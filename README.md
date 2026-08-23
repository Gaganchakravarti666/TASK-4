# TASK-4: Recommendation System Using Content-Based Filtering

## Aim

Create a simple recommendation system that suggests items to users based on their preferences. This project uses a content-based filtering approach to recommend movies.

## Python Program

```python id="l1w4qc"
# Simple Movie Recommendation System

movies = {
    "Action": ["Avengers", "John Wick", "Mad Max"],
    "Comedy": ["3 Idiots", "The Mask", "Home Alone"],
    "Sci-Fi": ["Interstellar", "Inception", "The Matrix"],
    "Horror": ["The Conjuring", "Insidious", "Annabelle"]
}

print("Movie Recommendation System")
print("Available Genres:")

for genre in movies:
    print("-", genre)

user_choice = input("\nEnter your favorite genre: ")

if user_choice in movies:
    print("\nRecommended Movies:")
    for movie in movies[user_choice]:
        print(movie)
else:
    print("Sorry! Genre not found.")
```

## Sample Output

```text id="g2y7pt"
Movie Recommendation System
Available Genres:
- Action
- Comedy
- Sci-Fi
- Horror

Enter your favorite genre: Sci-Fi

Recommended Movies:
Interstellar
Inception
The Matrix
```
