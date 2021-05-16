## People
PMR, Daniel Meitchen, Shweata N. Hegde

## Vision 
Daniel Meitchen: _While the research ecosystem is moving towards increased openness, the speed of this shift varies. For example, the process of ethical review and appraisal of scholarly research remains largely hidden from the public and even from interested observers, which impedes standardization, harmonization and interoperability, both within and across communities. A recent development in parts of biomedicine and related fields has been the systematic addition of ethics statements in publications, so as to provide some information about the ethical aspects of the reported research. Here, we propose to mine such statements for information about the process and to convert this into structured information._

More on the idea here: https://github.com/Daniel-Mietchen/ideas/issues/499

## Directions (2021-05-07)
- Create a dictionary with commonly used phrases (engrams) in Ethics Statements
- Pull out identifiers from these statements
- Pull out Ethics Committees and add them to Wikidata

## Initial Exploration - Shweata
- I wanted to get a feel for how many papers have Ethics Statements. I tried an exploratory topic-wise breakdown on a corpus of 100. In some cases, the papers didn't have an explicit Ethics Statement section and were buried within the methods. 

#### Clinical Research related to cancer
```
pygetpapers -q "(PUB_TYPE:'Clinical Trial') AND ('cancer')" -k 100 -o e_cancer_clinical_trial -x   
ami -p e_cancer_clinical_trial section
```
From a rough skim through using Windows directory search bar, I found almost all the papers have Ethics Statements. However, the placement of the statement within the paper, varied. 

#### Stem Cell Research:
```
pygetpapers -q "stem cell" -k 100 -o e_stem_cell -x
ami -p e_stem_cell section
````
Roughly 20-25% of the papers had Ethics Statements. 

#### Genetically Modified Crops

```
pygetpapers -q "genetically modified crops" -k 100 -o e_genetically_modified_crops -x
ami -p e_genetically_modified_crops section
```
Most of the hits were false positives (i.e., had nothing to do with GM crops). ~10-15 papers had Ethics Statement. 

#### Transgenic Plants
```
pygetpapers -q "transgenic plants" -k 100 -o e_transgenic_plants -x
ami -p e_transgenic_plants section
```
None had Ethics Statements. 
### Common Phrases in Ethics Statement:
- not required/ not applicable
```
-<notes>
<title>Declarations</title>
 -<notes id="FPar1">
 <title>Ethics approval and consent to participate</title>
<p id="Par41">Not applicable.</p>
```
- reviewed and approved by
- informed consent
- human participants
- animal study
- written informed consent
- potentially identifiable images  
...
```
<p>The studies involving human participants were reviewed and approved by the Research Ethics Committee of the Ninth People’s Hospital (approval NO. SH9H-2020-TK60-1).
 The patients/participants provided their written informed consent to participate in this study.
 The animal study was reviewed and approved by Animal Care and Use Committee of Shanghai Jiao Tong University Affiliated Ninth People’s Hospital (approval NO. SH9H-2020-A132-1).
Written informed consent was obtained from the individual(s) for the publication of any potentially identifiable images or data included in this article.</p>
```
_PMC8049442_
#### Hard to get structured information
- our institute committee (makes it hard to pull out the organization name)
```
<p>The study involving clinical outcome of human participants was reviewed and approved by Institutional Review Board. /
The patients/participants provided their written informed consent before treatment.</p>
```
_PMC8019941_
- national and institution requirements (which nation? which institute?)

## Resources:
- https://en.wikipedia.org/wiki/Ethics_committee_(European_Union)
- https://en.wikipedia.org/wiki/Institutional_review_board

### Meeting 2021-05-10
#### Build a manual dictionary with frequently used n-grams in Ethics Statements. 

### An example of well written Ethics Statement:
```
<?xml version="1.0" encoding="UTF-8"?>

-<notes id="FPar1">

<title>Ethics approval and consent to participate</title>

<p id="Par76">The study has been approved by the medical ethics committee Utrecht (MEC18/712). The medical ethics committee Utrecht belongs to the UMC Utrecht and the Prinses Máxima Center. Reference number SL/rc/19/009541. The study will be conducted according to the principles of the Declaration of Helsinki (10th version, Fortaleza 2013) and in concordance with the Dutch Medical Research Improving Human Subjects Act (WMO) and other applicable guidelines, regulations and acts.</p>


