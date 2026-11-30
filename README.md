  @EndUserText.label: 'Entsorgungsanlage'
  @UI.lineItem: [{ position: 132, importance: #HIGH }]
  /PLCE/R_PDService._ExtCustom.order_wdplantnr,

  // 30.11.2026 lock in BMS status BEGONNEN: read by @UI.updateHidden (07 §3.2)
  @UI.hidden: true
  /PLCE/R_PDService._ExtCustom.zz_bms_edit_locked,

  _TourForRefresh
