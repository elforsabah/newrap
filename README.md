  METHOD checkbmsstartedassignments.

    " Lock in BMS status BEGONNEN (07_Change_Lock 3.5, C1).
    " PROLOGA's determination assignment_changed stamps Tour.ServiceAssignmentChangedAt
    " for every assign, unassign, move and resequence. We compare the assignments
    " about to be saved with the ones on the database; a started service that was
    " added to or removed from a tour fails the save with message 059.
    " Every affected tour fails, the message is given once per service and names
    " the tour the service is on in the database.
    " The order within the tour (TourSequence) is not compared.

    TYPES:
      BEGIN OF ty_asgmt,
        touruuid    TYPE /plce/pdtour_uuid,
        serviceuuid TYPE /plce/pdservice_uuid,
        removed     TYPE abap_boolean,
      END OF ty_asgmt,
      tt_asgmt        TYPE SORTED TABLE OF ty_asgmt WITH UNIQUE KEY touruuid serviceuuid,
      tt_tour_uuid    TYPE STANDARD TABLE OF /plce/pdtour_uuid WITH EMPTY KEY,
      tt_service_uuid TYPE SORTED TABLE OF /plce/pdservice_uuid WITH UNIQUE KEY table_line.

    DATA:
      lt_new_asgmt TYPE tt_asgmt,
      lt_old_asgmt TYPE tt_asgmt,
      lt_changed   TYPE STANDARD TABLE OF ty_asgmt WITH EMPTY KEY,
      lt_reported  TYPE tt_service_uuid,
      lv_msg_tour  TYPE /plce/pdtour_uuid.

    " Tours: id for the message
    READ ENTITIES OF /plce/r_pdtour IN LOCAL MODE
      ENTITY tour
        FIELDS ( touruuid tourid )
        WITH CORRESPONDING #( keys )
      RESULT DATA(lt_tours).

    " Assignments as they are about to be saved (transactional buffer)
    READ ENTITIES OF /plce/r_pdtour IN LOCAL MODE
      ENTITY tour BY \_serviceassignments
        FIELDS ( touruuid serviceuuid removed )
        WITH CORRESPONDING #( keys )
      RESULT DATA(lt_new).

    LOOP AT lt_new ASSIGNING FIELD-SYMBOL(<ls_new_raw>).
      INSERT VALUE #( touruuid    = <ls_new_raw>-touruuid
                      serviceuuid = <ls_new_raw>-serviceuuid
                      removed     = xsdbool( <ls_new_raw>-removed IS NOT INITIAL ) )
        INTO TABLE lt_new_asgmt.
    ENDLOOP.

    " Assignments as they are on the database
    DATA(lt_tour_uuid) = VALUE tt_tour_uuid( FOR ls_t IN lt_tours ( ls_t-touruuid ) ).
    SORT lt_tour_uuid.
    DELETE ADJACENT DUPLICATES FROM lt_tour_uuid.

    IF lt_tour_uuid IS NOT INITIAL.
      SELECT touruuid, serviceuuid, removed
        FROM /plce/r_pdtourserviceasgmt
        FOR ALL ENTRIES IN @lt_tour_uuid
        WHERE touruuid = @lt_tour_uuid-table_line
        INTO TABLE @DATA(lt_old).

      LOOP AT lt_old ASSIGNING FIELD-SYMBOL(<ls_old_raw>).
        INSERT VALUE #( touruuid    = <ls_old_raw>-touruuid
                        serviceuuid = <ls_old_raw>-serviceuuid
                        removed     = xsdbool( <ls_old_raw>-removed IS NOT INITIAL ) )
          INTO TABLE lt_old_asgmt.
      ENDLOOP.
    ENDIF.

    " Added, re-activated, removed or deleted assignments
    LOOP AT lt_new_asgmt ASSIGNING FIELD-SYMBOL(<ls_new>).
      READ TABLE lt_old_asgmt ASSIGNING FIELD-SYMBOL(<ls_old>)
        WITH TABLE KEY touruuid    = <ls_new>-touruuid
                       serviceuuid = <ls_new>-serviceuuid.
      IF sy-subrc <> 0 OR <ls_old>-removed <> <ls_new>-removed.
        APPEND <ls_new> TO lt_changed.
      ENDIF.
    ENDLOOP.

    LOOP AT lt_old_asgmt ASSIGNING <ls_old>.
      IF NOT line_exists( lt_new_asgmt[ touruuid    = <ls_old>-touruuid
                                        serviceuuid = <ls_old>-serviceuuid ] ).
        APPEND <ls_old> TO lt_changed.
      ENDIF.
    ENDLOOP.

    IF lt_changed IS INITIAL.
      RETURN.
    ENDIF.

    " Which of them are started in BMS
    DATA(lt_bms_started) = zcl_wr_pd_tour_helper=>get_bms_started_services(
      VALUE #( FOR ls_c IN lt_changed ( ls_c-serviceuuid ) ) ).

    IF lt_bms_started IS INITIAL.
      RETURN.
    ENDIF.

    LOOP AT lt_changed ASSIGNING FIELD-SYMBOL(<ls_changed>).

      READ TABLE lt_bms_started ASSIGNING FIELD-SYMBOL(<ls_started>)
        WITH TABLE KEY service_uuid = <ls_changed>-serviceuuid.
      IF sy-subrc <> 0.
        CONTINUE.
      ENDIF.

      " Every affected tour fails
      LOOP AT lt_tours ASSIGNING FIELD-SYMBOL(<ls_tour>)
        WHERE touruuid = <ls_changed>-touruuid.
        APPEND VALUE #( %tky = <ls_tour>-%tky ) TO failed-tour.
      ENDLOOP.

      " The message once per service, on the tour it is on in the database
      IF line_exists( lt_reported[ table_line = <ls_changed>-serviceuuid ] ).
        CONTINUE.
      ENDIF.
      INSERT <ls_changed>-serviceuuid INTO TABLE lt_reported.

      lv_msg_tour = <ls_changed>-touruuid.
      LOOP AT lt_old_asgmt ASSIGNING <ls_old>
        WHERE serviceuuid = <ls_changed>-serviceuuid
          AND removed     = abap_false.
        lv_msg_tour = <ls_old>-touruuid.
        EXIT.
      ENDLOOP.

      LOOP AT lt_tours ASSIGNING <ls_tour>
        WHERE touruuid = lv_msg_tour.

        APPEND VALUE #( %tky = <ls_tour>-%tky
                        %msg = new_message(
                                 id       = 'Z_MSG_SVR_TOUR_EXT'
                                 number   = '059'
                                 severity = if_abap_behv_message=>severity-error
                                 v1       = condense( |{ <ls_started>-reference_id ALPHA = OUT }| )
                                 v2       = |{ <ls_tour>-tourid ALPHA = OUT }| )
                      ) TO reported-tour.
        EXIT.

      ENDLOOP.

    ENDLOOP.

  ENDMETHOD.
