# Report statistics and candidate example posts

Made on Dec 12, 2026 from the saved final results of the main notebook. No model was re-run, no project file was changed, and no newsgroup label was read (only the `text` column of the raw file).

**Checks before computing:**
- The raw file has 2,330 rows and `cleaned_data_with_results.csv` has 2,213 rows.
- `n_words` equals the whitespace word count of `clean_text` for every post.
- The 150 `set` / `my_code` values in the CSV match `set` / `label` in `coding_sheet_150.xlsx`.

## 1. Post length
Words are whitespace tokens (`str.split()`). SD is the sample standard deviation (ddof = 1).

In the raw file, 89 posts are empty or only whitespace; they count as 0 characters and 0 words. Characters include spaces and line breaks.

| data | measure | mean | median | SD | min | max |
|---|---|---|---|---|---|---|
| raw posts (2,330) | characters per post | 987.0 | 470.0 | 2323.6 | 0 | 32767 |
| raw posts (2,330) | words per post | 159.2 | 80.5 | 326.1 | 0 | 4475 |
| cleaned posts (2,213), clean_text | characters per post | 942.9 | 459.0 | 2043.1 | 20 | 30184 |
| cleaned posts (2,213), clean_text | words per post | 164.3 | 83.0 | 330.9 | 5 | 4467 |

| data | measure | mean | median | SD |
|---|---|---|---|---|
| cleaned posts (2,213), track_a | Track A tokens per post | 73.4 | 35.0 | 168.4 |

Track A min / max for reference: 0 / 2563 tokens; posts with 0 Track A tokens: 3.

## 2. Candidate example posts
Where several posts qualify and only one or two were asked for, I picked them at random with `random_state = 42` (the notebook's RANDOM_STATE) and give the number of posts that qualify. This is a reproducible pick, not a judgement of which post is best.

### 2a. Row 2133 (the Pol Pot post)
("Pol Pot" in its clean_text: yes)

**row_id 2133**: row 2133
- words (clean_text): 15
- hand label: Other (test post)
- NLI: Guns · embedding: Guns · seeded BERTopic: Guns
- BERTopic: topic 1, theme "Guns: law, crime and events"
- k-means: General questions · LDA: Gun politics · NMF: Gun politics
- first 60 words: > I've read estimates that Pol Pot killed somewhere in the neighborhood of 2 million. Drew

### 2b. Test posts that all three classifiers got wrong (5 of 100)

**row_id 553**: all three wrong
- words (clean_text): 79
- hand label: Other (test post)
- NLI: Cars · embedding: Cars · seeded BERTopic: Cars
- BERTopic: topic -1, theme "Outlier"
- k-means: General questions · LDA: Cars + general questions · NMF: Medical
- first 60 words: > I seem to recall that there was an article in Radio Electronics about this subject. In fact I have a copy of the article in front of me, but I can't find anywhere in the article a refrence as to what month it was in. The system they describe uses an automobile ignition coil for the high voltage. The article …

**row_id 663**: all three wrong
- words (clean_text): 56
- hand label: Other (test post)
- NLI: Baseball · embedding: Baseball · seeded BERTopic: Baseball
- BERTopic: topic 0, theme "Baseball"
- k-means: General questions · LDA: Gun politics · NMF: Baseball
- first 60 words: > I wish I hadn't sold my copy of Jewish Baseball Stars. It's a Short Shelf (i.e., the one on top of the toilet tank) Special. The writing in that books is so astonishingly awful -- every sportswriting cliche taken to the nth degree and then mangled -- that it's funny. Rusinow is the author, I think.

**row_id 1068**: all three wrong
- words (clean_text): 45
- hand label: Other (test post)
- NLI: Baseball · embedding: Baseball · seeded BERTopic: Baseball
- BERTopic: topic 0, theme "Baseball"
- k-means: Baseball · LDA: Baseball · NMF: Baseball
- first 60 words: > } How does one read the betting spreads for baseball? They tend to be something } like 8-9 which means it must not be runs! that spread means you bet $5 on the underdog to win $8, or $9 on the favorite to win $5.

**row_id 1998**: all three wrong
- words (clean_text): 56
- hand label: Other (test post)
- NLI: Guns · embedding: Guns · seeded BERTopic: Guns
- BERTopic: topic 2, theme "Guns: law, crime and events"
- k-means: General questions · LDA: Cars + general questions · NMF: Help requests
- first 60 words: > 1. Make a new Newsgroup called talk.politics.guns.PARANOID or talk.politics.guns.THEY'R.HERE.TO.TAKE.ME.AWAY 2. Move all postings about waco and burn to (guess where).. 3. Stop posting #### on this newsgroup We are all SO glad you're trying to save us from the evil goverment, but would you mail this #### in regular mail to let's say 1000 people ????

**row_id 2133**: all three wrong
- words (clean_text): 15
- hand label: Other (test post)
- NLI: Guns · embedding: Guns · seeded BERTopic: Guns
- BERTopic: topic 1, theme "Guns: law, crime and events"
- k-means: General questions · LDA: Gun politics · NMF: Gun politics
- first 60 words: > I've read estimates that Pol Pot killed somewhere in the neighborhood of 2 million. Drew