-<p id="Par77">
Authorships will be defined following the International Committee of Medical Journal Editors guidelines [ 
<xref rid="CR23" ref-type="bibr">23</xref>
]. 
</p>

<p id="Par78">The patients treating physicians, local investigator or research nurse of the participating hospitals will follow ICH-GCP and other applicable regulations in informing the patient and obtaining consent. This includes explaining the CONNECTION-II study to the patient, providing him/her with information such as the expected efficacy and possible side effects, and that refusal to participate will not influence further options for therapy. Before informed consent may be obtained, the investigator should provide the patient ample time and opportunity to inquire about details of the trial and to decide whether or not to participate in the trial. All questions about the trial should be answered to the satisfaction of the patient. Only after written informed consent, the patient will be included in this study. The inclusion has to take place shortly after diagnosis to prevent delay in treatment.</p>

<p id="Par79">Patients are well informed that participation in voluntary and that they may withdraw at any point during the study.</p>

</notes>
```
### `ami_gui.py` search results
```
MOVE make_dictionary
<dictionary title='ALL'>
  <entry term=`trial'/>
  <entry term=`protocol'/>
  <entry term=`complies'/>
  <entry term=`declaration'/>
  <entry term=`helsinki'/>
  <entry term=`ethical'/>
  <entry term=`guidelines'/>
  <entry term=`clinical'/>
  <entry term=`japan'/>
  <entry term=`approval'/>
  <entry term=`obtained'/>
  <entry term=`ethics'/>
  <entry term=`committee'/>
  <entry term=`ycu'/>
  <entry term=`hospital'/>
  <entry term=`may'/>
  <entry term=`informed'/>
  <entry term=`consent'/>
  <entry term=`documents'/>
  <entry term=`committee.'/>
  <entry term=`act'/>
  <entry term=`registered'/>
  <entry term=`registry'/>
  <entry term=`trials'/>
  <entry term=`medical'/>
  <entry term=`information'/>
  <entry term=`participants'/>
  <entry term=`submit'/>
  <entry term=`written'/>
  <entry term=`form.'/>
  <entry term=`regional'/>
  <entry term=`board'/>
  <entry term=`(dnr'/>
  <entry term=`review'/>
  <entry term=`care'/>
  <entry term=`patients'/>
  <entry term=`receive'/>
  <entry term=`ask'/>
  <entry term=`hospital,'/>
  <entry term=`capital'/>
  <entry term=`university.'/>
  <entry term=`according'/>
  <entry term=`requirements'/>
  <entry term=`conducted'/>
  <entry term=`enrolled'/>
  <entry term=`signed'/>
  <entry term=`principles'/>
  <entry term=`helsinki.'/>
  <entry term=`protect'/>
  <entry term=`patient'/>
  <entry term=`chinese'/>
  <entry term=`registration'/>
  <entry term=`number'/>
  <entry term=`required'/>
  <entry term=`participating'/>
  <entry term=`purpose'/>
  <entry term=`study,'/>
  <entry term=`risks'/>
  <entry term=`study.'/>
  <entry term=`participant'/>
  <entry term=`compliance'/>
  <entry term=`good'/>
  <entry term=`practice'/>
  <entry term=`stored'/>
  <entry term=`data.'/>
  <entry term=`results'/>
  <entry term=`via'/>
  <entry term=`publication'/>
  <entry term=`scientific'/>
  <entry term=`journal'/>
  <entry term=`conference.'/>
  <entry term=`form'/>
  <entry term=`also'/>
  <entry term=`biobank'/>
  <entry term=`subjects'/>
  <entry term=`accordance'/>
  <entry term=`helsinki,'/>
  <entry term=`institutional'/>
  <entry term=`following'/>
  <entry term=`cancer'/>
  <entry term=`center'/>
  <entry term=`national'/>
  <entry term=`participants.'/>
  <entry term=`well'/>
  <entry term=`collected'/>
  <entry term=`disseminated'/>
  <entry term=`peer-reviewed'/>
  <entry term=`relevant'/>
  <entry term=`conferences.'/>
  <entry term=`saitama'/>
  <entry term=`192002)'/>
  <entry term=`related'/>
  <entry term=`de-identified'/>
  <entry term=`line'/>
  <entry term=`hospital.'/>
  <entry term=`china'/>
  <entry term=`sign'/>
  <entry term=`2020.'/>
  <entry term=`journals,'/>
  <entry term=`presentations'/>
  <entry term=`plan'/>
  <entry term=`individual'/>
  <entry term=`scoping'/>
  <entry term=`present'/>
  <entry term=`(registration'/>
  <entry term=`number:'/>
  <entry term=`no.'/>
  <entry term=`consent.'/>
  <entry term=`randomization,'/>
  <entry term=`provided'/>
  <entry term=`experiment'/>
  <entry term=`doi'/>
  <entry term=`families'/>
  <entry term=`free'/>
  <entry term=`choose'/>
  <entry term=`whether'/>
  <entry term=`continue'/>
  <entry term=`open'/>
  <entry term=`science'/>
  <entry term=`framework'/>
  <entry term=`(osf)'/>
  <entry term=`time.'/>
