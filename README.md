# 🤖 Cloud-Based ChatBot 

**Student:** Hemanth | **Tech:** HTML, CSS, JavaScript | **Deployment:** GitHub Pages / Cloud

## What it Does
Automated customer support chatbot for Cloud Computing queries. Works 24/7 without human.

## Features
- Intent Detection (Dialogflow-style): greeting, cloud, AWS, Azure, GCP, pricing, courses, roadmap, jobs
- Entity Extraction: Detects AWS/Azure/GCP keywords from user message
- Quick Reply Chips for fast interaction
- Typing Indicator for real human-like feel
- Chat History saved in LocalStorage + Analytics table
- Fallback Response when bot doesn't understand

## How to Run
1. Open `index.html` OR
2. GitHub Pages Live Link

## Cloud Architecture (Real-World)
- Frontend: GitHub Pages / AWS S3 + CloudFront (CDN)
- Bot Logic: Currently JS Intent Engine → Upgrade to Dialogflow ES / Azure Bot Service / AWS Lex
- Backend (Future): AWS Lambda + DynamoDB for storing chats
- Scalable: Serverless - Auto scales to 1000s of users

## Real-World Use
Automated customer support, Virtual assistants on sites & apps
