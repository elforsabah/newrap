 // 30.11.2026 BMS status visible on the service page (07 §3.2)
  @EndUserText.label: 'BMS-Status'
  /PLCE/R_PDService._ExtCustom.zz_bms_status,


  @Metadata.layer: #CUSTOMER
@UI.updateHidden: #(zz_bms_edit_locked)
annotate view /PLCE/C_PDMNLServiceWR with
{
  // Copy of PROLOGA's facets (MDE layer #CORE, state 30.11.2026) plus the
  // BMS header facet. A layer replaces the whole array, so the copy must be
  // refreshed when PROLOGA changes its facets.
  @UI.facet: [{
      id: 'F0_CoreDefault',
      type: #FIELDGROUP_REFERENCE,
      targetElement: '_ServiceCore',
      targetQualifier: 'DefaultInformation'
    },
    {
      id: 'F1_CoreDefault',
      type: #FIELDGROUP_REFERENCE,
      targetElement: '_ServiceCore',
      targetQualifier: 'GeneralInformation'
    },
    {
      id: 'F2_CoreDefault',
      type: #FIELDGROUP_REFERENCE,
      targetElement: '_ServiceCore',
      targetQualifier: 'Location'
    },
    {
      id: 'F3_CoreDefault',
      type: #FIELDGROUP_REFERENCE,
      targetElement: '_ServiceCore',
      targetQualifier: 'Scheduling'
    },
    {
      id: 'F4_CoreDefault',
      type: #FIELDGROUP_REFERENCE,
      targetElement: '_ServiceCore',
      targetQualifier: 'Admin'
    },
    {
      id: 'F10_WRDefault',
      type: #FIELDGROUP_REFERENCE,
      targetQualifier: 'WR_Default'
    },
    {
      id: 'H1_BmsStatus',
      purpose: #HEADER,
      type: #DATAPOINT_REFERENCE,
      targetQualifier: 'BmsStatus'
    }]
  ServiceUUID;

  @UI.hidden: true
  zz_bms_edit_locked;

  @UI.dataPoint: { qualifier: 'BmsStatus', title: 'BMS-Status' }
  @UI.fieldGroup: [{ qualifier: 'WR_Default', position: 10, label: 'BMS-Status' }]
  zz_bms_status;
}
