# MXMOINFF AI ATO BET (Wingo 30S)

এটি একটি শক্তিশালী এবং ডাইনামিক Python ভিত্তিক অটো-বেটিং বট, যা WinGo 30S গেমের জন্য তৈরি। এটি ৩টি ভিন্ন API ব্যবহার করে সিগন্যাল অ্যানালাইসিস করে এবং স্বয়ংক্রিয়ভাবে বেট নেয়।

## 📂 ফাইল স্ট্রাকচার
- `ab.py`: সেন্ট্রাল ম্যানেজার নোড (Telegram বট এবং অ্যাডমিন প্যানেল)।
- `abc.py`: ডাইনামিক ওয়ার্কার নোড (ব্রাউজার অটোমেশন এবং ট্রেডিং ইঞ্জিন)।
- `run_bot.py`: এক কমান্ডে সব প্রসেস চালু করার স্ক্রিপ্ট।
- `wingo_panel_dragon_api.py`: প্যানেল API।

## ⚙️ যেকোনো ডিভাইসে (Termux/Linux) ইনস্টল করার নিয়ম

যেকোনো নতুন ডিভাইসে এই বট চালাতে চাইলে নিচের ধাপগুলো অনুসরণ করুন:

### ১. প্রয়োজনীয় প্যাকেজ ইনস্টল করুন
```bash
pkg update && pkg upgrade
pkg install python firefox geckodriver git
pip install pyTelegramBotAPI requests urllib3 psutil seleniumbase selenium
