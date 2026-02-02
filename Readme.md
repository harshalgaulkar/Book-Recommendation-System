📚 Book Recommendation System

A Flask-based Book Recommendation System that uses Machine Learning algorithms to provide personalized book suggestions.
The system applies Collaborative Filtering and Content-Based Filtering techniques to improve book discovery and user experience.

🚀 Features

📖 Recommend books based on user preferences

🤝 Collaborative Filtering (user-user & item-item similarity)

🧠 Content-Based Filtering using book metadata

🔍 Search and explore books

🌐 Web interface built using Flask

📊 Data processing using Pandas & NumPy

⚡ Fast and accurate recommendations

🛠️ Tech Stack

Frontend: HTML, CSS, Bootstrap

Backend: Flask (Python)

Machine Learning: Scikit-learn

Database: CSV / SQLite (or MySQL if used)

Libraries:

Pandas

NumPy

Scikit-learn

Flask

📂 Project Structure
Book-Recommendation-System/
│
├── static/
│   ├── css/
│   └── images/
│
├── templates/
│   ├── index.html
│   ├── recommend.html
│
├── model/
│   ├── similarity.pkl
│   ├── books.pkl
│
├── app.py
├── requirements.txt
└── README.md

⚙️ Installation & Setup

Clone the repository

git clone https://github.com/your-username/book-recommendation-system.git


Navigate to project folder

cd book-recommendation-system


Create virtual environment (optional)

python -m venv venv
venv\Scripts\activate


Install dependencies

pip install -r requirements.txt


Run the application

python app.py


Open in browser

http://127.0.0.1:5000/

🧠 Machine Learning Approach
✅ Collaborative Filtering

Finds similarity between users or books

Recommends books liked by similar users

✅ Content-Based Filtering

Uses book features like:

Title

Author

Genre

Recommends books similar to the selected book

📸 Screenshots (Optional)

You can add screenshots like:

screenshots/
 ├── home.png
 ├── recommend.png


And include them in README:

![Home Page](screenshots/home.png)

📌 Future Enhancements

🔐 User authentication system

⭐ Book rating feature

☁️ Cloud deployment

🧾 Recommendation explanation

📱 Mobile responsive UI

👨‍💻 Author

Harshal Avinash Gaulkar
Computer Science Engineering Student
RTMNU University