</dictionary>
trial protocol complies declaration helsinki 29] ethical guidelines clinical ministry health, labour, welfare, japan 30]. ethical approval trial obtained ethics committee ycu hospital may 2017. protocol informed consent documents ycu hospital ethics committee. trial clinical trial act japan registered japan registry clinical trials (jrct) jrcts031180094 hospital medical information network (umin) clinical trials registry umin000029926. participants submit written participation informed consent form. project regional board ethics stockholm (dnr 2012/221431/4) swedish ethical review authority (dnr 202001356). new model rehabilitation compared similar care patients given todays care delivery. yet, control receive less attention intervention find unethical ask patients come phc, pay visit receive, example, stretching exercises. addition, challenging motivate physiotherapists phc offer treatment. ethics committee xuan hospital, capital medical university. according requirements ethics committee, clinical conducted enrolled patients signed informed consent forms. design consistent principles declaration helsinki. recorded anonymously protect patient privacy. trial registered may chinese clinical trial registry website http://www.chictr.org.cn/index.aspx). registration number chictr2000032628. documentation informed consent required enrolled patients initiation. participating patients informed purpose significance study, benefits possible risks participation, confidentiality study. enrolled patients opportunity ask questions receive answers. irbs korea anam hospital (2020an0020), ajou hospital (ajirb-med-t12-19-479). current protocol 1.3. investigators obtain written informed consent participant prior initiation clinical trial. conducted compliance helsinki declaration according good clinical practice described mfds. participants identified identification number assigned beginning protect confidentiality. clinical trial documents stored locked cabinets password-protected computer files. authorized researchers access data. results trial communicated via publication scientific journal conference. protocol, patient information sheet declaration informed consent form evaluated ethics committee medical faculty heidelberg (s-203/2019). principles good clinical practice (gcp) guidelines supervised mentioned independent dsmb. patients must informed consent participate trial written form enrollment. trial also federal radiation safety agency germany (z522464/2019102-g). trial conducted according good clinical practice guidelines principles declaration helsinki (2013, 22]). medical ethical committee biobank committee amsterdam umc, location amc. protocol registered dutch central committee involving human subjects (nl67600.018.18) submitted trialregister.nl database (nl8261). conducted accordance principles expressed declaration helsinki, good clinical practice guidelines spirit (standard protocol items: recommendations interventional trials) guidelines. protocol 1.0 institutional review board keio hospital may institutional review board following participating center: tohoku hospital, niigata cancer center hospital, national cancer center hospital, nagoya hospital, kyoto hospital, wakayama medical hospital, national hospital organization kyushu cancer center. written informed consent obtained enrolled participants. institutional review board shanghai changhai hospital (ref. chec2019-070 chec2019-082). compliance applicable local legislation accordance ethical principles declaration helsinki 2013. eligible patients well informed purpose schedule study. written informed consent obtained physicians nurses patients decide participate. clinical confidentially collected members. findings disseminated publication peer-reviewed scientific journals well relevant medical conferences. protocol v.1.0 clinical review board saitama medical september (no. 192002) institutional review board participating institutions patient enrolment. complies latest declaration helsinki, clinical trial act related notifications. written informed consent obtained patients registration. personal information remain confidential, de-identified participant numbers. clinical review boards saitama medical (approved number 192002) institutes. ethics committee sun yat-sen memorial hospital ([2018]03) accordance standards declaration helsinki. written informed consent obtained participants study. methods accordance relevant guidelines regulations. protocol line helsinki declaration related laws. conducted ethical review accordance declaration regulations, trial ethics committee hangzhou normal affiliated hospital. trial also registered china clinical trial center registration number chictr1800016178. subjects sign written informed consent form retain copy receiving treatment, qualified ethics committee. study, follow requirements ethics committee. trial london-surrey borders ethics committee (15/lo/0539). first participant enrolled october 2015. recruitment scheduled complete spring 2020. expected trial report 2022, following results disseminated via peer-reviewed scientific journals, conference presentations submission regulatory authorities. plan submit peer-reviewed journal relevant conference. ethic approval document needed employ individual data. formal ethical approval required, primary patient collected scoping review. plan publish full scoping review peer-reviewed journal present results national international scientific conferences. medical ethics review committee harbin medical cancer hospital registered chinese clinical trial (registration number: chictr2000030878). protocol conducted accordance principles declaration helsinki 33] sichuan regional ethics review committee traditional chinese medicine (approval no. 2019kl-072). also, trial registered chinese clinical trial registry (registration no. chictr2000039161). trial accomplished strictly followed principles medical ethics outlined updated declaration helsinki. ethics committee chengdu second people's hospital, china (ethics reference: 2020077). committee ethical approval committee organized leading professors fields. obtained participants advance written signed informed consent. trial registered www.chictr.org.cn/edit.aspx?pid=63281&htm=4 (chictr2000040942) december 16, reported squared consort statement, 19] well stricta (standards reporting interventions clinical trials acupuncture). 20] chinese cochrane center responsible whole trial including randomization, blinding, statistical analyses, management, monitoring. trial conducted accordance declaration helsinki. ethics committee cancer hospital, chinese academy medical sciences beijing chaoyang hospital, capital medical university. patients provided written informed consent. enrolled patient provided written informed consent. present regional ethical review board uppsala, sweden (dnr 2016/230/2) registered clinicaltrials.gov (nct04586517), registered october, 2020. accordance declaration helsinki written informed consent according gdpr guidelines obtained participants. collections biological material blood tissue stored according regional biobank uppsala. results disseminated presentations scientific meetings, publications peer-reviewed journals, social media, patient organizations. sharing plan established, de-identified individual participant characteristics main outcomes made available reasonable request results published. protocol conforms helsinki declaration clinical ethics committee hospital. experiment already registered (osf)(registration number: doi 10.17605/osf.io/qhw86). fully inform patients families potential risks study. patients families required sign written informed consent form. patients free choose whether continue trial study. scheme line helsinki declaration clinical ethics committee hospital. experiment registered open science framework (osf) (registration number: doi 10.17605/osf.io/6hb9d). randomly divided groups, patients required sign written informed consent form completely free choose whether continue trial time. flow chart shown protocol line helsinki declaration clinical ethics committee hospital. experiment registered open science framework (osf) (registration number: doi 10.17605/osf.io/9zw34). randomization, patients sign written informed consent. freely choose whether continue trial time.
keywords [('2017', 0), ('3', 0), ('2013', 0), ('22]', 0), ('018', 0), ('18', 0), ('1', 0), ('192002', 0), ('[2018]03', 0), ('2020077', 0), ('19]', 0), ('2020', 0), ('labour', 1.0), ('welfare', 1.0), ('japan 30]', 1.0), ('jrct', 1.0), ('umin', 1.0), ('dnr 2012/221431/4', 1.0), ('dnr 202001356', 1.0), ('phc', 1.0), ('addition', 1.0), ('chictr', 1.0), ('org', 1.0), ('aspx', 1.0), ('benefits', 1.0), ('2020an0020', 1.0), ('mfds', 1.0), ('s-203/2019', 1.0), ('gcp', 1.0), ('z522464/2019102-', 1.0), ('nl67600', 1.0), ('nl8261', 1.0), ('ref', 1.0), ('institutes', 1.0), ('15/lo/0539', 1.0), ('chictr2000030878', 1.0), ('2019kl-072', 1.0), ('chictr2000039161', 1.0), ('people', 1.0), ('china', 1.0), ('chictr2000040942', 1.0), ('december 16', 1.0), ('stricta', 1.0), ('blinding', 1.0), ('management', 1.0), ('monitoring', 1.0), ('sweden', 1.0), ('dnr 2016/230/2', 1.0), ('gov', 1.0), ('nct04586517', 1.0), ('osf', 1.0), ('doi 10', 1.0), ('17605/osf', 1.0), ('protocol', 1.6), ('protocol 1', 1.6), ('//www', 2.0), ('registration', 2.0), ('randomization', 2.0), ('study', 2.5), ('approval', 2.5), ('patients', 2.857142857142857), ('registered', 2.857142857142857), ('trial', 3.066666666666667), ('hospital', 3.0833333333333335), ('current protocol 1', 3.6), ('experiment', 3.6666666666666665), ('stretching exercises', 4.0), ('cn/index', 4.0), ('risks participation', 4.0), ('location amc', 4.0), ('submitted trialregister', 4.0), ('nl database', 4.0), ('guidelines', 4.0), ('chec2019-070 chec2019-082', 4.0), ('cn/edit', 4.0), ('pid=63281&htm=4', 4.0), ('statistical analyses', 4.0), ('social media', 4.0), ('io/qhw86', 4.0), ('io/6hb9d', 4.0), ('io/9zw34', 4.0), ('approved number 192002', 4.166666666666666), ('registration number', 4.166666666666666), ('confidentiality study', 4.5), ('freely choose', 4.5), ('control receive', 4.666666666666666), ('eligible patients', 4.857142857142858), ('registered clinicaltrials', 4.857142857142858), ('ajou hospital', 5.083333333333334), ('tohoku hospital', 5.083333333333334), ('nagoya hospital', 5.083333333333334), ('kyoto hospital', 5.083333333333334), ('registered october', 5.357142857142858), ('participating center', 5.5), ('ethics reference', 5.777777777777778), ('trial registered', 5.923809523809524), ('patient organizations', 6.0), ('trial conducted', 6.733333333333333), ('results disseminated', 7.0), ('registration number chictr2000032628', 7.166666666666666), ('standard protocol items', 7.6), ('trial registered www', 7.923809523809524), ('trial including randomization', 8.066666666666666), ('patients free choose', 8.357142857142858), ('continue trial study', 8.566666666666666), ('pay visit receive', 8.666666666666666), ('questions receive answers', 8.666666666666666), ('enrolled patients opportunity', 8.857142857142858), ('todays care delivery', 9.0), ('ajirb-med-t12-19-479', 9.0), ('participant enrolled october 2015', 9.0), ('sharing plan established', 9.0), ('randomly divided groups', 9.0), ('expected trial report 2022', 9.066666666666666), ('trial accomplished strictly', 9.066666666666666), ('continue trial time', 9.066666666666666), ('recommendations interventional trials', 9.5), ('results trial communicated', 9.566666666666666), ('capital medical university', 9.666666666666666), ('wakayama medical hospital', 9.75), ('regional biobank uppsala', 10.0), ('qualified ethics committee', 10.634920634920634), ('ethics committee chengdu', 10.634920634920634), ('relevant medical conferences', 10.666666666666666), ('requirements ethics committee', 11.134920634920634), ('institutional review board', 11.25), ('good clinical practice', 12.285714285714285), ('formal ethical approval required', 14.5), ('niigata cancer center hospital', 14.583333333333334), ('national cancer center hospital', 14.583333333333334), ('ethics committee xuan hospital', 14.718253968253968), ('ethics committee cancer hospital', 14.718253968253968), ('irbs korea anam hospital', 15.083333333333334), ('follow requirements ethics committee', 15.134920634920636), ('informed purpose schedule study', 15.166666666666668), ('de-identified participant numbers', 15.5), ('20] chinese cochrane center responsible', 15.5), ('reasonable request results published', 15.5), ('clinical trials registry umin000029926', 15.785714285714285), ('attention intervention find unethical', 16.0), ('authorized researchers access data', 16.0), ('recruitment scheduled complete spring 2020', 16.0), ('reported squared consort statement', 16.0), ('gdpr guidelines obtained participants', 16.0), ('publications peer-reviewed journals', 16.0), ('swedish ethical review authority', 16.25), ('peer-reviewed scientific journals', 16.333333333333332), ('conducted compliance helsinki declaration', 16.46666666666667), ('personal information remain confidential', 16.5), ('principles good clinical practice', 16.785714285714285), ('clinical confidentially collected members', 16.785714285714285), ('complies latest declaration helsinki', 16.8), ('publication scientific journal conference', 16.833333333333332), ('accordance standards declaration helsinki', 17.46666666666667), ('trial conducted accordance declaration helsinki', 20.200000000000003), ('jrcts031180094 hospital medical information network', 21.25), ('good clinical practice guidelines spirit', 21.285714285714285), ('results disseminated presentations scientific meetings', 21.333333333333332), ('experiment registered open science framework', 21.523809523809526), ('project regional board ethics stockholm', 21.77777777777778), ('clinical review boards saitama medical', 22.202380952380953), ('clinical trial act related notifications', 22.352380952380955), ('patients provided written informed consent', 22.523809523809526), ('patients sign written informed consent', 22.523809523809526), ('methods accordance relevant guidelines regulations', 22.666666666666668), ('primary patient collected scoping review', 22.75), ('design consistent principles declaration helsinki', 23.299999999999997), ('recorded anonymously protect patient privacy', 24.0), ('guidelines supervised mentioned independent dsmb', 24.0), ('conference presentations submission regulatory authorities', 24.5), ('federal radiation safety agency germany', 25.0), ('trial london-surrey borders ethics committee', 28.701587301587303)]
keywords None
phrases ['patients required sign written informed consent form completely free choose whether continue trial time', 'identified individual participant characteristics main outcomes made available reasonable request results published', 'patient information sheet declaration informed consent form evaluated ethics committee medical faculty heidelberg', 'new model rehabilitation compared similar care patients given todays care delivery', '0 institutional review board keio hospital may institutional review board following participating center', 'control receive less attention intervention find unethical ask patients come phc', 'trial accomplished strictly followed principles medical ethics outlined updated declaration helsinki', 'trial registered may chinese clinical trial registry website http :// www', 'medical ethics review committee harbin medical cancer hospital registered chinese clinical trial', 'collections biological material blood tissue stored according regional biobank uppsala', 'subjects sign written informed consent form retain copy receiving treatment', 'flow chart shown protocol line helsinki declaration clinical ethics committee hospital', 'accordance declaration helsinki written informed consent according gdpr guidelines obtained participants', 'investigators obtain written informed consent participant prior initiation clinical trial', 'conducted compliance helsinki declaration according good clinical practice described mfds', 'compliance applicable local legislation accordance ethical principles declaration helsinki 2013', 'ethical approval trial obtained ethics committee ycu hospital may 2017', 'patients must informed consent participate trial written form enrollment', 'written informed consent obtained physicians nurses patients decide participate', 'trial conducted according good clinical practice guidelines principles declaration helsinki', 'trial clinical trial act japan registered japan registry clinical trials', 'trial also registered china clinical trial center registration number chictr1800016178', 'patients families required sign written informed consent form', 'sichuan regional ethics review committee traditional chinese medicine', 'clinical conducted enrolled patients signed informed consent forms', 'chinese cochrane center responsible whole trial including randomization', 'protocol registered dutch central committee involving human subjects', 'scheme line helsinki declaration clinical ethics committee hospital', 'committee ethical approval committee organized leading professors fields', 'patients free choose whether continue trial study', 'protocol informed consent documents ycu hospital ethics committee', 'protocol conforms helsinki declaration clinical ethics committee hospital', 'participants identified identification number assigned beginning protect confidentiality', 'results trial communicated via publication scientific journal conference', 'institutional review board participating institutions patient enrolment', 'documentation informed consent required enrolled patients initiation', '0 clinical review board saitama medical september', 'obtained participants advance written signed informed consent', 'reviewed journal present results national international scientific conferences', 'clinical trial documents stored locked cabinets password', 'participants submit written participation informed consent form', 'enrolled patients opportunity ask questions receive answers', 'freely choose whether continue trial time', 'medical ethical committee biobank committee amsterdam umc', 'chinese academy medical sciences beijing chaoyang hospital', 'protocol conducted accordance principles declaration helsinki 33', 'trial also federal radiation safety agency germany', 'ethic approval document needed employ individual data', 'trial ethics committee hangzhou normal affiliated hospital', 'fully inform patients families potential risks study', 'eligible patients well informed purpose schedule study', 'trial registered chinese clinical trial registry', 'written informed consent obtained enrolled participants', 'present regional ethical review board uppsala', 'written informed consent obtained participants study', 'written informed consent obtained patients registration', 'institutional review board shanghai changhai hospital', 'conducted accordance principles expressed declaration helsinki', 'standards reporting interventions clinical trials acupuncture ).', 'enrolled patient provided written informed consent', 'participating patients informed purpose significance study', 'conducted ethical review accordance declaration regulations', 'patients sign written informed consent', 'reviewed scientific journals well relevant medical conferences', 'protocol line helsinki declaration related laws', 'challenging motivate physiotherapists phc offer treatment', 'trial protocol complies declaration helsinki 29', 'trial conducted accordance declaration helsinki', 'patients provided written informed consent', 'national hospital organization kyushu cancer center', 'clinical review boards saitama medical', 'clinical trial act related notifications', 'good clinical practice guidelines spirit', 'plan publish full scoping review peer', 'design consistent principles declaration helsinki', 'project regional board ethics stockholm', 'following results disseminated via peer', 'jrcts031180094 hospital medical information network', 'ethical guidelines clinical ministry health', 'principles good clinical practice', 'primary patient collected scoping review', 'ethics committee chengdu second people', 'methods accordance relevant guidelines regulations', 'first participant enrolled october 2015', 'results disseminated presentations scientific meetings', 'recorded anonymously protect patient privacy', 'accordance standards declaration helsinki', 'according requirements ethics committee', 'guidelines supervised mentioned independent dsmb', 'sen memorial hospital ([ 2018', 'experiment registered open science framework', 'conference presentations submission regulatory authorities', 'ethics committee cancer hospital', 'clinical trials registry umin000029926', 'national cancer center hospital', 'formal ethical approval required', 'complies latest declaration helsinki', 'ethics committee xuan hospital', 'niigata cancer center hospital', 'recruitment scheduled complete spring 2020', 'reviewed journal relevant conference', 'swedish ethical review authority', 'surrey borders ethics committee', 'follow requirements ethics committee', 'ethics committee sun yat', 'trial registered www', 'clinical confidentially collected members', 'expected trial report 2022', 'personal information remain confidential', 'nct04586517 ), registered october', 'benefits possible risks participation', 'findings disseminated publication peer', 'identified participant numbers', 'irbs korea anam hospital', '2020an0020 ), ajou hospital', 'authorized researchers access data', 'qualified ethics committee', 'wakayama medical hospital', 'reported squared consort statement', 'osf )( registration number', 'reviewed scientific journals', 'experiment already registered', 'japan 30 ].', 'capital medical university', 'plan submit peer', 'pay visit receive', 'registration number chictr2000032628', 'recommendations interventional trials', 'standard protocol items', 'current protocol 1', 'confidentiality study', 'trial london', 'sharing plan established', 'approved number 192002', 'registration number', 'randomly divided groups', 'protected computer files', 'reviewed journals', 'ethics reference', 'registered clinicaltrials', 'patient organizations', 'tohoku hospital', 'nagoya hospital', 'kyoto hospital', 'dnr 202001356 ).', 'protocol v', 'protocol 1', 'well stricta', 'publications peer', 'guidelines', 'approval', 'also', 'hospital', 'china', '2013', 'protocol', 'study', 'randomization', 'qhw86 ).', 'nl8261 ).', 'g ).', 'chictr2000039161 ).', 'chictr2000030878 ).', '9zw34 ).', '6hb9d ).', '479 ).', '2020077 ).', '2019 ).', '082 ).', '072 ).', '0539 ).', 'dnr 2016', 'dnr 2012', 'registration', 'submitted trialregister', 'stretching exercises', 'statistical analyses', 'social media', 'nl database', 'location amc', 'doi 10', 'december 16', '22 ]).', 'aspx ).', '070 chec2019', '2020', 'osf', '192002', '1', 'chec2019', 'aspx', 'z522464', 'yet', 'welfare', 'umin', 't12', 'sweden', 'ref', 'pid', 'org', 'nl67600', 'monitoring', 'med', 'management', 'lo', 'labour', 'jrct', 'io', 'institutes', 'index', 'htm', 'gov', 'gcp', 'example', 'edit', 'de', 'cn', 'chictr2000040942', 'chictr', 'blinding', 'ajirb', 'addition', '63281', '4', '3', '230', '221431', '203', '2019kl', '2019102', '20', '2', '19', '18', '17605', '15', '03', '018']
```