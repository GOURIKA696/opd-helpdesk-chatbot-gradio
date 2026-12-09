# opd-helpdesk-chatbot-gradio
Multilingual OPD help-desk chatbot built only with prompts (Gemini + Gradio in Google Colab). 
# 🏥 OPD Help-Desk Chatbot
### A Prompt-Based Multilingual Hospital Assistance Chatbot

🎓 **Course:** Prompt Engineering, AI & ML  
🏫 **Institution:** Chitkara Business School  
📚 **Program:** MBA Healthcare Management  
📅 **Activity:** Day 1  
👤 **Author:** Your Name  

---

## 🎯 1. Project Overview

The OPD Help-Desk Chatbot is an AI-powered virtual assistant designed for a fictional healthcare facility named **Sunrise Multispeciality Hospital**.

The chatbot helps patients and visitors access basic hospital-related information without waiting for assistance from the front desk.

It uses prompt engineering and Google's Gemini API to understand user queries and provide structured responses in multiple languages.

### 🌟 Key Features

- 🕒 Provides OPD timings and consultation fee information.
- 🏥 Answers basic hospital-related queries.
- 💳 Provides general health insurance and TPA-related information.
- 🌐 Supports English, Hindi, and Punjabi.
- 🚫 Refuses to provide medical diagnoses or treatment advice.
- 🚨 Directs emergency-related queries to call **108**.
- 💬 Provides an interactive chat interface using Gradio.

---

## 🛠️ 2. Technologies Used

| Technology | Purpose |
|---|---|
| 🤖 Google Gemini API | AI-powered response generation |
| 🐍 Python | Running the chatbot |
| 📓 Google Colab | Development and execution environment |
| 💬 Gradio | Interactive chatbot interface |
| ✍️ Prompt Engineering | Defining chatbot behaviour and responses |
| 📚 NotebookLM | Reviewing and analysing prompt experiments |

---

## ⚙️ 3. How I Built It

The chatbot was developed through the following steps:

**Step 1 – System Prompt Development**

Created a system prompt defining the chatbot's role, hospital information, response format, and safety guidelines.

**Step 2 – Gemini API Integration**

Connected Google Gemini API through Google Colab to generate AI-powered responses.

**Step 3 – Gradio Interface**

Used Gradio to create an interactive chat window where users can enter questions and receive responses.

**Step 4 – Prompt Testing**

Tested different prompts using weak-versus-strong prompt comparisons to observe changes in chatbot performance.

**Step 5 – NotebookLM Analysis**

Uploaded the prompt testing session to NotebookLM to review the results and identify which prompts performed better.

---

## 🧠 4. System Prompt

The chatbot follows a structured system prompt that defines its responsibilities and limitations.

**Core instructions:**

- Act as a professional hospital OPD help-desk assistant.
- Answer questions using the provided Sunrise Multispeciality Hospital information.
- Communicate in English, Hindi, or Punjabi according to the user's language.
- Keep responses simple, polite, and easy to understand.
- Do not provide medical diagnoses, prescriptions, or treatment recommendations.
- For emergencies, instruct users to call 108 or visit the nearest emergency department.
- Do not invent hospital timings, fees, insurance policies, or other information.

**Final System Prompt:**  
[Paste your complete final system prompt here.]

---

## 📸 5. Chatbot Screenshots

### Hindi Response

![Hindi Answer](screenshots/day1-chatbot-hindi-answer.png)

*Example of the chatbot responding to a user query in Hindi.*

---

## 💡 6. Key Learnings

- System prompts help define the chatbot's behaviour, responsibilities, and limitations.
- Prompt engineering can be used to build useful healthcare assistance tools without developing a complex application from scratch.
- Multilingual support can improve accessibility for patients from different language backgrounds.
- Safety guardrails are essential when developing AI applications for healthcare environments.
- Testing and improving prompts can significantly influence the quality of chatbot responses.

---

## 📁 7. Project Structure

```text
📦 OPD-Help-Desk-Chatbot
│
├── 📄 README.md
│
├── 📓 Day1_Your_First_Hospital_Chatbot.ipynb
│
├── 📊 prompt_log_day1.csv
│
├── 📝 notebooklm_source_pack_day1.md
│
├── 📑 Day1_Lab_Report.docx
│
└── 📂 screenshots
    └── 🖼️ day1-chatbot-hindi-answer.png
```

### 📂 File Description

| File | Description |
|---|---|
| README.md | Project documentation |
| Day1_Your_First_Hospital_Chatbot.ipynb | Google Colab notebook containing chatbot implementation |
| prompt_log_day1.csv | Record of prompts tested during development |
| notebooklm_source_pack_day1.md | Prompt analysis material uploaded to NotebookLM |
| Day1_Lab_Report.docx | Detailed academic lab report |
| screenshots/ | Chatbot testing screenshots |

---

## 🎓 8. Skills Demonstrated

- ✍️ System Prompt Engineering
- 🛡️ AI Safety Guardrails
- 🌐 Multilingual Chatbot Development
- 💬 Gradio Interface Integration
- 🤖 Gemini API Integration
- 📊 A/B Prompt Testing
- 📚 NotebookLM-Based Analysis

**Course Learning Outcomes:** CLO01 – CLO03

---

## 🔐 9. AI Usage & Data Privacy

- Google Gemini API was used to generate chatbot responses.
- Sunrise Multispeciality Hospital is a fictional hospital created for academic purposes.
- No real patient information or confidential hospital records were used.
- Prompt testing, evaluation, and project conclusions are based on my own work.
- The chatbot is intended for informational assistance and not for clinical decision-making.

---

## 🚀 10. How to Run the Project

1. Open `Day1_Your_First_Hospital_Chatbot.ipynb` in Google Colab.
2. Add your Gemini API key securely when prompted.
3. Run the notebook cells in the correct order.
4. Wait for the Gradio interface to launch.
5. Open the generated Gradio link.
6. Start interacting with the OPD Help-Desk Chatbot.

**Note:** Never upload your actual API key to a public GitHub repository.

---

### 🌟 Academic Project

**MBA Healthcare Management | Chitkara Business School**

*Making hospital information more accessible through prompt engineering and artificial intelligence.*
