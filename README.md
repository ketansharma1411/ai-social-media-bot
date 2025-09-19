# AI Social Media Bot (n8n Workflow)

This repository contains an **AI-powered social media automation workflow** built with [n8n](https://n8n.io).  
It automatically generates captions and hashtags for new product images, sends them for **Telegram approval**, and posts approved content to **Twitter**.  

---

## 🚀 Features
- 📂 **Google Drive Trigger** → Start when a new file is uploaded  
- 🤖 **AI Captioning & Hashtags** → Powered by Gemini  
- 💬 **Telegram Approval Flow** → Approve, regenerate, or discard content  
- 🐦 **Auto-Tweeting** → Post approved content to Twitter  
- 🔄 **Regeneration Loop** → Request new captions/hashtags if needed  
- ❌ **Discard Option** → End the flow gracefully with Telegram confirmation  

---

## 🛠️ How It Works
1. A new file in a Google Drive folder triggers the workflow.  
2. The file is analyzed to extract product details.  
3. Gemini generates a caption and 5 hashtags.  
4. Telegram sends the image + text for approval.  
   - ✅ **Approve** → Post to Twitter + send confirmation on Telegram  
   - 🔄 **Regenerate** → Gemini generates a new version  
   - ❌ **Discard** → Send discard message and end workflow  

---

## 📦 Requirements
- Google Drive account  
- Gemini API credentials (for AI captions & hashtags)  
- Telegram bot (for approvals & confirmations)  
- Twitter Developer Account & API credentials  

---

## 🔧 Customization
- Swap **Google Drive** with Dropbox, Notion, or Airtable.  
- Post to **multiple platforms** (LinkedIn, Instagram, Twitter).  
- Add **multi-user approval flows** in Telegram.  

---

## 📸 Workflow Preview
![Workflow Preview](https://drive.google.com/uc?export=view&id=1NddqndvVGTjjdBhmbphOrHYxJMQQPuxv)


---

## 📜 License
MIT License © 2025  
