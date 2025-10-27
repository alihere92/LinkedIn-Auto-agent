# Automated Social Posting Workflow (n8n)

## 📖 Overview
This workflow automates social media posting using **n8n**. It connects **Google Sheets**, **Slack**, and **LinkedIn** to streamline the content publishing process. Whenever a new entry is added to a Google Sheet, the workflow automatically generates a post and shares it on configured platforms — reducing manual effort and improving consistency.

---

## ⚙️ How It Works

### 1. **Trigger: Google Sheets Node**
- The workflow starts automatically whenever a new **row is added** to the connected Google Sheet.
- Each new row represents a new post to be published.

### 2. **IF Node (Condition Check)**
- Checks if the new entry meets the required conditions (e.g., “Status = Pending”).
- If true, the workflow continues to message generation.

### 3. **Message a Model (AI Node)**
- Uses an AI model to format or enhance the message text.
- Can auto-generate engaging captions or summaries for the post.

### 4. **Send Message (Slack Node)**
- Sends the generated message to a **Slack channel** for review, approval, or notification.

### 5. **IF Node (Second Condition)**
- After Slack confirmation or internal logic check, determines where to post next.
- If approved, continues to posting stage.

### 6. **Slack Post Node**
- Publishes the final message directly to Slack (marketing or team channel).

### 7. **LinkedIn Post Node**
- Creates and publishes the message as a **LinkedIn post** on a connected profile or company page.

### 8. **Send Message Node (Optional Notification)**
- Sends a success notification to Slack or another communication channel.

### 9. **Status Update (Google Sheets Node)**
- Updates the “Status” column in the Google Sheet to **Posted/Completed**, ensuring no duplicate posting.

---

## 🚀 Key Features
- ✅ Automated multi-platform posting (Slack + LinkedIn)  
- ✅ Real-time trigger from Google Sheets  
- ✅ AI-enhanced message generation  
- ✅ Auto-status tracking and update  
- ✅ Reduces manual posting time and improves accuracy  

---

## 🧠 Example Use Case
Perfect for **marketing teams**, **content managers**, or **freelancers** managing multiple brands.  
Simply maintain a posting sheet — once you add new content, it automatically gets formatted and shared across platforms.

---

## 🔧 Setup Requirements
- **n8n Instance**
- Connected accounts for:
  - Google Sheets
  - Slack
  - LinkedIn
- Proper column headers in Google Sheet (e.g., *Message, Status, Date*)

---

## 🧩 Workflow Flow Summary

