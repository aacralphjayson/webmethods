# SLED intake: PLCWebMethods validation checklist

## Quick Create: case, draft and submission

- [x] [SubmitQCDraft](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L237)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `formname`, `content`, `dept_code`, `dept_case_num`, `is_new_case`, `qc_attachment_keys`, `xml_key`
  - Call site: [QCAdvanced.js:2302](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L2302)

- [x] [GetQCDraft](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L279)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `formname`
  - Call site: [QCAdvanced.js:6194](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6194)

- [x] [GetQCDraftByKey](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L308)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `key`
  - Call site: [QCAdvanced.js:6232](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6232)

- [x] [DeleteQCDraftByKey](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L336)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `key`
  - Call site: [QCAdvanced.js:9160](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L9160)

- [x] [DeleteQCDraft](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L361)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `formname`
  - Call site: [QCAdvanced.js:6237](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6237)

- [x] [LoadDraftList](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L4843)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `formname`
  - Call site: [QCAdvanced.js:9080](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L9080)

- [x] [SubmitQC](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L477)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `jsoncasesubmission`, `jsonmisc`, `jsoninfotab`, `jsonnames`, `jsonexistingnames`, `jsonitems`, `jsonexistingitems`, `jsoncontainers`, `jsonreferences`, `batchseq`, `receivedBy`, `receivedDate`, `receivedTime`, `prelogseq`, `auxdata`, `rmscasecustody`, `jsonlpnames`, `jsonnamerefrec`, `testkey`, `jsondistributions`, `qcAttachmentKeys`, `xmlKey`, `offensecodes`, `redirectnameslist`, `preloglimsdata`
  - Call site: [QCAdvanced.js:6870](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6870)

- [x] [ValidateSubmitQC](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L631)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `jsoncasesubmission`, `jsonmisc`, `jsoninfotab`, `jsonnames`, `jsonitems`, `jsonexistingitems`, `jsonexistingnames`, `jsoncontainers`, `jsonreferences`, `jsondistributions`, `offensecodes`
  - Call site: [QCAdvanced.js:7053](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7053)

- [x] [SignHighVolume](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L580)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `submissionkeys`, `printReceipt`
  - Call site: [QCAdvanced.js:1414](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L1414)

- [x] [CreateEmptyCases](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2561)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `casecount`
  - Call site: [QCAdvanced.js:14428](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14428)

- [x] [QCSearchCase](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2590)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `jsonqcsearch`, `jsoncasesubmission`
  - Call site: [QCAdvanced.js:667](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L667)

- [x] [QCDefaultSearchCase](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L4395)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCaseNumber`, `firstName`, `lastName`, `departmentCode`, `requestID`, `prelogNameSeqList`, `isPrelog`, `isPrelogLIMS`, `prelogNameSubmissionNumber`
  - Call site: [QCAdvanced.js:9679](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L9679)

- [x] [SearchSDSCaseByLabNumber](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2820)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `labcasenumber`, `departmentcode`, `isSDHistoricalCase`
  - Call site: [QCAdvanced.js:722](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L722)

- [x] [CheckCaseExistence](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L4880)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `labCase`
  - Call site: [QCAdvanced.js:6514](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6514)

- [x] [ValidateQuickCreateReference](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L35330)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `referenceType`, `referenceText`
  - Call site: [QCAdvanced.js:5458](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L5458)

- [x] [GetCaseLastContainer](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L21391)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `casekey`
  - Call site: [QCAdvanced.js:6138](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6138)

- [x] [GetProsNo](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L20726)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `deptCase`, `deptCode`, `labCase`
  - Call site: [QCAdvanced.js:6652](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6652)

- [x] [GetCaseTypePriority](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L32495)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `CASE_TYPE`
  - Call site: [QCAdvanced.js:14137](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14137)

- [x] [GetCaseJacket](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L35260)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `casekey`, `deptcase`
  - Call site: [QCAdvanced.js:14476](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14476)

## Bulk intake and external case lookups

- [ ] [DeleteBulkIntakeCase](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L1553)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `casekey`
  - Call site: [QCAdvanced.js:6631](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L6631)

- [ ] [LoadBulkIntakeCase](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L913)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `barcodetxt`, `jsoncasesubmission`, `jsonmisc`, `jsonnames`
  - Call site: [QCAdvanced.js:7722](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7722)

- [ ] [LoadCaseDataFromURN](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L702)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `urn`, `jsoncasesubmission`, `jsonnames`, `editstate`
  - Call site: [QCAdvanced.js:7241](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7241)

- [ ] [LoadCaseDataFromLabCaseNumber](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L765)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `labcasenumber`, `jsoncasesubmission`
  - Call site: [QCAdvanced.js:7656](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7656)

- [ ] [LoadCaseDataOMNIFromURN](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L811)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `urn`, `jsoncasesubmission`, `jsonnames`, `editstate`
  - Call site: [QCAdvanced.js:7292](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7292)

- [ ] [LoadCaseDataOMNIFromArrestNumber](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L844)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `arrestnumber`, `jsoncasesubmission`, `jsonnames`, `editstate`
  - Call site: [QCAdvanced.js:7342](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7342)

- [ ] [LoadCaseDataOMNIFromCSU](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L877)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `csuyear`, `csunumber`
  - Call site: [QCAdvanced.js:7373](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7373)

- [ ] [LoadCaseDataFromVoucherNumber](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2723)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `vouchernumber`, `jsoncasesubmission`, `jsonnames`, `jsonitems`, `editstate`
  - Call site: [QCAdvanced.js:7972](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L7972)

- [ ] [LoadCaseLogData](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2780)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `labcasenumber`, `jsoncasesubmission`, `jsonnames`, `jsonitems`, `itemsToImport`
  - Call site: [QCAdvanced.js:8035](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L8035)

- [ ] [LoadItemsCaselog](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2852)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `labcasenumber`
  - Call site: [QCAdvanced.js:12911](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L12911)

- [ ] [EvidenceTracker](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L13030)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCaseNumber`
  - Call site: [QCAdvanced.js:10821](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10821)

