# NextRead Analytics: Hybrid Book Recommendation Engine 📚

NextRead Analytics is a Flask web app that serves personalized book recommendations from a 5-tier hybrid recommender (user-based CF, item-based CF, demographic, popularity, latest releases), built with Pandas and scikit-learn on the Book-Crossing dataset (1.15M ratings).


---
## Demo video
![App Demo](assets/NextRead-Analytics-Demo.gif)
---
## 🚀 Key Features & Architecture

The app builds several recommendation shelves from different signals:

* 👥 **Collaborative Filtering ("Users Like You Also Read"):** Finds users with similar rating histories over a sparse user-item matrix and recommends books they liked.
* 📖 **Item-Based Collaborative Filtering ("Because You Like"):** Finds books with similar rating patterns to the ones a user has rated.
* 📊 **Demographic Filtering ("Popular Among Your Age Group"):** Recommends books that are popular within the user's age group, which helps users with little or no rating history.
* 🌟 **Popular Choices:** Ranks books by how many ratings they receive.
* ⏳ **Latest Release:** Shows the most recently published titles in the dataset.
* ⚡ **Precomputed similarity matrices:**  `bashdataset_prep.py` computes the similarity matrices once and saves them to `models/`. The app loads them at startup, so each request is a lookup.

![System Architecture Diagram](assets/system_architecture.png)

---

## 🛠️ Tech Stack & Tools

* **Language:** Python (OOP)
* **Data and modeling:** Pandas, NumPy, scikit-learn (cosine similarity)
* **Backend:** Flask
* **Frontend:** HTML, CSS

---
## 📊 Dataset Insights
- 1.15M ratings; ~62% are implicit (0), so interaction is used as a signal
- Explicit scores skew positive (7, 8, 10)
- The top 1% of titles receive ~25% of all ratings
---
## ⚡ Performance
Recommendation response time dropped ~87% (12s to <1.5s) after precomputing similarity matrices and restructuring the backend into OOP modules. Measured locally: one machine, single user, 5-run average.
---
## ⚠️ Limitations
- No offline evaluation yet (next step: precision@k on a held-out split)
- Similarity matrices must be recomputed when new ratings arrive
- Users with no history rely on the demographic and popularity tiers
- Runs locally on the Flask development server, not deployed

---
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
