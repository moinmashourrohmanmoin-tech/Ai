---

## 🔑 .env ফাইল সেটআপ (সবচেয়ে জরুরি)

বট চালু করার আগে প্রজেক্ট ফোল্ডারে একটি `.env` ফাইল তৈরি করতে হবে এবং নিচের তথ্যগুলো নিজের দিয়ে পূরণ করতে হবে। 

টার্মিনালে টাইপ করুন:
`nano .env`

এবং নিচের টেমপ্লেটটি কপি করে আপনার নিজের আসল টোকেন বসান:

```env
BOT_TOKEN=আপনার_টেলিগ্রাম_বট_টোকেন_এখানে_বসান
GEMINI_API_KEY=আপনার_জেমিনি_এপিআই_কি
FIREBASE_AUTH_TOKEN=আপনার_ফায়ারবেস_অথ_টোকেন
CHANNEL_USERNAME=@আপনার_চ্যানেল_ইউজারনেম
CHANNEL_URL=https://t.me/আপনার_চ্যানেল_লিংক
SUPER_ADMIN_ID=আপনার_টেলিগ্রাম_আইডি
OWNER_USERNAME=@আপনার_ইউজারনেম
FIREBASE_RTDB_URL=https://আপনার_প্রজেক্ট_আইডি.firebaseio.com# MXMOINFF AI ATO BET (Wingo 30S)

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
