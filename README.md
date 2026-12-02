# Freelancer.com: Sentiment and Earnings Analysis

A web analytics project from Stevens Institute of Technology (Spring 2018). I scraped public freelancer profiles from Freelancer.com, classified their client reviews as positive or negative, and modeled how reviews relate to earnings.

## Goals
1. Collect profile data for the **top 200 freelancers**: skill rating, country, hourly rate, and recent reviews.
2. Classify each freelancer's recent reviews as **positive, negative, or neutral**.
3. Explore how review volume, recommendations, and sentiment relate to **earnings**.

## Approach
- **Data collection:** Python web scraping (`requests`, `BeautifulSoup`), with geocoding of freelancer locations (`geopy`).
- **Sentiment analysis:** a lexicon-based classifier. Each freelancer's six most recent reviews are scored against positive and negative word lists. The freelancer's overall label is a majority vote, and a tie counts as neutral.
- **Regression:** a linear regression of earnings on number of reviews and recommendations.

## Key findings
- Earnings increase with the number of reviews and recommendations.
- The relationship is noisy at low review counts and close to linear at higher volumes.
- Future work: apply log transformations and use richer NLP models, such as transformer-based sentiment.

## Repository contents
| File | Description |
|---|---|
| `Sentiment Analysis.ipynb` | Scraping, cleaning, and sentiment classification |
| `Midterm report - Freelancer dataset.pdf` | Project report with methodology and results |
| `Mid Term Regression.ipynb` | Regression analysis (*saved as HTML; open in a browser*) |

## Tech stack
Python · BeautifulSoup · pandas · geopy · scikit-learn · matplotlib

*Data was collected from publicly available profile pages for academic coursework. To protect individuals' privacy, the scraped dataset, which included usernames, isn't published in this repository.*
