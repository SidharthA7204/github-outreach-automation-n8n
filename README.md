# GitHub Outreach Automation (n8n)

## 🚀 Overview
This project automates fetching GitHub users, filtering relevant profiles, and sending personalized outreach messages to Discord.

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
