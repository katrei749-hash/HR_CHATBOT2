# UW Oshkosh HR Interview Chatbot

A polished, AI-powered chatbot for conducting **Stay Interviews**, **90-Day Check-Ins**, and **Exit Interviews** — fully anonymous, with personalized AI follow-up questions and automatic Excel logging.

---

## Features

- Three interview types: Stay, 90-Day Check-In, Exit
- Department and tenure selection on entry
- Fully anonymous (no names or IDs collected)
- AI-powered personalized follow-up questions (Claude Haiku)
- 10–12 questions per interview
- Partial save — responses are logged even if the interviewee leaves early
- HR contact banner with direct link to https://www.uwosh.edu/hr/about-us/
- Polished UW Oshkosh–branded interface
- All responses exported to `hr_interview_responses.xlsx` (one tab per interview type)

---

## Project Structure

```
uwo-hr-chatbot/
├── server.js                   ← Express backend + Anthropic API + Excel export
├── package.json
├── .env.example                ← Copy to .env and add your API key
├── .gitignore
├── public/
│   └── index.html              ← Full frontend (single file)
└── hr_interview_responses.xlsx ← Created automatically on first response
```

---

## Setup Instructions

### 1. Prerequisites
- **Node.js** v18 or higher ([download](https://nodejs.org))
- An **Anthropic API key** ([get one](https://console.anthropic.com))

### 2. Install

```bash
# Clone or copy this folder, then:
cd uwo-hr-chatbot
npm install
```

### 3. Configure your API key

```bash
cp .env.example .env
```

Open `.env` and replace `your_api_key_here` with your actual Anthropic API key:

```
ANTHROPIC_API_KEY=sk-ant-...
PORT=3000
```

### 4. Run

```bash
npm start
```

Then open your browser to: **http://localhost:3000**

For development with auto-restart on file changes:
```bash
npm run dev
```

---

## Accessing the Excel Responses

Responses are saved to **`hr_interview_responses.xlsx`** in the project root.

- **Stay Interviews** → Sheet: `Stay Interviews`
- **90-Day Check-Ins** → Sheet: `90-Day Check-Ins`
- **Exit Interviews** → Sheet: `Exit Interviews`

Each row contains:
| Column | Description |
|---|---|
| Session ID | Unique anonymous identifier |
| Interview Type | stay / ninety_day / exit |
| Department | Selected department |
| Tenure | Selected tenure range |
| Started At | Timestamp |
| Saved At | Last save timestamp |
| Status | Complete or Partial |
| Q1, A1 ... Q12, A12 | Question and answer pairs |

> **Tip:** Partial responses (where the employee left early) are still logged with whatever was collected.

---

## Updating Departments

To update the department list, open `public/index.html` and find the `<select id="department">` block around line 200. Add or remove `<option>` entries as needed.

---

## Deploying (Optional)

### Netlify / Render / Railway
This is a standard Node/Express app. You can deploy it to any Node hosting platform.

1. Set the `ANTHROPIC_API_KEY` environment variable in your hosting dashboard.
2. Set the start command to `npm start`.
3. Note: The Excel file saves locally on the server — for production, consider replacing the Excel export with a database or Google Sheets integration.

---

## Model Used
- **Claude Haiku** (`claude-haiku-4-5-20251001`) — the fastest, most cost-efficient Claude model

---

## Questions?
Contact the UW Oshkosh HR Department: https://www.uwosh.edu/hr/about-us/
