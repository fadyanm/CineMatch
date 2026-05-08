
# 🎬 CineMatch – Personalized Movie Recommender

**CineMatch** is your intelligent movie discovery platform built with Streamlit. Get movie recommendations based on your preferences using content-based filtering and explore trending or genre-based films in a sleek, dark-themed interface.

View the website demo here: https://youtu.be/TBvKfd2aDPc

---

## 🚀 Features

- 🎥 Featured movie carousel  
- 🔍 Search movies with detailed poster cards  
- 📈 Trending movies display  
- 🎭 Movies by genre (Action, Comedy, Horror, Drama)  
- 💡 Personalized movie recommendations (top 5 similar movies using content-based filtering)  
- 🌐 Poster and movie details fetched from TMDB API  

---

## 🛠️ How to Run

⚠️ Python Compatibility Note
This project is only tested and confirmed working with Python 3.10.
❌ Python 3.13 is currently not supported due to compatibility issues with dependencies (e.g., NumPy).
✅ Please use Python 3.10 for a smooth setup experience.


**Step 1 – Install Python 3.10**

This project requires Python 3.10. If you don’t have it:

    Download Python 3.10 from the official site:
    👉 https://www.python.org/downloads/release/python-3100

    During installation:

   ✅ Make sure to check "Add Python to PATH" before clicking "Install".
        Finish the setup.


   **If your system has other Python versions that conflict with this project:**

    Search for “Apps & features” in Windows Search.

    Scroll to find any Python version (e.g., Python 3.11, 3.12, etc.).

    Click on each and choose Uninstall.

    Make sure to uninstall all older Python versions except 3.10 (if already installed).
   

**Step 2 – Install Dependencies**

   Open a terminal (e.g. VSCode terminal or PowerShell), then:

   Navigate to the project directory:

   cd "MovieRecom_Final\MovieRecom_Final\MovieRecom"

   Install the required packages using Python 3.10:

   py -3.10 -m pip install -r requirements.txt

**Step 3 – Run the App**

After installing dependencies:

py -3.10 -m streamlit run app.py

Then open your browser to:
👉 http://localhost:8501```

**Make Sure These Files Exist**

In the same folder as app.py, you should have:

    movies_list.pkl

    similarity.pkl




