# Job-refferal-automation
This is my first automation project using n8n
# 🤖 AI-Powered Email Automation with n8n

This project automates **job outreach and email follow-ups** using [n8n](https://n8n.io/), **OpenAI GPT models**, **Google Sheets**, and **Gmail API**.  
It acts as a **mini CRM** system, logging communication data, generating emails dynamically, and sending automated follow-ups.

---

## 🚀 Features
- 🔗 **Workflow Automation**: Designed two modular workflows:
  - `Main_Agent` → Orchestrates email generation, sending, and follow-ups.
  - `Email_Agent` → Generates professional job application emails with GPT.
- 🧠 **AI-Powered Emails**: Uses **OpenAI GPT-4o-mini** for email drafting.
- 📧 **Gmail Integration**: Sends personalized job application emails and follow-ups automatically.
- 📊 **Google Sheets Integration**:
  - Fetch job/candidate data dynamically.
  - Update records in real-time with email status.
- 🔍 **LangChain Agents**: Contextual automation with memory buffer for conversation-like workflows.
- ⚠️ **Error Handling**: Validates inputs and provides error messages for smooth execution.

---

## 🏗️ Tech Stack
| Tool/Service          | Purpose                                |
|----------------------|----------------------------------------|
| **n8n**              | Workflow automation platform           |
| **OpenAI GPT-4o-mini**| AI-based email generation              |
| **Google Sheets API** | Data storage & tracking                |
| **Gmail API**         | Sending and managing emails            |
| **LangChain**         | Agent-based AI workflow management     |

---

## 📂 Workflows
1. **Main Agent**  
   - Triggered by incoming chat/email request.
   - Calls `Email_Agent` to draft an email.
   - Updates Google Sheets and manages follow-ups.

2. **Email Agent**  
   - Uses GPT to generate a professional job application email.
   - Sends the email via Gmail and returns status to `Main_Agent`.

---

## 🔧 Setup Instructions
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/n8n-email-automation.git
   cd n8n-email-automation
   2. Import workflows:
2. Upload workflows/Main_Agent.json and workflows/Emai1_Agent . j son into your
n8n instance.
3. Configure credentials:
• Set up Gmail API, Google Sheets API, and OpenAl API keys in n8n.
4. Test the workflows.

🌟 Highlights

Automated job application and follow-up process.

Dynamic email generation with AI.

Real-time logging in Google Sheets (acts as a mini-CRM).

Completely no-code/low-code solution using n8n.

📜 License

This project is licensed under the MIT License - see the LICENSE
 file for details.

🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.
