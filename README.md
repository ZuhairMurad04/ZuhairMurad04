# Hi, I'm Zuhair 👋

AI & Data Science graduate (BSc, Princess Sumaya University for Technology, 2026). I build machine learning and data projects end to end, from collecting the data to deploying the result. I also measure whether each part actually works.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-zuhairmurad-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zuhairmurad)

## Projects

### 🛋️ [VisionSpace](https://github.com/ZuhairMurad04/visionspace): furniture recommendations from a photo of your room
My graduation project. Upload a room photo and get a shopping list that matches its style, colours, size and your budget, then preview the furniture inside your own photo.
**Python · PyTorch · Flask · SQLite · JavaScript** · ResNet-50 room classifier (88.4% test accuracy), colour-matching recommender, JWT accounts, AI image preview

### 🔬 [Room classifier study](https://github.com/ZuhairMurad04/room-classifier-study): a careful look at one model
I went back to VisionSpace's classifier and tested what I had skipped. I audited the dataset (28 duplicate groups) and compared colour features, CNN features, CLIP and fine-tuning on a held-out test set. A frozen CLIP model with a simple classifier on top reached **92.4%**, beating every CNN, including a fully fine-tuned one. The write-up also covers learning curves, calibration, and an error analysis of the 21 mistakes.
**PyTorch · CLIP · scikit-learn · matplotlib**

### 🌫️ [Air quality pipeline](https://github.com/ZuhairMurad04/air-quality-pipeline): API → Postgres → dashboard, every hour
Pulls air quality and weather data for 8 cities and loads it into Postgres with idempotent upserts. It runs data-quality checks after every load and serves a dashboard from SQL views. The checks caught a real problem in the source data, which is documented in the README.
**Python · PostgreSQL · SQL · Docker · Streamlit · GitHub Actions**

### 📄 [DocQA](https://github.com/ZuhairMurad04/docqa): ask questions about PDFs, with page citations
Retrieval-augmented question answering with a labelled evaluation set. On 40 questions, combining keyword and embedding search found the right page first 85% of the time, against 62.5% for either one alone.
**Python · BM25 · sentence-transformers · OpenAI API · Streamlit**

## Education

**BSc in Artificial Intelligence & Data Science**, Princess Sumaya University for Technology (PSUT), Amman, Jordan, 2026<br>
Coursework: Machine Learning, Data Mining & Pattern Recognition, Statistics for Data Science, Databases & Advanced SQL, Big Data Systems, NLP, Cloud & Distributed Systems

## Tools I use

Python · PyTorch · scikit-learn · pandas · SQL / PostgreSQL · Flask · Streamlit · Docker · Git & GitHub Actions
