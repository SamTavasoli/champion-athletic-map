CHAMPIONS ATHLETIC MAP
Earlier Agent-Ready Data Package

For the full capstone project, start with README.md in the repository root.
It explains the project, links to the notebooks, and describes the results.

FINAL PROJECT DATASET

The final project uses data/unified/v1/champions_unified_dataset.csv.
It contains 264,921 records and 24 columns, including all 256,337 records
from the earlier package described below. Each original record appears once
in the final dataset.

The guide to the final dataset is data/unified/v1/READ_ME_FIRST.txt.

EARLIER DATA PACKAGE

File: champions_master_agent_ready.csv
Records: 256,337
Columns: record_id, entity_type, source_file, source_row, entity_label,
         agent_text, data_json

The earlier package combines records from nine source tables. Each row
represents one source record. Athlete, food, and exercise records remain
separate. Use entity_type to select a record type and data_json to access
the fields specific to that type. The file was designed for ingestion
and indexing. Select the relevant records and fields before building a
model training table.

DATA NOTES

- Nutrition: The nutrient_result table lacks a food identifier, nutrient
  units, and sufficient links to food_portion. It cannot support per-food
  nutrient estimates on its own. Use food_sample_link only as a linkage
  table.

- Player records: Player names are not reliable unique identifiers.
  The preparation pipeline keeps player biographies and career records
  separate.

- Basketball statistics: Traded players may have both a season-total
  row (TOT) and team-specific rows. For player-season totals, avoid
  counting the TOT row together with its team rows.

- Missing values: Missing exercise descriptions and nutrient amounts
  remain null. A missing injury_status is recorded as unknown. It does
  not establish that an athlete has no injury.

- Athlete profiles: Profile fields can contain sensitive personal
  information. Apply appropriate access controls when using real
  athlete records.

- Exercise tags: Goal tags are heuristic labels for organizing exercises.
  They have not been validated as exercise prescriptions.

- Application rules: Applications using these nine source tables must
  enforce their own planning and safety rules.

- Before production use, review source licensing, nutrient units,
  age appropriateness, and numeric ranges.
