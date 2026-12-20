# Customers Like You: A Movie Recommender from Scratch

This project builds a "customers like you also liked..." recommender, like the one you see on shopping and streaming apps. It is explained **from zero**, so you can follow it even if you have never built a recommender before.

Based on the slide "Where these models are used" (C03, Naive Bayes & KNN, slide 38), card *Customers like you*.

## Contents
1. [The problem in one line](#1-the-problem-in-one-line)
2. [Where you see this in real life](#2-where-you-see-this-in-real-life)
3. [Words you need to know](#3-words-you-need-to-know)
4. [The data](#4-the-data)
5. [Turning data into a matrix](#5-turning-data-into-a-matrix)
6. [Measuring similarity (cosine similarity)](#6-measuring-similarity-cosine-similarity)
7. [A tiny worked example](#7-a-tiny-worked-example)
8. [Nearest neighbours (KNN)](#8-nearest-neighbours-knn)
9. [Two ways to recommend](#9-two-ways-to-recommend)
10. [Step-by-step workflow of the project](#10-step-by-step-workflow-of-the-project)
11. [How we check if it works](#11-how-we-check-if-it-works)
12. [Results](#12-results)
13. [Set up and run from scratch](#13-set-up-and-run-from-scratch)
14. [Common errors and fixes](#14-common-errors-and-fixes)
15. [Limitations](#15-limitations)
16. [What to learn next](#16-what-to-learn-next)

---

## 1. The problem in one line
**Given what a customer already liked, suggest other items they will probably like.**

The idea behind it: people with similar taste like similar things. If you and another person loved the same 10 movies, a movie that person loved is a good guess for you.

**Cost of a mistake:** a bad suggestion is irrelevant, so the customer ignores it and the shop may lose a sale. That is why we judge the system by how often it puts something the user really likes into a short list.

## 2. Where you see this in real life
- "Customers who bought this also bought..." on shopping sites.
- "Because you watched..." on streaming apps.
- "Recommended for you" playlists in music apps.

## 3. Words you need to know

| Word | Simple meaning |
|---|---|
| **Recommender system** | A program that suggests items to a user |
| **Rating** | A score a user gives an item, here 0.5 to 5 stars |
| **Liked** | In this project, a rating of **4.0 or higher** |
| **User** | A customer, here a movie viewer |
| **Item** | A product, here a movie |
| **Matrix** | A table of numbers with rows and columns |
| **Sparse** | Mostly empty. Most users have rated only a few items |
| **Vector** | A list of numbers, for example one user's ratings |
| **Similarity** | A number showing how alike two vectors are |
| **Cosine similarity** | A similarity score from 0 (nothing in common) to 1 (identical taste) |
| **Neighbour** | One of the most similar users or items |
| **KNN** | K Nearest Neighbours: use the K closest neighbours to decide |
| **Baseline** | A simple method that a smarter model must beat |
| **Hit rate@10** | How often the item we hid shows up in our top-10 list |

## 4. The data
MovieLens small: two files.

**`ratings.csv`** has one row per rating.

| userId | movieId | rating | timestamp |
|---|---|---|---|
| 1 | 1 | 4.0 | 964982703 |
| 1 | 3 | 4.0 | 964981247 |

**`movies.csv`** has the movie titles.

| movieId | title | genres |
|---|---|---|
| 1 | Toy Story (1995) | Adventure\|Animation\|Children\|Comedy\|Fantasy |

Size: **100,836 ratings** from **610 users** on **9,742 movies**.

## 5. Turning data into a matrix
We arrange the ratings in a table with one row per user and one column per movie.

| | Movie 1 | Movie 2 | Movie 3 | Movie 4 |
|---|---|---|---|---|
| User A | 5 | 4 | | 1 |
| User B | 4 | 5 | 4 | |
| User C | | 1 | 5 | 4 |

Empty cells mean "not rated yet" (stored as 0). In the real data **98.3% of the matrix is empty**, because nobody watches thousands of movies. This is called **sparsity**, and it is why we store the matrix in a special sparse format (`scipy.sparse`) to save memory.

The goal: **guess which empty cells this user would rate highly.**

## 6. Measuring similarity (cosine similarity)
To find "customers like you", we need a number for how similar two customers are.

Treat each user's row as an arrow (a vector). **Cosine similarity** is the cosine of the angle between two arrows:
- Same direction, similar taste: close to **1**.
- Nothing in common: close to **0**.

The formula is:

```
similarity(A, B) = (A . B) / (length of A x length of B)
```

Why cosine and not a plain distance? Cosine looks at the **pattern** of ratings and ignores how many movies someone rated, so a heavy user and a light user with the same taste still match.

## 7. A tiny worked example
Three users rated five movies (0 means not rated):

| | M1 | M2 | M3 | M4 | M5 |
|---|---|---|---|---|---|
| Asha | 5 | 4 | 0 | 1 | 0 |
| Bala | 4 | 5 | 4 | 0 | 0 |
| Chitra | 0 | 1 | 5 | 4 | 5 |

**Step 1: similarity of Asha to the others**

- Asha and Bala: both love M1 and M2, so similarity is **0.82** (very similar).
- Asha and Chitra: almost no overlap, so similarity is **0.15** (not similar).

**Step 2: what has Asha not seen?** M3 and M5.

**Step 3: score each unseen movie.** Add the similarity of every user who *liked* it (rating 4 or more):

| Movie | Who liked it | Score |
|---|---|---|
| M3 | Bala (0.82), Chitra (0.15) | 0.82 + 0.15 = **0.97** |
| M5 | Chitra (0.15) | **0.15** |

**Step 4: recommend M3 first.** It was liked by Bala, who is very much like Asha. This is exactly what the project does, for 610 users and 2,269 movies.

## 8. Nearest neighbours (KNN)
Instead of using every user, **KNN keeps only the K closest neighbours** (for example K = 50) and ignores the rest. Far-away users add noise.

The size of K matters:
- **K too small:** only a few people decide, so the result is noisy.
- **K too large:** unlike people are included, so the similarity gets diluted.

In this project K was tested from 5 to 200 and compared.

## 9. Two ways to recommend

| | User-to-user ("customers like you") | Item-to-item |
|---|---|---|
| Look at | Rows (users) | Columns (movies) |
| Question | Who has taste like mine? | Which movies are rated like this one? |
| Recommend | What my neighbours liked | Movies similar to ones I liked |
| Example | Asha is like Bala, so she gets what Bala liked | Movies 3 and 5 have similarity 0.78 |

Item-to-item is what the slide mentions, and big shops often prefer it because movie similarities change slowly and can be computed in advance.

## 10. Step-by-step workflow of the project

| Step | What happens | Why |
|---|---|---|
| 1 | Load `ratings.csv` and `movies.csv` | Get the data |
| 2 | Explore: rating values, ratings per movie, ratings per user | See the long tail: a few movies get most ratings |
| 3 | Keep movies with **at least 10 ratings** | Similarity from 1 or 2 ratings is just noise. 2,269 movies remain |
| 4 | Mark a movie as **liked** if the rating is 4.0 or higher | Turns stars into a clear "liked / not liked" signal |
| 5 | **Hide each user's latest liked movie** (601 users) | This is our exam: can the model find it again? |
| 6 | Build the ratings matrix from everything except the hidden movies | The model must not see the answers |
| 7 | Popularity baseline | The simple method to beat |
| 8 | Item-based KNN with cosine similarity | Model 1 |
| 9 | User-based KNN with cosine similarity | Model 2 |
| 10 | Compare, and try K = 5, 10, 20, 50, 100, 200 | Pick the best K |
| 11 | Show similar movies and one user's top-5 | See that the answers make sense |

Movies a user has already rated are **never** recommended.

## 11. How we check if it works
We cannot ask real customers, so we run a test with a **hidden answer**.

1. For each user, hide the most recent movie they liked.
2. Give the model the rest of their history.
3. Ask for a **top-10 list**.
4. If the hidden movie is in the list, that is a **hit**.

```
hit rate@10 = users with a hit / all test users
```

A random guess from about 2,300 movies would give only about **0.5%**. A **popularity baseline** (recommend the same famous movies to everyone) shows how much personalisation really adds.

## 12. Results

| Method | Hit rate@10 |
|---|---|
| Popularity baseline | 0.057 |
| Item-based KNN (K = 50) | 0.098 |
| User-based KNN (K = 50) | 0.098 |
| Item-based KNN (K = 5) | **0.118** |

What this tells us:
- Nearest-neighbour recommendations are about **1.7 times better** than recommending popular movies.
- With 601 test users, a hit rate has an uncertainty of about plus or minus 0.012, so item-based and user-based are **effectively tied**.
- A small K works best for item-based, because only the closest few movies are really relevant.

**Does it make sense?** Movies most similar to *The Matrix* were Fight Club, Star Wars: The Empire Strikes Back, Saving Private Ryan, Star Wars: A New Hope and Star Wars: Return of the Jedi. The model used only star ratings, with no genre or text, and still found movies that fit together.

Numbers can shift slightly with different library versions.

## 13. Set up and run from scratch

**Step 1: Install Python 3.12** from python.org. Check with `python --version`.

**Step 2: Create a project folder** and open it in VS Code:
```
cd D:\ML-COURSE
mkdir customer-likes
cd customer-likes
code .
```

**Step 3: Create and activate the virtual environment** (a private box of libraries for this project):
```
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```
Your prompt must start with `(.venv)`.

**Step 4: Install the libraries:**
```
pip install numpy pandas scipy scikit-learn matplotlib jupyter ipykernel
pip freeze > requirements.txt
```

**Step 5: Add the data** into the same folder as the notebook:
```
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/smanihwr/ml-latest-small/master/ratings.csv" -OutFile ratings.csv
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/smanihwr/ml-latest-small/master/movies.csv" -OutFile movies.csv
```

**Step 6: Open `customer-likes-you.ipynb`**, click **Select Kernel**, choose **Enter Interpreter Path**, then select `.venv\Scripts\python.exe` from this folder. Do not use "Quick Create".

**Step 7: Click Run All.** It takes under a minute and creates a `plots` folder.

## 14. Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `No module named 'numpy'` | Wrong kernel selected | Pick the `.venv` of this folder |
| `No module named 'scipy'` | Library not installed | `pip install scipy` with `(.venv)` showing |
| `FileNotFoundError: ratings.csv` | The CSV is not next to the notebook | Put both CSV files in the notebook's folder |
| `.venv\Scripts\Activate.ps1` fails | Missing `.\` in PowerShell | Type `.\.venv\Scripts\Activate.ps1` |
| `%pip` not recognised | `%pip` only works inside a notebook cell | In the terminal use plain `pip` |

## 15. Limitations
- Small dataset (610 users) with explicit star ratings. Real shops mostly have purchases or clicks.
- **Cold start:** a brand-new user or movie has no history, so it cannot be recommended well.
- Only movies with at least 10 ratings are used.
- K was chosen by looking at the same test users, so the best score is slightly optimistic.
- An offline hit rate is not the same as real click-through or sales.
- Educational project only.

## 16. What to learn next
- **Mean-centre the ratings** so a generous rater and a harsh rater are comparable.
- Add **genres or text** so new movies can be recommended.
- Try **matrix factorisation** (SVD or ALS), which learns hidden tastes.
- Measure more than hit rate: **recall@k**, **NDCG**, and how much of the catalogue is covered.
- For huge catalogues use **approximate nearest neighbours** (FAISS or HNSW), as the slide says.
- Build a small **Streamlit** app: pick a movie and see similar ones.
