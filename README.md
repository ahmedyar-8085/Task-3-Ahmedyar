#  AI Recommendation System using TF-IDF & Cosine Similarity

##  Project Overview

This project implements a simple **Content-Based Recommendation System** using **TF-IDF (Term Frequency-Inverse Document Frequency)** and **Cosine Similarity**. The system recommends movies based on the user's interests by comparing the similarity between the user's preference profile and the movie descriptions.

This project was developed as part of the **DecodeLabs Artificial Intelligence Internship - Project 3**, focusing on recommendation concepts, pattern matching, and similarity-based logic.

---

##  Features

- Accepts at least three user interests as input.
- Converts movie descriptions into TF-IDF vectors.
- Creates a TF-IDF vector for the user's interests.
- Computes similarity using Cosine Similarity.
- Ranks all movies based on similarity scores.
- Displays the Top-N most relevant recommendations.

---

##  Technologies Used

- Python
- Pandas
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity

---

## 📂 Dataset

The project uses a small custom dataset containing movies and their genres.

Example:

| Movie | Genres |
|--------|---------|
| Interstellar | space science fiction adventure |
| Inception | dream science fiction thriller |
| John Wick | action assassin gun thriller |
| Titanic | romance drama ship |

The genres are used as textual features for generating recommendations.

---

##  Recommendation Pipeline

The recommendation system follows these steps:

### Step 1: User Input

The user enters at least three interests.

Example:

```
action
superhero
adventure
```

---

### Step 2: TF-IDF Vectorization

The movie genres and user interests are converted into numerical vectors using the **TF-IDF Vectorizer**.

TF-IDF assigns higher importance to meaningful words while reducing the influence of commonly occurring words.

---

### Step 3: Cosine Similarity

The similarity between the user's TF-IDF vector and every movie vector is calculated using **Cosine Similarity**.

Similarity scores range from:

- **1** → Perfect Match
- **0** → No Similarity

---

### Step 4: Sorting

All movies are sorted in descending order based on their similarity scores.

---

### Step 5: Top-N Recommendation

The system displays the top matching movies.

Example Output:

```
Top Recommendations

1. Avengers Endgame
Score : 0.94

2. The Dark Knight
Score : 0.81

3. John Wick
Score : 0.52
```

---

## 📁 Project Structure

```
AI-Recommendation-System/
│
├── recommendation_system.py
├── README.md
├── requirements.txt
└── screenshots/
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YourUsername/AI-Recommendation-System.git
```

Move into the project directory:

```bash
cd AI-Recommendation-System
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the program:

```bash
python recommendation_system.py
```

---

## 📦 Requirements

Create a `requirements.txt` file with:

```
pandas
scikit-learn
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 📊 Sample Run

```
===== Movie Recommendation System =====

Interest 1: action
Interest 2: superhero
Interest 3: adventure

Top Recommendations

1. Avengers Endgame
Score : 0.94

2. The Dark Knight
Score : 0.81

3. John Wick
Score : 0.52
```

---

## 🎯 Learning Outcomes

This project demonstrates:

- Recommendation System fundamentals
- Content-Based Filtering
- Text Vectorization using TF-IDF
- Similarity Measurement using Cosine Similarity
- Ranking and Filtering Results
- Pattern Matching Concepts

---

## 🔮 Future Improvements

- Add a larger movie dataset.
- Read movie data from a CSV file.
- Recommend books, songs, or products.
- Build a graphical user interface (GUI).
- Deploy the system using Flask or Streamlit.
- Allow users to rate recommendations.
- Improve recommendations using hybrid techniques.

---

## 👨‍💻 Author

**Ahmed Yar Khan**

Artificial Intelligence Internship Project

DecodeLabs

