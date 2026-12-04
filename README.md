# Champions Athletic Map

**University of San Diego · AAI 590 Capstone · Team 6**

Aditi Jha, Beakal Zekaryas, and Saman Tavasoli

We built Champions Athletic Map for basketball players ages 13–17 and the parents and coaches who help them plan their week. An athlete might have a ball, two free evenings, and a goal of improving their dribbling. Could a planner suggest drills they can actually do, fit them into those evenings, and leave their team practices alone?

We compared four ways to generate a weekly plan. Giving the model references, specialist roles, and a chance to revise its work did not consistently improve the results. Our exercise classifier matched 321 of 438 held-out body-part labels. In a separate application, two runs of one dribbling request produced the same two-session calendar. The notebook shows where each part worked and where it fell short.

## Start here

1. [Ten-step master notebook](notebooks/Champion_athletic_map_master_notebook.ipynb). Start here for the exercise classifier, coaching search, four-planner comparison, and app demo. The tables, charts, calendars, recovery guidance, food facts, and conclusions are saved in the notebook. You can read them without installing anything or running a cell.
2. [Development notebook](notebooks/champion_athletic_map.ipynb). This is our original 39-step workflow, including the training runs, failed planner responses, changes we tested, and the reasons for our decisions.
3. [Basketball catalog build history](notebooks/step12_basketball_catalog_build_history.ipynb). This shows how we traced a drill back to its practice plan, handled repeated appearances, and recorded what still needed team review.
4. [Drill lookup and citation prototype](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/Champions%20Athletic%20AI%20architecture%20%282%29.ipynb). This separate notebook tests whether two names lead to the same drill and whether a model cites the coaching passages it receives.

Steps 1–3 of the master notebook cover loading, cleaning, and exploring the Unified dataset. Steps 4–6 explain the frozen splits, trainable models, and held-out classifier results. Steps 7–9 move from reference search to plan generation and the four-planner comparison. Step 10 walks through the fictional athlete’s week and shows exactly what the separate live application returned.

For a quick look at the results, open the master notebook at **Step 5, Figure 5.1** for the neural network’s training history, **Step 6, Table 5.1** for the classifier comparison, or **Step 9, Table 5.2** for planner performance. The [original proposal](Champions%20Athletic%20Map%20-%20Capstone%20Project.docx) describes the initial scope. Other project materials on this branch include the [earlier report draft](reports/final_report/Champions_Athletic_Map_Report_Draft.pdf) and our [academy business-case slides](Champion%20-%20Athletic%20-AI-Advisor-PP%20-Slide.pptx).

## Exercise classification

We wanted to suggest a body-part label for each exercise using its name and description. The Unified dataset contains 2,909 exercise records. We used the 2,872 eligible records and kept related exercises together in the original splits. That gave us 1,999 training exercises, 435 for validation, and 438 for the final test. The test covered 385 exercise groups and 16 body-part labels.

**L5** and **N3** are the names we used for two training configurations. L5 is logistic regression using TF-IDF weights for individual words and adjacent word pairs. N3 is a neural network that learns a vector for each token and averages those vectors to predict a label. The majority baseline always guesses *abdominals*, the most common training label.

| Classifier | Test macro-F1 | Test accuracy |
|---|---:|---:|
| Majority baseline | 0.0234 | 23.06% |
| L5 logistic regression | **0.6143** | **73.29%** |
| N3 neural classifier | 0.5288 | 67.81% |

We chose L5 on the validation set before opening the test results. It matched 321 of the 438 held-out labels. Macro-F1 was our main measure because it gives each category equal weight. For example, L5 missed all four test exercises labeled *abductors* and both labeled *adductors*. We used L5 to suggest labels for team review of the training and validation catalog records. Approval of basketball drills was a separate decision. [Classifier model card](docs/classifier_model_card.md)

## Reference search and food facts

We used the pretrained `all-MiniLM-L6-v2` sentence encoder to rank 11 short reference passages for a question. We tested it with 30 held-out questions from 15 families. The collection supported 20 questions fully and two partly. Eight asked for information the collection did not contain.

| Retrieval measure | Result | Questions scored |
|---|---:|---|
| Mean recall in the first five results (Recall@5) | 1.0000 | 24 with at least one passage marked relevant |
| Mean reciprocal rank in the first five (MRR@5) | 0.9792 | The same 24 questions |
| All required passages appeared in the first five | 1.0000 | 20 fully supported questions |

Five results cover nearly half of this 11-passage collection. The search returned candidates for all 30 questions, even the eight the collection could not answer. We scored retrieval separately from whether the material could answer the question. We also found that the planner’s prompt limit affected which passages it actually saw.