- [ ] [GetETCaseFullData](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L13168)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `items`, `parameters`
  - Call site: [QCAdvanced.js:10724](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10724)

- [ ] [RMSInterfaceSearchCase](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L13814)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `casenumber`, `agency`
  - Call site: [QCAdvanced.js:11184](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L11184)

- [ ] [IsBPDCounty](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L13996)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `string departmentCode`
  - Call site: [QCAdvanced.js:11607](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L11607)

- [ ] [GetProficiencyTestCase](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L14321)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `testkey`
  - Call site: [QCAdvanced.js:11854](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L11854)

## Prelog intake and service requests

- [ ] [CaseSearch](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L8841)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)<br>[LIMSPrelog/PrelogDashboard.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogDashboard.aspx)
  - Inputs: `deptCaseNum`, `deptCode`, `fromDashboard`, `labcase`
  - Call site: [PrelogClientCore.js:7](1/BEASTiLIMS/LIMSPrelog/JavaScripts/PrelogClientCore.js#L7)

- [ ] [SubmitPrelog](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L8986)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `header`, `names`, `items`, `itemsforremoval`, `namesforremoval`, `distributionforremoval`, `submissionattachments`, `opcode`, `currentdeptcasenum`, `newdeptcasenum`, `distribution`
  - Call site: [CasePrelog.js:1027](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L1027)

- [ ] [GetPrelogData](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9049)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `header`, `keylist`, `addNewSubmission`, `fromSubRedirect`, `dictHeader`
  - Call site: [CasePrelog.js:211](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L211)

- [ ] [SetPrelogGlobals](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9228)
  - Pages: [LIMSPrelog/PrelogDashboard.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogDashboard.aspx)
  - Inputs: `header`
  - Call site: [PrelogDashboard.aspx:121](1/BEASTiLIMS/LIMSPrelog/PrelogDashboard.aspx#L121)

- [ ] [CheckPrelogExistence](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9485)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `deptCaseNum`, `deptCode`
  - Call site: [CasePrelog.js:5230](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L5230)

- [ ] [ValidateServiceRequest](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L26464)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `submissionnumber`, `deptcase`, `deptcode`
  - Call site: [CasePrelog.js:4044](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L4044)

- [ ] [ImportTiburonSubmission](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9672)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `keylist`, `itemkeylist`, `namekeylist`
  - Call site: [CasePrelog.js:4463](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L4463)

- [ ] [GetRemoteSubmissionInfo](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9710)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `deptCaseNum`, `deptCode`, `subNum`, `caseKey`
  - Call site: [CasePrelog.js:4404](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L4404)

- [ ] [GetPrelogCaseFromBarcode](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9299)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `barcode`, `usespreloglimssearch`
  - Call site: [QCAdvanced.js:11682](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L11682)

- [ ] [GetPrelogTran](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L4985)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`, `isPDF417`
  - Call site: [QCAdvanced.js:9974](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L9974)

- [ ] [GetPrelogNames](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L5088)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`, `isPrelogLIMSSearch`, `LIMSLabCaseNumber`
  - Call site: [QCAdvanced.js:10233](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10233)

- [ ] [GetPrelogExtraInfo](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L5182)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`
  - Call site: [QCAdvanced.js:10199](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10199)

- [ ] [GetPrelogItems](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L5253)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`
  - Call site: [QCAdvanced.js:10217](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10217)

- [ ] [GetPrelogItemsForResubmission](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L5458)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`
  - Call site: [QCAdvanced.js:10249](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10249)

- [ ] [GetPrelogNamesForResubmission](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L21257)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`
  - Call site: [QCAdvanced.js:10270](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10270)

- [ ] [GetPrelogLIMSLinkedNames](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L21339)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`, `prelogSequence`, `LIMSLabCaseNumber`
  - Call site: [QCAdvanced.js:10160](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L10160)

- [ ] [GetSRDetailsItemAnswers](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L12692)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)<br>[PrelogBatchIntake.aspx](1/BEASTiLIMS/PrelogBatchIntake.aspx)
  - Inputs: `departmentCaseNumber`, `itemNumber`, `submissionNumber`
  - Call site: [QCAdvanced.js:4181](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L4181)

- [ ] [RetrieveItemAttributesPrelog](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L12832)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `itemtype`
  - Call site: [CasePrelog.js:2790](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L2790)

- [ ] [FormPrelogNameLinkTable](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L25993)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `names`, `namelinksavedtext`
  - Call site: [CasePrelog.js:3576](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L3576)

- [ ] [CheckRequiredNameLink](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L25955)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)<br>[LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `itemtype`
  - Call site: [QCAdvanced.js:3675](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L3675)

- [ ] [CheckRequiredDescription](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L27186)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `itemtype`
  - Call site: [CasePrelog.js:4301](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L4301)

- [ ] [GetLIMSDistribution](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L27228)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`, `departmentCaseNumber`, `submissionNumber`
  - Call site: [QCAdvanced.js:13624](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L13624)

- [ ] [FormPrelogRedirectItemList](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L27394)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentcase`, `departmentcode`, `submissionnumber`
  - Call site: [QCAdvanced.js:13689](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L13689)

- [ ] [UpdateInsertPrelogRecord](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L27477)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentcase`, `departmentcode`, `submissionnumber`, `jsonitemredirect`, `newlabcode`, `ischangelabcode`, `existingredirectnames`
  - Call site: [QCAdvanced.js:13817](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L13817)

- [ ] [GetPrelogPictureMask](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L5842)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)<br>[LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)<br>[LIMSPrelog/PrelogDashboard.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogDashboard.aspx)
  - Inputs: `departmentCode`
  - Call site: [QCAdvanced.js:12016](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L12016)

- [ ] [GetDepartmentPictureMask](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L5823)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `departmentCode`
  - Call site: [QCAdvanced.js:12016](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L12016)

- [ ] [GetDeptPersEmail](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L32524)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)<br>[LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `attentionValue`
  - Call site: [QCAdvanced.js:13533](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L13533)

- [ ] [GetFilteredServiceRequests](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L32636)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `section`
  - Call site: [QCAdvanced.js:14370](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14370)

## Items, attachments and department details

- [ ] [AddDepartment](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L2905)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `deptcode`, `deptname`, `active`, `email`, `mailingAddress`, `depttype`
  - Call site: [QCAdvanced.js:1559](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L1559)

- [ ] [RetrieveItemAttributes](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L4147)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)<br>[PrelogBatchIntake.aspx](1/BEASTiLIMS/PrelogBatchIntake.aspx)
  - Inputs: `itemtype`, `ecn`
  - Call site: [QCAdvanced.js:8230](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L8230)

