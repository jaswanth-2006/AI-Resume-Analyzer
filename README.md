# AI Resume Analyzer

An AI-powered resume analyzer built with **n8n**, **Groq AI (LLaMA 3.3)**, and a custom **HTML frontend** that instantly analyzes any resume PDF and provides detailed feedback — no manual review needed.

---

## What It Does

User uploads a resume PDF on the web page → the system automatically:

1. Receives the PDF via n8n Webhook
2. Extracts all text from the PDF
3. Sends the text to Groq AI (LLaMA 3.3 70B model)
4. AI analyzes the resume and returns structured feedback
5. Results display instantly on the web page

**All of this happens in under 30 seconds.**

---

## Live Output Example

```json
{
  "score": 80,
  "skills_found": ["Python", "React", "Node.js", "SQL", "JavaScript", "HTML", "CSS"],
  "skills_missing": ["Docker", "AWS", "Kubernetes"],
  "strengths": [
    "Strong foundation in web development",
    "Hands-on experience in AI tools and data analysis",
    "Solid understanding of Data Structures and Algorithms"
  ],
  "improvements": [
    "Expand expertise in cloud computing",
    "Gain experience with containerization tools",
    "Develop skills in cybersecurity"
  ]
}
```

---

## What the User Sees

The HTML frontend displays:

- 📊 **Resume Score** — out of 100 with animated progress bar
- ✅ **Skills Found** — green tags for detected skills
- ❌ **Missing Skills** — red tags for important gaps
- 💪 **Strengths** — 3 key strengths identified
- 📝 **Improvements** — 3 actionable suggestions

---

## Architecture

```
User opens resume_analyzer.html
        ↓
Selects and uploads Resume PDF
        ↓
HTML sends PDF to n8n Webhook (POST request)
        ↓
Extract from File node (extracts text from PDF)
        ↓
Code node (builds Groq API request body)
        ↓
HTTP Request node (calls Groq AI API)
        ↓
Code node (parses AI response JSON)
        ↓
Respond to Webhook (sends result back to HTML)
        ↓
HTML page displays results instantly
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation — connects all components |
| Groq API | Free AI inference — LLaMA 3.3 70B model |
| HTML + CSS + JS | Custom frontend with drag-and-drop upload |
| PDF Extract node | Extracts text from uploaded resume PDF |
| Webhook | Receives PDF from frontend, sends results back |

**Cost: 100% free** — Groq has a generous free tier, n8n free trial or self-hosted.

---

## n8n Workflow Nodes

```
Webhook (POST)
    ↓
Extract from File (PDF → text)
    ↓
Code Node 1 (build Groq API body)
    ↓
HTTP Request (POST to Groq API)
    ↓
Code Node 2 (parse JSON response)
    ↓
Respond to Webhook (return results)
```

---

## AI Prompt Used

```
Analyze this resume and respond ONLY in valid JSON format with these exact fields:
{
  "score": (number out of 100),
  "skills_found": [list of technical skills],
  "skills_missing": [important missing skills for a tech role],
  "strengths": [3 key strengths],
  "improvements": [3 actionable suggestions]
}

Resume text: [extracted PDF text]
```

---

## How to Run This Yourself

**Prerequisites:**
- n8n account (free at n8n.io or self-hosted with Docker)
- Groq API key (free at console.groq.com — no credit card needed)

**Steps:**

1. **Import the workflow** — download `workflow.json` from this repo → import into n8n
2. **Add your Groq API key** — in the HTTP Request node → Authorization header → `Bearer YOUR_KEY`
3. **Copy your webhook URL** — from the Webhook node in n8n
4. **Update the HTML file** — replace `WEBHOOK_URL` in `resume_analyzer.html` with your URL
5. **Start listening** — click Execute Workflow in n8n
6. **Open the HTML file** in Chrome → upload a PDF resume → click Analyze

---

## Frontend Features

- Drag and drop PDF upload
- File size display
- Animated loading spinner during analysis
- Animated score progress bar
- Color-coded skill tags (green = found, red = missing)
- Error handling with clear messages
- "Analyze Another Resume" button to reset

---

## Groq AI Model Used

**Model:** `llama-3.3-70b-versatile`
- Free tier: 14,400 requests per day
- Context window: 128K tokens
- Speed: ~0.05 seconds queue time

---

## Skills Demonstrated

- n8n workflow automation
- REST API integration (Groq AI API)
- PDF text extraction
- Webhook design (request + response)
- JavaScript (Code nodes, JSON parsing)
- HTML/CSS/JS frontend development
- Prompt engineering for structured AI output
- Error handling in automation workflows

---

## Project Structure

```
ai-resume-analyzer-n8n/
│
├── resume_analyzer.html     ← Frontend (open in browser)
├── workflow.json            ← n8n workflow (import this)
└── README.md                ← This file
```

---

## Author

B.Tech 3rd Year — CSE Student
Built as an internship portfolio project demonstrating AI integration, workflow automation, and full-stack thinking.
