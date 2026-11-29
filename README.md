# Campus Mess Feedback & Crowd Pulse

A lightweight web application for tracking real-time campus mess food ratings, crowd levels, and student feedback logs.

## Live Demo
- **Deployed App:** https://aditithakur01.github.io/campus-mess-feedback/

## Key Features
- **Crowd Pulse & Ratings:** Tracks average meal ratings, current crowd status (`Low`, `Moderate`, `High`), and total feedback logs.
- **Instant Log Submission:** Allows students to log feedback by meal (`Breakfast`, `Lunch`, `Evening Snacks`, `Dinner`) with rating, crowd level, and comments.
- **Zero-Cost Hosting:** Built with HTML, CSS, and JavaScript using `localStorage` for instant client-side persistence and hosted on GitHub Pages.

## Planned Serverless Architecture (AWS)
- **Frontend:** Static web hosting on Amazon S3 / GitHub Pages
- **API Layer:** Amazon API Gateway (`GET /feedback`, `POST /feedback`)
- **Compute:** AWS Lambda (Python)
- **Database:** Amazon DynamoDB (`CampusMessFeedback` table with `meal` partition key and `timestamp` sort key)
