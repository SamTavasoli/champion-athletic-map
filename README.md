# Champions Athletic Map

**University of San Diego · AAI 590 Capstone · Team 6**  
Aditi Jha, Beakal Zekaryas, and Saman Tavasoli

**Start with the [ten-step master notebook][master].** It contains our research question, code, figures, results, and a worked example. You can read the saved outputs without installing anything. This README is the guide to the full project. [README.txt](README.txt) explains the earlier data package that we incorporated into our final dataset.

## Our question

Can a planner build a weekly basketball schedule that a teenager can actually use? We built a prototype for players ages 13–17 who want to fit extra practice around school and team commitments. We tested whether giving the same language model coaching references, specialist roles, or a chance to revise its answer helped it build a better week.

One test captured the problem well. A player had practice on Monday and asked for two extra sessions totaling at most 40 minutes. All four planners produced a reply in the required format. Every one left Monday’s practice off the calendar and scheduled more than 40 extra minutes. That difference between a well-formed answer and a usable schedule shaped our conclusions.

## Where to find the project code

The [master notebook][master] walks through the finished project in ten steps. The [development notebook][development] contains the original training and experiment code in Steps 1–38. Its saved outputs include the problems we encountered and the changes we tested. To inspect how we **trained and tuned the models**, go directly to **development Steps 19–21**.

| Course component | Where to look | What you can see there |
|---|---|---|
| Data cleaning | [Cleaning pipeline][cleaning], development Steps 9–10, master Steps 1–2 | How we cleaned the source tables, checked the Unified data, handled missing values, and decided which exercises were eligible. |
| Exploratory data analysis | Master Step 3 and development Step 11 | Distributions of exercise labels, missing descriptions, and differences in the amount of training data per label. |
| Model and pipeline design | Master Steps 4 and 7–8, development Steps 4, 18, 23 and 25–28 | Text features, grouped splits, reference search, and the design of the [four planning workflows](src/champion_athletic_map/planners/). |
| Model training | Development Steps 19–20 and 21-3 | The majority baseline, TF-IDF logistic regression, and the PyTorch neural classifier we trained from scratch. |
| Model optimization | Development Steps 21-2, 21-3 and 21-5, master Step 5 | The configurations we compared, how we selected L5 and N3 using validation data, and the N3 training curves in **Figure 5.1**. |
| Evaluation and discussion | Master Steps 6, 7, 9 and 10, development Steps 32–37 | Held-out classifier scores in **Table 5.1**, retrieval results, the four-planner comparison in **Table 5.2**, and the separate app demonstration. |