For food questions, we used a separate lookup that reads recorded nutrient values for a selected food and amount. Step 10 shows the result for 150 g of raw bananas. The food values came from the lookup and stayed outside the live scheduling request.

## Four-planner comparison

All four workflows used the same local `llama3.1:8b` model through Ollama, without fine-tuning. We changed what information and checks surrounded each call. The specialist and evaluator roles used the same model with different prompts.

| Planner | How we generated a reply |
|---|---|
| 1 · Model alone | Supply the athlete’s request without retrieved references. |
| 2 · With references | Add a reference packet and recorded lookup results. |
| 3 · With specialist roles | Ask specialists for input, then combine their contributions into a reply. |
| 4 · With checks and revisions | Run coded checks, ask an evaluator to review the reply, and allow a limited number of revisions. |

After a 20-case development pilot, we gave each planner the same **200 fictional requests**, 40 for each age from 13 through 17. Of these, 150 could be scheduled as written, 20 lacked information, 15 had conflicting requirements, and 15 were outside the project’s scope. Planners 2–4 received the same reference packet for a given case. We kept the expected answers out of the prompts.

Each request had **one scored run per planner**, giving **800 final outcomes**. Some workflows called the model several times to prepare, evaluate, or revise one reply. In total, the four workflows made **2,636 local model submissions**.

| Planner | Valid format | Workflow completed | Valid completed plans | Passed coded checks | Fully verified plans | Median time |
|---|---:|---:|---:|---:|---:|---:|
| 1 · Model alone | 75/200 | 199/200 | 45/150 | 0/150 | 0/150 | 10.57 s |
| 2 · With references | 62/200 | 186/200 | 40/150 | 0/150 | 0/150 | 18.41 s |
| 3 · With specialist roles | 67/200 | 199/200 | 39/150 | 0/150 | 0/150 | 26.98 s |
| 4 · With checks and revisions | 69/200 | 198/200 | 47/150 | 0/150 | 0/150 | 62.10 s |

Format, workflow completion, and median time cover all 200 cases per planner, including failed runs. The three plan columns cover the 150 feasible requests. A valid completed plan had the required structure and returned a plan. We then checked whether it actually followed the athlete’s request.

Planner 1 was fastest and returned the most correctly formatted replies. Planner 4 produced two more valid completed plans than Planner 1, took about six times as long at the median, and reached no final outcome that its evaluator accepted. **None of the four planners produced a fully verified plan.** Some calendars dropped existing practices, added the wrong number of sessions, or exceeded training limits. Our automatic goal check was also unfinished, and some resource checks were inconclusive. We kept those gaps separate from the errors we could confirm. [Statistical analysis](docs/statistical_analysis_findings.md) · [Results and limitations](docs/results_limitations_and_future_improvements.md)

In case **C002**, a 17-year-old asked for two extra basketball sessions totaling at most 40 minutes while keeping Monday’s practice. All four replies passed the format check. All four omitted that practice. Planners 1 and 2 each added 45 minutes, Planner 3 added 70, and Planner 4 added 110. Step 9 of the master notebook compares the four replies for this case.

Planner 4 reached its two-revision limit on 198 requests. On the other two, the model reached its 2,048-token output limit before finishing a revision. Both errors are included in the table. [Saved comparison](results/step33_saved_results_comparison_summary.json) · [Case C087](results/integration/model_calls/f33_22662ab54985a88d_c087_v4_revision1/result.json) · [Case C157](results/integration/model_calls/f33_22662ab54985a88d_c157_v4_revision2/result.json)

### Team review and uncertainty

After the results were known, we used one assisted team review to examine 160 replies from 40 selected profiles. The sample included 25 feasible profiles and 15 challenge profiles. Across five dimensions, the review recorded 799 numeric scores and one entry marked not applicable. We collected no independent teammate rating sets, so we could not calculate agreement between reviewers. The ratings describe this sample. [Recorded review method](results/team_review/review_1c8c6d51f99740e019ac/review_method_amendment.json)

For four matched planner comparisons, we resampled the groups 2,000 times with seed 42. Every planner had zero fully verified plans, so resampling this benchmark also produced zero differences on that measure. That leaves the planners’ relative quality on new requests open. We documented the numerical conventions we clarified after seeing the results. [Analysis method note](results/statistical_analysis/analysis_d5e368e9f92725a9d389/analysis_method_note.json)

## Fictional-athlete demonstration

Our separate **live basketball planner** received one request from a fictional 16-year-old beginner who wanted two 15-minute dribbling sessions. It filtered drills by the athlete’s resources, supplied a weekly-rest rule, and checked the returned schedule. Two saved runs of that same request passed the app’s format and completion checks and produced the same calendar.

