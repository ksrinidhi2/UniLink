# UniLink

**A Campus-Only Platform for Students**

[🌐 Live Website](https://uni-link-eta.vercel.app/)

## About

UniLink is a platform built to make everyday exchanges between college students easier.

Students often depend on WhatsApp groups or ask around campus when they want to find lost belongings, buy or sell something, or borrow an item. UniLink brings all these activities together in one place.

The goal is to make it easier for students to connect and help each other within their college community.

## Features

- **Lost & Found:** Report lost belongings and post found items.
- **Marketplace:** Buy and sell items within the campus community.
- **Borrow & Lend:** List items for borrowing and send borrow requests.
- **Messaging:** Chat directly with other students.
- **Notifications:** Get updates about messages, requests and other activities.
- **Student Profiles:** Manage personal details and profile avatars.
- **Saved Items:** Bookmark listings for later.
- **Recently Listed:** View newly added items from different sections.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML, CSS, JavaScript | Frontend |
| Tailwind CSS | Styling |
| Python | Backend |
| FastAPI | API development |
| PostgreSQL (Neon) | Database |
| SQLAlchemy | Database ORM |
| Cloudinary | Image storage |
| Vercel | Deployment |

## Project Structure

```text
UniLink/
│
├── api/
│   └── index.py
│
├── assets/
│   ├── avatars/
│   │   ├── dark/
│   │   └── light/
│   ├── items/
│   ├── mascots-dark.jpg
│   └── mascots-light.jpg
│
├── backend/
│   ├── routers/
│   │   ├── auth.py
│   │   ├── listings.py
│   │   ├── borrow.py
│   │   ├── lost_found.py
│   │   ├── messages.py
│   │   ├── notifications.py
│   │   ├── saved_items.py
│   │   └── uploads.py
│   │
│   ├── config.py
│   ├── database.py
│   ├── dependencies.py
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   └── security.py
│
├── scripts/
│   ├── start.ps1
│   ├── stop.ps1
│   └── test_responsive.js
│
├── code.html
├── index.html
├── main.py
├── requirements.txt
├── serve_frontend.js
├── tailwindcss.js
├── Start-UniLink.bat
├── Stop-UniLink.bat
└── vercel.json
```

## Running Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/ksrinidhi2/UniLink.git
   ```

2. Open the project folder:

   ```bash
   cd UniLink
   ```

3. Install the required Python dependencies:

   ```bash
   python -m venv backend/.venv
   backend/.venv/Scripts/activate
   pip install -r requirements.txt
   ```

4. Configure the required environment variables in `backend/.env` and make sure PostgreSQL is running.

5. Start the application using `Start-UniLink.bat`.

**Note:** Database and Cloudinary configuration are required for the complete application to work locally. Never upload your `.env` file or share secret credentials.

## Live Demo

Check out the deployed version of UniLink:

**https://uni-link-eta.vercel.app/**

## Project

UniLink is a student project focused on bringing everyday campus activities into one convenient platform and making student-to-student interactions easier.
