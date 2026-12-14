# Project Report

## Problem
Product teams cannot read this many reviews by hand, and ratings alone do not explain user experience.

## Data preparation
The raw data has 196,727 rows and 4 columns. Six reviews with no text and 3,573 duplicate review IDs were removed, leaving 193,148. Repeated text was kept because different users often write the same short review.

## Methods
VADER polarity (thresholds +/-0.05), TextBlob subjectivity, word and phrase frequencies, word clouds and keyword rules for complaint types.

## Findings
- 147,808 reviews are five-star; 11,741 are one-star.
- Monthly volume peaked at 25,609 in May 2024, while average monthly rating stayed between 4.33 and 4.55.
- Median length is 12 words for negative reviews and 3 for positive and neutral.
- Complaints (categories can overlap): errors 16.0%, wrong answers 11.0%, cost and limits 8.7%, login 7.1%, slow 3.6%, other 61.8%.

## Recommendations
Improve reliability and answer accuracy, give clearer messages on limits and login, and track negative sentiment monthly.

## Limitations
VADER can miss sarcasm and mixed opinions, keyword rules are estimates, and trends do not prove the product changed.

## Charts

### Rating distribution

![Rating distribution](../images/01_rating_distribution.png)

### Monthly review trend

![Monthly review trend](../images/02_monthly_review_trend.png)

### Sentiment distribution

![Sentiment distribution](../images/03_sentiment_distribution.png)

### Sentiment by rating

![Sentiment by rating](../images/04_sentiment_by_rating.png)

### Review length by sentiment

![Review length by sentiment](../images/05_review_length_by_sentiment.png)

### Volume vs rating

![Volume vs rating](../images/06_volume_vs_rating.png)

### Problem categories

![Problem categories](../images/07_problem_categories.png)

### Negative words

![Negative words](../images/08_negative_words.png)

### Monthly sentiment counts

![Monthly sentiment counts](../images/09_monthly_sentiment_counts.png)

### Positive phrases

![Positive phrases](../images/10_positive_phrases.png)

### Negative phrases

![Negative phrases](../images/11_negative_phrases.png)

### Monthly sentiment percentage

![Monthly sentiment percentage](../images/12_monthly_sentiment_percentage.png)
