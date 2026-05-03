# BRO Chatbot (Telegram AI Bot)

BRO Chatbot is a simple Telegram-based AI assistant built using Python.
It connects with an AI model (Gemini/OpenAI) to respond to user messages in real-time.

The project is designed to be beginner-friendly while still showing how real-world AI bots are built and deployed.


---
## Features

* Telegram bot integration
* AI-powered responses
* Command handling (/help, /start)
* Easy API key configuration
* Lightweight and simple structure

---

## Tech Stack

* Python
* Telegram Bot API
* Gemini API / OpenAI API
* dotenv (for environment variables)

---

## Project Structure

```
BRO-Chatbot/
│
├── bot.py            # Main bot logic
├── .env              # API keys (not pushed to GitHub)
├── requirements.txt  # Dependencies
└── README.md         # Project documentation
```

---

## Setup Instructions

### 1. Clone the Repository

```
git clone https://github.com/your-username/bro-chatbot.git
cd bro-chatbot
```

---

### 2. Install Dependencies

```
pip install -r requirements.txt
```

---

### 3. Create .env File

Create a `.env` file in the root folder and add:

```
GEMINI_API_KEY=your_api_key_here
TELEGRAM_BOT_TOKEN=your_telegram_token_here
```

---

### 4. Run the Bot

```
python bot.py
```

---

## Commands

* `/start` → Starts the bot
* `/help` → Shows available commands

---

## Common Issues

### API Billing Error

If you see:
"API provider returned a billing error"

It means:

* Your API key has no credits
* Billing is not enabled

Solution:

* Generate a new API key
* Enable billing in provider dashboard

---

### Bot Not Responding

* Check if token is correct
* Make sure the bot is running
* Restart the script after changes

---

## Notes

* Do not upload `.env` file to GitHub
* Keep your API keys private
* Always restart the bot after changing keys

---

## Future Improvements

* Add chat history
* Add voice input
* Add file upload support
* Deploy to cloud (Render / Railway / VPS)

---

## Author

Prashanth
BCA Student | Aspiring Data Scientist & Developer

---

## License

This project is for educational purposes.
