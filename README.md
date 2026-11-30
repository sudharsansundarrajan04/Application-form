AI-Powered Job Application Automation

Project Overview
This project automates the job application screening process using n8n and Google Gemini AI.

It helps HR departments analyze candidate applications, check eligibility, identify technical skills, and forward eligible applications to the respective technical teams.

Technologies Used
- n8n – Workflow Automation
- Google Gemini AI – Candidate Analysis
- Google Sheets – Candidate Data Storage
- Gmail – Email Notifications

Application Form Fields
1. Candidate Name
2. Email
3. Applied Position
4. Years of Experience
5. Expected Salary
6. Technical Skills
7. Project Description

Key Features

1. Google Sheets Integration
Automatically stores candidate details and application status.

2. Gemini AI Integration
- Analyzes technical skills.
- Generates candidate profile summaries.
- Identifies relevant skills.
- Identifies missing or unclear information.
- Generates three technical interview questions.

3. Eligibility Checking
Uses the IF Node:
- Experience >= 2 years: Eligible.
- Experience < 2 years: Not Eligible.

4. Department Routing
Uses the Switch Node:
- Python Developer → Python Development Team.
- Java Developer → Java Development Team.
- Data Analyst → Data Analytics Team.

5. Gmail Integration
- Sends eligibility updates to candidates who do not meet the experience requirement.
- Sends candidate details and AI-generated summaries to the respective technical teams.

Workflow Architecture

Application Form → Google Sheets → Gemini AI → IF Node → Switch Node → Gmail

Expected Benefits
- Reduces manual HR work.
- Speeds up candidate screening.
- Improves application management.
- Helps technical teams review relevant candidates.

How to Use
1. Import the workflow JSON file into n8n.
2. Configure Google Sheets credentials.
3. Configure Gemini AI credentials.
4. Configure Gmail credentials.
5. Test the workflow.
6. Publish the workflow.
