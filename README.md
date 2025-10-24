# 📰 Fake News Detection Using Machine Learning

## 📖 Project Description

This project is focused on **detecting fake news using machine learning** techniques. With increasing misinformation online, especially through news articles and social media, it has become critical to differentiate between credible information and fake content. This repository contains a complete data science workflow on real and fake news articles, featuring data preprocessing, feature extraction, model training using Logistic Regression, evaluation, and interactive manual testing—all implemented and demonstrated in a Jupyter Notebook.

***

## 📁 Dataset Details

This repository includes both the code and datasets:

| File Name                               | Description             |
|------------------------------------------|--------------------------|
| [Fake.zip](Fake.zip)                     | Compressed file of fake news samples (CSV) |
| [True.zip](True.zip)                     | Compressed file of real news samples (CSV) |
| Fake_News_Detectioin.ipynb               | Main notebook for analysis, modeling, and prediction |

**Each CSV (after unzipping) contains:**

| Column   | Description                                 |
|----------|---------------------------------------------|
| title    | News headline                               |
| text     | Full article content                        |
| subject  | News category (e.g., politics, world)       |
| date     | Publication date                            |
| class    | 0 = Fake news, 1 = Real news                |

***

## ⚡ How to Run This Project

**Requirements:**  
- Python 3.x  
- Jupyter Notebook (or Google Colab)  
- Packages: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

**Steps:**

1. **Clone this repository:**
   ```bash
   git clone https://github.com/vikassinghz/ML_News_Detection.git
   cd ML_News_Detection
   ```

2. **Download and extract datasets:**  
   - Extract `Fake.csv` and `True.csv` from `Fake.zip` and `True.zip`
   - Place the CSV files in the repository root.

3. **Open the notebook:**  
   - Using Jupyter: `jupyter notebook Fake_News_Detectioin.ipynb`
   - Or upload to [Google Colab](https://colab.research.google.com/)

4. **Run all notebook cells:**  
   - The notebook will process the data, train the model, and show results.

5. **Manual testing:**  
   - Use the example or input your own news headline/content for live prediction.

***

## 🔑 Main Functionalities

- **Dataset Loading and Exploration:** Loads real and fake news data, merges and shuffles it for analysis.
- **Text Preprocessing:** Cleans and prepares textual data (lowercasing, punctuation removal, etc.).
- **Feature Extraction:** Uses TF-IDF vectorization for converting text to numeric features.
- **Model Training:** Trains a Logistic Regression classifier for binary classification (Fake vs Real).
- **Performance Evaluation:** Outputs accuracy, precision, recall, and F1-score.
- **Manual Prediction:** Test headlines or content manually within the notebook cell.
- **Interactive Analysis:** Visualizes data and classification outputs for further understanding.

***

## 🛑 Limitations

- **Dataset Scope:** Model is only as good as the dataset—new, evolving forms of fake news or niche topics not in the CSVs may not be identified accurately.
- **Domain Adaptability:** Trained exclusively on the provided datasets, which may not generalize well to news outside similar style or topics.
- **Language:** Only supports English; headlines/content in other languages will likely yield incorrect predictions.
- **ML Model Simplicity:** Uses Logistic Regression; more advanced or ensemble models might improve performance but are not implemented here.
- **Web Integration:** The project does not fetch live news or run as a web app—it is a standalone notebook solution.

***

## 💡 Future Improvements

- Add more machine learning and deep learning models.
- Integrate live news scraping and automated detection.
- Support for multiple languages and more diverse topics.
- Improve explainability (why a specific news is classified as fake/real).

***

## 🤝 Contributing

Contributions are welcome!  
- Fork the project
- Create your feature branch (`git checkout -b feature/fooBar`)
- Commit your changes (`git commit -am 'Add some feature'`)
- Push to the branch (`git push origin feature/fooBar`)
- Create a new Pull Request

***

## 📃 License

This project is licensed under the MIT License.

***

**For questions, manual tests, or suggestions—please open an issue or contact the repository owner. Happy Detecting!**
