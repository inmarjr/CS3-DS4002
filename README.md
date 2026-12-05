# CS3: IMDb Reviews Project

Inmar Chavarria-Ramirez
Course: DS4002
Fall 2026

# Context

Please read: Hook Document.pdf and Rubric.pdf for an introduction to this case study.

# Software and Platform
- Software: Python 3 (notebook: IMDb_Reviews_Project.ipynb)
- Platform: Google Colab
- Python Version:  3.13.16

| Package | Version | Used for|
|----------|----------|----------|
| numpy   |    2.1.3      |  Array operations, sorting model coefficients  |
| pandas    |   2.2.3      |  	Loading, cleaning, and splitting the dataset   |
| matplotlib    |    3.10.0      |  	Plots (confusion matrix, word charts, histograms)   |
| seaborn   |  0.13.2        |   	Imported for visualization       |
| scikit-learn   |    1.6.1      |   	CountVectorizer, TfidfVectorizer, LogisticRegression, cross-validation, metrics    |
| re   |  Python standard library       |   Regex text cleaning (no install needed)    |

# Documentation

# Reproducibility

# Reproducibility

This section walks through the full analysis, from raw data to final results. Running `IMDb_Reviews_Project.ipynb` top to bottom reproduces every table and figure.

## Step 1: Set up the environment

1. Open `IMDb_Reviews_Project.ipynb` in Google Colab (File → Open notebook → GitHub tab → `inmarjr/CS3-DS4002`), or clone the repo and run it locally with Python 3.
2. Use the package versions listed in the Software and Platform table above. If running locally:
   ```bash
   pip install numpy==2.1.3 pandas==2.2.3 matplotlib==3.10.0 seaborn==0.13.2 scikit-learn==1.6.1
   ```
3. Set one random seed at the top of the notebook and reuse it everywhere: `SEED = 42`.

## Step 2: Get the data

1. Download the Large Movie Review Dataset v1.0 (Maas et al., 2011) from https://ai.stanford.edu/~amaas/data/sentiment/ (`aclImdb_v1.tar.gz`, about 80 MB).
2. Extract it. You should see `aclImdb/train/pos`, `aclImdb/train/neg`, `aclImdb/test/pos`, and `aclImdb/test/neg`, each containing 12,500 `.txt` files.
3. Place the extracted folder in `Data/`, or download it directly in Colab:
   ```python
   !wget https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz
   !tar -xzf aclImdb_v1.tar.gz
   ```
4. Ignore the `train/unsup` folder. It holds unlabeled reviews and is not used.

## Step 3: Load the reviews into a DataFrame

1. Read every `.txt` file in the four folders.
2. Assign label `1` to `pos` and `0` to `neg`.
3. Build `train_df` and `test_df` with the columns `review` and `label`.
4. Confirm the sizes: 25,000 training reviews and 25,000 test reviews, each exactly 50% positive (check with `.shape` and `.label.value_counts()`).

## Step 4: Clean the text

Apply the same cleaning function to train and test:
1. Lowercase the text.
2. Remove HTML line breaks (`<br />`).
3. Remove everything except letters and spaces: `re.sub(r"[^a-z\s]", " ", text)`.
4. Collapse repeated whitespace.
5. Save the result in a new `clean_review` column. Keep the original `review` column for error analysis.

## Step 5: Exploratory analysis

1. **Review length:** compute word count per review, plot a histogram, and compare positive vs. negative reviews (mean, median, spread).
2. **Word frequencies:** list the most common words overall and within each class, with and without English stop words, and plot them as bar charts.

## Step 6: Build the two feature representations

- **Word counts:** `CountVectorizer(stop_words="english", min_df=5)`
- **TF-IDF:** `TfidfVectorizer(stop_words="english", min_df=5)`

Use identical settings for both so the comparison isolates the effect of the weighting. Vectorizers are fit on training data only. Inside cross-validation this is handled by placing the vectorizer in a `Pipeline` (Step 7), which prevents data leakage.

## Step 7: Compare approaches with 5-fold cross-validation

1. Build one pipeline per representation:
   ```python
   Pipeline([("vec", vectorizer),
             ("clf", LogisticRegression(max_iter=1000, random_state=SEED))])
   ```
2. Use `StratifiedKFold(n_splits=5, shuffle=True, random_state=SEED)` on the training set only.
3. Run `cross_val_score(..., scoring="accuracy")` for each pipeline.
4. Report the mean and standard deviation of accuracy across folds for word counts vs. TF-IDF.
5. Select the representation with the higher mean CV accuracy. The test set has not been used at this point.

## Step 8: Train the final model and evaluate on the test set

1. Fit the winning pipeline on all 25,000 training reviews.
2. Predict on the 25,000 test reviews. This is the only time the test set is used.
3. Report accuracy, precision, recall, and F1 (`classification_report`) and plot the confusion matrix.

## Step 9: Interpret the model

1. Extract the logistic regression coefficients and match them to the vocabulary with `get_feature_names_out()`.
2. Sort them with `numpy.argsort`. The largest positive coefficients push a review toward positive, and the most negative push it toward negative.
3. Plot the top 15–20 words in each direction.

## Step 10: Error analysis

1. Find the test reviews where the prediction does not match the label.
2. Split them into false positives and false negatives.
3. Read a sample of each using the original `review` column, and look for patterns such as sarcasm, mixed opinions, negation ("not good"), or plot summaries that use negative words.
4. Summarize these patterns in the write-up.

## Expected outputs

| Output | Produced in |
|---|---|
| Review length histogram | Step 5 |
| Top word frequency charts | Step 5 |
| CV accuracy: word counts vs. TF-IDF | Step 7 |
| Test metrics and confusion matrix | Step 8 |
| Top positive and negative words | Step 9 |
| Misclassified review examples | Step 10 |

The random seed is fixed and the train/test split is predefined by the dataset, so rerunning the notebook with the listed package versions should reproduce the same results. Small differences may appear with different library versions.
