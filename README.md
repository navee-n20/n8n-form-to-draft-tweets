# n8n Automation: Form → Draft Tweets with Approval

This workflow automates the process of turning Google Form ideas into tweets.  
- Ideas are submitted via **Google Form** → stored in **Google Sheets**.  
- When the **Approved column = Yes**, the workflow automatically posts the tweet to X (Twitter).  
- Includes validation, duplicate prevention, and a post log.

---

## 🚀 Workflow Overview
1. **Google Sheets Trigger** – Watches for new form responses.
2. **IF Node (Validation)** – Ensures idea is not empty and checks if Approved = Yes, Posted = No.
3. **Twitter Node** – Posts the tweet.
4. **Update Row Node** – Marks the tweet as “Posted” and records timestamp.
5. **Optional Log Sheet** – Maintains a post log.

---

## 📂 Files in this Repo
- `workflow.json` → Exported n8n workflow (import this into n8n).
- `screenshots/` → Screenshots of the workflow and node configurations.

---

## 🖼️ Screenshots

### Full Workflow Canvas
![Workflow Canvas](screenshots/workflow-canvas.png)

### Google Sheets Trigger
![Google Sheets Trigger](screenshots/-google-sheets-trigger.png)

### IF Validation Node
![IF Validation](screenshots/-if-validation.png)

### Twitter Node
![Twitter Node](screenshots/-twitter-node.png)

### Tweet Output
![Tweet Output](screenshots/twitter%20tweet%20output.png)

---

## ⚙️ Setup Instructions
1. Import `workflow.json` into your n8n instance.
2. Connect your **Google Sheets** credentials.
3. Connect your **X/Twitter API** credentials.
4. Update spreadsheet IDs and sheet names if different.
5. Run the workflow.

---

## ✅ Features Implemented
- Google Form → Google Sheet integration
- Approval-based tweet posting (`Approved = Yes`)
- Prevents duplicate posting (checks `Posted` column)
- Maintains a simple post log
