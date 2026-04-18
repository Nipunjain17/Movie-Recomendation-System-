# Movie-Recomendation-System-

This repository contains a Machine Learning-powered Movie Recommendation Engine built using Python. By leveraging Content-Based Filtering, the script suggests a curated list of movies based on their similarity to a user's favorite film.

⚙️ How It Works
Feature Extraction: The engine processes a movie dataset, focusing on text-based features (like genres, keywords, taglines, cast, and director).

Vectorization: It uses Scikit-Learn's TfidfVectorizer to convert these textual attributes into numerical feature vectors.

Similarity Calculation: The model computes the Cosine Similarity between all movie vectors to determine their mathematical closeness.

Generating Recommendations: When provided with a movie title, the script uses difflib to find the closest matching name in the dataset (which gracefully handles typos). It then retrieves and sorts the similarity scores to display the top 30 closest matches.

🛠️ Built With
Pandas & NumPy: For robust data manipulation and analysis.

Scikit-Learn: Utilized for TfidfVectorizer and cosine_similarity metrics.

Difflib: For intelligent string matching to capture user input accurately.
