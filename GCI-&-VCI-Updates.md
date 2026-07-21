# 2.0 GCI/VCI Platform

## 2026-07-20
### Gene Curation Interface (GCI) 
* The GCI now enforces that that all contributing groups may only be listed once on a curation.  

## 2026-06-30
### Variant and Gene Curation Interfaces (VCI & GCI) 
* There is now an AI-driven chatbot to assist curators navigating the interfaces help documentation.  

## 2026-03-12
### Gene Curation Interfaces (GCI) 
* The GCI logic for point ranges for classifications has been updated to match the new SOP. 

## 2026-02-02
### Gene Curation Interface (GCI) 
* The GCI now defaults to the Gene-Disease Validity Standard Operating Procedure version 12 (SOPv12). 

## 2026-01-07
### Gene Curation Interface (GCI) 
* Variants curated for individual probands in the GCI will now display the gnomAD v4.1 GroupMax Filtering Allele Frequency table as well as links to the variant in gnomAD. For variants from older records, users will be able to select to retrieve gnomAD data for the variants from within the Individual Variant Section of the GCI.

* For a guide on how to use this new GCI feature, please see our [GCI Help Documentation](https://vci-gci-docs.clinicalgenome.org/vci-gci-docs/gci-help/evidence-collection-genetic-evidence/curating-variant-information#population-data-in-the-gci)

## 2025-12-17
### Variant and Gene Curation TEST site
* The demo/test site (at https://curation-test.clinicalgenome.org/) is wiped of curation data annually. 
* This does NOT affect any data or curation work in the production site (https://curation.clinicalgenome.org/).
* This does NOT affect user access to the demo/test site once the wipe is complete.

## 2025-05-20
### Variant Curation Interface (VCI)
* The VCI now displays population data from gnomad version 4.1, the data is sourced from ClinGen's Linked Data Hub.
### The Variant and Gene Curation Interfaces (VCI & GCI)
* Both interfaces now display the type of ClinGen affiliation (VCEP or GCEP) in the affiliation name. 

## 2025-03-26
### Variant Curation Interface (VCI) 
* Updated links to continue support for identifying ClinVar variants in the same codon as the variant being considered, and updated HGNC links. 


## 2025-02-20
### Gene Curation Interface (GCI) 
* The GCI landing page has been redesigned to highlight the evidence scored per source. This improved user experience is intended to assist curators in navigating the GCI. Components of this feature include: 
    * A streamlined visual experience on the landing page. 
    * A new modal to add/edit notes, and view publication abstracts and SCV comments.
    * The prominent display of scored points on the landing page. 
    * Prominent visual indicators of which sources are the earliest reports of a variant in the literature and/or have non-scorable evidence.

## 2024-12-04
### Variant Curation Interface (VCI) 
* The VCI now displays additional information to VCEP curators about the CSpec documents (MOI and disease terms) during CSpec selection.  
### VCI and GCI 
* The interfaces now block curators from adding preprint publications, and visually warn users of preprints that have already been added as evidence. 

## 2024-11-06
### Gene Curation Interface (GCI) 
* Users can now update secondary contributors, secondary approvers, approval dates, and make minor edits such as typo corrections to the evidence summary itself using a new “Edit Published Summary” button. The Edit Published Summary button is intended for administrative updates only. 

* A record of all historical changes to the published summary will be viewable via a new “View Published Edit History” link in the GCI. For a guide on how to use this new GCI feature, please see the [GCI Help Documentation on Editing and Re-Publishing a Published Summary](https://vci-gci-docs.clinicalgenome.org/vci-gci-docs/gci-help/publishing-an-approved-gene-disease-record/editing-and-re-publishing-a-published-summary). You can also view the  [YouTube recording of the Biocurator Working Group call](https://youtu.be/0RnGM_qqnTY). 


## 2024-09-23
### Variant Curation Interface (VCI) 
*  The REVEL scores displayed in the Variant Type tab have been updated. The VCI now displays all transcripts which have a REVEL score, with their associated score and [MANE](https://www.ncbi.nlm.nih.gov/refseq/MANE/) status. The data is sourced from ClinGen's Linked Data Hub [LDH](https://ldh.clinicalgenome.org/ldh/ui/).  

## 2024-09-16
### Gene Curation Interface (GCI)
* Phase status can now be specified in the gene curation evidence for AR and semidominant conditions (see [Help Documentation](https://vci-gci-docs.clinicalgenome.org/vci-gci-docs/gci-help/evidence-collection-genetic-evidence/curating-variant-information#phase-status) for details)


## 2024-08-13
### Variant Curation Interface (VCI) 
* The Variant Curation Interface now supports the criteria strength "Very Strong" for PM6, PS3, and PS4. 

## 2024-08-08
### Gene Curation Interface (GCI)
* ClinVar submissions can now be used as gene curation evidence (see [Help Documentation](https://vci-gci-docs.clinicalgenome.org/vci-gci-docs/gci-help/adding-clinvar-submissions) for details)

## 2024-06-25
### Gene Curation Interface (GCI)
* More model organisms have been added as experimental evidence options: Ferret (Mustela putorius furo) 9669; Hydra (Hydra vulgaris) 6087; Anole (Anolis carolinensis) 28377; Aspergillus (Aspergillus nidulans) 162425; Neurospora (Neurospora crassa) 5141; Marmoset (Callithrix jacchus) 9483)
* Additional scoring options now available in dropdown menu for scoring individual homozygous probands

## 2024-05-13
### Variant Curation Interface (VCI) 
* Final approval date is now required to be set by the curators to match GCI functionality. 


## 2024-03-12
### Variant Curation Interface (VCI) 
* Updated XML parsing to support ClinVar changes. ClinVar updated their XML files and changed element names that we access for variant data. We updated our variant parsing function to support this change
* Updated Hypothesis linking. Changes the page that we link to from the VCI. Instead of the first annotation in a list of annotations, we display a list of annotations via the search page for that tag (ClinVar ID or CAID). We have also added a tooltip next to the link for context/help
* Updated BRCA Exchange smart link.  The VCI links to BRCA Exchange needed to be updated to due to their resource changing their output structure


## 2024-01-24
### Variant Curation Interface (VCI) 
* Variant IDs (both ClinGen Allele Registry and ClinVar when available) are now part of the dashboard .csv download 

## 2024-01-14
### Variant Curation Interface (VCI) and Gene Curation Interface (GCI)
* The test interface underwent the annual data wipe, this does not impact any of the curations in the production version 
* CIViC links have been updated to be compatible with the CIViC v2 REST API 

## 2023-12-18
### Variant Curation Interface (VCI) 
* Curation URls are now a part of the dashboard .csv download  
* The gnomAD links now correctly link to the variants in gnomAD v2 

## 2023-11-21

### Variant Curation Interface (VCI) 
* There is a more streamlined process for adding evidence repository publishing rights to approved ClinGen VCEPs 
* There is a warning and further information next to the displayed REVEL scores 


## 2023-09-28

### Variant Curation Interface (VCI)
* Curators can capture their curation reasons and publish them to the ERepo

### Gene Curation Interface (GCI)
* Curators can capture their curation reasons and publish them to the ClinGen website


## 2023-09-06

### Variant Curation Interface (VCI)
* Duplicated PMIDs warning in Case/Seg -- a warning is now displayed to users in the case/segregation evidence table; when two PMIDs are from the same source they are both highlighted
* Disease now required in order to publish


## 2023-07-20

### Gene Curation Interface (GCI)
* Text updates to the GCI  

## 2023-07-11

### Sitewide 
* Fixed display issue for non-affiliation dashboards 

## 2023-06-01

### Gene Curation Interface (GCI)
* Gene Tracker precuration ID required to start GDM 


## 2023-04-17

### Sitewide
* OLS v4 update -- updating the modals for bringing in MONDO terms to get data via EBI's OLS version 4 API (was v3)


## 2023-04-07

### Gene Curation Interface (GCI)
* Enable the scoring and publishing of CNVs during Gene Curation -- support the use of the ClinGen Allele Registry's CACN IDs for copy number variants added into the GCI.

## 2023-03-17

### Gene Curation Interface (GCI)
* Preview Evidence Summary links -- the labels for each evidence type within the Preview Evidence Summary table now provide a link back to where the data associated with that evidence can be edited. This improves the navigation within the UI. Now, if you discover an error or typo, it can be corrected easily by clicking on the "Label" name in the leftmost column in the table; this will open a new tab where that evidence can be edited. 


## 2023-02-22

### Gene Curation Interface (GCI)
* Case/Control Contradictory/Review options -- ability added to select Review and Contradicts as options for Case/Control evidence, and if Contradicts is selected, contradictory evidence will be indicated on the classification matrix page, as well as in the Evidence summary.


## 2023-02-14

### Variant Curation Interface (VCI)
* LitVar link -- variants with hits in LitVar now have a link to that resource displayed in the external resources table of the basic info tab and the number of hits is shown in parentheses.
* support for versioned CSpec links in VCI (links to specific document version)
* new genes available in the Variant Prioritization (VP) feature in the VCI (increased from 36 genes to 107 genes)


## 2022-10-14

### Sitewide
* Generate all variant titles using the Community Standard Title provided by the ClinGen Allele Registry


## 2022-10-07

### Variant Curation Interface (VCI) 
* ClinVar bulk submission, allowing grouping of ClinVar submissions within the VCI to generate a batch output - alpha version released for VCI stakeholder testing


## 2022-08-18

### Gene Curation Interface (GCI) 
* Added 9 new organisms to the non-human model organism pulldowns for both Model Systems and Rescue Experiment types
* Updated non-human model organism pulldowns to allow for type-ahead search functionality


## 2022-08-12

### Gene Curation Interface (GCI) 
* Acknowledgements panel updated with contextual help


## 2022-08-02

### Sitewide
* Improved links to Help support in header, including links to the new Help documentation in GitBook


## 2022-07-28

### Gene Curation Interface (GCI)
* Send full status update message to Data Exchange whenever a GDM transfer and/or disease change occurs
* 'Notes' field added for GDM transfers


## 2022-07-25

### Variant Curation Interface (VCI) 
* Display MANE Select and MANE Clinical labels on the Basic Information tab transcript tables


## 2022-07-06

### Sitewide 
* Added APP_STAGE environment so can create user with different properties
* Affiliations sorted in ascending alphabetical order
* Disable allow obsolete disease to be selected and associated with any objects.
* Add obsolete disease icon to dashboard tables, GDM curation page header and details sections
* Updated to React v16.14

### Variant Curation Interface (VCI)
* Display obsolete disease icon if VCI interpretation associated with obsolete disease
* CSpec backend changes and link in VCI header
* Changes to hypothes.is linkout logo and text changes
* 'Add in New Format' button to VCI Case Segregation page
* PM3 tracking report
* UI changes to handle CSpec link with criteria panels
* Minor comment fix in AuditTrail, revert config to gcsop8
* Added VP wiki page to external linkout in header
* Added better error handling/UI when requests fail on GeneSearch

### Gene Curation Interface (GCI)
* When add/edit/view GCI evidence, disallow copy obsolete disease and display obsolete disease icon if appropriate
* Do not allow to approve or publish classification if GDM associated with obsolete disease
* When directing user through approval process after saving classification, only guide up to provisional if GDM is associated with obsolete disease
* For Animal Model Only tag, check there's no altered/modified classification

## 2022-05-31

### Gene Curation Interface (GCI) 
* Default SOP version switched to version 9 (SOPv9)
* Final Approval Date is now a required field
* 0.25 increments added to scoring pulldowns


## 2022-05-14

### Gene Curation Interface (GCI) 
* New "Test Site Example Affiliation" attached to all users in the Test Interface, thus allowing all users to access the test version of the GCI and to try out how affiliations work


## 2022-03-01

### Variant Curation Interface (VCI) 
* Curation restricted within the UI for obsolete MONDO IDs
* Improved the "Saved Provisional and Approved" UI experience
* Improved dashboard performance
* Published and disseminated VCI paper
* Workflow updates to Variant Prioritization (VP)

### Gene Curation Interface (GCI) 
* GCI records updated so that each GDM only has one GCEP owner
* Restricted gene curation to GCEPs only
* Curation restricted within the UI for obsolete MONDO IDs

### Sitewide
* Affiliation data now available via API 
* Improved affiliations field in users table


## 2022-01-11

### Variant Curation Interface (VCI) 
* All sections of the VCI now display the term "Classification" when referring to the 5 ACMG classification categories (Benign/Likely Benign/ Variant of Uncertain Significance/Likely Pathogenic/Pathogenic)


## 2021-12-15

### Gene Curation Interface (GCI)
* Text formatting in evidence summaries via markdown editor -- comprehensive text editing capabilities (e.g. paragraph/line breaks, bold, italics, etc.) in GCI evidence summaries can now be saved, displayed and published

## 2021-12-03

### Variant Curation Interface (VCI)
* Specification document support -- users can now add a specification document to VCI curations, as well as link to the CSpec specifications for each individual ACMG criteria code 

## 2021-11-01

### Variant Curation Interface (VCI)
* Hypothes.is link -- variants with Baseline C3 Community annotations now have a link to those annotations within the Hypothes.is resource displayed in the header


## 2021-10-08

### Variant Curation Interface (VCI)
* BRCA Exchange link -- variants with BRCA Exchange data now have a link to that resource displayed in the external resources table of the basic info tab


## 2021-10-01

### Variant Curation Interface (VCI)
* CIViC link -- variants with CIViC data now have a link to that resource displayed in the external resources table of the basic info tab


## 2021-09-24

### Gene Curation Interface (GCI)
* Alphabetize pulldown lists -- Affiliations, Contributors, and Secondary Approvers pulldown lists are now all alphabetized


## 2021-09-21

### Gene Curation Interface (GCI)
* Evidence Summary linking improvement -- UI updated to make links to provisional and approved evidence summaries clearer
* Preview Evidence Summary -- restricted access to display only for GCEP owner
* Experimental info texts updated -- 'yellow box' texts updated by GCWG 

### Variant Curation Interface (VCI)
* SCV automatic updates -- SCV data updated via ClinGen's ClinVar submitter service to allow automatic updates of SCV data in user-generated ClinVar submission files


## 2021-09-02

### Sitewide
* Dashboard speed improvement -- now loads over twice as fast due to re-indexing of affiliations, access to bulk snapshots, and preinstantiation of microservices

### Gene Curation Interface (GCI)
* Custom API -- each GCEP affiliation can access and export a customized set of their own gene curation data in JSON format  


## 2021-09-01

### Variant Curation Interface (VCI)
* Variant Prioritization (VP) -- This feature supports curators in exploring all variants in ClinGen's Allele Registry for select genes, providing curators with filters for specific associated variant data including some ClinVar statuses, gnomAD v2.1.1 subpopulation allele frequencies, REVEL predictor scores, and VCI curation statuses.  This first version of the VP supports the following genes: CDH1, GAA, GJB2, HRAS, MAP2K1, MAP2K2, MYH7, PAH, PTEN, PTPN11, RAF1, RUNX1, SHOC2, SLC26A4, and SOS1.  The data for the VP is supplied by ClinGen's Linked Data Hub (LDH). 



## 2021-07-30

### Gene Curation Interface (GCI)
* SOPv8 update -- the GCI now supports SOPv8 (https://www.clinicalgenome.org/docs/gene-disease-validity-standard-operating-procedure-version-8/), such as the scoring of individual variants instead of probands
* Earliest clinical publication -- users can select which paper(s) represents the earliest clinical publication(s) to assist with determining 'Replication Over Time'




## 2021-07-29

### Variant Curation Interface (VCI)
* Comprehensive audit trail -- view the full edit history for each interpretation


## 2021-07-08

### Gene Curation Interface (GCI)
* SOPv8 test site -- released for testing new GCI SOPv8 scoring framework


## 2021-07-07

### Gene Curation Interface (GCI)
* Age units -- extended to include options for "Hours", and "Weeks gestation" 


## 2021-06-14

### Sitewide
* Dashboard tables -- loading speeds up to three times faster


## 2021-06-01

### Variant Curation Interface (VCI)
* LOVD link -- displayed on basic info tab when data is available at that genomic position


## 2021-05-21

### Gene Curation Interface (GCI)
* Mitochondrial inheritance -- ability to score, approve, and publish gene-disease classifications with mitochondrial inheritance


## 2021-04-05

### Variant Curation Interface (VCI)
* Variant Prioritization -- beta release (5 genes: PTEN, CDH1, GAA, PAH, and RUNX1)

## 2021-03-04

### Gene Curation Interface (GCI)
* Header buttons texts updated:"Preview Evidence Summary" changed to "Preview Evidence Scored", and "Classification Matrix" changed to "View Classification Summary"


## 2021-02-03

### Sitewide
* Demo site registration is now self-service


## 2021-01-26

### Sitewide
* VCI dashboard table "pathogenicity" updated to "classification" and only show final classifications for provisional/approved classifications
* GCI dashboard table updated to only show final classifications for provisional/approved classifications 


## 2021-01-21

### Gene Curation Interface (GCI)
* Evidence summary text now required to save a classification


## 2020-12-10 

### New functionality and features:

### Sitewide
* Variant selection UI improved (ClinGen Allele Registry IDs and ClinVar Variation IDs are now automatically recognized)
* 5 new Affiliations (81 total)

### Gene Curation Interface (GCI)
* Users able to change MONDO IDs on unpublished Gene-Disease records
* 2 new searchable fields added to GCI dashboard table (Classification and Last Modified)
* SOP version 8 added as an option upon Approval (updates to GCI to fully support SOP v8 in the gene curation process will be released in early 2021)
* Medaka added as an option for non-human model organism
* Links to the GeneTracker updated

### Variant Curation Interface (VCI)
* 3 new searchable fields added to VCI dashboard table (Classification, Met Criteria, and Last Modified)
* Links added to 2 splice tools: SpliceAI and varSEAK



# 1.0 GCI/VCI Platform
A comprehensive list of all the updates to the 1.0 Platform, that was replaced with 2.0 in December 2020, can be found [HERE](https://github.com/ClinGen/clincoded/wiki/GCI-&-VCI-Updates-(2015-to-2020))