- [ ] [GetItemFromBarcodeQC](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L32551)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `barcode`, `casekey`
  - Call site: [QCAdvanced.js:14326](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14326)

- [ ] [DeleteQCImages](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L18722)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)<br>[PrelogBatchIntake.aspx](1/BEASTiLIMS/PrelogBatchIntake.aspx)
  - Inputs: `qcattachmentkeys`
  - Call site: [QCAdvanced.js:14039](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14039)

- [ ] [CheckItemPrelogAttachment](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L33483)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `guid`, `fldnum`, `prelogmode`, `itemnum`, `subnum`
  - Call site: [QCAdvanced.js:14276](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14276)

- [ ] [CheckQCItemAttachment](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L33519)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `itemnum`, `qcimagekeys`
  - Call site: [QCAdvanced.js:14149](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14149)

- [ ] [DeleteQCItemAttachments](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L33549)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `itemnum`, `qcimagekeys`
  - Call site: [QCAdvanced.js:13904](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L13904)

- [ ] [DeleteTemporaryItemAttachmentFolder](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L33579)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `guid`, `rownumber`, `prelogmode`
  - Call site: [QCAdvanced.js:14204](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14204)

- [ ] [DeleteTemporaryItemAttachmentGuidFolder](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L33614)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `guid`, `type`
  - Call site: [QCAdvanced.js:14219](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14219)

