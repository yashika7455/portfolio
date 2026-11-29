# Portfolio Website

A personal portfolio built with Flask, HTML and CSS, with Home, Education, Projects and Contact pages.

## Tech Stack
Python, Flask, HTML, CSS, Docker, GitHub Actions, Amazon S3

## Run Locally
```bash
pip install -r requirements.txt
python app.py
```
Open http://localhost:5000

## Run with Docker
```bash
docker build -t portfolio .
docker run -p 5000:5000 portfolio
```

## CI/CD
On every push to `main`, GitHub Actions syncs the repository to an S3 bucket.