For the underlying numbers, open the [classifier test results](results/step32_classifier_test_summary.json), [saved planner comparison](results/step33_saved_results_comparison_summary.json), or [statistical analysis](docs/statistical_analysis_findings.md). The [file guide](#file-guide) lists the individual notebooks, application files, source modules, and supporting material.

## Data we used

Our working file is `data/unified/v1/champions_unified_dataset.csv`. It contains **264,921 rows and 24 columns**, including all 256,337 rows from our earlier cleaned package. A row can describe an exercise, a drill, a rule, a food, a reference passage, or a fictional profile. Each experiment uses the rows relevant to its question. The [dataset guide](data/unified/v1/READ_ME_FIRST.txt) explains how to select them, the [manifest](data/unified/v1/dataset_manifest.json) defines the fields, and the [source register](data/source_manifest.csv) records where the material came from.

We used exercise descriptions to study body-part classification. For weekly planning, we used fictional athlete profiles, Jr. NBA/WNBA basketball material, coaching passages, and recovery guidance. We made 127 basketball records, nine warm-ups, and 29 rule definitions available to the planning workflows. We held back seven drills. We kept general gym exercises outside the planner. For food questions, we used a separate lookup that returns recorded USDA values.

## What we found

### 1. Labeling gym exercises

We started with 2,909 exercise records. After 37 exclusions, 2,872 were eligible. We kept related exercises together when we split the data into **1,999 training, 435 validation, and 438 test records**. The test set covered 385 exercise groups and 16 body-part labels.

| Classifier | Correct out of 438 | Accuracy | Macro-F1 |
|---|---:|---:|---:|
| Majority baseline, always predicting *abdominals* | 101 | 23.06% | 0.0234 |
| L5, TF-IDF and logistic regression | **321** | **73.29%** | **0.6143** |
| N3, neural text classifier | 297 | 67.81% | 0.5288 |

L5 used individual words and word pairs from the exercise text. N3 learned a vector for each word, averaged those vectors, and used a hidden layer to predict the label. Its validation macro-F1 peaked at epoch 19, and training stopped at epoch 24. We selected L5 using validation results before opening the test scores. Macro-F1 gave each body-part label equal weight. L5 missed all four test exercises labeled *abductors* and both labeled *adductors*. We used its labels as suggestions for team review. Basketball drills went through a separate approval process. [Classifier model card](docs/classifier_model_card.md)

### 2. Finding coaching passages

We used the pretrained `all-MiniLM-L6-v2` sentence encoder to search **11 passages**. We tested 30 held-out questions from 15 question families. For the 24 questions with at least one passage labeled relevant, **Recall@5 was 1.0000** and **MRR@5 was 0.9792**. In other words, the first five results contained every passage labeled relevant for those questions, and the first relevant passage usually ranked first.

Could the passages actually answer the question? They fully supported 20 questions, partly supported two, and supplied no answer for eight. The search still returned candidates for all eight unsupported questions. With only 11 passages, examining the top five also covers nearly half the collection. Master Step 7 shows both the ranking and the support judgments. [Retrieval results and analysis](docs/statistical_analysis_findings.md)

### 3. Building a weekly schedule

All four planners used the same pretrained `llama3.1:8b` model locally through Ollama. We changed how each workflow used it. We used 20 cases for development. For the final comparison, each workflow received the same **200 fictional requests**, with 40 for each age from 13 through 17. Of these, 150 were feasible, 20 lacked information, 15 had conflicting requirements, and 15 were outside scope. Planners 2–4 received the same reference packet for each case. We kept the expected answers out of their prompts. We recorded one scored outcome per request and planner, giving **800 outcomes**. Specialist and revision steps made additional calls, bringing the total to **2,636 model submissions**.

| Workflow | Valid format / 200 | Workflow completed / 200 | Structured plan returned / 150 feasible | Passed coded checks / 150 | Fully verified / 150 | Median time |
|---|---:|---:|---:|---:|---:|---:|
| 1. Model answered directly | 75 | 199 | 45 | 0 | 0 | 10.57 s |
| 2. Added coaching references and lookup results | 62 | 186 | 40 | 0 | 0 | 18.41 s |
| 3. Used specialist roles and combined their replies | 67 | 199 | 39 | 0 | 0 | 26.98 s |
| 4. Added coded checks, an evaluator, and revisions | 69 | 198 | 47 | 0 | 0 | 62.10 s |

The median times include failed runs. The direct planner was fastest and returned the most replies in the required format. The revision workflow returned two more structured plans on feasible requests, at about six times the median runtime. In the Monday-practice example (**C002**), the four workflows added **45, 45, 70, and 110 minutes**, respectively. Each exceeded the player’s 40-minute limit.

**No workflow produced a fully verified plan on the 150 feasible requests.** We observed concrete scheduling errors, including dropped practices and incorrect session counts. Our automatic check for whether drills met the player’s skill goal was unfinished, and some resource checks were inconclusive. The study supports a coach reviewing a draft before a player uses it. We did not test outcomes with real athletes. [Results and limitations](docs/results_limitations_and_future_improvements.md)

<details>
<summary>Revision failures and uncertainty</summary>

Planner 4 reached its two-revision limit on 198 requests. For the other two, the model reached its 2,048-token output limit before it finished a revision. We counted both failures in the results. [Case C087](results/integration/model_calls/f33_22662ab54985a88d_c087_v4_revision1/result.json) · [Case C157](results/integration/model_calls/f33_22662ab54985a88d_c157_v4_revision2/result.json)

We used 2,000 paired group resamples with seed 42 to compare workflows on the same cases. Every workflow had zero fully verified plans, so the differences on that measure were zero throughout the resamples. The 150 feasible requests came from just three wording patterns. The rankings could change with new players and new ways of asking. [Analysis method note](results/statistical_analysis/analysis_d5e368e9f92725a9d389/analysis_method_note.json)

</details>

### 4. What one player saw in the app

In a **separate demonstration**, a fictional 16-year-old beginner asked for two 15-minute dribbling sessions. We ran the same request twice. Both runs returned this calendar:

| Day | Time | Drill |
|---|---|---|
| Monday, November 16, 2026 | 5:30–5:45 p.m. | 5-5-5 Creative Dribble |
| Wednesday, November 18, 2026 | 5:30–5:45 p.m. | Rhythm Dribbling |

Both runs passed the app’s format and completion checks. The source descriptions cover one minute of Monday’s drill and three minutes of Wednesday’s. A coach would still need to explain how to fill the rest of each block. Master Step 10 shows the saved calendar, recovery guidance, and a separate food lookup for 150 g of raw bananas. The two app runs are separate from the 800 study outcomes. [Saved app runs](results/app_live/jobs/)

We also tested drill lookup and citations in a [separate architecture notebook][architecture]. “Triple Threat” and “1-2-3 Triple Threat” found the same drill, and a made-up name returned no match. In a second test, Gemma 3 1B received three coaching passages and cited none in its reply. We scored the presence of citations. We did not grade the accuracy of that advice. These are the two tests we reported on slide 11 of our presentation.

## How we used AI tools

We used **Llama 3.1 8B** to generate the planner replies, **all-MiniLM-L6-v2** to rank reference passages, and **Gemma 3 1B** for the separate citation test. We also used an OpenAI assistant to help review the recorded scope of selected sources and the relevance judgments for retrieval questions. The repository includes the [source review decisions](results/retrieval/source_evidence/evidence_d77dd07041ecfe6d/assistant_review_decisions.csv) and [benchmark review records](artifacts/retrieval/benchmark/benchmark_9b572b07c872d1a7/assistant_review_events.jsonl).

After the planner runs, we used ChatGPT under Sam’s direction for a supplementary review of **160 replies from 40 selected profiles**. We recorded 799 numeric ratings and one entry marked inapplicable. We had no independent teammate rating sets from which to calculate agreement. The supplementary review left the original automated scores unchanged. We used ChatGPT to help organize the master notebook, work through code and documentation changes, and draft this README. [Recorded review method](results/team_review/review_1c8c6d51f99740e019ac/review_method_amendment.json)

## Opening and running the project

### Read the saved work

Open the [master notebook][master] and scroll to the step you want. Its outputs are saved. Reading the tables, charts, and app example requires no local environment, model download, or training run. The [development notebook][development] contains cells that train models and make local model calls. For the two early prototype notebooks, start with their saved outputs. Some of those cells use paths from the original machine.

### Open the master notebook locally on Windows

We developed the project with Python 3.12.6. With Git LFS installed, run the following in PowerShell for a new checkout. The clone settings preserve the line endings used by our file checks and download the Unified CSV at the path the master notebook reads.

```powershell
git lfs install
git clone -c core.autocrlf=false -c lfs.fetchinclude="data/unified/v1/champions_unified_dataset.csv" --branch main https://github.com/SamTavasoli/champion-athletic-map.git champion-athletic-map-review
cd champion-athletic-map-review
git lfs pull --include="data/unified/v1/champions_unified_dataset.csv"
(Get-Item .\data\unified\v1\champions_unified_dataset.csv).Length
```

The full CSV is **525,355,627 bytes**. Keep the CSV alongside the manifest, loader, and data guide in [data/unified/v1](data/unified/v1/). To open the notebook in a new environment, run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab ipykernel pandas numpy matplotlib jsonschema tzdata
.\.venv\Scripts\python.exe -m jupyterlab notebooks/Champion_athletic_map_master_notebook.ipynb
```

These packages cover the imports used for viewing and working through the master notebook’s default path. We have not verified an end-to-end rebuild from a fresh Windows clone. The notebook leaves new classifier predictions, new planner responses, and new app requests switched off. To enable the optional L5 example, use the version-matched [classifier requirements](artifacts/classifiers/exercise-classifier-4f6b6f435ef52fef8f4cca6d/requirements.txt). The [recorded environment](docs/current_environment_recorded.md) lists the versions and hardware we used.

### Open either Streamlit app

From the same checkout and virtual environment, install the project’s [Streamlit requirement](requirements/prototype.txt):

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements/prototype.txt
```

| To do this | Run this command from the repository root |
|---|---|
| View a saved fictional calendar, edit a session, record progress, or export CSV/JSON | `.\.venv\Scripts\python.exe -m streamlit run app/streamlit_app.py --server.address 127.0.0.1` |
| Generate a fresh draft with the live planner | `.\.venv\Scripts\python.exe -m streamlit run app/live_planner.py --server.address 127.0.0.1` |

Open the local address printed by Streamlit. For a fresh draft, start Ollama with the project’s recorded `llama3.1:8b` model installed. The live app checks the model digest and writes each run to `results/app_live/jobs/`. The saved-example viewer has its own readiness checks for live features. [App user guide](docs/prototype_user_guide.md) · [Technical guide](docs/technical_guide.md)

### What we verified

- **Saved analysis.** In development Step 36, all **37 output comparisons passed** when we replayed the saved analysis in a fresh environment and kernel. The public checkout contains the [verification report](results/reproducibility/repro_20261117T174153Z_3e7049a7/verification_report.md) and [per-file comparison](results/reproducibility/repro_20261117T174153Z_3e7049a7/result_comparison.csv). Repeating that run requires the original review archive (`results/step33_saved_results_review.zip`) and 205 files under `results/final_case_review/` that are absent from the public checkout. The [input manifest](results/reproducibility/repro_20261117T174153Z_3e7049a7/input_manifest.json) identifies them. The historical run covered saved outputs only. It did not repeat model training or live generation.
- **Software checks.** Step 30 recorded **248 passing checks** after corrections. The [test summary](results/step30_testing_summary.json) contains the outcomes. The [runner](tests/run_step30.py) checks source and fixture versions before running the suite. Later development steps have their own targeted checks.

## File guide

<details>
<summary>All 14 project notebooks and what each one contains</summary>

| Notebook | What we used it for |
|---|---|
| [Ten-step master notebook][master] | Read the finished project in order, from loading the data to the saved app calendar. |
| [Development notebook][development] | Inspect the original implementation, training, model selection, planner runs, evaluation, and discussion. |
| [Basketball catalog build history](notebooks/step12_basketball_catalog_build_history.ipynb) | Trace drills to their practice plans and see how we handled repeated appearances and review decisions. |
| [01 · MegaGym EDA](notebooks/supporting/01_MegaGymDataset_eda.ipynb) | Explore exercise types, body-part labels, equipment, and missing fields. Its saved Colab setup includes Drive access and source-path errors. |
| [02 · Athlete profile EDA](notebooks/supporting/02_SyntheticAthleteProfiles_EDA.ipynb) | Inspect the fields and distributions in the fictional athlete profiles. |
| [03 · Generate athlete profiles](notebooks/03_Generate_Athlete_Profiles.ipynb) | Create fictional examples with athlete characteristics and goals. |
| [04 · Jr. NBA drills](notebooks/supporting/04_JrNBA_Drill_Dataset.ipynb) | Prepare drill records from the youth basketball material. |
| [05 · Jr. NBA starter practice](notebooks/supporting/05_JrNBA_Starter_Practice2.ipynb) | Extract drill and practice information from a starter practice plan. |
| [06 · Combined Jr. NBA data](notebooks/06_JrNBA_Combined_Dataset.ipynb) | Combine the prepared basketball drill records. |
| [07 · Jr. NBA retrieval preparation](notebooks/07_JrNBA_RAG_Preparation.ipynb) | Turn drill records into documents for retrieval. |
| [08 · Nutrition preparation](notebooks/08_Nutrition_Data_Preparation.ipynb) | Prepare the earlier nutrition records and inspect their fields. |
| [09 · Recovery preparation](notebooks/09_Recovery_Data_Preparation.ipynb) | Prepare five recovery guidance records. The final cell uses the corrected `recovery_df` variable. Its saved output still shows the earlier error. |
| [Drill lookup and citation prototype][architecture] | Test drill aliases, a missing drill, and citations in one Gemma reply. |
| [Companion prototype notebook](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/Capstone_Project%20%281%29.ipynb) | Explore data and athlete profiles and try early local Ollama requests. |

</details>

<details>
<summary>Data preparation, app entry points, and standalone scripts</summary>

| File | What it does |
|---|---|
| [Champions Athletic data-cleaning pipeline.py][cleaning] | Cleans the nine early source tables and writes the original 256,337-record package. |
| [load_unified_dataset.py](data/unified/v1/load_unified_dataset.py) | Reads the final Unified CSV and filters rows by their recorded use. |
| [usda_food_reference.py](data/processed/usda_sr_legacy_2018_04/reference_ee67cf780262d24b/usda_food_reference.py) | Looks up the recorded nutrient values and scales them to a selected amount. |
| [streamlit_app.py](app/streamlit_app.py) | Opens the saved-example viewer for editing, progress tracking, and export. |
| [live_planner.py](app/live_planner.py) | Collects a player’s request and displays the generated calendar. |
| [live_engine.py](app/live_engine.py) | Runs the local planning request, checks the reply, and saves the job. |
| [live_resources.py](app/live_resources.py) | Selects the drill and guidance records used by the live planner. |
| [backend_confirmation.py](src/champion_athletic_map/backend_confirmation.py) and [its test](tests/backend_continuation/test_backend_confirmation.py) | Check that five corrected development requests reach the backend in the expected form before generation. |
| [saved_continuation.py](src/champion_athletic_map/saved_continuation.py) and [its test](tests/backend_continuation/test_saved_continuation.py) | Resume a saved development case and check the continuation behavior. |

</details>

<details>
<summary>Python source and tests by purpose</summary>

The [source package](src/champion_athletic_map/) contains the code our notebooks and apps use. The development notebook shows how we trained the classifiers. The modules below apply the trained models, run the planners and check their results.

| Source files | What we used them for |
|---|---|
| [unified_data.py](src/champion_athletic_map/unified_data.py), [unified_references.py](src/champion_athletic_map/unified_references.py) | **Read the working dataset.** Read fictional player profiles and source-linked references from the Unified CSV. |
| [text_preprocessing.py](src/champion_athletic_map/text_preprocessing.py), [neural_classifier.py](src/champion_athletic_map/neural_classifier.py), [classifier_inference.py](src/champion_athletic_map/classifier_inference.py), [classifier_test_evaluation.py](src/champion_athletic_map/classifier_test_evaluation.py), [classifier_test_reports.py](src/champion_athletic_map/classifier_test_reports.py) | **Classify exercises.** Prepare the exercise text, define the neural network, apply the fitted classifiers and score their saved test predictions. |
| [reference_tools.py](src/champion_athletic_map/reference_tools.py), [selected_drill_context.py](src/champion_athletic_map/selected_drill_context.py), [reference_packets.py](src/champion_athletic_map/reference_packets.py), [reference_preparation.py](src/champion_athletic_map/reference_preparation.py), [reference_context.py](src/champion_athletic_map/reference_context.py) | **Build reference packets.** Look up approved drills, guidance and food facts, and assemble the passages and values supplied to the planners. |
| [llm.py](src/champion_athletic_map/llm.py), [runtime_settings.py](src/champion_athletic_map/runtime_settings.py), [role_adapter.py](src/champion_athletic_map/role_adapter.py), [evaluated_role_adapter.py](src/champion_athletic_map/evaluated_role_adapter.py), [context_encoding.py](src/champion_athletic_map/context_encoding.py), [review_encoding.py](src/champion_athletic_map/review_encoding.py) | **Call the planning model.** Set up the shared local model, prepare role-specific calls, and represent calendars and review findings in a prompt. |
| [llm_only.py](src/champion_athletic_map/planners/llm_only.py), [rag.py](src/champion_athletic_map/planners/rag.py), [specialists.py](src/champion_athletic_map/planners/specialists.py), [evaluated_specialists.py](src/champion_athletic_map/planners/evaluated_specialists.py), [candidate_focused.py](src/champion_athletic_map/planners/candidate_focused.py), [evaluator_prompt_fix.py](src/champion_athletic_map/planners/evaluator_prompt_fix.py) | **Generate a plan.** Implement direct, reference-supported, specialist and evaluated-specialist planning. The last two helper files record changes to evaluator prompts tested during development. |
| [planning_checks.py](src/champion_athletic_map/planning_checks.py), [rule_checks.py](src/champion_athletic_map/rule_checks.py), [request_contracts.py](src/champion_athletic_map/request_contracts.py), [contract_preparation.py](src/champion_athletic_map/contract_preparation.py), [contract_runtime.py](src/champion_athletic_map/contract_runtime.py), [contract_probe.py](src/champion_athletic_map/contract_probe.py), [food_expectations.py](src/champion_athletic_map/food_expectations.py), [food_answer_audit.py](src/champion_athletic_map/food_answer_audit.py), [food_response_validation.py](src/champion_athletic_map/food_response_validation.py), [food_fact_focus.py](src/champion_athletic_map/food_fact_focus.py), [food_reference_encoding.py](src/champion_athletic_map/food_reference_encoding.py) | **Check schedules, responses and food facts.** Check schedules and available evidence, validate the form of a reply, and compare the food facts in a response with the recorded values. |
| [pilot_selection.py](src/champion_athletic_map/pilot_selection.py), [pilot_case_review.py](src/champion_athletic_map/pilot_case_review.py), [pilot_schedule.py](src/champion_athletic_map/pilot_schedule.py), [pilot_preparation.py](src/champion_athletic_map/pilot_preparation.py), [pilot_readiness.py](src/champion_athletic_map/pilot_readiness.py), [pilot_references.py](src/champion_athletic_map/pilot_references.py), [pilot_runtime.py](src/champion_athletic_map/pilot_runtime.py), [pilot_probe.py](src/champion_athletic_map/pilot_probe.py), [pilot_trace.py](src/champion_athletic_map/pilot_trace.py), [development_pilot.py](src/champion_athletic_map/development_pilot.py) | **Run the development pilot.** Select the development cases, prepare the shared references, check the local setup and record what the four workflows returned. |
| [independent_assessment_run.py](src/champion_athletic_map/independent_assessment_run.py), [independent_food.py](src/champion_athletic_map/independent_food.py), [independent_plan_assessment.py](src/champion_athletic_map/independent_plan_assessment.py), [independent_resources.py](src/champion_athletic_map/independent_resources.py), [bounded_revision.py](src/champion_athletic_map/bounded_revision.py), [corrected_runtime.py](src/champion_athletic_map/corrected_runtime.py), [offline_corrections.py](src/champion_athletic_map/offline_corrections.py), [operational_preparation.py](src/champion_athletic_map/operational_preparation.py), [operational_runtime.py](src/champion_athletic_map/operational_runtime.py), [reviewed_preparation.py](src/champion_athletic_map/reviewed_preparation.py), [reviewed_runtime.py](src/champion_athletic_map/reviewed_runtime.py), [reviewed_probe.py](src/champion_athletic_map/reviewed_probe.py), [reviewed_planning_checks.py](src/champion_athletic_map/reviewed_planning_checks.py), [live_reviewed_runtime.py](src/champion_athletic_map/live_reviewed_runtime.py), [shared_guidance_runtime.py](src/champion_athletic_map/shared_guidance_runtime.py), [shared_guidance_probe.py](src/champion_athletic_map/shared_guidance_probe.py) | **Examine development failures.** Investigate saved replies, check food and resource claims, and test corrections to revision, guidance and schedule checks. |
| [backend_confirmation.py](src/champion_athletic_map/backend_confirmation.py), [saved_continuation.py](src/champion_athletic_map/saved_continuation.py), [resumed_continuation.py](src/champion_athletic_map/resumed_continuation.py), [preflight_recovery.py](src/champion_athletic_map/preflight_recovery.py), [pilot_continuation.py](src/champion_athletic_map/pilot_continuation.py), [continuation_runtime.py](src/champion_athletic_map/continuation_runtime.py) | **Resume interrupted development work.** Check corrected requests and resume specific saved pilot jobs. |
| [activity_case_audit.py](src/champion_athletic_map/activity_case_audit.py), [activity_resolutions.py](src/champion_athletic_map/activity_resolutions.py), [activity_screening.py](src/champion_athletic_map/activity_screening.py), [case_acceptance.py](src/champion_athletic_map/case_acceptance.py), [case_corrections.py](src/champion_athletic_map/case_corrections.py), [case_decision_sheet.py](src/champion_athletic_map/case_decision_sheet.py), [case_relationship_proposals.py](src/champion_athletic_map/case_relationship_proposals.py), [case_resolution_report.py](src/champion_athletic_map/case_resolution_report.py), [case_resolutions.py](src/champion_athletic_map/case_resolutions.py), [case_rule_review.py](src/champion_athletic_map/case_rule_review.py), [challenge_case_review.py](src/champion_athletic_map/challenge_case_review.py), [conditioning_case_review.py](src/champion_athletic_map/conditioning_case_review.py), [family_decision_builder.py](src/champion_athletic_map/family_decision_builder.py), [family_reconciliation.py](src/champion_athletic_map/family_reconciliation.py), [final_case_review.py](src/champion_athletic_map/final_case_review.py), [final_case_settings.py](src/champion_athletic_map/final_case_settings.py) | **Prepare and review final cases.** Check fictional case facts, resource constraints, expected responses and related case families before the final experiment. |
| [final_setup_preparation.py](src/champion_athletic_map/final_setup_preparation.py), [final_runtime_setup.py](src/champion_athletic_map/final_runtime_setup.py), [final_comparison_runner.py](src/champion_athletic_map/final_comparison_runner.py), [common_response_preparation.py](src/champion_athletic_map/common_response_preparation.py), [final_request_checks.py](src/champion_athletic_map/final_request_checks.py), [final_resource_checks.py](src/champion_athletic_map/final_resource_checks.py), [final_response_checks.py](src/champion_athletic_map/final_response_checks.py) | **Run and assess the final comparison.** Set up the frozen cases, run the four planners and compare their replies with each public request. |
| [final_saved_results.py](src/champion_athletic_map/final_saved_results.py), [final_results_summary.py](src/champion_athletic_map/final_results_summary.py), [final_team_review_preparation.py](src/champion_athletic_map/final_team_review_preparation.py), [final_review_packets.py](src/champion_athletic_map/final_review_packets.py), [final_saved_export.py](src/champion_athletic_map/final_saved_export.py) | **Summarize and review the results.** Read the saved outcomes, prepare the review sample, export masked review packets and summarize results. |
| [application_state.py](src/champion_athletic_map/application_state.py), [interactive_review.py](src/champion_athletic_map/interactive_review.py), [plan_exports.py](src/champion_athletic_map/plan_exports.py), [runtime_controller.py](src/champion_athletic_map/runtime_controller.py) | **Use and edit a saved calendar.** Manage edits, progress, snapshots and interactive model jobs for the saved-example viewer. |

| Tests | What they check |
|---|---|
| [conftest.py](tests/conftest.py), [app_fixtures.py](tests/app_fixtures.py), [run_step30.py](tests/run_step30.py) | **Test setup and fixtures.** Common pytest configuration, example data and the Step 30 runner. |
| [app/](tests/app/), [unit/](tests/unit/), [integration/](tests/integration/), [real_backend/](tests/real_backend/) | **Core behavior.** Tests for the app, classifier boundaries, result accounting, planner workflows, reference tools and the local model connection. |
| [development_pilot/](tests/development_pilot/), [pilot_case_review/](tests/pilot_case_review/), [pilot_continuation/](tests/pilot_continuation/), [pilot_preparation/](tests/pilot_preparation/), [pilot_probe/](tests/pilot_probe/), [backend_continuation/](tests/backend_continuation/), [backend_continuation_fix/](tests/backend_continuation_fix/) | **Development pilot.** Tests for choosing pilot cases, preparing references, recording runs and resuming selected jobs. |
| [case_corrections/](tests/case_corrections/), [contract_probe/](tests/contract_probe/), [independent_assessment/](tests/independent_assessment/), [offline_corrections/](tests/offline_corrections/), [operational_corrections/](tests/operational_corrections/), [request_contracts/](tests/request_contracts/), [reviewed_probe/](tests/reviewed_probe/), [reviewed_workflow/](tests/reviewed_workflow/), [shared_guidance/](tests/shared_guidance/) | **Corrections and review.** Tests for response contracts, revisions, guidance, resource use, food facts and assessment of saved replies. |
| [step32/](tests/step32/) | **Held-out classifier evaluation.** Test execution and reporting code for development notebook Step 32. |
| [step33/](tests/step33/), [step33_7/](tests/step33_7/), [step33_8/](tests/step33_8/), [step33_10/](tests/step33_10/) | **Final planner comparison.** Tests for final-case review, request and resource checks, the comparison runner, review packets and saved outcome summaries. |

</details>

<details>
<summary>Datasets, saved outputs, reports, and earlier files</summary>

| Location | Contents |
|---|---|
| [data/](data/) | [Raw](data/raw/), [processed](data/processed/), [synthetic](data/synthetic/), and [reference](data/references/) inputs. The [Unified package](data/unified/v1/) is the starting point for the master notebook. |
| [artifacts/](artifacts/) | Saved [data splits](artifacts/splits/), [preprocessing](artifacts/preprocessing/), [classifier packages](artifacts/classifiers/), [model selection](artifacts/model_selection.json), [retrieval components](artifacts/retrieval/), [planner settings](artifacts/planners/), and [evaluation rules](artifacts/evaluation/). |
| [results/](results/) | Saved experiment outcomes. The `step*_summary.json` files summarize named steps. [Model-call folders](results/integration/model_calls/) hold requests and replies. [Statistical analysis](results/statistical_analysis/) holds tables, resampling results, and figures. [Team review](results/team_review/) holds review records and [app jobs](results/app_live/jobs/) hold the separate demo runs. |
| [docs/](docs/) | [Evaluation protocol](docs/evaluation_protocol.md), [classifier model card](docs/classifier_model_card.md), [planner designs](docs/technical_guide.md), [testing strategy](docs/testing_strategy.md), and [discussion of limitations](docs/results_limitations_and_future_improvements.md). Earlier notes are in [docs/archive](docs/archive/). |
| [reports/](reports/) | [Earlier report draft](reports/final_report/Champions_Athletic_Map_Report_Draft.pdf), [figures](reports/figures/), and [code exports](reports/code_exports/). The full Python export is a copy of the development notebook. The [export guide](docs/report_figures_and_code_exports.md) explains the analysis helpers. |
| [requirements/](requirements/) | Component-specific dependencies for [Streamlit](requirements/prototype.txt) and [software tests](requirements/testing.txt). |
| [Architecture prototype folder](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/) | The two prototype notebooks, their [reference CSV](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/champions_rag_approved_references%20%281%29.csv), and an additional copy of the Unified CSV. |
| [Earlier preparation package](Champions_Athletic_Agent_Ready_Dataset%20_Package/), [dataset backup](Champions_Dataset_Backup/), [earlier project snapshot](champion-athletic-map/), [notebook archive](notebooks/archive/) | Earlier versions kept to document where the working data and notebooks came from. [README.txt](README.txt) describes the earlier data package. |
| [Original proposal](Champions%20Athletic%20Map%20-%20Capstone%20Project.docx) and [advisor proposal](AAI590%20Capstone%20Project%20-%20%5BChampion%20Athletic%20AI%20Advisor%20Proposal%5D.docx) | The original problem, audience, and proposed scope. |
| [Academy business-case slides](Champion%20-%20Athletic%20-AI-Advisor-PP%20-Slide.pptx) | The academy scenario discussed in our presentation. |
| Project management plan ([PDF](Assignment_2.1_Project_Management_Planning_Team6%20%281%29.pdf), [Word](Assignment_2.1_Project_Management_Planning_Team6%20%281%29.docx)), [data summary](AAI590_Assignment_3_1_Data_Summary%20%281%29.docx), and [background draft](AAI590_Assignment_4_1_Background_Information_Draft%20%281%29.docx) | Earlier course deliverables on our proposed work, data sources, and background. |

</details>

## What we would change next

We would put a player’s existing practices on the calendar first, then check time limits, rest days, and equipment before adding a drill. We would also ask the planner to account for every minute of a session. We would evaluate those changes on fresh requests and ask coaches which drafts they would accept, edit, or reject. The current results cover fictional requests and one planning model.

The [source register](data/source_manifest.csv) identifies the datasets and guidance we used. Third-party datasets, publications, and model weights retain their original terms. We used CDC guidance for this educational project. CDC does not endorse the project.

[master]: notebooks/Champion_athletic_map_master_notebook.ipynb
[development]: notebooks/champion_athletic_map.ipynb
[architecture]: Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/Champions%20Athletic%20AI%20architecture%20%282%29.ipynb
[cleaning]: Champions%20Athletic%20data-cleaning%20pipeline.py
