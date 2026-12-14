# 🤖 ChatGPT Reviews Analysis Using Python

📝 Sentiment analysis of ChatGPT user reviews (July 2023 to August 2024) to understand satisfaction, common complaints and trends.

## 🎯 Objectives
- 😊 Measure review sentiment and subjectivity
- 🔍 Find what users praise and criticise
- 📈 Study monthly trends
- 💡 Recommend improvements

## 📊 Key Results

| Metric | Value |
|---|---|
| 🗂️ Reviews after cleaning | 193,148 |
| ⭐ Average rating | 4.51 / 5 |
| 😊 Positive sentiment | 78.91% |
| 😐 Neutral sentiment | 15.44% |
| 😞 Negative sentiment | 5.65% |
| ⚠️ Errors / app not working | 16.0% of negative reviews |
| ❌ Wrong answers | 11.0% of negative reviews |

![Sentiment distribution](images/03_sentiment_distribution.png)

![Problem categories](images/07_problem_categories.png)

## 📁 Project Structure
- 📓 `notebooks/` – analysis notebook
- 🖼️ `images/` – charts
- 📄 `docs/` – project report and description
- 💾 `data/` – dataset instructions

## 🚀 How to Run
1. Put `chatgpt_reviews.csv` in the `data/` folder.
2. Run `pip install -r requirements.txt`
3. Open the notebook in Jupyter or Google Colab and run all cells. On Colab, upload the CSV to `/content/`.

## 🛠️ Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, VADER, TextBlob, scikit-learn, WordCloud

## 👩‍💻 Author
Janani
