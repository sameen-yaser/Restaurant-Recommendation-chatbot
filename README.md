# Restaurant Recommendation Chatbot

A desktop chatbot that recommends restaurants based on a user's **city**, **budget** and **preferred cuisine**, using real Swiggy restaurant data.

## Dataset
`modified_swiggy.csv`: about 148,000 restaurants across 821 Indian cities from Swiggy, with name, city, cuisine, cost, rating, rating count and address.

## How it works
1. **Budget categories:** each restaurant's cost is grouped into **Low** (under 200), **Medium** (200–399) or **High** (400 and above).
2. **User input:** the user enters a city, a price range and, optionally, a cuisine in a Tkinter interface.
3. **Validation:** the app checks the cuisine against those actually available in the chosen city and suggests valid options if it isn't found.
4. **Recommendations:** it filters restaurants that match all the criteria and returns their name, cuisine, address and rating.

## Tech stack
Python · pandas · Tkinter · spaCy

## How to run
```bash
pip install pandas spacy
python -m spacy download en_core_web_sm
python tinker.py
```

## Next steps
- Use spaCy (already loaded) to understand free-text requests such as "cheap Chinese food in Delhi" instead of separate input boxes.
- Rank results by rating and number of ratings, and show the top 10 instead of every match.
- Add fuzzy matching for misspelt city and cuisine names.
