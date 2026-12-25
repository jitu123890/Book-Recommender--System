# 📚 Book Recommender System

## About the Project
This project is a **Book Recommender System** developed using Python and Machine Learning techniques. It helps users discover books based on popularity and similarities between books rated by different users.

The system implements two recommendation approaches:

### 1. Popularity-Based Recommendation
- Identifies popular books based on the number of ratings.
- Calculates average ratings for each book.
- Filters books with at least 250 ratings.
- Displays the top 50 highly rated popular books.

### 2. Collaborative Filtering Recommendation
- Filters users who have rated more than 200 books.
- Selects books with at least 50 ratings.
- Creates a user-book rating matrix.
- Uses Cosine Similarity to calculate similarities between books.
- Recommends the top 4 similar books based on the selected book.

## Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook
- Pickle

## Dataset
The project uses three datasets:
- `Books.csv` – Book information and image URLs.
- `Users.csv` – User information.
- `Ratings.csv` – User ratings for books.

## Project Files
- `book-recommender-system.ipynb` – Data analysis and recommendation model.
- `popular.pkl` – Saved popularity-based recommendations.
- `pt.pkl` – User-book rating matrix.
- `books.pkl` – Processed book information.
- `similarity_scores.pkl` – Precomputed book similarity scores.

## Key Features
- Discover popular books.
- Get personalized book suggestions based on collaborative filtering.
- Find similar books using Cosine Similarity.
- Display book titles, authors, and cover images.

## Future Improvements
- Develop an interactive web application using Flask.
- Improve the recommendation system.
- Add search functionality.
- Build a user-friendly interface.

## Author
Developed as a Python and Machine Learning project.
