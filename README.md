# Task_03_Maryam_Masood
# DecodeLab_internship
# AI Recommendation System

## Project Description

This project implements a simple AI-based Recommendation System using Python. The system recommends movies to users based on their preferred genres through a content-based filtering approach. It compares the user's selected genres with the genres of movies in a predefined dataset and recommends the best matching movies.

The project demonstrates the basic concept of recommendation systems without using machine learning algorithms. Instead, it uses a similarity score calculated from overlapping genres to generate personalized recommendations.

## Objectives

- Build a simple recommendation system.
- Understand content-based filtering.
- Match user preferences with movie genres.
- Rank recommendations based on similarity scores.

## Features

- Displays available movie genres.
- Accepts user preferences as input.
- Validates user input.
- Calculates similarity scores between user preferences and movie genres.
- Recommends the top matching movies.
- Handles invalid or unknown genres.
- Provides default recommendations when necessary.

## Technologies Used

- Python 3
- Built-in Python Data Structures (Lists, Dictionaries, Sets)

## Dataset

The project uses a small predefined movie dataset containing:

- 10 Movies
- Multiple genres including:
  - Action
  - Adventure
  - Comedy
  - Drama
  - Horror
  - Mystery
  - Romance
  - Sci-Fi
  - Thriller

Each movie is tagged with one or more genres to enable content-based recommendations.

## Recommendation Method

The recommendation system uses **Content-Based Filtering**.

### Similarity Score

The similarity score is calculated by counting the number of matching genres between:

- User's selected genres
- Movie genres

Movies with higher similarity scores are ranked higher in the recommendation list.

## Project Structure

```
AI-Recommendation-System/
│── recommender.py
│── README.md
```

## How to Run

1. Install Python 3.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Run the following command:

```bash
python recommender.py
```

5. Enter your favorite genres separated by commas.

Example:

```
action, sci-fi
```

6. View the recommended movies.

## Workflow

1. Display available genres.
2. Receive user preferences.
3. Validate the entered genres.
4. Compare preferences with movie genres.
5. Calculate similarity scores.
6. Rank matching movies.
7. Display the top recommendations.

## Sample Output

```
STEP 1: Tell Us Your Preferences

Available genres:
- action
- adventure
- comedy
- drama
- horror
- mystery
- romance
- sci-fi
- thriller

Enter your favorite genres:
action, sci-fi

STEP 2: Matching Your Preferences

STEP 3: Your Recommendations

1. Galaxy Raiders
   Match Score: 2

2. Starlight Odyssey
   Match Score: 1

3. Code Red
   Match Score: 1
```

## Learning Outcomes

This project demonstrates:

- Content-Based Recommendation Systems
- User Preference Matching
- Similarity Score Calculation
- Python Lists, Dictionaries, and Sets
- User Input Validation
- Ranking and Sorting
- Recommendation Logic

## Future Improvements

- Add a larger movie dataset.
- Read movie data from a CSV file.
- Build a graphical user interface (GUI).
- Recommend books, songs, or products.
- Implement collaborative filtering.
- Integrate machine learning recommendation algorithms.

## Conclusion

This project demonstrates the fundamental principles of AI recommendation systems using a content-based filtering approach. It provides personalized movie recommendations by comparing user preferences with movie genres and ranking results according to similarity scores. It serves as an excellent introductory project for understanding recommendation system concepts in Artificial Intelligence.

## Author

**Maryam Masood**

Biostatistics Student | Learning Artificial Intelligence and Machine Learning
