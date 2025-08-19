# Social Video Uploader 🎥

This project is a Django-based application that allows uploading videos via **Django Admin** and provides a **REST API** for automated uploads to third-party platforms.

---

## 📌 Features
- Manage video uploads through Django Admin.
- Expose REST API endpoints for automated video uploads.
- Structured database models to manage:
  - **VideoPost**
  - **Platform**
  - **UploadHistory**
  - **User**

---

## 🌿 Branching Strategy
We follow a **feature-branch workflow**:

- `main` → Stable production-ready branch.
- `dev` → Active development branch.
- `feature/<name>` → For individual features (e.g., `feature/setup`).

Example:
```bash
git checkout -b feature/setup

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/social_video_uploader.git
cd social_video_uploader

### 2. Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows

### 3. Install Dependencies
```bash
pip install -r requirements.txt

### 4. Configure Environment Variables
```bash
# Django
SECRET_KEY=your_secret_key_here
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost

# Database (default: SQLite, update if using PostgreSQL or others)
DB_ENGINE=django.db.backends.sqlite3
DB_NAME=db.sqlite3
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=

# Social Media API Keys (placeholders, update with real credentials)
YOUTUBE_API_KEY=your_youtube_api_key_here
FACEBOOK_API_KEY=your_facebook_api_key_here
INSTAGRAM_API_KEY=your_instagram_api_key_here
TIKTOK_API_KEY=your_tiktok_api_key_here



### 5. Apply Migrations
```bash
python manage.py migrate

### 6. Run the Server
```bash
python manage.py runserver
