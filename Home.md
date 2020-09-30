
# Data workflow guidelines

These guidelines are for building the project. They are based on guidelines from the [TIER protocol process](https://www.projecttier.org/tier-protocol/process/#the-three-major-phases-of-your-research).

## Add new data

- Put new data in `data_origin`, insuring that file format and naming
  comply with guidelines in `data_origin/metadata/metadata_guide.txt`.  
  IMPORTANT: file content must not be edited. It must be as close as possible to the
  original measure.
- Add an entry about each new data file in `metadata_guide.txt` or nirs_manifest.tsv
- Validate nirs_manifest.tsv against nirs_manifest.tsvs using csv-validator
- Commit a set of data files that are homogeneous (eg one time point, one group of subjects).

## Import new data

- Update the script `command_files/data_origin_to_analysis.m` with any special
  processing step specific to the added data.
- IMPORTANT: any operation that modifies data should be done automatically in a script.
- Propagate the newly added data to `data_analysis`, by running the script `command_files/data_origin_to_analysis.m`.

## Define analyses


## Wrap-up

When the paper is complete, wrap-up the replication documentation:
+ finish this README file: insure that file descriptions are complete, review all step-by-step instructions for clarity and completeness.
+ Review command files: insure documentation readability and completeness. Use peer-review. Aim at simpler code.
+ Test command files by restarting from scratch, until paper-ready figure generation
+ Purge unnecessary template-related guidelines from READMEs (like this one).
+ Clean-up unnecessary files.