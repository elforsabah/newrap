@Metadata.layer: #CUSTOMER
@UI: {
lineItem: [{ criticality: 'service_criticality' }]
}
annotate entity /PLCE/C_PDMNLServiceWR with

{
@UI.lineItem: [
{ position: 190, importance: #HIGH },
{
type                : #FOR_ACTION,
dataAction          : 'assignworkarea',   // bound action name
label               : 'Arbeitsbereich zuweisen',
iconUrl: 'sap-icon://wrench',
//      requiresSelection   : false,              // => global action
invocationGrouping  : #CHANGE_SET,        // optional
emphasized          : true,               // optional
position            : 100,
importance          : #HIGH

},
{ 
type                : #FOR_ACTION,
dataAction          : 'adjusttime',   // bound action name
label               : 'Zeitanpassung ändern',
iconUrl: 'sap-icon://wrench',
//        requiresSelection   : false,              // => global action
invocationGrouping  : #CHANGE_SET,        // optional
emphasized          : true,               // optional
position            : 100,
importance          : #HIGH
}, 
{
type                : #FOR_ACTION,
dataAction          : 'terminateservice',   // bound action name
label               : 'Service stornieren',
iconUrl: 'sap-icon://wrench',
invocationGrouping  : #CHANGE_SET,        // optional
emphasized          : true,               // optional
position            : 100,
importance          : #HIGH

},
{
type                : #FOR_ACTION,
dataAction          : 'anlageaendern',   // bound action name
label               : 'Anlage ändern',
iconUrl: 'sap-icon://wrench',
invocationGrouping  : #CHANGE_SET,        // optional
emphasized          : true,               // optional
position            : 100,
importance          : #HIGH

}
]
@EndUserText.label: 'Fachbereich'
@UI.selectionField: [{position: 20}]
@Consumption.valueHelpDefinition: [
{
entity         : { name: 'ZZPD_WORKREA_VH', element: 'WorkArea' },
label          : 'Workarea',
useForValidation: true
}
]
zz_tech_fachbe;
@EndUserText.label: 'Termin-Diskrepanz'
zz_discrepancy; // Termin-Diskrepanz
@EndUserText.label: 'Reaktionszeit'
zz_reactiontime; // “Reaktionszeit
@EndUserText.label: 'Fahrzeuginfo'
zz_vehicleinfo;  // Fahrzeuginfo
@EndUserText.label: 'Zeitanpassung in Min'
@UI.lineItem: [{ position: 131, importance: #HIGH } ]
zz_timeadjust_display; // Zeitanpassung
@UI.hidden: true
service_criticality;
//  @UI.hidden: true
@EndUserText.label: 'main Criticallity'
@UI.lineItem: [{ position: 135, importance: #HIGH , hidden: true } ]
zz_main_pos_criticality;
@EndUserText.label: 'Entsorgungsanlage'
@UI.lineItem: [{ position: 132, importance: #HIGH } ]
wdplantnr;
@UI.lineItem: [{ position: 137, importance: #HIGH , criticality: 'zz_main_pos_criticality'} ]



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
  
  _ExtCustomHelper.wdplantnr as order_wdplantnr
  
}
  
extend view entity /PLCE/C_PDMNLServiceWR with
  association [0..1] to /PLCE/C_PDMNLTourWR as _TourForRefresh 
    on $projection.TourId = _TourForRefresh.TourId
      
{
  /PLCE/R_PDService._ExtCustom.zz_tech_fachbe,
  /PLCE/R_PDService._ExtCustom.zz_discrepancy,
   
  @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_WR_SERVICE_EXTEND_CALC'
  virtual service_criticality : abap.int1,
  
  /PLCE/R_PDService._ExtCustom.zz_reactiontime,
  /PLCE/R_PDService._ExtCustom.zz_vehicleinfo,
  
  @UI.hidden: true
  /PLCE/R_PDService._ExtCustom.zz_timeadjustment,
   
  @ObjectModel.virtualElement: true
  @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_WR_SERVICE_EXTEND_CALC'
  @EndUserText.label: 'Zeitanpassung in Min'
  virtual zz_timeadjust_display : abap.char(35),
  
  @ObjectModel.virtualElement: true
  @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_WR_SERVICE_EXTEND_CALC'
  @EndUserText.label: 'Hauptposition Kritikalität'
  virtual zz_main_pos_criticality : abap.int1,
  
//  @EndUserText.label: 'Hauptposition'
//  /PLCE/R_PDService._ExtCustom.zz_pobjnr_main,
  
    @EndUserText.label: 'Hauptposition'
  /PLCE/R_PDService._ExtCustom.zz_informational_group,

  @EndUserText.label: 'Entsorgungsanlage'
  @UI.lineItem: [{ position: 132, importance: #HIGH }]
  /PLCE/R_PDService._ExtCustom.order_wdplantnr,
  _TourForRefresh

  
}


extend view entity /PLCE/C_PDMNLServiceWR with
  association [0..1] to /PLCE/C_PDMNLTourWR as _TourForRefresh 
    on $projection.TourId = _TourForRefresh.TourId
      
{
  /PLCE/R_PDService._ExtCustom.zz_tech_fachbe,
  /PLCE/R_PDService._ExtCustom.zz_discrepancy,
   
  @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_WR_SERVICE_EXTEND_CALC'
  virtual service_criticality : abap.int1,
  
  /PLCE/R_PDService._ExtCustom.zz_reactiontime,
  /PLCE/R_PDService._ExtCustom.zz_vehicleinfo,
  
  @UI.hidden: true
  /PLCE/R_PDService._ExtCustom.zz_timeadjustment,
   
  @ObjectModel.virtualElement: true
  @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_WR_SERVICE_EXTEND_CALC'
  @EndUserText.label: 'Zeitanpassung in Min'
  virtual zz_timeadjust_display : abap.char(35),
  
  @ObjectModel.virtualElement: true
  @ObjectModel.virtualElementCalculatedBy: 'ABAP:ZCL_WR_SERVICE_EXTEND_CALC'
  @EndUserText.label: 'Hauptposition Kritikalität'
  virtual zz_main_pos_criticality : abap.int1,
  
//  @EndUserText.label: 'Hauptposition'
//  /PLCE/R_PDService._ExtCustom.zz_pobjnr_main,
  
    @EndUserText.label: 'Hauptposition'
  /PLCE/R_PDService._ExtCustom.zz_informational_group,

  @EndUserText.label: 'Entsorgungsanlage'
  @UI.lineItem: [{ position: 132, importance: #HIGH }]
  /PLCE/R_PDService._ExtCustom.order_wdplantnr,
  _TourForRefresh

  
}



zz_informational_group;
//  zz_pobjnr_main;
}
