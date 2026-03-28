# GitHub Outreach Automation (n8n)
<img width="1536" height="1024" alt="ChatGPT Image Mar 28, 2026, 06_45_38 PM (2)" src="https://github.com/user-attachments/assets/ebbc49d1-63eb-4d34-8750-b6bfa7ebcd35" />



## 🚀 Overview
This project automates fetching GitHub users, filtering relevant profiles, and sending personalized outreach messages to Discord.
demo video:https://drive.google.com/file/d/1_l3rwGW0xY42nSZBYAaGlhCz4uu8g5oX/view?usp=drive_link


## ⚙️ Workflow Steps
- Schedule trigger starts workflow
- Fetch GitHub users via API
- Process users in loop
- Fetch detailed user data
- Filter valid profiles (followers & repos)
- Generate personalized outreach message
- Send message to Discord

## 🧠 Message Strategy
Currently uses a template-based message due to free API limitations.  
The workflow is designed to integrate AI (GPT/Gemini) in the future.

## 📹 Demo
(Add your Google Drive recording link here)

## 📂 Files
- workflow.json → n8n workflow export

## 🛠 Tech Stack
- n8n
- GitHub API
- Discord Webhooks