- [ ] [UpdateQCItemAttachment](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L33673)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `newitemnum`, `previtemnum`, `qcimagekeys`
  - Call site: [QCAdvanced.js:14162](1/BEASTiLIMS/JavaScripts/QCAdvanced.js#L14162)

## Prelog configuration and county access

- [ ] [GetConfigDBGrid](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9508)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `gridname`, `gridsetup`, `sqlcondition`
  - Call site: [PrelogConfig.js:227](1/BEASTiLIMS/LIMSPrelog/JavaScripts/PrelogConfig.js#L227)

- [ ] [GetConfigDBPanel](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9528)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `mode`, `header`
  - Call site: [PrelogConfig.js:300](1/BEASTiLIMS/LIMSPrelog/JavaScripts/PrelogConfig.js#L300)

- [ ] [AddEditPrelogUser](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9556)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `header`, `mode`, `sqlcondition`
  - Call site: [PrelogConfig.js:98](1/BEASTiLIMS/LIMSPrelog/JavaScripts/PrelogConfig.js#L98)

- [ ] [DeletePrelogUser](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9600)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `header`, `mode`
  - Call site: [PrelogConfig.js:115](1/BEASTiLIMS/LIMSPrelog/JavaScripts/PrelogConfig.js#L115)

- [ ] [SetNewPrelogPassword](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9632)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `userid`, `userpassword`, `userrpassword`
  - Call site: [PrelogConfig.js:646](1/BEASTiLIMS/LIMSPrelog/JavaScripts/PrelogConfig.js#L646)

- [ ] [GetCountyData](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L26699)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `userID`, `selCountyCode`, `selDeptCode`
  - Call site: [PrelogConfigTAB1Users.aspx:667](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx#L667)

- [ ] [SaveCountyData](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L26766)
  - Pages: [LIMSPrelog/PrelogConfigTAB1Users.aspx](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx)
  - Inputs: `userID`, `saveData`
  - Call site: [PrelogConfigTAB1Users.aspx:831](1/BEASTiLIMS/LIMSPrelog/PrelogConfigTAB1Users.aspx#L831)

## Prelog summary and receipts

- [ ] [GetDBGridHtml](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9093)
  - Pages: [LIMSPrelog/CaseSummary.aspx](1/BEASTiLIMS/LIMSPrelog/CaseSummary.aspx)
  - Inputs: `gridName`
  - Call site: [CaseSummary.js:94](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CaseSummary.js#L94)

- [ ] [GetPrelogReport](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9124)
  - Pages: [LIMSPrelog/CasePrelog.aspx](1/BEASTiLIMS/LIMSPrelog/CasePrelog.aspx)
  - Inputs: `receiptType`
  - Call site: [CasePrelog.js:1560](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CasePrelog.js#L1560)

- [ ] [PrintReport](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9254)
  - Pages: [LIMSPrelog/CaseSummary.aspx](1/BEASTiLIMS/LIMSPrelog/CaseSummary.aspx)
  - Inputs: `dataKey`
  - Call site: [CaseSummary.js:44](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CaseSummary.js#L44)

- [ ] [GetSubmissionReport](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L9278)
  - Pages: [LIMSPrelog/CaseSummary.aspx](1/BEASTiLIMS/LIMSPrelog/CaseSummary.aspx)
  - Inputs: `dataKey`
  - Call site: [CaseSummary.js:44](1/BEASTiLIMS/LIMSPrelog/JavaScripts/CaseSummary.js#L44)

## Shared PLCURI calls used by intake

- [ ] [GetPLCWebParameters](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L1648)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `methodname`, `additional Request.Form keys / method-specific values`
  - Call site: [Utility.js:965](1/BEASTiLIMS/PLCWEBCOMMON/JavaScripts/Utility.js#L965)

- [ ] [CheckPLCUri](1/BEASTiLIMS/PLCWEBCOMMON/PLCWebMethods.asmx.cs#L16728)
  - Pages: [QuickCreate_Advanced.aspx](1/BEASTiLIMS/QuickCreate_Advanced.aspx)
  - Inputs: `plcuri_key`
  - Call site: [Utility.js:1109](1/BEASTiLIMS/PLCWEBCOMMON/JavaScripts/Utility.js#L1109)
