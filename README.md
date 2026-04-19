AI Text Summarization API (n8n + OpenAI)

🚀 Overview

This project is a simple AI-powered API built using n8n and OpenAI.

It receives text input via a webhook and returns a summarized version along with key information.

⚙️ How it works

1. Receives input via webhook (POST request)
2. Sends the text to OpenAI
3. Generates a concise summary
4. Returns structured JSON response

📥 Input


curl -X POST http://localhost:5678/webhook-test/summarize \
-H "Content-Type: application/json" \
-d '{"text":"AI tools help automate tasks and improve productivity"}'



📤 Output

{
  "summary": "AI tools automate tasks and improve productivity."
}



🛠️ Tech Stack

* n8n (workflow automation)
* OpenAI API
* JavaScript (Code node)
* Webhooks

💡 Use Cases

* Text summarization
* Content processing
* AI-powered APIs
* Automation workflows

📸 Screenshot

(Add your workflow screenshot here)

📌 Notes

* Built using n8n workflows
* Uses OpenAI for summarization
* Returns clean JSON response
    
