# 🤖 AI Personal Assistant

A simple AI-powered web app built with Python, Flask, and OpenAI.

It helps you with two things:
1. Ask any question and get an AI answer
2. Paste an email and get a short summary in 2-3 sentences

## ✨ Features

- **Ask Anything** - Chat with a helpful personal assistant
- **Email Summarizer** - Summarize long emails in 2-3 sentences
- Clean and simple web interface
- Loading indicator while AI is thinking

## 🛠️ Tech Used

- Python
- Flask
- OpenAI API (gpt-5)
- HTML, CSS, JavaScript
- python-dotenv

## 📁 Project Structure

AIAssistant/
├── main.py              # Flask app - /ask and /summarize routes
├── templates/
│   └── index.html       # Main web page
├── static/
│   └── style.css        # Styling
├── requirements.txt     # Python packages
└── .env                 # Your API key (not uploaded to GitHub)

## 🚀 How to Run

1. Clone the repo
   git clone https://github.com/AratiLikitha/AIAssistant.git
   cd AIAssistant

2. Install requirements
   pip install -r requirements.txt

3. Create a .env file
   OPENAI_API_KEY=your_api_key_here

4. Run the app
   python main.py

5. Open in a browser:
   http://127.0.0.1:5000

## 🔒 Note

My .env file with your API key is NOT uploaded to GitHub. It is in .gitignore for safety.

## 👩‍💻 Made By
Arati Likitha
