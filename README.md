# Movie Recommendation System

A sleek, containerized Movie Recommendation Web Application built with Python and Streamlit. The system leverages hybrid content-based filtering techniques to deliver real-time movie suggestions based on text similarity (TF-IDF) and metadata classification (genres).

---

## 🚀 Features

- **Interactive Search & Autocomplete:** Dynamically search for movies with real-time suggestions and dropdown matching.
- **Trending Showcases:** Home feed featuring trending movies with high-quality poster art.
- **Detailed Metadata View:** Instantly inspect movie overviews, genres, release dates, and high-resolution backdrop graphics.
- **Dual-Engine Recommendation pipeline:**
  - **Text-Similarity Engine (TF-IDF):** Compares movie plot overviews using Term Frequency-Inverse Document Frequency and Cosine Similarity.
  - **Genre Matching Engine:** Filters and ranks recommendations by genre classification overlap.

---

## 🛠️ Architecture & Core Algorithms

The recommendation pipeline relies on **Content-Based Filtering**:

1. **Vectorization:** Plot overviews are preprocessed (lowercasing, stop-word removal) and converted into numerical vectors using `TfidfVectorizer`.
2. **Similarity Metric:** Cosine similarity is computed between the target movie vector and the rest of the corpus dataset:

$$\text{Cosine Similarity}(A, B) = \frac{A \cdot B}{\|A\| \|B\|}$$

3. **Hybrid Fallback:** If the text-based similarity matrix yields low-confidence scores, the system surfaces recommendations leveraging genre-matching constraints to prevent cold-start anomalies.

---

## 💻 Tech Stack

- **Frontend & UI:** [Streamlit](https://streamlit.io/)
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning & NLP:** `scikit-learn` (TF-IDF Vectorizer, Cosine Similarity)
- **APIs:** TMDb (The Movie Database) API for real-time poster and backdrop retrieval

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.10+
- TMDb API Key (Sign up at [themoviedb.org](https://www.themoviedb.org/))

### Local Installation

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/NeuralDataMind/Movie-Recommendation-System.git](https://github.com/NeuralDataMind/Movie-Recommendation-System.git)
   cd Movie-Recommendation-System
