<img width="1408" height="856" alt="image" src="https://github.com/user-attachments/assets/f7d2efa8-2122-4828-a48e-e20365548cd1" />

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
  
  //   // lock in BMS status BEGONNEN: true hides the Edit button (07 §3.2)
@EndUserText.label: 'Bearbeiten gesperrt (BMS begonnen)'
  cast( case /plce/tpdsrvcst.zz_bms_status
          when 'BEGONNEN' then 'X'
          else ''
        end as abap_boolean ) as zz_bms_edit_locked
}
  

extension implementation in class zbp_e_bp_r_pdmnlservice_ext unique;

extend behavior for Service
{

  action ( precheck, features : global ) assignworkarea parameter ZAE_D_WORKAREA_AB result [0..*] $self;
  action ( precheck, features : global ) adjusttime parameter ZAE_D_adjusttime_AB result [0..*] $self;

  action ( precheck, features : global ) anlageaendern parameter ZAE_D_ANLAGE_AENDERN_AB result [0..*] $self;


  validation checkBmsNotStarted on save { create; update; }


  action ( precheck, features : global ) terminateservice
    parameter ZAE_D_TERMINATE_SERVICE
    result [0..*] $self;


  //determination determination PopulateExtCustomFromOrder on modify { create; update; }
determination PopulateExtCustomFromOrder on modify
{
  create;
  update;

}



  side effects
  {

    action adjusttime affects $self, entity _ExtCustom;
    action assignworkarea affects $self;
    action terminateservice affects $self;
    action anlageaendern affects $self , entity _ExtCustom;
  }

}

extend behavior for ServiceTask
{
}

extend behavior for ExtCustom
{
  mapping for /plce/tpdsrvcst
    {
      zz_tech_fachbe    = zz_tech_fachbe;
      zz_vehicleinfo    = zz_vehicleinfo;
      zz_discrepancy    = zz_discrepancy;
      zz_reactiontime   = zz_reactiontime;
      zz_order_date     = zz_order_date;
      zz_timeadjustment = zz_timeadjustment;
      zz_pobjnr_main    = zz_pobjnr_main;
      zz_informational_group = zz_informational_group;
      zz_bms_status     = zz_bms_status;
      wdplantnr   = wdplantnr;
    }

  field ( readonly : update ) zz_tech_fachbe;
  field ( readonly : update ) zz_vehicleinfo;
  field ( readonly : update ) zz_discrepancy;
  field ( readonly : update ) zz_reactiontime;
  field ( readonly : update ) zz_order_date;
  field ( readonly : update ) zz_timeadjustment;
  field ( readonly : update ) zz_pobjnr_main;
  field ( readonly : update ) zz_informational_group;
  field ( readonly : update ) WDPLANTNR;
}
