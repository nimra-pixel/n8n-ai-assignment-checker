# 🤖 AI Student Assignment Checker — n8n Workflow

> Fully automated assignment grading — Google Form → Groq AI → Gmail → Google Sheets

[![n8n](https://img.shields.io/badge/n8n-Workflow-orange)](https://n8n.io)
[![Groq](https://img.shields.io/badge/Groq-Free-black)](https://groq.com)
[![Llama](https://img.shields.io/badge/Llama-3.3_70B-blue)](https://llama.meta.com)

---

## 🔄 How It Works

```
Student fills Google Form
         ↓
n8n Webhook receives submission
         ↓
Groq AI (Llama 3.3 70B) grades assignment
         ↓
├── Gmail sends result email to student
└── Google Sheets logs all data
```

---

## ⚡ What the AI Generates

- ✅ Score out of 100
- ✅ Grade letter (A+, A, B+, C+, F...)
- ✅ Executive summary
- ✅ 3 strengths
- ✅ 3 areas for improvement
- ✅ Detailed feedback paragraph
- ✅ Pass / Fail / Distinction recommendation

---

## ⏱️ Time Saved

| Task | Manual | AI |
|---|---|---|
| Grade 1 assignment | 10-15 mins | 30 seconds |
| Grade 50 assignments | 12 hours | 25 minutes |

---

## 🛠️ Setup Instructions

### Step 1 — Import Workflow
1. Open [n8n](https://app.n8n.cloud)
2. New workflow → Import → upload `workflow.json`

### Step 2 — Add Groq API Key
1. n8n → Credentials → New → HTTP Header Auth
2. Name: `GroqAuth`
3. Value: `Bearer gsk_YOUR_KEY`
4. Get free key: [console.groq.com](https://console.groq.com)

### Step 3 — Connect Gmail
1. Click Gmail node → Sign in with Google → OAuth

### Step 4 — Connect Google Sheets
1. Create sheet: `Assignment Results` → tab: `Submissions`
2. Add headers in Row 1:
```
Timestamp | Student Name | Student ID | Student Email | Course | Assignment | Word Count | Score | Max Marks | Percentage | Grade | Recommendation | Summary | Strengths | Improvements | Feedback | Graded At
```
3. Click Google Sheets node → Sign in with Google → select your sheet

### Step 5 — Create Google Form
Add these 6 fields:
- Student Name
- Student Email
- Student ID
- Course Name
- Assignment Title
- Assignment Text *(Paragraph)*

### Step 6 — Connect Form via Apps Script
In Google Form → Extensions → Apps Script → paste:

```javascript
function onFormSubmit(e) {
  var responses = e.response.getItemResponses();
  var data = {
    studentName: '', studentEmail: '', studentId: '',
    courseName: '', assignTitle: '', assignText: '',
    rubric: 'Clarity, accuracy, depth, examples',
    maxMarks: '100'
  };
  for (var i = 0; i < responses.length; i++) {
    var title = responses[i].getItem().getTitle().trim();
    var answer = responses[i].getResponse();
    if (title === 'Student Name')     data.studentName  = answer;
    if (title === 'Student Email')    data.studentEmail = answer;
    if (title === 'Student ID')       data.studentId    = answer;
    if (title === 'Course Name')      data.courseName   = answer;
    if (title === 'Assignment Title') data.assignTitle  = answer;
    if (title === 'Assignment Text')  data.assignText   = answer;
  }
  UrlFetchApp.fetch('YOUR_N8N_PRODUCTION_WEBHOOK_URL', {
    method: 'post',
    contentType: 'application/json',
    payload: JSON.stringify(data),
    muteHttpExceptions: true
  });
}

function createTrigger() {
  var triggers = ScriptApp.getProjectTriggers();
  for (var i = 0; i < triggers.length; i++) ScriptApp.deleteTrigger(triggers[i]);
  ScriptApp.newTrigger('onFormSubmit').forForm(FormApp.getActiveForm()).onFormSubmit().create();
}
```

Replace `YOUR_N8N_PRODUCTION_WEBHOOK_URL` → Run `createTrigger`

### Step 7 — Publish
Click **Publish** in n8n → workflow is live!

---

## 📁 Files

| File | Purpose |
|---|---|
| `workflow.json` | n8n workflow — import this |
| `README.md` | Setup instructions |

---

## 🚀 Future Directions
- Custom rubric per assignment
- Plagiarism detection
- PDF assignment upload
- Student performance dashboard
- WhatsApp notifications

---

## 🔧 Tech Stack
n8n · Google Forms · Groq · Llama 3.3 70B · Gmail · Google Sheets · Apps Script

---

## 👩‍💻 Built By
**Nimra Tariq** — AI Engineer & Assistant Professor, Superior University, Pakistan
- GitHub: [github.com/nimra-pixel](https://github.com/nimra-pixel)
