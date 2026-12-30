# scaling-happiness
import os  BOT_TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")  if not BOT_TOKEN:     raise ValueError("Missing Telegram Bot Token")
