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

* DATA folder
    * Access_Data.md
* OUTPUT folder
    * conclusion.md
    * confusion_matrix.png
    * final_lr_model_performance.png
    * review_length_by_sentiment.png
    * top_negative_words.png
    * top_positive_words.png
    * word_count_v_tfidf.png
* SCRIPTS folder
    * IMDb_Reviews_Project.ipynb
* LICENSE.md
* README.md
* Hook Document.pdf
* Rubric.pdf
  
# Reproducibility

Follow these steps to set up the project and run the code. What your analysis should contain and how it will be assessed is described in `Rubric.pdf`.

## 1. Set up the environment

- Open `IMDb_Reviews_Project.ipynb` in Google Colab (File → Open notebook → GitHub tab → `inmarjr/CS3-DS4002`), or clone this repo and run it locally with Python 3.
- Use the package versions listed in the Software and Platform table above. To install them locally:
  ```bash
  pip install numpy==2.1.3 pandas==2.2.3 matplotlib==3.10.0 seaborn==0.13.2 scikit-learn==1.6.1
  ```

## 2. Get the data

- Download the Large Movie Review Dataset v1.0 from https://ai.stanford.edu/~amaas/data/sentiment/ (`aclImdb_v1.tar.gz`, about 80 MB) and extract it into `Data/`. In Colab you can run:
  ```python
  !wget https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz
  !tar -xzf aclImdb_v1.tar.gz
  ```
- After extraction you should see `train/` and `test/` folders, each containing `pos/` and `neg/` subfolders with 12,500 `.txt` reviews each (25,000 reviews per split, 50,000 total).
- Ignore the `train/unsup` folder. It holds unlabeled reviews and is not used in this case study.

## 3. Run the code

- Run `IMDb_Reviews_Project.ipynb` from top to bottom. Starter code is in the `Scripts/` folder.
- Use the dataset's predefined train/test split. Do not re-split the data.

## 4. Match results across runs

- Set a single random seed at the top of your notebook (for example, `SEED = 42`) and use it in every step that involves randomness, such as cross-validation and model fitting.
- With the same seed, package versions, and data, your results should match from run to run. Small differences can appear if you use different library versions.

## 5. Next steps

- See `Rubric.pdf` for what your analysis should include and the criteria for success.
- See the `Supplemental Materials/` folder for the background readings.

# References

[1] A. L. Maas, R. E. Daly, P. T. Pham, D. Huang, A. Y. Ng, and C. Potts, "Learning word vectors for sentiment analysis," in *Proc. 49th Annu. Meeting Assoc. Comput. Linguistics: Human Language Technologies*, Portland, OR, USA, Jun. 2011, pp. 142–150. [Online]. Available: http://www.aclweb.org/anthology/P11-1015

[2] A. L. Maas, "Large Movie Review Data Set," Stanford University, 2011. [Online]. Available: https://ai.stanford.edu/~amaas/data/sentiment/
