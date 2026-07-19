# AI-Powered Resume Intelligence & Interview Preparation Platform

CVForge AI is a full-stack career intelligence platform that helps candidates analyze resumes, evaluate job compatibility, identify skill gaps, generate interview questions, and create professional reports using Generative AI.

The platform enables users to upload their resume, provide a target job description, and receive a comprehensive AI-generated report designed to improve interview readiness and career preparation.

---

## Overview

Modern hiring processes require more than a well-written resume. Candidates must understand how their profile aligns with a specific role, what skills are missing, and what interview topics they should prepare for.

CVForge AI automates this process by combining resume analysis, job description matching, interview preparation, and report generation into a single workflow.

---

## Features

### Authentication

* Google OAuth Authentication
* Microsoft OAuth Authentication
* JWT-Based Authorization
* Protected Routes

### Resume Analysis

* PDF Resume Upload
* Resume Text Extraction
* Resume Content Structuring
* Candidate Profile Analysis

### Job Description Matching

* Resume vs Job Description Comparison
* Compatibility Scoring
* Requirement Analysis
* Candidate Fit Evaluation

### AI Report Generation

Generate detailed reports containing:

* Match Score
* Resume Summary
* Strength Analysis
* Weakness Analysis
* Skill Gap Detection
* Technical Interview Questions
* Behavioral Interview Questions
* Personalized Preparation Plan

### PDF Reports

* Professional Report Layout
* Downloadable PDF Reports
* Print-Friendly Design

---

## Tech Stack

### Frontend

* React
* React Router
* Axios
* Tailwind CSS

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Google GenAI SDK
* Zod
* Puppeteer

### Infrastructure

* Vercel
* Render
* MongoDB Atlas

---

## Project Structure

```text
CVForge-AI/
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── utils/
│   └── server.js
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── App.jsx
│
└── README.md
```

---`




## AI Output Structure

The platform enforces strict schema validation using Zod to ensure reliable and predictable AI responses.

```javascript
{
  summary: string,
  strengths: string[],
  weaknesses: string[],
  matchScore: number,
  interviewQuestions: string[]
}
```

---

## Roadmap

* Resume Builder
* ATS Optimization
* Resume Templates
* Cover Letter Generation
* LinkedIn Profile Optimization
* Mock Interview System
* AI Career Roadmaps
* Report Sharing
* Advanced Analytics

---



```