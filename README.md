# Platform and Architecture for Data Science – Sample Website (Sentimo)

<p align="center">
  <img src="https://img.shields.io/badge/NEDUET-Course%20Assignment-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

---

## About

This repository contains a sample website built for my **Platform and Architecture for Data Science** course assignment at NED University of Engineering & Technology. The assignment asks for a data science product idea to be presented as a company and a platform, so I designed a fictional startup, **Sentimo**, as the example.

Sentimo is an imagined feedback analytics platform for small businesses in Pakistan. It would read customer reviews written in Urdu script, Roman Urdu and English, often mixed in the same sentence, and turn them into simple summaries for the owner.

> **Note:** This is a sample website for coursework only. Sentimo is not a real product or company, and there is no working NLP model or backend. The dashboard, reviews, pricing and contact details shown on the site are placeholders that illustrate the idea.

### What the Website Presents

* **Problem:** Feedback in mixed languages is hard to read and analyse
* **Solution:** A platform that collects feedback, detects sentiment and topics, and writes a weekly summary
* **Data Science Approach:** Why NLP is needed, data and evaluation plan, and how the idea compares with other approaches
* **Platform Features:** Core features, roadmap, target customers and pricing plans
* **Company Profile:** Vision, values, objectives and team roles
* **Business Model:** Plans, roadmap and privacy considerations

### Pages

* Home
* Company
* Vision
* Team
* Products
* Solution
* Contact
* Privacy & Terms

### Tech Stack

* React 18 with TypeScript
* Vite
* Tailwind CSS
* React Router
* Framer Motion
* Lucide React

---

## Screenshots

<img width="1403" height="806" alt="image" src="https://github.com/user-attachments/assets/2e621d2c-805c-42c3-a468-89f8d91fe0b7" />

<img width="1335" height="763" alt="image" src="https://github.com/user-attachments/assets/e43e8931-b4e4-416c-990f-ecab768a137f" />

<img width="1408" height="487" alt="image" src="https://github.com/user-attachments/assets/527749c2-f0fe-4a0e-9613-9d76c1130bc4" />

<img width="1357" height="538" alt="image" src="https://github.com/user-attachments/assets/110de09a-a710-40fa-a18c-317b363b23f0" />

<img width="1015" height="557" alt="image" src="https://github.com/user-attachments/assets/1c972f88-6be7-4bd1-b339-b45e512add05" />

---

## Running the Project

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

The site runs at `http://localhost:5173`. To create a production build, run `npm run build`.

The contact form uses an optional `VITE_FORMSPREE_ENDPOINT` variable (see `.env.example`). If it is empty, the form opens the user's email app instead.

---

## Purpose

This repository serves as a submission and reference for the Platform and Architecture for Data Science assignment, showing how a data science idea can be presented as a platform with a clear problem, solution and architecture.
