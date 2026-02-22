# 🤖 AI Job Application Generator

> Automatically generate tailored cover letters, resume bullets, and LinkedIn messages using AI — powered by n8n workflow automation and OpenAI GPT-4.1-mini.

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-412991?logo=openai&logoColor=white)
![Google Docs](https://img.shields.io/badge/Google-Docs%20%26%20Sheets-4285F4?logo=google&logoColor=white)

---

## ✨ Features

- **AI-Powered Analysis** — Extracts key skills from job descriptions and generates customized content
- **Cover Letter Generator** — Professional, company-specific cover letters (3-4 paragraphs)
- **Resume Bullets** — Action-verb driven resume bullet points with metrics
- **LinkedIn Message** — Concise recruiter outreach messages
- **Google Docs Integration** — Auto-creates a formatted Google Doc with all content
- **Google Sheets Logging** — Tracks all applications in a spreadsheet
- **Premium UI** — Dark theme frontend with animations and responsive design

## 🏗️ Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Frontend      │────▶│   n8n Webhook     │────▶│  OpenAI GPT-4   │
│   (index.html)  │     │   Trigger         │     │  Analysis       │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                           │
                         ┌──────────────────┐     ┌────────▼────────┐
                         │  Google Sheets    │◀────│  Parse & Set    │
                         │  (Log)           │     │  Variables      │
                         └──────────────────┘     └────────┬────────┘
                                                           │
                         ┌──────────────────┐     ┌────────▼────────┐
                         │  Webhook Response │◀────│  Google Docs    │
                         │  (JSON)          │     │  (Create Doc)   │
                         └──────────────────┘     └─────────────────┘
```

## 🚀 Setup

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [n8n](https://n8n.io/) installed locally (`npm install -g n8n`)
- OpenAI API key
- Google Cloud project with Docs & Sheets APIs enabled

### 1. Start n8n

```bash
npx n8n start
```

### 2. Import the Workflow

1. Open `http://localhost:5678` in your browser
2. Go to **Workflows** → **Import from File**
3. Select `job_application_workflow.json`

### 3. Configure Credentials

In the n8n UI, set up the following credentials:

| Credential | Type | Purpose |
|---|---|---|
| **OpenAI API Key** | OpenAI API | Powers the AI analysis |
| **Google Docs OAuth2** | Google Docs OAuth2 API | Creates application documents |
| **Google Sheets OAuth2** | Google Sheets OAuth2 API | Logs applications to spreadsheet |

> **Note:** For Google credentials, you'll need to create OAuth2 credentials in the [Google Cloud Console](https://console.cloud.google.com/) and enable the Google Docs API, Google Sheets API, and Google Drive API.

### 4. Configure Google Sheet

1. Create a Google Sheet named **"Job Applications Log"**
2. Add these column headers in Row 1:

| Date | Job Title | Company | Extracted Skills | Google Doc Link |
|---|---|---|---|---|

3. Copy the Sheet ID from the URL and update it in the **Log to Google Sheet** node

### 5. Assign Credentials to Nodes

After importing, click on each node and select the correct credential:
- **Analyze Job with AI** → Select your OpenAI credential
- **Create Google Doc** → Select your Google Docs credential
- **Log to Google Sheet** → Select your Google Sheets credential

### 6. Launch the Frontend

Simply open `index.html` in your browser. Configure the webhook URL at the top if needed:
- **Test mode:** `http://localhost:5678/webhook-test/job-application`
- **Production:** `http://localhost:5678/webhook/job-application`

## 📁 Project Structure

```
├── index.html                      # Frontend UI (dark theme, responsive)
├── job_application_workflow.json   # n8n workflow (import this)
├── README.md                       # This file
└── .gitignore
```

## 🎯 Usage

1. **Start n8n** and activate the workflow
2. **Open** `index.html` in a browser
3. **Fill in** the job title, company name, and paste the job description
4. **Click** "Generate Application Content"
5. **View** the extracted skills, cover letter, resume bullets, and LinkedIn message
6. **Click** the Google Doc link to see the full document

## 📸 How It Works

1. **Webhook receives** job details from the frontend form
2. **OpenAI analyzes** the job description and generates tailored content
3. **Set node parses** the AI output into structured fields
4. **Google Docs creates** a formatted document with all the content
5. **Google Sheets logs** the application (date, title, company, skills, doc link)
6. **Webhook responds** with the results back to the frontend

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Workflow Engine | [n8n](https://n8n.io/) v2.9+ |
| AI Model | OpenAI GPT-4.1-mini |
| Frontend | Vanilla HTML/CSS/JS |
| Document Storage | Google Docs API |
| Data Logging | Google Sheets API |
| Design | Custom dark theme with CSS animations |

## 📝 License

MIT License — feel free to use, modify, and share.

---

<p align="center">
  Built with ❤️ using <a href="https://n8n.io">n8n</a> + OpenAI
</p>
