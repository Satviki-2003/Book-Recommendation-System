# NextRead Analytics: Hybrid Book Recommendation Engine 📚

NextRead Analytics is a Flask web app that serves personalized book recommendations from a 5-tier hybrid recommender (user-based CF, item-based CF, demographic, popularity, latest releases), built with Pandas and scikit-learn on the Book-Crossing dataset (1.15M ratings).


## Demo video
![App Demo](assets/NextRead-Analytics-Demo.gif)

## 🚀 Key Features & Architecture

The app builds several recommendation shelves from different signals:

* 👥 **User-Based Collaborative Filtering ("Users Like You Also Read"):** Finds users with similar rating histories over a sparse user-item matrix and recommends books they read.
* 📖 **Item-Based Collaborative Filtering ("Because You Like"):** Finds books with similar rating patterns to the ones a user has rated.
* 📊 **Demographic Filtering ("Popular Among Your Age Group"):** Recommends books that are popular within the user's age group.
* 🌟 **Popular Choices:** Ranks books by how many ratings they receive.
* ⏳ **Latest Release:** Shows the most recently published titles in the dataset.
* ⚡ **Lookup structures built once at startup:** `RecommendationSystem` builds user histories and popularity lists when the app starts, so each request is a lookup. `dataset_prep.py` saves the similarity matrices and data to `models/`.

![System Architecture Diagram](assets/system_architecture.png)



## 🛠️ Tech Stack & Tools

* **Language:** Python (OOP)
* **Data and modeling:** Pandas, NumPy, scikit-learn (cosine similarity)
* **Backend:** Flask
* **Frontend:** HTML, CSS


## 📊 Dataset Insights
- 1.15M ratings; ~62% are implicit (0), so interaction is used as a signal
- Explicit scores skew positive (7, 8, 10)
- The top 1% of titles receive ~25% of all ratings

## ⚡ Performance
Per-request recommendation time dropped ~98% (2.9s to 0.05s) after refactoring into an OOP class that builds user histories, popularity lists, and age-group lists once at startup, instead of filtering and sorting 1M-row DataFrames on every call. Benchmarked in the notebook on one machine: 20 randomly sampled users with history, 5 runs each, averaged. The OOP class returns up to 5 recommendations per personalized tier vs. 3 in the original functions, so it does slightly more work.

## ⚠️ Limitations
- No offline evaluation yet (next step: precision@k on a held-out split).
- Similarity matrices must be recomputed when new ratings arrive.
- Users with no rating history get only the popularity and latest tiers.
- Runs locally on the Flask development server, not deployed.
- Personalized tiers cover only users with more than 200 interactions and books with at least 50 ratings; everyone else gets the popularity, age-group, and latest tiers.
- About 40% of user ages were missing and imputed with the median, which affects the age-group tier.


## 📂 Repository Structure
```
├── Data_Preparation
    ├── Dataset                      # Folder to store downloaded datasets
    ├── dataset_prep.py              # Data prep and similarity-matrix precomputation
├── Jupyter Notebook
    ├── Book_Recommendation.ipynb    # Jupyter Notebook 
├── assets/
    ├── system_architecture.png      # System Architecture
├── models                           # Folder to store models
├── static
    ├── images
        ├── Generic-book-cover.png   # A generic book cover for missing images
    ├── styling
        ├── style.css                # CSS file for home page
        ├── result-page-styling.css  # CSS file for Recommendation page
├── templates
    ├── index.html                   # Home Page
    ├── result_page.html             # Recommendations result page
├── app.py                           # Main server logic
├── recommendation_system.py         # Recommendation System Logic
├── requirements.txt                 # Project dependencies
├── README.md                        # Documentation
```

## ⚙️ Local Installation & Setup
To run this project locally, clone the repository and install the required dependencies:

### Clone the repository
```
git clone https://github.com/Satviki-2003/Book-Recommendation-System.git
```

### Navigate into the project directory
```
cd Book-Recommendation-System/NextRead-Analytics
```

### Install dependencies
```
pip install -r requirements.txt
```

### Download the dataset
Download the [Book Recommendation Dataset](https://www.kaggle.com/datasets/saurabhbagchi/books-dataset) and place `Books.csv`, `Ratings.csv` and `Users.csv` in `Data_Preparation/Dataset/` 

### Model Preparation
```
cd Data_Preparation
python dataset_prep.py
```


### Run the Flask development server
```
cd ..
python app.py
```
Once the server initializes, open your browser and navigate to http://127.0.0.1:5000/.

### Usage
Enter a User-ID on the home page to see the recommendation shelves.

## 📓 Reproducing the Numbers

The figures in this README come from the notebook
[`Jupyter Notebook/Book_Recommendation.ipynb`](Jupyter%20Notebook/Book_Recommendation.ipynb):

| Claim | Where in the notebook |
|---|---|
| ~62% implicit ratings, positive skew in explicit scores | Visualizations section (rating distribution) |
| Top 1% of titles receive ~25% of ratings | Visualizations section (popularity concentration) |
| 2.9s to 0.05s per request (~98%) | Final cell (benchmark: 20 sampled users, 5 runs each) |

The notebook reads the CSVs from its own folder, so copy them there or change the paths in the first cells.
