# QIS Offline Audit V3.6 Corrective Photos Final Complete
Adds optional multi-select Corrective Photos for OBQ and Inline. Corrective photos are stored offline separately and sent through QIS fields image_append2 and image_append_original_name2. Keeps V2.6.1 master data, Prime Issue mapping, sync repair, Location rules, database qis-v17, and Created by Dennis.

### V3.6 review gate update
- OBQ sends `review_gate=OKR`.
- Inline sends `review_gate=IKR`.


### V3.6 field and master-data update
- OBQ and Inline use the same 13 Location Code values.
- OBQ RP Number is a required free-text field, not a fixed list.
- Defect mappings loaded from Defect code OBQ.xlsx and Defect code Inline.xlsx.
- Review gates remain OBQ=OKR and Inline=IKR.


### V3.6 Action and Priority options
- Action: Audit, Engineering Change Order, No Action Needed, Test, RP Pack Review.
- Priority: High, Medium, Low, HS Operations, Pack Improvement, No Defect, 100% Defect.


### V3.6
- Restored Rework in Priority.


### V3.6 field update
- Removed Critical Item and Dimension.
- Added manual Contributor, Shade Sequence, QP Group Number.
- Added Material Type: Fabric/Leather.
- Added Smell Check and Shedding Check: Good/Bad.


### V3.6
- Renamed MO/PO label to MO/PO Number.


### V3.6
- Renamed Item label to Item Number.


### V3.6
- Renamed Line/Cell label to Line/Cell Number.


### V3.6 clean-install build
- Fresh install package with a fixed signing key for future updates built from this same project.
- Keep `app/qis-release.jks` unchanged in future versions.
- OBQ uses OKR; Inline uses IKR.
- Includes all field changes through V3.5.


#### V3.6.1 field behavior update
- Quantity Defective no longer changes Priority automatically.
- Prime Issue is optional and may be left blank.


#### V3.6.2 cleanup update
- Removed RP Number from OBQ and Inline UI, validation, offline record, export/payload.
- Removed Created by Dennis from the UI.
- Location Code remains visible when applicable but is optional for OBQ and Inline; blank values submit as blank.
- Quantity Defective does not change Priority automatically.
- Prime Issue remains optional.
