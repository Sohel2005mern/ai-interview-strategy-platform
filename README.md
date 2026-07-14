# AI-Powered Interview Strategy Platform

A full-stack web application that helps candidates prepare for technical interviews using AI. Users can upload their resume and a job description to receive an ATS match score, personalized interview questions, skill-gap analysis, and a preparation roadmap generated using Google Gemini AI.

## Features

- User authentication using JWT
- Resume upload and PDF parsing
- Job description analysis
- ATS match score generation
- Technical and behavioral interview questions
- Skill-gap analysis
- Personalized preparation roadmap
- AI-powered resume generation
- Download generated resumes as PDF

## Tech Stack

### Frontend
- React.js
- HTML
- CSS
- JavaScript

### Backend
- Node.js
- Express.js
- JWT
- Multer
- pdf-parse
- Puppeteer
- Zod

### Database
- MongoDB
- Mongoose

### AI
- Google Gemini API

## Project Structure

```
Frontend/
Backend/
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/Sohel2005mern/ai-interview-strategy-platform.git
```

### Install dependencies

Backend

```bash
cd Backend
npm install
```

Frontend

```bash
cd Frontend
npm install
```

### Environment Variables

Create a `.env` file inside the Backend folder and add:

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

### Run the project

Backend

```bash
npm start
```

Frontend

```bash
npm start
```

## Future Improvements

- Mock interview feature
- AI feedback on interview answers
- Company-specific interview preparation
- Interview history and progress tracking

## Author

**Sohel Shekh**

GitHub: https://github.com/Sohel2005mern

LinkedIn: https://www.linkedin.com/in/sohel-shekh-5b0160306/
