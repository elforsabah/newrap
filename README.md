extend view entity /PLCE/R_PDServiceExtCustom with
  association [0..1] to ZI_WR_SERVICE_EXTCUSTOM as _ExtCustomHelper
    on _ExtCustomHelper.ServiceUUID = $projection.ServiceUUID
{
  /plce/tpdsrvcst.zz_tech_fachbe,
  /plce/tpdsrvcst.zz_discrepancy,
  /plce/tpdsrvcst.zz_reactiontime,
  /plce/tpdsrvcst.zz_vehicleinfo,
  /plce/tpdsrvcst.zz_order_date,
  /plce/tpdsrvcst.zz_timeadjustment,
  _ExtCustomHelper.zz_pobjnr_main,
  _ExtCustomHelper.zz_informational_group,
  /plce/tpdsrvcst.wdplantnr,
  /plce/tpdsrvcst.zz_bms_status,

  _ExtCustomHelper.wdplantnr as order_wdplantnr,

  // 30.11.2026 lock in BMS status BEGONNEN: true hides the Edit button (07 §3.2)
  @EndUserText.label: 'Bearbeiten gesperrt (BMS begonnen)'
  cast( case /plce/tpdsrvcst.zz_bms_status
          when 'BEGONNEN' then 'X'
          else ''
        end as abap_boolean ) as zz_bms_edit_locked
}
