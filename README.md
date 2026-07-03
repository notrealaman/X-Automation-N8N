# 🚀 X Automation for Post

## 📘 Overview
**X Automation for Post** is an automated workflow built with **n8n** to streamline posting on **X (formerly Twitter)**.  
It allows you to schedule posts, manage captions dynamically, and upload media files automatically through the official X API — minimizing manual work for creators and brands.

---

## 🎯 Objectives
- Automate the process of posting tweets on X.  
- Maintain a consistent and professional posting schedule.  
- Reduce manual effort and save time.  
- Optionally integrate with AI tools for smart caption generation.

---

## ⚙️ Key Features
- **Automated Scheduling:** Set post times in advance and publish automatically.  
- **Dynamic Captions:** Fetch captions from sources like Google Sheets, Notion, or APIs.  
- **Media Uploads:** Supports images, GIFs, and videos via X API.  
- **Error Handling:** Built-in checks to prevent failed or duplicate posts.  
- **AI Caption Integration (Optional):** Use GPT or Gemini for automated content creation.

---

## 🧰 Tech Stack
| Component | Description |
|------------|-------------|
| **Workflow Engine** | n8n |
| **API Used** | X API (Twitter API v2) |
| **Data Format** | JSON |
| **Integrations** | Webhooks, AI Tools (optional) |

---

## 🔌 Optional Xquik Node
Add Xquik when you want one X/Twitter API source for content research or
posting, while keeping this workflow's existing schedule, captions, media, and
notifications.

### Source Context Before Posting
Place an HTTP Request node before the caption-formatting step:

| Field | Value |
|-------|-------|
| **Method** | `GET` |
| **URL** | `https://xquik.com/api/v1/x/tweets/search` |
| **Header** | `X-API-Key: {{$env.XQUIK_API_KEY}}` |
| **Query `q`** | `{{$json.captionTopic || $json.caption || $json.keyword}}` |
| **Query `limit`** | `10` |

Use the returned tweet text, author, URL, and date as source material for the
caption node. Store `XQUIK_API_KEY` in n8n credentials or environment variables,
not inside the workflow JSON.

### Optional Post Node
If you want Xquik to handle the final X post, add a reviewed HTTP Request node
after media and caption validation:

```json
{
  "method": "POST",
  "url": "https://xquik.com/api/v1/x/tweets",
  "headers": {
    "X-API-Key": "{{$env.XQUIK_API_KEY}}"
  },
  "body": {
    "account": "@your_account",
    "text": "{{$json.caption}}"
  }
}
```

Keep a manual approval or test-account gate before this node so generated posts
are reviewed before publishing.

---

## 💡 Use Case
This workflow is ideal for **social media agencies**, **content creators**, and **brands** who want to automate X posting.  
It ensures consistent, high-quality output with zero manual intervention — perfect for maintaining daily or weekly content calendars.

---

## 🪜 Workflow Steps
1. Trigger the workflow manually or on schedule.  
2. Fetch post content and media from your source (Google Sheet, Notion, or database).  
3. Format caption and media URL.  
4. Send data to X API for posting.  
5. Log post status and send success/failure notification.

---

## 🧩 Example n8n Nodes
- **Trigger Node:** Cron or Manual  
- **HTTP Request Node:** X API POST endpoint  
- **Set Node:** To format tweet text and image URL  
- **Function Node:** (Optional) Generate caption using GPT  
- **Telegram/Email Node:** Send success notification  

---

## 📈 Future Enhancements
- Add analytics tracking (likes, retweets, engagement).  
- Enable multi-account posting.  
- Add auto-reply to comments or mentions.

---

## 👨‍💻 Author
**Aman Prajapati**  
Built as part of a personal automation suite using n8n.  