### 2c. One test post under 20 words that all three got right (7 qualify: row_ids 263, 375, 946, 988, 1091, 1459, 1667)

**row_id 263**: under 20 words, all three right
- words (clean_text): 11
- hand label: Other (test post)
- NLI: Other · embedding: Other · seeded BERTopic: Other
- BERTopic: topic -1, theme "Outlier"
- k-means: General questions · LDA: Gun politics · NMF: Help requests
- first 60 words: > In case you haven't sent it yet, it's "Bentsen", not "Bensen".

### 2d. Two BERTopic outliers, topic −1 (435 qualify)

**row_id 376**: BERTopic outlier
- words (clean_text): 9
- hand label: not hand-labelled
- NLI: Other · embedding: Other · seeded BERTopic: Cars
- BERTopic: topic -1, theme "Outlier"
- k-means: General questions · LDA: Gun politics · NMF: Baseball
- first 60 words: > ^^^^^^^ Huh! I though Beamers were IBM employees :-)

**row_id 1588**: BERTopic outlier
- words (clean_text): 77
- hand label: not hand-labelled
- NLI: Guns · embedding: Other · seeded BERTopic: Other
- BERTopic: topic -1, theme "Outlier"
- k-means: General questions · LDA: Cars + general questions · NMF: Medical
- first 60 words: > That's a revisionist account of what happened. Gritz was well-aware of Duke's presence on the ticket. Given that Gritz is not at all shy about associating and promoting other white supremacists (such as the Christian Identity movement or Willis Carto), whatever reasons Gritz had to leave the ticket had nothing to do with Duke's presence. I believe Chip Berlet has …

### 2e. Two posts in NMF's "Help requests" topic (NMF topic 5; 229 qualify)

**row_id 623**: NMF Help requests
- words (clean_text): 173
- hand label: not hand-labelled
- NLI: Medicine & health · embedding: Medicine & health · seeded BERTopic: Medicine & health
- BERTopic: topic -1, theme "Outlier"
- k-means: Medical · LDA: Cars + general questions · NMF: Help requests
- first 60 words: > Hi, I am not sure where to post this message, please contact me if I'm way off the mark. On 19.3.93 my wife went to her General Practitioner (Doctor). He mentioned an article from a medical journal that is of great interest to us. He had read it in the previous three months but has been unable to find it …

**row_id 2097**: NMF Help requests
- words (clean_text): 35
- hand label: not hand-labelled
- NLI: Cars · embedding: Cars · seeded BERTopic: Cars
- BERTopic: topic 3, theme "Cars"
- k-means: General questions · LDA: Cars + general questions · NMF: Help requests
- first 60 words: > I have a 1982 Regal and I am interested in buying a fiberglass hood, trunk, and bumpers for it. Does anybody know of a company who makes fiberglass parts for Regals ?? Thanks in advance,

### 2f. One post with BERTopic theme "Food and diet" and NLI label "Medicine & health" (85 qualify)

(The theme is called "Food and diet" in the notebook, not "Food & diet".)

**row_id 2218**: Food and diet theme, NLI Medicine & health
- words (clean_text): 22
- hand label: not hand-labelled
- NLI: Medicine & health · embedding: Medicine & health · seeded BERTopic: Medicine & health
- BERTopic: topic 17, theme "Food and diet"
- k-means: General questions · LDA: Cars + general questions · NMF: MSG & food
- first 60 words: > My comments about the Feingold Diet have no relevance to your daughter's purported FrostedFlakes-related seizures. I can't imagine why you included it.

## 3. Columns used (for tracing)

| item | file | columns |
|---|---|---|
| 1, raw posts | `dataset/NewsGroupData.xlsx` | `text` only (empty cells read as "") |
| 1, cleaned posts | `outputs/cleaned_data_with_results.csv` | `clean_text` (characters, words), `n_words` (checked equal to the word count), `track_a` (Track A tokens) |
| 2, all items | `outputs/cleaned_data_with_results.csv` | `row_id`, `n_words`, `clean_text` (first 60 words), `set` and `my_code` (hand label), `pred_ZSC_NLI`, `pred_ZSC_embedding`, `pred_Seeded_BERTopic`, `topic_bertopic`, `bertopic_theme`, `topic_kmeans`, `topic_lda`, `topic_nmf` |
| 2, topic names | `EE598_Final_Project_YangZhu.ipynb`, cell 65 | the `TOPIC_NAMES` dict, mapping `topic_kmeans` / `topic_lda` / `topic_nmf` numbers to names |
| 2, hand-label check | `outputs/coding_sheet_150.xlsx`, sheet Posts | `row_id`, `set`, `label` (read only) |
| 2a | as above | `row_id == 2133` |
| 2b | as above | `set == "test"` and none of the 3 `pred_*` columns equals `my_code` |
| 2c | as above | `set == "test"`, all 3 `pred_*` columns equal `my_code`, `n_words < 20` |
| 2d | as above | `topic_bertopic == -1` |
| 2e | as above | `topic_nmf == 5` ("Help requests" in TOPIC_NAMES) |
| 2f | as above | `bertopic_theme == "Food and diet"` and `pred_ZSC_NLI == "Medicine & health"` |

Notebook: checks/report_stats.ipynb
