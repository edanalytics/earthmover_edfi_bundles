# Unreleased
## New features
- TELPAS and TELPAS Alternate bundle
- Ed-Fi Data Standard 6 support (`academicSubjectDescriptor` on assessments, `parentObjectiveAssessments` on objectiveAssessments) via the `EDFI_DS_VERSION` parameter for the ACCESS, ACT, AP, ASVAB, Dibels_8_Benchmark, Dibels_Next_Benchmark, MAP_Growth, PreACT, PSAT_SAT and STAR bundles

## Under the hood

## Fixes

# earthmover_edfi_bundles v.0.4.1
## New features
- AP (Advanced Placement) bundle
- FastBridge CAT aMath & aReading, FastBridge Math, and FastBridge English bundles
- Missouri Assessment Program (MAP) bundle
- MVPA (Mastery View Predictive Assessments) bundle

## Under the hood
- Restructured the KRA bundle to use the vendor file directly and updated the standard admin date from Aug 10 to Aug 25
- Updated MAP Growth bundle to handle screeners as separate assessments
- Updated EOCEP bundle with objective assessment changes, new performance level columns, and biology standards fixes for 2025-2026
- Rewrote WIN bundle to make all objective assessments optional and updated platform type descriptor references
- Made the Cambridge, DIBELS 8, DIBELS Next, MAP Fluency, myIGDIs, and PALS bundles Runway compatible
- Updated STAR bundle with expanded PerformanceLevelDescriptors and gradeLevelDescriptors
- Updated PSAT/SAT bundle to improve date and null validation
- Added platform descriptors to registry and assessment family to ACT_EdFi bundle
- Updated CIRCLE sample data to match Grand Bend

## Fixes
- Fixed STAMP bundle to handle null grades
- Fixed WIN bundle to check list element length instead of list length and fixed typos for performance level column and optional student objective assessment performance levels
- Fixed typos in ACT and ACT_EdFi objective assessments seed and ACT_EdFi score names
- Trimmed subject field in IB bundle

# earthmover_edfi_bundles v.0.4.0
## New features
- Cambridge bundle

## Under the hood
- Restructured the ACCESS, ACT, ASVAB, CIRCLE, DIBELS 8, DIBELS Next, SC EOCEP, IB, KRA, MAP Growth, PSAT/SAT, SC Alt, SCREADY, STAMP, STAR, TX KEA, WIN, and i-Ready bundles for Runway needs.
    - Adds `_metadata.yaml` files used by Runway app.
    - Updates the seed structure to work with descriptor mapping feature in Runway.
        - NOTE: This is considered a breaking change for any implementations that use project composition to override descriptor values. 
    - Other standardizations.
- Updated the student ID bundle to:
    1. Compare the edfi student ID types to the `studentIdentificationSystemDescriptor` instead of the `assigningOrganizationIdentificationCode` when `EDFI_ROSTER_TYPE` = 'File'.
    2. Remove the error when no matches reach the 50% threshold. Instead, all records will be moved to the student no match file.
- Modified the template bundle to match up-to-date best-practices.

## Fixes
- Modifies the student ID package to handle when there is only 1 roster ID type _and_ only 1 possible ID type from the assessment source.

# earthmover_edfi_bundles v.0.3.2
## New features
- STAMP Bundle
- myIGDIs Bundle
- PALS Bundle
- KRA Bundle

## Under the hood
- Rename studentAssessments.jsont file for STAAR Summative
- Addition of ACT Readme file and sample file

## Fixes
- Fix ACCESS gradeLevelDescriptors namespace
- Update WIN objectiveAssessment possible performance levels
- Modified IB bundle to match bundle best-practices
- Handle empty `edfi_student_id_types` array or spaces in `edfi_student_id` in student ID package

# earthmover_edfi_bundles v0.3.1
## Fixes
- Modified ACCESS / Alt-ACCESS bundle to match bundle best-practices
- Removed deprecated performance level from objective assessment template in ACT bundle

## Under the hood
- Updated the SCREADY bundle for 2025 changes
- Updated the SC-Alt bundle for 2025 changes
- Updated the SC EOCEP bundle for 2025 changes
- Changed the student id package sort for highest match to include `source_column_name` and `edfi_column_name` columns to ensure a consistent winner


# earthmover_edfi_bundles v0.3.0
## New features
- i-Ready Bundle
- ASVAB Bundle
- WIN Bundle
- SC EOCEP Bundle
- ACT (file-based) Bundle
- ACT (Ed-Fi) Bundle
- STAAR Summative 2025 compatibility updates

## Fixes
- Updated data model for PSAT/SAT bundle to follow governance best-practices
- Updated data model for MAP Growth bundle to follow governance best-practices
- Updated data model for STAR bundle to follow governance best-practices
- Change MAP Fluency testing language to optional
- Switch assessed grade in SCREADY
- Remove null subjects in SC Alt

# earthmover_edfi_bundles v0.2.2
## New features
- South Carolina Alternate Assessment Bundle

## Fixes
- Capitalize student ID columns for TX-KEA bundle to work with the student ID wrapper
- Update 2024 entries in the administration window xwalk and removes a blank descriptor field in STAAR Summative bundle
- Fix academic subject array structure in MAP Fluency bundle

# earthmover_edfi_bundles v0.2.1
## New features
- MAP Reading Fluency Bundle

## Under the hood
- Add parameter defaults for output and temp dir for the student ID and student ID wrapper packages
- Expand the objective assessment codes xwalk for STAAR Interim to include 2022, 2024, and 2025
- Remove DIBELS 8 records with empty dates
- Add compatibility with the student ID package to the IB bundle

## Fixes
- Add quotes around values to fix an issue with writing out a non-matched students file when there are commas in the data

# earthmover_edfi_bundles v0.2.0
## New features
This release adds two packages that offer better functionality for handling student IDs:

1. `student_ids`: This package will merge all student IDs from an assessment file against all IDs from an Ed-Fi studentEducationOrganizationAssociation file/database source to determine the highest merge rate and remove student assessment records without a matching roster record. See the README file in the package folder for more detailed functionality information.

2. `student_id_wrapper`: This package uses [project composition](https://github.com/edanalytics/earthmover?tab=readme-ov-file#project-composition) to combine the student id package with any assessment bundle, which is passed as a parameter. See the README file in the package folder for more detailed functionality information.

Additionally, the SC Ready assessment bundle was added to this release.

## Under the hood
This release also contains a major refactor of all existing assessment bundles, which include:

1. Updating the assessment bundles to be compatible with the `student_id` package.

2. Improving the assessment bundles for better consistency and to follow the best practices:
    - Adding an anonymized sample file for better testing.
    - Removing the `BUNDLE_DIR` parameter and replaced with relative pathing.
    - Removing the vendor from folder names.
    - Removing any hardcoded descriptors from the templates and moving to seeds.
