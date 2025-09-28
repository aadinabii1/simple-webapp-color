# 🎨 Simple WebApp Color (Flask + Docker)

A minimal Flask web application that displays a colored page based on an environment variable.
Perfect for learning **Flask basics**, **Docker builds**, and **environment variable injection**.

---

## 🚀 Features

* Flask web server with a single route (`/`).
* Background color changes dynamically using the `APP_COLOR` environment variable.
* Packaged into a lightweight Docker container (`python:3.9-alpine`).

---

## 📂 Project Structure

```
.
├── app.py              # Flask application
├── requirements.txt    # Python dependencies
├── Dockerfile          # Docker build file
└── templates/
    └── hello.html      # HTML template
```

---

## ⚡ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/simple-webapp-color.git
cd simple-webapp-color
```

### 2. Build the Docker image

```bash
docker build -t simple-webapp-color .
```

### 3. Run the container

```bash
docker run -e APP_COLOR=blue -p 8000:8080 simple-webapp-color
```

Now open 👉 [http://localhost:8000](http://localhost:8000)

---

## 🎨 Environment Variable

* `APP_COLOR` → sets the background color of the page.

  * Example: `red`, `blue`, `green`, `yellow`
  * Default: `red`

```bash
docker run -e APP_COLOR=green -p 8000:8080 simple-webapp-color
```

---

## 📦 Requirements

* Docker
* Python 3.9 (if running locally)

Install dependencies locally (optional):

```bash
pip install -r requirements.txt
```

---

## 📸 Example

Running with:

```bash
docker run -e APP_COLOR=blue -p 8000:8080 simple-webapp-color
```

Gives you a **blue background web page**.

---

## 🛠 Notes

* This app uses Flask’s built-in development server (not production-ready).
* For production, use a WSGI server like **Gunicorn** or **uWSGI**.

