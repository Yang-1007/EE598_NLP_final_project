# Clear Subjects, Fuzzy Leftovers: Comparing Topic Models and Zero-Shot Labels on Short, Noisy Discussion Posts

EE400/EE598 Natural Language Processing, University of Washington, Autumn 2026
Yang Zhu (yzhu394@uw.edu)

This repository holds the code and results of my final project. The question: how do four topic models (k-means, LDA, NMF and BERTopic) compare at finding clear topics in short, noisy discussion posts, and how well can zero-shot classification then label each post?

Data: the course subset of the 20 Newsgroups corpus, 2,330 posts from four groups (baseball, cars, guns, medicine); 2,213 posts after cleaning. The newsgroup labels are never used to choose settings or to score models. 150 random posts were labelled by hand (50 for tuning, 100 for testing).

## Which notebook does what

| Workflow step (Fig. 1 in the report) | Notebook | Sections | Main outputs |
|---|---|---|---|
| 1. Prepare: clean the posts; build two text versions (Track A: word version, Track B: meaning version) | `EE598_Final_Project_YangZhu.ipynb` | Parts 1-6 (3 cleaning, 4 segmentation, 5 preprocessing, 6 vectors and embeddings) | `cleaned_dataset.xlsx`, `outputs/removal_log.csv`, `outputs/figures/01_post_length_histogram.png`, `outputs/figures/02_top_words_track_a.png` |
| 2. Explore: find topics with four models; group them into themes | `EE598_Final_Project_YangZhu.ipynb` | Parts 7-9 (8 k-means, LDA, NMF; 9 BERTopic) | k sweep: `outputs/k_sweep_full.csv`, `outputs/figures/03_k_sweep_full.png`; topic figures: `04_topwords_*.png`, `05_wordclouds_lda.png`, `06_kmeans_silhouette.png`, `08_kmeans_tsne.png`; sentence embeddings (computed in Part 9): `outputs/embeddings_minilm_trackb.npy`; BERTopic sweep: `outputs/bertopic_sweep_dev.csv`; themes: `outputs/bertopic_themes.csv`; BERTopic maps: `outputs/figures/08_bertopic_barchart.html`, `09_bertopic_intertopic_map.html`, `10_bertopic_hierarchy.html`, `11_bertopic_document_map.html` |
| 3. Classify: turn the themes into 5 labels; label every post | `EE598_Final_Project_YangZhu.ipynb` | Part 11 (codebook, hand-coded answer key, zero-shot NLI and embedding, seeded BERTopic, final test scores) | `outputs/zsc_tuning_log.csv`, `outputs/seeded_bertopic_tuning_log.csv`, `outputs/classification_summary.csv`, `outputs/classification_predictions_all.csv`, `outputs/figures/12_confusion_*_test.png`, `16_seeded_intertopic_map.html`, `17_seeded_hierarchy.html` (the hand codes are read from `outputs/coding_sheet_150.xlsx`) |
| 4. Synthesize: compare the models; answer the question | `EE598_Final_Project_YangZhu.ipynb` | Parts 13-14 (four-part framework: internal quality, topic quality, dataset characteristics, agreement with hand labels) | exploration summary: `outputs/summary_exploration.csv` (13.1); `outputs/length_groups.csv`, `outputs/figures/14_length_groups.png`; noise test: `outputs/noise_ablation_dev.csv`; `outputs/theme_agreement.csv`; final figure `outputs/figures/15_final_comparison.png`; final results file `outputs/cleaned_data_with_results.csv` |
| Extra checks for the report | `checks/` (notebooks) | `rigor_checks.ipynb`: bootstrap 95% intervals (2,000 resamples) and paired differences (NLI - seeded, NLI - embedding); `label_recheck_30.ipynb`: blind re-check of 30 hand labels; `report_stats.ipynb`: corpus statistics and example posts | the saved notebook outputs, plus `checks/report_stats.md` |

The notebook headings use the 12 workflow steps from Milestone 2. They map to the four report steps: steps 1-6 = Prepare, 7-8 = Explore, 9-10 = Classify, 11-12 = Synthesize.

Cells marked [Your decision] are the human-in-the-loop steps: choosing the number of topics, naming topics, grouping BERTopic topics into themes, the codebook and the hand labels.

## Files
- dataset/NewsGroupData.xlsx: the input posts. The posts are from the public 20 Newsgroups corpus and keep the original posters' headers and addresses.
- cleaned_dataset.xlsx: the cleaned posts (Part 3). The notebook saves it in the folder Jupyter runs from.
- outputs/coding_sheet_150.xlsx: my hand labels (rows 1-50 tune, 51-150 test).
- outputs/label_recheck_30.xlsx: blind re-check of 30 hand labels.
- outputs/: all tables, figures and the cached embeddings from the final run.
- checks/: three small notebooks for the extra checks in the report (bootstrap intervals, label re-check, corpus statistics). The report uses the example posts with row_id 2133, 1998, 623, 2218 and 376 (from checks/report_stats.md).

## How to run
1. Python 3.11 (the final run used 3.11.18) with the packages in requirements.txt (pip install -r requirements.txt; see the note in the file for torch) and the spaCy model en_core_web_sm 3.8.0 (python -m spacy download en_core_web_sm).
2. In cell 0.3, set USE_DRIVE = False and LOCAL_FOLDER to this folder. Skip the package install cell (0.1; its !pip install line is already commented out). The notebooks in checks/ use paths relative to this folder; open them from checks/ and run all cells.
3. Run all cells. A GPU is recommended for the NLI model (facebook/bart-large-mnli). The final run used an NVIDIA GeForce RTX 3080 (CUDA 12.8).
4. outputs/embeddings_minilm_trackb.npy caches the sentence embeddings, so BERTopic gives the same topics as in the report. If you delete it, the embeddings are recomputed and BERTopic's topics can change slightly on other hardware.

The methods and results are described in my final report for the course.
