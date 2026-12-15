# Personalised Movie Recommendation System

A personalised movie recommendation system built using the **MovieLens 32M dataset**. The project recommends movies based on user preferences and rating patterns using collaborative filtering, popularity-based recommendations, and a hybrid recommendation approach.

## Project Overview

The goal of this project is to provide users with relevant movie recommendations based on their previous movie ratings and preferences.

The system includes multiple recommendation approaches and a simple interactive web interface built using Gradio.

## Objectives

- Recommend movies based on user preferences.
- Identify popular movies using rating statistics.
- Apply collaborative filtering techniques.
- Compare recommendation approaches using evaluation metrics.
- Provide an interactive interface for generating recommendations.

## Dataset

**MovieLens 32M Dataset**

The dataset contains:
- `ratings.csv` – User ratings for movies.
- `movies.csv` – Movie titles and genres.

Dataset source: [MovieLens](https://grouplens.org/datasets/movielens/32m/)

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | KNN and similarity calculations |
| SciPy | Sparse matrices |
| Implicit | ALS recommendation model |
| PyTorch | Deep learning framework |
| Gradio | Interactive user interface |
| TMDb API | Movie poster information |
| Google Colab | Development environment |

## Recommendation Algorithms

### 1. Popularity-Based Recommendation
Recommends movies based on rating counts and average ratings using a weighted rating approach.

### 2. K-Nearest Neighbors (KNN)
Uses item similarity to identify movies related to those a user has rated positively.

### 3. Alternating Least Squares (ALS)
Uses collaborative filtering and latent factors to discover relationships between users and movies.

### 4. Hybrid Recommendation
Combines ALS recommendations with popularity-based recommendations to generate a combined recommendation list.

## Project Workflow

1. Load the MovieLens dataset.
2. Explore and preprocess the ratings and movie information.
3. Select users and prepare training, validation, and test datasets.
4. Build recommendation models.
5. Generate recommendations for users.
6. Evaluate model performance.
7. Integrate recommendation methods into a Gradio interface.
8. Display recommended movies with movie information.

## Model Evaluation

The models were evaluated using:

- Precision@10
- Recall@10
- NDCG@10

### Final Model Comparison

| Model | Precision@10 | Recall@10 | NDCG@10 |
|---|---:|---:|---:|
| ALS | 0.004952 | 0.049523 | 0.026470 |
| Popularity | 0.002655 | 0.026550 | 0.012895 |

**Observation:** ALS performed better than the Popularity model across all three reported evaluation metrics.

The evaluation uses a held-out test interaction per user. Results should be interpreted in the context of this evaluation setup.

## Interactive Application

The project includes a Gradio interface where users can:

- Enter a User ID.
- Select a recommendation model.
- Filter recommendations by genre.
- Generate personalised movie recommendations.

### Available Models
- Popularity
- KNN
- ALS
- Hybrid

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/personalised-movie-recommendation-system.git
```

### 2. Navigate to the project folder

```bash
cd personalised-movie-recommendation-system
```

### 3. Install the required libraries

```bash
pip install pandas numpy scipy scikit-learn implicit torch gradio requests
```

### 4. Download the dataset

Download the MovieLens 32M dataset from:

https://grouplens.org/datasets/movielens/32m/

Extract the dataset and place the `ml-32m` folder in your Colab or project working directory.

### 5. Run the notebook

Open the `.ipynb` notebook using Google Colab or Jupyter Notebook and execute the cells in order.

**TMDb API:** Add your API key securely through Google Colab Secrets using the name `TMDB_API_KEY`. Do not publish API keys in the repository.

## Repository Structure

```text
personalised-movie-recommendation-system/
│
├── movie_recommendation.ipynb
├── final_model_comparison.csv
├── candidate_evaluation.csv
├── source_candidate_evaluation.csv
└── README.md
```

*Note: The notebook filename may differ depending on the downloaded file.*

## Future Enhancements

- Improve recommendation quality and candidate coverage.
- Integrate deep learning-based Two-Tower recommendations.
- Explore learning-to-rank models such as LightGBM.
- Add more advanced hybrid recommendation techniques.
- Improve the user interface with interactive movie posters.
- Deploy the application as a permanent web application.

## Author

**Monika**

GitHub: [Monika2004-sys](https://github.com/Monika2004-sys)

---
If you find this project interesting, feel free to explore the repository!
