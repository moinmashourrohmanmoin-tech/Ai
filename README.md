# MXMOINFF AI ATO BET (Wingo 30S)

এটি একটি শক্তিশালী এবং ডাইনামিক Python ভিত্তিক অটো-বেটিং বট, যা WinGo 30S গেমের জন্য তৈরি। এটি ৩টি ভিন্ন API ব্যবহার করে সিগন্যাল অ্যানালাইসিস করে এবং স্বয়ংক্রিয়ভাবে বেট নেয়।

---

## ⚙️ নতুন ফোনে (Termux) বট চালানোর সম্পূর্ণ নিয়ম

যেকোনো নতুন ফোনে বা নতুন Termux-এ এই বটটি চালাতে চাইলে নিচের কমান্ডগুলো ধাপে ধাপে চালান:

### ধাপ ১: প্যাকেজ আপডেট এবং ইনস্টল
pkg update && pkg upgrade -y
pkg install python git firefox geckodriver -y
pip install pyTelegramBotAPI requests urllib3 psutil seleniumbase selenium

### ধাপ ২: GitHub থেকে কোড নামান (Clone)
cd ~
git clone https://github.com/moinmashourrohmanmoin-tech/Ai.git
cd Ai

### ধাপ ৩: নতুন বট টোকেন সেটআপ (.env তৈরি)
প্রজেক্ট ফোল্ডারে .env ফাইল তৈরি করুন:
nano .env

এখন নিচের তথ্যগুলো কপি করে আপনার নিজের আসল টোকেন বসান:
BOT_TOKEN=আপনার_নতুন_বটের_টোকেন_এখানে_বসান
GEMINI_API_KEY=আপনার_জেমিনি_এপিআই_কি
FIREBASE_AUTH_TOKEN=আপনার_ফায়ারবেস_অথ_টোকেন
CHANNEL_USERNAME=@আপনার_চ্যানেল_ইউজারনেম
CHANNEL_URL=https://t.me/আপনার_চ্যানেল_লিংক
SUPER_ADMIN_ID=আপনার_টেলিগ্রাম_আইডি
OWNER_USERNAME=@আপনার_ইউজারনেম
FIREBASE_RTDB_URL=https://আপনার_প্রজেক্ট_আইডি.firebaseio.com

(সেভ করতে: Ctrl+O -> Enter -> Ctrl+X চাপুন)

### ধাপ ৪: বট চালু করুন
set -a; source .env; set +a
python run_bot.py

---

## 📂 ফাইল স্ট্রাকচার
- ab.py: সেন্ট্রাল ম্যানেজার নোড (Telegram বট এবং অ্যাডমিন প্যানেল)।
- abc.py: ডাইনামিক ওয়ার্কার নোড (ব্রাউজার অটোমেশন এবং ট্রেডিং ইঞ্জিন)।
- run_bot.py: এক কমান্ডে সব প্রসেস চালু করার স্ক্রিপ্ট।
- wingo_panel_dragon_api.py: প্যানেল API।

## 🧠 সিগন্যাল লজিক (৩টি API)
এই বটটি নিচের ৩টি API-এর ভোটের ভিত্তিতে বেট নেয়:
1. PID API: প্রথম সিগন্যাল।
2. APIPID API: দ্বিতীয় সিগন্যাল।
3. DARK KILLER API: তৃতীয় সিগন্যাল (টাইব্রেকার)।

নিয়ম:
- PID এবং APIPID একমত হলে -> সেই দিকে বেট।
- PID এবং APIPID আলাদা হলে -> DARK KILLER এর সিগন্যালে বেট।
- পিরিয়ড না মিললে -> বট অপেক্ষা করবে (ভুল সিগন্যালে বেট নেবে না)।

## ⚠️ সতর্কতা
এই বটটি শুধুমাত্র শিক্ষামূলক উদ্দেশ্যে তৈরি। জুয়া খেলা অনেক দেশে অবৈধ এবং আর্থিক ক্ষতির কারণ হতে পারে। এটি ব্যবহারের সম্পূর্ণ দায়ভার ব্যবহারকারীর।
