# Auto Gmail AI Automation

An AI-powered email automation workflow built using n8n + OpenAI + Gmail API.

When a user submits a form:
1. The form data is collected.
2. OpenAI generates a personalized thank-you email.
3. Gmail automatically sends the email to the user.

---

## Features

- Automated form handling
- AI-generated professional emails
- Gmail integration
- Personalized responses
- No manual work required

---

## Technologies Used

- n8n
- OpenAI GPT-4o-mini
- Gmail API

---

## Workflow Overview

1. User submits form
2. Form data goes to OpenAI
3. AI generates email
4. Gmail sends message automatically

---

## Form Fields

- Full Name
- Age
- Company Name
- Email

---

## AI Prompt Used

```txt
Write a professional thank-you email for the person who submitted this form.

Keep the email short, friendly, and professional.

Return only the email body.

Use this signature at the end:

Best regards,
Nikhil Kumar
AI Automation Specialist
```

---

## Setup Instructions

### 1. Install n8n

```bash
npm install n8n -g
```

### 2. Start n8n

```bash
n8n
```

### 3. Import Workflow

- Open browser:
  
```txt
http://localhost:5678
```

- Import `workflow.json`

### 4. Connect APIs

Add:
- OpenAI API credentials
- Gmail OAuth credentials

### 5. Activate Workflow

Turn workflow ON.

---

## Terminal Commands

### Run n8n

```bash
n8n
```

### Run on specific port

```bash
n8n start --port 5678
```

### Stop n8n

```bash
CTRL + C
```

---

## Future Improvements

- CRM Integration
- Google Sheets storage
- Slack notifications
- Lead scoring
- Multi-language email generation

---

## Author

Nikhil Kumar  
AI Automation Specialist