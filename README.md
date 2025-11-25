# 🎮 Text Mining - Klasifikasi Rating Review Game Play Store (Genshin Impact)

Proyek ini bertujuan untuk melakukan **klasifikasi rating review aplikasi Genshin Impact** pada Google Play Store menggunakan pendekatan **Text Mining & Machine Learning**. Data diambil melalui scraping review asli dari pengguna dan dianalisis menggunakan teknik NLP modern seperti **TF-IDF** dan **Word2Vec**.

---

## 📊 Tujuan Proyek
- Mengumpulkan *user reviews* secara langsung dari Google Play Store
- Melakukan preprocessing teks untuk membersihkan dan menormalkan data
- Mengubah teks menjadi representasi numerik (*text representation*)
- Melatih model machine learning untuk prediksi rating otomatis
- Mengevaluasi model dalam kondisi imbalanced dan setelah SMOTE

---

## 🗂️ Source Data
- Game: **Genshin Impact**
- Jumlah data: **1000 reviews**
- Platform: Google Play Store (US - English)
- Teknik scraping: `google-play-scraper`

---

## 🛠️ Tools & Libraries
- Python 3
- NLP & Preprocessing: `nltk`, `emoji`, `re`, `WordNetLemmatizer`
- Visualisasi: `matplotlib`, `seaborn`, `WordCloud`
- Machine Learning: `scikit-learn`, `RandomForest`, `SVM`
- Imbalance Handling: `SMOTE` dari `imblearn`
- Word Embedding: `Word2Vec` (gensim)

---

## 🔄 Pipeline Proyek

1️⃣ **Scraping Data**  
2️⃣ **Exploratory Data Analysis (EDA)**  
3️⃣ **Text Cleaning**
   - Lowercase
   - Remove noise (symbol, numbers)
   - Tokenization
   - Stopword Removal
   - POS Tagging + Lemmatization  
4️⃣ **Text Representation**
   - **TF-IDF**
   - **Word2Vec**
5️⃣ **Model Training**
   - Random Forest Classifier
   - Support Vector Machine (SVM)
6️⃣ **Evaluation**
7️⃣ **SMOTE Oversampling**
8️⃣ **Comparison of Best Models**

---

## 🧪 Model Performance

📍 Model terbaik:
| Representation | Algorithm | Data Condition | Accuracy | F1-Score |
|---------------|-----------|---------------|----------|----------|
| TF-IDF | **SVM** | **Imbalanced** | **0.71** | **0.64** |

📌 Insight:
- **TF-IDF outperform Word2Vec**
- SVM lebih bagus pada kondisi data asli (imbalanced)
- Random Forest lebih stabil setelah balancing data (SMOTE)

---

## 📈 Hasil Penting
- Rating 5 & rating 1 mendominasi dataset → menyebabkan **class imbalance**
- SMOTE membantu meningkatkan performa beberapa model
- Word2Vec kurang efektif pada dataset kecil

---

## 📝 File Output
- Dataset hasil scraping: `game_reviews_scraping.csv` atau 'dataset.csv'
- Plot & confusion matrix dari tiap model
- Notebook utama: `.ipynb`

---

🎥 Video Presentasi

Link video:  https://drive.google.com/file/d/1N2EmXOId_rPmfsiuSaUdI9eQ1Wx6IMu5/view?usp=sharing


✍️ Author

Alvin Febrian — 2702370814
Teknik Informatika — Bina Nusantara University

📜 License

Proyek ini dibuat untuk keperluan pembelajaran akademik ✨

Jika repo ini bermanfaat, jangan lupa ⭐ GitHub repo-nya ya! 🤝
