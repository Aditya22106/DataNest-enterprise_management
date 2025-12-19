# 📁 DataNest – Enterprise Content Management System (ECMS)

DataNest is a web-based **Enterprise Content Management System (ECMS)** designed to help organizations efficiently manage, store, organize, and retrieve digital content such as documents, files, and records in a secure and structured manner.
This project is developed as part of an **academic / final-year project** and demonstrates real-world use of web technologies and best practices.

---

## 🚀 Features

- 🔐 User Authentication & Authorization
- 📂 Centralized Document Management
- 🏷️ Categorization & Metadata Management
- 🔍 Advanced Search & Filtering
- 📤 File Upload, Download & Version Control
- 👥 Role-Based Access Control (Admin / User)
- 🛡️ Secure Data Handling
- 📊 Activity Tracking & Audit Logs *(optional/extendable)*



## 🛠️ Tech Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Python
- Django Framework

**Database**
- SQLite (Development)
- PostgreSQL / MySQL (Production – optional)

**Tools**
- Git & GitHub
- VS Code

---

⚙️ Installation & Setup

Follow these steps to run the project locally:

1️⃣ Clone the Repository

    git clone https://github.com/Aditya22106/DataNest---enterprise_management.git
    cd DataNest---enterprise_management
    
2️⃣ Create Virtual Environment

    python -m venv venv
    venv\Scripts\activate   # For Windows

3️⃣ Install Dependencies

    pip install -r requirements.txt

4️⃣ Apply Migrations

    python manage.py makemigrations
    python manage.py migrate

5️⃣ Run the Server

    python manage.py runserver
    
🔗 Open browser and visit:

    http://127.0.0.1:8000/

📁 Project Structure
DataNest/
│── ecms_app/
│── templates/
│── static/
│── media/
│── manage.py
│── requirements.txt
│── README.md

🎯Objectives

- Reduce manual document handling
- Improve data accessibility and security
- Enable efficient collaboration within organizations
- Provide a scalable content management solution

🔮Future Enhancements

- Cloud Storage Integration (AWS / Azure)
- AI-based Document Classification
- OCR for Scanned Documents
- Real-time Collaboration
- Mobile Application Support

👨‍💻 Author

Aditya Yeole
GitHub: Aditya22106

📜 License