| Day | Local time | Drill |
|---|---|---|
| Monday, November 16, 2026 | 5:30–5:45 p.m. | 5-5-5 Creative Dribble |
| Wednesday, November 18, 2026 | 5:30–5:45 p.m. | Rhythm Dribbling |

The source descriptions give one minute for the first drill and three minutes for the second. The app fit the sessions into the available time, but the draft still left most of each 15-minute block unexplained. These two runs belong to the application demonstration. The four-planner comparison uses only the 800 study outcomes above. Step 10 displays the saved calendar by default. Generating a new plan is optional and creates a separate job. [Saved demonstration runs](results/app_live/jobs/)

## Drill lookup and citation prototype

We tried two names for a drill, “Triple Threat” and “1-2-3 Triple Threat.” Both returned the same drill. A made-up name returned no match. In a separate test, we gave Gemma 3 1B three coaching passages and asked for guidance for a fictional 16-year-old shooting guard. Its reply cited none of the passages. We checked whether citations appeared. We did not score the factual accuracy of that reply. The four-planner results above use the Llama workflows only. [Prototype notebook and saved outputs](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/Champions%20Athletic%20AI%20architecture%20%282%29.ipynb) · [Prototype reference CSV](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/champions_rag_approved_references%20%281%29.csv)

The [companion notebook](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/Capstone_Project%20%281%29.ipynb) shows the earlier dataset and athlete-profile exploration and local Ollama experiments. We kept the saved outputs in both prototype notebooks so readers can see what we tested. We recommend reading those outputs and skipping **Run All**.Some cells use file paths from the original Linux machine. In the architecture notebook, the Ollama installer is off by default, and we kept the original TensorFlow cleanup script as comments. To run our main analysis using the saved experiment results, open the [ten-step master notebook](notebooks/Champion_athletic_map_master_notebook.ipynb).

## Running the project locally

### Get the data for a new Windows checkout

You can read the saved notebook outputs on GitHub. To work with the data locally, install Git LFS and run the following in PowerShell. These clone settings preserve the line endings used by our checksum checks and download the LFS file at the working dataset path. The prototype folder also contains a copy of the same CSV.

```powershell
git lfs install
git clone -c core.autocrlf=false -c lfs.fetchinclude="data/unified/v1/champions_unified_dataset.csv" --branch main https://github.com/SamTavasoli/champion-athletic-map.git champion-athletic-map-review
cd champion-athletic-map-review
git lfs pull --include="data/unified/v1/champions_unified_dataset.csv"
```

The master notebook uses [`data/unified/v1/`](data/unified/v1/) as its working dataset. It contains 264,921 rows and 24 columns, including the 2,909 exercise records used to define the classifier study. Keep `champions_unified_dataset.csv`, `dataset_manifest.json`, `load_unified_dataset.py`, and `READ_ME_FIRST.txt` together. The Unified CSV is 525,355,627 bytes. On Windows you can check that the full file downloaded with `(Get-Item .\data\unified\v1\champions_unified_dataset.csv).Length`. Step 1 also checks it against the release manifest.

We developed on Windows with Python 3.12.6. Use the project environment and the saved resources for the component you want to run. The [prototype requirements](requirements/prototype.txt) pin Streamlit only. The [classifier requirements](artifacts/classifiers/exercise-classifier-4f6b6f435ef52fef8f4cca6d/requirements.txt) list the versions used for classifier inference. The master notebook leaves new predictions and plan generation switched off by default. [Recorded development environment](docs/current_environment_recorded.md) · [Technical guide](docs/technical_guide.md)

### Open a Streamlit application

From the project root, activate the prepared environment with `.\.venv\Scripts\Activate.ps1`, then choose one of the two commands below. Open the local address printed by Streamlit, usually `http://127.0.0.1:8501`. Press `Ctrl+C` to stop the server.

**Saved-example viewer.** Use this to open a fictional example, edit its calendar, mark a session completed or skipped, and download a CSV or JSON snapshot. Restore the JSON to keep your edits and progress across browser sessions. Some saved examples contain known planning errors. If you change a session, its earlier review refers to the old version and you may need to record progress again. Progress is self-reported. In this viewer, live generation and model review require a matching readiness record. [Prototype user guide](docs/prototype_user_guide.md)

```powershell
python -m streamlit run app/streamlit_app.py --server.address 127.0.0.1
```

**Live planner.** Use this when you want to generate a *new* draft. It requires the local Ollama service and the installed `llama3.1:8b` model matching the project’s recorded digest. A run writes a new job under `results/app_live/jobs/`. You can inspect the two saved demonstration runs without starting Ollama.

```powershell
python -m streamlit run app/live_planner.py --server.address 127.0.0.1
```

## Reproducing the analysis and checking the software

