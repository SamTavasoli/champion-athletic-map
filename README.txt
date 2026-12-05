CHAMPIONS ATHLETIC MAP
Notes on the original data package

For an overview of our capstone, start with README.md in the main project
folder. It explains what we built, which notebooks to open, and what we
found.

WHICH DATASET DID WE USE?

Our final project uses data/unified/v1/champions_unified_dataset.csv.
It has 264,921 rows and 24 columns. You can find the column descriptions
and examples in data/unified/v1/READ_ME_FIRST.txt.

Earlier in the project, we combined nine source tables into one file
called champions_master_agent_ready.csv. That file had 256,337 rows.
We kept each of those rows once when we built the final dataset.

HOW WE ORGANIZED THE EARLIER FILE

The earlier file has seven columns:

record_id, entity_type, source_file, source_row, entity_label,
agent_text, data_json

We kept one row for each source record so we could search the tables
in one place. For example, an exercise and a food appear in separate
rows. To work with exercises, first filter by entity_type. Then look
in data_json for the details specific to each exercise.

WHAT TO KNOW ABOUT THE DATA

- Nutrition. The nutrient_result table is missing food IDs and units.
  The food_sample_link table records links between entries, but it does
  not give us enough information to calculate nutrients per food from
  this package alone.

- Player records. We kept player biographies and career records
  separate because two players can share the same name.

- Basketball statistics. A player who changed teams can have a row
  for each team and a season-total row labeled TOT. Adding all those
  rows together would count the same statistics twice.

- Missing information. We left missing exercise descriptions and
  nutrient amounts blank. For injury_status, we used "unknown" when
  the source did not say whether the athlete had an injury.

- Athlete profiles. If this package is used with real athlete records,
  access to personal information should be limited to authorized users.

- Exercise tags. We used simple rules to group exercises by goal.
  We did not validate these tags for recommending exercises to an
  individual athlete.

The nine source tables contain data only. An application that uses them
needs its own planning and safety checks. Before using the data outside
this project, check the source licenses, nutrient units, numeric ranges,
and whether the guidance fits the athlete's age.