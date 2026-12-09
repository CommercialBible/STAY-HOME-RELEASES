# STAY HOME — শুধু ডাউনলোড (builds only)

এই রিপোজিটরিতে **কোনো সোর্স কোড নেই**। এখানে শুধু ইনস্টল করার ফাইলগুলো আছে — Android
ফোন আর Android TV-র APK। অ্যাপের কোড আলাদা, প্রাইভেট রিপোজিটরিতে থাকে; এখানে শুধু
বিল্ড-করা ফাইল রাখা হয় যাতে GitHub অ্যাকাউন্ট ছাড়াই যে কেউ ডাউনলোড করতে পারে।

> **This repository contains build artefacts only — no source code.** The source lives in a
> separate private repository. Nothing here can be used to rebuild or modify the app.

---

## ⬇️ কোন ফাইল নামাবেন

| আপনার ডিভাইস | ফাইল |
|---|---|
| Android ফোন / ট্যাবলেট (৬৪-বিট) — **এটাই বেশিরভাগ ফোন** | `STAY-HOME-Mobile-arm64-v8a.apk` |
| পুরনো Android ফোন (৩২-বিট) | `STAY-HOME-Mobile-armeabi-v7a.apk` |
| Android TV / TV Box / Google TV / Fire TV (৬৪-বিট) | `STAY-HOME-TV-arm64-v8a.apk` |
| পুরনো Android TV / TV Box (৩২-বিট) | `STAY-HOME-TV-armeabi-v7a.apk` |

নিশ্চিত না হলে **64-bit** ফাইলটা নামান। ফোনে TV-র APK কাজ করবে না, আর TV-তে ফোনের
APK চালালে রিমোট ঠিকভাবে কাজ করবে না — লেআউট দুটোতে আলাদা করে বানানো।

সবচেয়ে সহজ: [`bdix-stay-home.web.app/apk`](https://bdix-stay-home.web.app/apk) — এই পেজটা
আপনার ডিভাইস দেখে নিজেই ঠিক ফাইলটা দেয়।

### যাচাই করা (ঐচ্ছিক)

প্রতিটা বিল্ডের সাথে `SHA256SUMS.txt` থাকে। নামানোর পর মিলিয়ে দেখতে পারেন:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## 📥 ইনস্টল করার নিয়ম

**ফোনে:** ফাইলটা নামিয়ে খুলুন → **Install** চাপুন। "Unknown sources / অজানা উৎস" জিজ্ঞেস
করলে **Allow** দিন। Play Protect স্ক্যান চাইলে **Scan app** → তারপর **Install**। Play
Store-এর বাইরের অ্যাপে এটা স্বাভাবিক।

**Android TV-তে:** Play Store থেকে **Downloader** (by AFTVnews) ইনস্টল করুন → খুলে এই
ঠিকানা লিখুন `bdix-stay-home.web.app/apk` → আপনার TV-র ফাইলটা বেছে নিন → Install।

প্রথমবার খুললে ভাষা বেছে নিন, তারপর অ্যাপ নিজেই খুঁজে দেখবে আপনার ISP-তে কোন কোন BDIX
সার্ভার চলে।

---

### যা অ্যাপ করে না

* কোনো ভিডিও হোস্ট বা আপলোড করে না — সব ফাইল Hosting সার্ভারের, তাদেরই ব্যান্ডউইথে চলে
* কোনো অ্যাকাউন্ট ছাড়াই কাজ করে; লগইন শুধু সাবস্ক্রিপশন/ডিভাইস লিমিটের জন্য
* এখানে **অ্যাডমিন প্যানেলের APK নেই** — সেটা শুধু মালিকের নিজের ডিভাইসের জন্য, পাবলিক না

---

## ⚠️ দায়মুক্তি / Disclaimer

**এই অ্যাপটি একটি পাবলিক পোস্ট থেকে আসছে।**

* অ্যাপটি কোথাও বিক্রি হচ্ছে না, কোনো সাবস্ক্রিপশন বাধ্যতামূলক নয়।
* অ্যাপের ভেতরে কোনো ভিডিও, মুভি, সিরিজ বা চ্যানেল **হোস্ট করা নেই**। অ্যাপ শুধু আপনার
  নিজের ইন্টারনেটে পাওয়া পাবলিক সার্ভারের ঠিকানা দেখায় — ঠিক যেমন একটা ব্রাউজার করে।
* যে কনটেন্ট আপনি দেখছেন তার **দায়ভার সম্পূর্ণভাবে যে পোস্ট করেছে / যে সার্ভার চালায়
  তাদের**। কনটেন্টের মালিকানা, লাইসেন্স বা আইনি অধিকার সম্পর্কিত কোনো দাবির সাথে এই
  অ্যাপের তৈরি-কর্তা বা ডিস্ট্রিবিউটরের সম্পর্ক নেই।
* কোনো সার্ভারের কনটেন্ট আমরা নিয়ন্ত্রণ করি না, হোস্ট করি না, এবং তার জন্য দায়ী নই।
  কোনো সার্ভার সরিয়ে নিতে চাইলে সার্ভার-মালিককেই বলতে হবে — আমাদের নয়।
* কপিরাইট বা অন্য কোনো অধিকার নিয়ে আপত্তি থাকলে **সার্ভার-মালিকের** সাথে যোগাযোগ করুন;
  অ্যাপ শুধু ঠিকানা দেখায়, ফাইল রাখে না।

**আমরা যা করি:** শুধু **অ্যাপের সাপোর্ট** — অ্যাপ ইনস্টল না হলে, ক্র্যাশ করলে, চালু না
হলে, নতুন ভার্সনে সমস্যা হলে আমাদের জানাতে পারেন। কনটেন্ট নিয়ে (কোনো মুভি নেই, লিংক
ভাঙা, সার্ভার বন্ধ) অভিযোগ সার্ভার-মালিকের জায়গায় যাবে, আমাদের কাছে নয়।

> **English:** This app is distributed as-is, as found in a public post. It does not host,
> store, upload or stream any media itself — it only reads addresses of servers that are
> already publicly reachable on the viewer's own network, exactly as a web browser would. All
> content is served by those third-party servers, and **responsibility for that content rests
> with whoever posted it and whoever runs those servers**, not with the author or distributor
> of this app. We do not control, endorse or host any of it. Takedown requests must go to the
> server operator. **We provide support for the application only** — installation, crashes,
> playback of a file the app was given, and updates.

---

## 🔐 এই রিপোতে কী নেই

* সোর্স কোড নেই (আলাদা প্রাইভেট রিপোজিটরি)
* সাইনিং কী / keystore নেই
* Firebase কনফিগ, API key বা কোনো টোকেন নেই
* অ্যাডমিন প্যানেলের APK নেই — সেটা কখনো পাবলিক করা হয় না

APK-গুলো একই কী দিয়ে সাইন করা, তাই নতুন ভার্সন পুরনোটার উপরে ইনস্টল হবে — আগে আনইনস্টল
করতে হবে না। (একবারই ব্যতিক্রম: অন্য কারো বানানো STAY HOME থাকলে তার কী আলাদা, সেটা
আগে মুছতে হবে।)

---

## 📄 লাইসেন্স

অ্যাপের কোড AGPL-3.0। এখানে শুধু বিল্ড করা ফাইল আছে, কোড নেই — তাই এই রিপোতে লাইসেন্স
ফাইল নেই। কোড ও এর উৎসের তথ্য প্রাইভেট রিপোজিটরিতে রাখা আছে, যা AGPL অনুযায়ী যে কেউ
চাইলে পেতে পারেন।