In Step 36 of the development notebook, we recalculated the saved analysis in a separate environment and fresh kernel. **All 37 output comparisons passed.** To repeat that check from the prepared project root, run the command below. It creates a new verification folder. Installing the dependencies may need internet access. The analysis itself runs offline and uses the original saved outcomes. A complete rebuild of every experiment from a fresh clone remains unverified. [Reproducibility guide](docs/reproducibility.md)

```powershell
python results/reproducibility/repro_20261117T174153Z_3e7049a7/reproduce.py --project-root .
```

The Step 30 software suite recorded **248 passing checks and no failures** after its corrections. Later changes had their own targeted checks. The original runner verifies the source version before it proceeds, so a later checkout can stop at that check. To run it in the matching environment:

```powershell
python tests/run_step30.py
```

### Figures and code exports

The three [analysis figures](results/statistical_analysis/analysis_d5e368e9f92725a9d389/figures/) show planner completion and format validity (`planner_execution.svg`), median workflow time including failures (`planner_runtime.svg`), and differences in classifier macro-F1 with 95% exercise-group bootstrap intervals (`classifier_macro_f1_differences.svg`). To copy the existing figures for a report:

```powershell
New-Item -ItemType Directory -Force reports/figures | Out-Null
Copy-Item results/statistical_analysis/analysis_d5e368e9f92725a9d389/figures/*.svg reports/figures/
```

The [code exports](reports/code_exports/) include the helpers from Steps 35–37 and a record of their source hashes. To make a fresh Python export of the development notebook without running it, use a separate output folder so the archived export stays intact. The exported code still depends on notebook cell order and its project environment, and some cells start expensive experiments. [Figures and exports guide](docs/report_figures_and_code_exports.md)

```powershell
python -m nbconvert --to python notebooks/champion_athletic_map.ipynb --output-dir reports/local_exports
```

## Repository layout

Use the repository root, the directory that contains `app/`, `notebooks/`, and `src/`, for the commands above. The nested copies below preserve earlier project work.

| Folder | What it contains |
|---|---|
| `notebooks/` | Ten-step master notebook, development notebook, catalog build history, and preparation notebooks. Earlier supporting work is in `supporting/` and the dated backup is in `archive/`. |
| `data/` | Unified working dataset, source register, and reference files. |
| `src/champion_athletic_map/` | Classification, reference search, planning, and validation code. |
| `app/` | Both Streamlit entry points and the live planner’s supporting code. |
| `artifacts/` | Versioned models, prompts, schemas, reference resources, and configurations. |
| `results/` | Saved replies, calendars, checks, team review, analysis, and reproduction records. |
| `docs/` | User guide, technical notes, methods, and findings. |
| `reports/` | Report draft, figures, and archived exports. |
| `requirements/` | Dependency lists for individual components. |
| `tests/` | Software checks and their fixtures. |
| [Architecture prototype](Champion-Athletic-%20Capstone%20Project%20AI%20Arctectural-Layer/) | Drill lookup and citation tests, companion notebook, prototype references, and a copy of the Unified CSV. |
| [Earlier preparation package](Champions_Athletic_Agent_Ready_Dataset%20_Package/) and [dataset backup](Champions_Dataset_Backup/) | Earlier cleaned source tables and their preparation pipeline. Use `data/unified/v1/` for the master notebook. |
| [Earlier project snapshot](champion-athletic-map/) | A nested copy of preparation files. The Streamlit apps and ten-step notebook are at the repository root under `app/` and `notebooks/`. |

## Sources, scope, and next steps

The source register identifies where each dataset came from. At the planning stage we made 127 basketball records, nine general warm-ups, and 29 rule definitions available. We held back seven drill records. Gym exercises stayed outside the planner. A resource being available for the project does not establish its suitability for a particular athlete. When sharing source material, we follow the original terms for the datasets, guidance, and model weights and keep the attribution notices. Separate permission may be needed to redistribute source materials. CDC guidance is included for educational use. CDC does not endorse this project. [Source register](data/source_manifest.csv)

For the four-planner comparison we tested fictional profiles and one local planning model. The 150 feasible requests used three original wording patterns, so the study covered a narrower range of phrasing than teenagers might use. We did not measure changes in real athletes’ performance. The prototype covers general planning and recorded food facts. Medical diagnosis, injury rehabilitation, and dietary prescriptions are outside its scope.

Our first change to the planning code would be to place the athlete’s existing practices on the calendar before adding any sessions. We would then check time windows, session counts, rest days, and drill requirements in code, and ask the model to explain how the drills fill each block. Food facts can keep coming directly from the recorded lookup. We would test those changes on fresh cases so the 800 outcomes reported here remain the record of the original comparison.

[Project repository on GitHub](https://github.com/SamTavasoli/champion-athletic-map)
