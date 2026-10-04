# 📘 SmartRX Master Product Specification & Architecture Blueprint
### সম্পূর্ণ প্রজেক্ট আর্কিটেকচার, ৯২টি স্ক্রিন স্পেসিফিকেশন ও বিজনেস লজিক ম্যানুয়াল

> **প্রজেক্টের নাম:** SmartRX (Mobile Digital Health Companion)  
> **ক্লাইন্ট / অর্গানাইজেশন:** Divergent  
> **প্রোটোটাইপ সোর্স:** `SmartRX App (shareable) v04.html`  
> **রিলিজ ভার্সন:** v2.1.0 (Build 214)  
> **টার্গেট মার্কেট:** বাংলাদেশ (রোগী, পরিবার এবং স্বাস্থ্যসেবা গ্রহীতা)  
> **ভাষা সাপোর্ট:** দ্বিভাষিক (English ও বাংলা - সম্পূর্ণ টগলযোগ্য)  
> **ডকুমেন্টেশন লেভেল:** Comprehensive Master Technical & Functional Specification

---

## 📑 সূচিপত্র (Table of Contents)
1. [প্রজেক্টের দর্শন ও ব্যবসায়িক প্রেক্ষাপট (Vision, Mission & Market Context)](#1-প্রজেক্টের-দর্শন-ও-ব্যবসায়িক-প্রেক্ষাপট)
2. [কোর আর্কিটেকচার ও ৭টি প্রধান মডিউল (System Modules Overview)](#2-কোর-আর্কিটেকচার-ও-৭টি-প্রধান-মডিউল)
3. [ইউজার পারসোনা ও এন্ড-টু-এন্ড জার্নি (User Personas & Customer Journeys)](#3-ইউজার-পারসোনা-ও-এন্ড-টু-এন্ড-জার্নি)
4. [প্রেসক্রিপশন এনালাইসিস ইঞ্জিন: ৮টি স্ট্রাকচার্ড সেকশন](#4-প্রেসক্রিপশন-এনালাইসিস-ইঞ্জিন-৮টি-স্ট্রাকচার্ড-সেকশন)
5. [স্মার্ট প্রাইস ইঞ্জিন ও ড্রাগ কম্প্যারিজন সিস্টেম](#5-স্মার্ট-প্রাইস-ইঞ্জিন-ও-ড্রাগ-কম্প্যারিজন-সিস্টেম)
6. [ডায়াগনস্টিক সেন্টার কম্প্যারিজন ও ভেরিফাইড মডেল](#6-ডায়াগনস্টিক-সেন্টার-কম্প্যারিজন-ও-ভেরিফাইড-মডেল)
7. [হেলথ লিটারেসি ও ডিগ্রি ডিকোডার একাডেমি](#7-হেলথ-লিটারেসি-ও-ডিগ্রি-ডিকোডার-একাডেমি)
8. [পারিবারিক হেলথ হাব ও ভাইটালস ট্র্যাকিং আর্কিটেকচার](#8-পারিবারিক-হেলথ-হাব-ও-ভাইটালস-ট্র্যাকিং-আর্কিটেকচার)
9. [মেডিকেল খরচ ট্র্যাকিং ও কস্ট ক্যাটেগরি](#9-মেডিকেল-খরচ-ট্র্যাকিং-ও-কস্ট-ক্যাটেগরি)
10. [গ্যামিফিকেশন, রিওয়ার্ড পয়েন্টস ও bKash ক্যাশআউট মডেল](#10-গ্যামিফিকেশন-রিওয়ার্ড-পয়েন্টস-ও-bkash-ক্যাশআউট-মডেল)
11. [পূর্ণাঙ্গ ৯২টি স্ক্রিনের বিশদ ফাংশনাল স্পেসিফিকেশন (Full 92-Screen Catalog)](#11-পূর্ণাঙ্গ-৯২টি-স্ক্রিনের-বিশদ-ফাংশনাল-স্পেসিফিকেশন)
12. [ডাটাবেজ স্কিমা ও ডাটা মডেলিং (Data Models & TypeScript Interfaces)](#12-ডাটাবেজ-স্কিমা-ও-ডাটা-মডেলিং)
13. [নিরাপত্তা, প্রাইভেসি ও কমপ্লায়েন্স নীতি](#13-নিরাপত্তা-প্রাইভেসি-ও-কমপ্লায়েন্স-নীতি)
14. [ভবিষ্যৎ রোডম্যাপ (Phase 2 Backlog)](#14-ভবিষ্যৎ-রোডম্যাপ-phase-2-backlog)

---

## 1. প্রজেক্টের দর্শন ও ব্যবসায়িক প্রেক্ষাপট

### ১.১ প্রেক্ষাপট ও সমস্যা (The Problem Landscape)
বাংলাদেশের স্বাস্থ্যসেবা ব্যবস্থায় বেশিরভাগ তথ্য এখনও কাগজে বন্দি। একজন রোগী যখন ডাক্তারের চেম্বারে যান, তখন নিম্নলিখিত বড় বাধাগুলোর সৃষ্টি হয়:
- **প্রেসক্রিপশন হারিয়ে ফেলা বা নষ্ট হওয়া:** রোগীরা বিভিন্ন পলিথিন বা ফাইলে প্রেসক্রিপশন রাখেন, যা ভিজিটের কয়েক মাস পর খুঁজে পাওয়া যায় না। এর ফলে ফলো-আপ চিকিৎসার সময় ডাক্তার আগের ওষুধের হিস্ট্রি জানতে পারেন না।
- **ডাক্তারের হাতের লেখা না বোঝা:** প্রচলিত প্রেসক্রিপশনের ভাষা ও হাতের লেখা সাধারণ মানুষের জন্য পাঠোদ্ধার করা প্রায় অসম্ভব। ফলে রোগীরা জানেন না কোন রোগটি তাদের হয়েছে, কোন ওষুধটি কী কাজ করে এবং কেন নির্দিষ্ট টেস্টগুলো দেওয়া হয়েছে।
- **ওষুধের অস্বাভাবিক দামের বৈষম্য:** বাংলাদেশে একই জেনেরিক উপাদানের ওষুধ বিভিন্ন ফার্মাসিউটিক্যাল কোম্পানি বিভিন্ন দামে বিক্রি করে। সাধারণ রোগীরা জানেন না যে বাজারে স্কয়ার, বেক্সিমকো, ইনসেপ্টা, রেনাটার মতো স্বনামধন্য কোম্পানির একই কার্যক্ষমতাসম্পন্ন ওষুধ অনেক কম মূল্যে বিদ্যমান।
- **ডায়াগনস্টিক টেস্টের অতিরিক্ত খরচ:** ল্যাব টেস্টের মূল্যের কোনো কেন্দ্রীয় স্বচ্ছ তালিকা না থাকায় রোগীরা বাধ্য হয়ে যেকোনো ল্যাবে অতিরিক্ত খরচে টেস্ট করান।
- **স্বাস্থ্য জ্ঞানের অভাব (Low Health Literacy):** রোগীরা জানেন না ডাক্তারের নামের পাশে লেখা বিভিন্ন ডিগ্রির অর্থ কী (যেমন: MBBS, FCPS, MD, Diploma, MPH)। কোনটি স্পেশালিস্ট ডিগ্রি এবং কোনটি নন-ক্লিনিক্যাল—তা না জানায় সঠিক ডাক্তারের কাছে পৌঁছাতে বিভ্রান্তি তৈরি হয়।

### ১.২ সমাধান ও ভিশন (The SmartRX Solution)
**SmartRX** হলো একটি মোবাইল ডিজিটাল হেলথ কম্প্যানিয়ন (Mobile Digital Health Companion), যা সাধারণ রোগীর হাতে একটি আধুনিক ও শক্তিশালী স্বাস্থ্যসেবা টুলকিট তুলে দেয়। প্রেসক্রিপশনের একটি ছবি তোলার মাধ্যমে সিস্টেমটি:
1. কাগজের প্রেসক্রিপশনকে ৮টি সুনির্দিষ্ট ডিজিটাল সেকশনে রূপান্তর করে।
2. ওষুধের ব্র্যান্ডের বদলে সুলভ মূল্যের নির্ভরযোগ্য জেনেরিক বিকল্প খুঁজে দেয়।
3. বিভিন্ন অনুমোদিত ডায়াগনস্টিক সেন্টারের টেস্ট ফি তুলনা করে খরচের সাশ্রয় ঘটায়।
4. একটি অ্যাকাউন্টে পুরো পরিবারের স্বাস্থ্য রেকর্ড ও ভাইটালস (রক্তচাপ, সুগার ইত্যাদি) সংরক্ষণ করে।
5. ব্যবহারকারীদের সহজ বাংলায় স্বাস্থ্য সচেতনতামূলক পাঠ দেয়।
6. প্রেসক্রিপশন আপলোড করার বিনিময়ে রিওয়ার্ড পয়েন্ট দেয়, যা সরাসরি **bKash, Nagad, Rocket** অথবা **মোবাইল রিচার্জের** মাধ্যমে ক্যাশ-আউট করা যায়।

---

## 2. কোর আর্কিটেকচার ও ৭টি প্রধান মডিউল

SmartRX সিস্টেমটি মোট **৭টি কোর ফাংশনাল মডিউল** এবং **৯২টি সুনির্দিষ্ট স্ক্রিনে** বিভক্ত:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        SMARTRX PLATFORM HUB                            │
└────────────────────────────────────────────────────────────────────────┘
     │
     ├── 1. Onboarding & Authentication Module (19 Screens)
     │     └── স্প্ল্যাশ, ক্যারোজেল, স্মার্ট-লগইন (PIN/Google/Phone), গেস্ট মোড, ডেমো প্রিভিউ
     │
     ├── 2. Home & Shell Hub (9 Screens)
     │     └── কেয়ার মোড বনাম হেলথ লিটারেসি মোড, গ্লোবাল সার্চ, AI সার্চ, নোটিফিকেশন, মেনু
     │
     ├── 3. Prescription Upload & Edge-Detection Pipeline (9 Screens)
     │     └── লাইভ ক্যামেরা ফ্রেম, ক্রপ/এনহ্যান্স, মাল্টি-পেজ রিভিউ, আপলোড ট্র্যাকিং
     │
     ├── 4. Prescriptions Core & Intelligence Engine (31 Screens)
     │     └── ৮-সেকশন একর্ডিয়ন ভিউ, ড্রাগ কম্প্যারিজন, ল্যাব সেন্টার কম্প্যারিজন, FAQ, ডিগ্রি গাইড
     │
     ├── 5. Patients & Vitals Hub (8 Screens)
     │     └── মাল্টি-পেশেন্ট সুইচিং, ভাইটালস হিস্ট্রি (BP, Sugar, Pulse), অস্বাভাবিক রিডিং অ্যালার্ট
     │
     ├── 6. Spending & Rewards Ecosystem (7 Screens)
     │     └── আনুমানিক বনাম বাস্তব খরচ ট্র্যাকার, পয়েন্ট রিওয়ার্ডস, bKash/Nagad ক্যাশআউট, এয়ারটাইম রিচার্জ
     │
     └── 7. System & Settings Engine (9 Screens)
           └── অ্যাকাউন্ট ও সিকিউরিটি, স্টোরেজ, সাবস্ক্রিপশন, ভাষা প্রেফারেন্স, ফেজ ২ ব্যাকলগ
```

---

## 3. ইউজার পারসোনা ও এন্ড-টু-এন্ড জার্নি

### পারসোনা ১: শফিক সাহেব (৫৫ বছর, ক্রনিক রোগী)
- **অবস্থা:** গত ৮ বছর ধরে উচ্চ রক্তচাপ ও টাইপ-২ ডায়াবেটিসে ভুগছেন। প্রতি ৩ মাস পরপর ডাক্তার বদলান বা ফলোআপে যান।
- **সমস্যা:** আগের প্রেসক্রিপশন হারিয়ে ফেলেন; ডাক্তারকে বলতে পারেন না গত মাসে প্রেশার কত ছিল।
- **SmartRX জার্নি:** শফিক সাহেব তাঁর প্রেসক্রিপশন অ্যাপে স্ক্যান করেন। অ্যাপ তাঁর ডায়াবেটিস ও প্রেশারের রিডিং স্বয়ংক্রিয়ভাবে ভিজিট হিস্ট্রিতে রেকর্ড করে। তিনি বাসায় বসে নিয়মিত ব্লাড সুগার ইনপুট দেন, যা গ্রাফ আকারে চার্ট তৈরি করে। পরবর্তী ভিজিটে ডাক্তার এক ক্লিকেই তাঁর ৬ মাসের ট্রেন্ড দেখতে পান।

### পারসোনা ২: তানভীর (২৮ বছর, পরিবারের উপার্জনক্ষম কেয়ারগিভার)
- **অবস্থা:** বৃদ্ধ মা-বাবার ওষুধের মাসিক খরচ চালান। প্রতি মাসে ৭,০০০-৮,০০০ টাকা ওষুধে চলে যায়।
- **সমস্যা:** ওষুধের চড়া দাম বহন করা কঠিন হয়ে পড়ছে।
- **SmartRX জার্নি:** তানভীর প্রেসক্রিপশন আপলোড করে **Compare Drug** ফিচারে যান। অ্যাপ তাঁকে দেখায় যে একই উপাদানের জেনেরিক অন্য স্বনামধন্য কোম্পানির ওষুধ কিনলে তাঁর মাসিক খরচ ৩,২০০ টাকায় নেমে আসবে। তিনি "Show Total" টগল করে পুরো কোর্সের সাশ্রয় দেখতে পান এবং প্রতি আপলোডে পয়েন্ট অর্জন করে তা bKash-এ ক্যাশ-আউট করেন।

---

## 4. প্রেসক্রিপশন এনালাইসিস ইঞ্জিন: ৮টি স্ট্রাকচার্ড সেকশন

SmartRX যখন কোনো প্রেসক্রিপশনের ছবি পায়, তখন তা OCR ও ভেরিফিকেশন স্টেজের মাধ্যমে ৮টি সুনির্দিষ্ট কার্ড/একর্ডিয়নে বিন্যস্ত হয়:

| ক্র. | সেকশন নাম | কি-ফাংশনালিটি ও ডাটা ফিল্ডস |
|---|---|---|
| **১** | **Overview (ওভারভিউ)** | • রোগ নির্ণয় (Primary & Secondary Diagnosis)<br>• ওষুধের মোট সংখ্যা ও ল্যাব টেস্টের মোট সংখ্যা<br>• কস্ট ব্রেকডাউন কার্ড: ডাক্তার ফি, ওষুধ, ল্যাব টেস্ট, পরিবহন ও অন্যান্য খরচের অনুপাতিক বার গ্রাফ এবং মোট খরচ। |
| **২** | **Chief Complaint (মূল লক্ষণ)** | • রোগী যে প্রধান সমস্যাগুলো নিয়ে ডাক্তারের কাছে এসেছেন (যেমন: তীব্র মাথাব্যথা, মাথা ঘোরা, বুকে চাপ)।<br>• সমস্যার স্থায়িত্ব ও মাত্রা। |
| **৩** | **Patient History (রোগীর অতীত ইতিহাস)** | • পূর্ববর্তী দীর্ঘমেয়াদী অসুস্থতা (অ্যাজমা, হার্ট ডিজিজ, স্ট্রোক ইত্যাদি)।<br>• পূর্ববর্তী অপারেশনের ইতিহাস ও ড্রাগ অ্যালার্জি। |
| **৪** | **Doctor's Information (ডাক্তারের বিবরণ)** | • ডাক্তারের পূর্ণ নাম, ডিগ্রি ও স্পেশালাইজেশন।<br>• চেম্বারের অবস্থান, যোগাযোগের নম্বর ও রোগী রেটিং স্কোর। |
| **৫** | **Vitals (ভিজিট ভাইটালস)** | • ভিজিটের সময় রেকর্ডকৃত রক্তচাপ (BP: Systolic/Diastolic)।<br>• পালস রেট, বডি টেম্পারেচার, ওজন ও BMI। |
| **৬** | **Medicine (ওষুধের তালিকা)** | • প্রতিটি ওষুধের বাণিজ্যিক ব্র্যান্ড নাম ও জেনেরিক নাম।<br>• ডোজের নিয়ম (যেমন: ১+০+১, খাবারের পূর্বে/পরে)।<br>• মোট মেয়াদের দিনসংখ্যা, প্রতি পিস ও পাতার খুচরা মূল্য। |
| **৭** | **Investigation (ল্যাব টেস্টসমূহ)** | • প্রস্তাবিত ডায়াগনস্টিক পরীক্ষার তালিকা (যেমন: CBC, Serum Creatinine, ECG)।<br>• পরীক্ষার ক্লিনিক্যাল কারণ ও নির্দেশিত নিয়ম। |
| **৮** | **Health Advice (স্বাস্থ্যবিধি ও পরামর্শ)** | • খাবার সংক্রান্ত বিধিনিষেধ (লবণ কম খাওয়া, তৈলাক্ত খাবার বর্জন ইত্যাদি)।<br>• শরীরচর্চা, পর্যাপ্ত ঘুম ও ফলোআপের তারিখ। |

---

## 5. স্মার্ট প্রাইস ইঞ্জিন ও ড্রাগ কম্প্যারিজন সিস্টেম

### ৫.১ জেনেরিক অল্টারনেটিভ ম্যাচিং লজিক
বাংলাদেশে ফার্মাসিউটিক্যাল কোম্পানিগুলোর দামের বড় ফারাক থাকে। SmartRX-এর প্রাইস ইঞ্জিন প্রেসক্রাইবড ওষুধটির জেনেরিক মালিকানা (Generic Molecule & Strength) অনুযায়ী অন্যান্য সকল ব্র্যান্ডকে ফিল্টার করে।
- **র‍্যাংকিং অর্ডার:** সর্বনিম্ন মূল্য থেকে সর্বোচ্চ মূল্য (Lowest Unit Price First)।
- **কোম্পানি প্রোফাইল ইন্টিগ্রেশন:** প্রতিটি ওষুধের পাশে উৎপাদনকারী কোম্পানির নাম (Square, Incepta, Beximco, Renata, Healthcare ইত্যাদি) প্রদর্শিত হয়।
- **"Show Total" টগল:** দৈনিক খাওয়ার সংখ্যা × প্রেসক্রিপশনের দিনসংখ্যা গুণ করে পুরো কোর্সে কোন ব্র্যান্ড কিনলে ঠিক কত টাকা সাশ্রয় হবে তা তাৎক্ষণিক হিসাব করে দেয়।

### ৫.২ ক্রাউডসোর্সড প্যাক ইমেজ আপলোড
- ইউজারদের দিয়ে সঠিক ও আপডেটেড ওষুধের প্যাকেটের ছবি সংগ্রহ করার জন্য একটি ইনসেনটিভ রাখা হয়েছে:
  - নিজের ওষুধের প্যাকেটের ছবি আপলোড করলেই ব্যবহারকারী পেয়ে যান **+২০ রিওয়ার্ড পয়েন্ট**।
  - এর মাধ্যমে সিস্টেমের ওষুধ ডাটাবেজ স্বয়ংক্রিয়ভাবে সমৃদ্ধ হয়।

---

## 6. ডায়াগনস্টিক সেন্টার কম্প্যারিজন ও ভেরিফাইড মডেল

- **Pick-Only আর্কিটেকচার:** অনেক অ্যাপে ব্যবহারকারী ভুল টেস্ট ফি ইনপুট দেন। SmartRX-এ ইউজারদের কোনো টেস্টের নাম বা মূল্য ম্যানুয়ালি টাইপ করতে হয় না।
- **সেন্টার ডেটাবেজ:** দেশের শীর্ষস্থানীয় ডায়াগনস্টিক সেন্টারসমূহ (Popular, Ibn Sina, Labaid, Medinova, Square Hospital Labs, Evercare ইত্যাদি) সিস্টেমের ব্যাকএন্ডে অথেন্টিকেটেড।
- **টেস্ট বাস্কেট কম্প্যারিজন:** প্রেসক্রিপশনে যদি ৩টি টেস্ট থাকে (উদা: CBC + Serum Creatinine + USG of Whole Abdomen), তবে কোন সেন্টারে এই তিনটির প্যাকেজ মূল্য কত হবে তা পাশাপাশি কার্ড আকারে দেখানো হয়। ইউজার সরাসরি শাখা ও বুকিং ডিটেইলস দেখতে পারেন।

---

## 7. হেলথ লিটারেসি ও ডিগ্রি ডিকোডার একাডেমি

### ৭.১ ডিগ্রি ডিকোডার (Demystifying Medical Qualifications)
রোগীরা যাতে প্রতারিত না হন বা সঠিক বিশেষজ্ঞ নির্বাচন করতে পারেন:
- **MBBS:** প্রাথমিক মেডিকেল গ্র্যাজুয়েশন।
- **FCPS বনাম MD/MS:** FCPS হলো বাংলাদেশ কলেজ অব ফিজিশিয়ানস অ্যান্ড সার্জনস থেকে প্রাপ্ত স্পেশালিস্ট ফেলোশিপ; MD/MS হলো বিশ্ববিদ্যালয় ও রেসিডেন্সিয়াল ট্রেইনিং প্রাপ্ত পোস্ট-গ্র্যাজুয়েট বিশেষজ্ঞ ডিগ্রি।
- **Diploma (ডিপ্লোমা):** স্বল্পমেয়াদী বিশেষ প্রশিক্ষণ—এটি পূর্ণাঙ্গ স্পেশালিস্ট ডিগ্রির পূর্ববর্তী ধাপ।
- **MPH:** মাস্টার অব পাবলিক হেলথ—এটি জনস্বাস্থ্য ও গবেষণার ডিগ্রি, ক্লিনিক্যাল চিকিৎসার বিশেষজ্ঞ ডিগ্রি নয়।
- **নার্সিং ও ফিজিওথেরাপি স্পেশালিটি:** ফিজিওথেরাপিস্ট কখন দরকার (যেমন: স্ট্রোক রোগীর জন্য Neuro-Physiotherapist)।

### ৭.২ ক্রনিক ডিজিজ লার্নিং মডিউল
- **উচ্চ রক্তচাপ (Hypertension):** প্রেশারের রিডিং বোঝা, লবণ নিয়ন্ত্রণ, বিপদচিহ্ন এবং ৪টি ইন্টারঅ্যাক্টিভ লেসন।
- **ডায়াবেটিস (Diabetes Type 2):** HbA1c টেস্টের তাৎপর্য, খাবারের প্লেট পদ্ধতি, ডায়াবেটিক ফুটের যত্ন।
- **অ্যাজমা (Asthma):** সঠিক নিয়মে ইনহেলার গ্রহণ, ট্রিগার উপাদান পরিহার।

---

## 8. পারিবারিক হেলথ হাব ও ভাইটালস ট্র্যাকিং আর্কিটেকচার

- **মাল্টি-প্রোফাইল ডাটাবেজ:** একটি ইউজার অ্যাকাউন্টে একাধিক রোগীর প্রোফাইল (Self, Father, Mother, Spouse, Child, Friend)।
- **এক-ট্যাপ সুইচিং:** হেডার বার থেকে রোগীর নাম ট্যাপ করলেই পুরো অ্যাপের কনটেক্সট (প্রেসক্রিপশন, ভাইটালস, খরচ) তৎক্ষণাৎ পরিবর্তিত হয়।
- **অস্বাভাবিক ভাইটালস ফিল্টারিং (Plausibility Validation):**
  - সিস্টেমে কোনো অবাস্তব রিডিং ইনপুট দেওয়া হলে (যেমন: সিস্টোলিক প্রেশার ৩০০ বা ৩০, ব্লাড সুগার ৫০ ইত্যাদি) সিস্টেম সতর্কবার্তা দেয়: *"The entered value seems unusually out of range. Please recheck."*

---

## 9. মেডিকেল খরচ ট্র্যাকিং ও কস্ট ক্যাটেগরি

- **Probable vs Real Cost Model:**
  - *Probable Cost:* প্রেসক্রিপশনের ওষুধ ও টেস্টের বাজারদর অনুযায়ী সম্ভাব্য মোট খরচ।
  - *Real Cost:* রোগী বাস্তবে ওষুধের দোকান ও ল্যাবে কত টাকা পরিশোধ করেছেন।
- **ক্যাটেগরি স্প্লিট:**
  1. 👨‍⚕️ ডাক্তারের পরামর্শ ফি (Doctor Consultation)
  2. 💊 ওষুধের ক্রয়মূল্য (Medicines)
  3. 🧪 ল্যাবরেটরি ও ডায়াগনস্টিক ফি (Diagnostics / Investigations)
  4. 🚗 যাতায়াত ও পরিবহন (Ambulance / Transport)
  5. 🏷️ বিবিধ আনুষঙ্গিক খরচ (Others)

---

## 10. গ্যামিফিকেশন, রিওয়ার্ড পয়েন্টস ও bKash ক্যাশআউট মডেল

### ১০.১ পয়েন্ট অর্জন (Earning Actions)
| অ্যাকশন | অর্জিত পয়েন্ট | শর্তাবলী |
|---|---|---|
| নতুন প্রেসক্রিপশন আপলোড | **+২০০ পয়েন্ট** | বৈধ প্রেসক্রিপশন ভেরিফিকেশন সাপেক্ষে। |
| ওষুধের প্যাকের ছবি আপলোড | **+২০ পয়েন্ট** | পরিষ্কার ও ব্র্যান্ড নাম দৃশ্যমান ছবি। |
| বন্ধুকে রেফারেল (Invite) | **+৫০০ পয়েন্ট** | আমন্ত্রিত বন্ধু প্রথম প্রেসক্রিপশন সফলভাবে আপলোড করলে। |

### ১০.২ ক্যাশ-আউট চ্যানেল (Cash Out Channels)
- **মোবাইল ফিনান্সিয়াল সার্ভিসেস (MFS):** সরাসরি **bKash, Nagad, Rocket** অ্যাকাউন্টে সমমূল্যের বাংলাদেশি টাকায় (BDT) স্থানান্তর।
- **মোবাইল এয়ারটাইম রিচার্জ:** গ্রামীণফোন, বাংলালিংক, রবি, এয়ারটেল ও টেলিটক নম্বরে সরাসরি টকটাইম বা ডাটা রিচার্জ।
- **টায়ার সিস্টেম:**
  - 🥉 Bronze -> 🥈 Silver -> 🥇 Gold -> 💎 Platinum (উচ্চ টায়ারে ফ্রি হেলথ রিপোর্ট ও প্রায়োরিটি ভেরিফিকেশন)।

---

## 11. পূর্ণাঙ্গ ৯২টি স্ক্রিনের বিশদ ফাংশনাল স্পেসিফিকেশন

নিচে সিস্টেমের মোট ৯২টি স্ক্রিনের বিস্তারিত স্টেট, ফাংশন ও উদ্দেশ্য তুলে ধরা হলো:


### 📂 মডিউল: Onboarding & auth (19টি স্ক্রিন)

#### 🖥️ Splash (`splash`)
- **উদ্দেশ্য ও ভূমিকা:** App launch. Auto-advances to onboarding (new) or Home (session valid).
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `update-required`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • অ্যাপ লঞ্চ হওয়ার পর ভ্যালিড সেশন চেক করে স্বয়ংক্রিয়ভাবে Home অথবা Onboarding-এ নিয়ে যায়। আপডেট রিকোয়ার্ড হলে জোরপূর্বক আপডেট ডায়ালগ দেখায়।

#### 🖥️ Onboarding carousel (`onboard`)
- **উদ্দেশ্য ও ভূমিকা:** Five feature slides per meeting: archive, capture, SmartRX, price engine, health literacy — Skip goes to Guest home; the last slide advances into Login. Replayable from App settings.
- **সম্ভাব্য স্টেটসমূহ (States):** `1`, `2`, `3`, `4`, `5`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ৫টি স্লাইড বিশিষ্ট পরিচিতিমূলক ক্যারোজেল (আর্কাইভ, ক্যাপচার, স্মার্টআরএক্স, প্রাইস ইঞ্জিন, হেলথ লিটারেসি)। 'Skip' চাপলে Guest মোডে এবং শেষ স্লাইড অতিক্রম করলে Login স্ক্রিনে নিয়ে যায়।

#### 🖥️ Login (`login`)
- **উদ্দেশ্য ও ভূমিকা:** Login with PIN, Google, guest entry, and a Sign up link to Create SmartRX ID. Biometrics removed per meeting. Agree-all terms gate; guest mode entry.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `terms-required`, `error`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • পিন কোড দিয়ে লগইন, গুগল সাইন-ইন, গেস্ট মোডে প্রবেশ এবং নতুন আইডি তৈরির অপশন। ক্লায়েন্ট মিটিং অনুযায়ী বায়োমেট্রিক রিমুভ করা হয়েছে।

#### 🖥️ Google sign-in (`google`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 Google account chooser, permission consent, and the no-account / failed states.
- **সম্ভাব্য স্টেটসমূহ (States):** `choose`, `consent`, `no-account`, `error`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Google sign-in সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Login with PIN (`idlogin`)
- **উদ্দেশ্য ও ভূমিকা:** Primary login: SmartRX ID (phone or email) + 4-digit PIN, with Forgot PIN recovery and lockout after 5 attempts.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `wrong-pin`, `locked`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • SmartRX আইডি (১১-ডিজিটের ফোন নম্বর অথবা ইমেইল) এবং ৪-সংখ্যার পিন দিয়ে লগইন। ৫ বার ভুল পিন দিলে অ্যাকাউন্ট সাময়িক লক হয়ে যায়।

#### 🖥️ Reset your PIN (`forgotpin`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 recover PIN access: confirm the ID, verify by SMS code, set a new PIN.
- **সম্ভাব্য স্টেটসমূহ (States):** `verify`, `code`, `new-pin`, `done`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • পিন রিসেট করার নিরাপদ ৪-ধাপের ফ্লো: আইডি কনফার্ম -> এসএমএস ওটিপি ভেরিফিকেশন -> নতুন ৪-সংখ্যার পিন সেট -> সম্পন্ন।

#### 🖥️ Create SmartRX ID (`createid`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 register an ID with an email address or phone number.
- **সম্ভাব্য স্টেটসমূহ (States):** `phone`, `email`, `taken`, `sending`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Create SmartRX ID সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Set your PIN (`setpin`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 choose and confirm a 4-digit PIN for ID login.
- **সম্ভাব্য স্টেটসমূহ (States):** `empty`, `filled`, `mismatch`, `saving`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Set your PIN সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Enter phone number (`phone`)
- **উদ্দেশ্য ও ভূমিকা:** Validates 11-digit BD number before enabling send.
- **সম্ভাব্য স্টেটসমূহ (States):** `empty`, `filled`, `invalid`, `sending`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Enter phone number সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Verification code (`otp`)
- **উদ্দেশ্য ও ভূমিকা:** 6-digit code, resend timer, wrong/expired code states.
- **সম্ভাব্য স্টেটসমূহ (States):** `empty`, `filled`, `verifying`, `error`, `expired`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Verification code সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Enter your name (`name`)
- **উদ্দেশ্য ও ভূমিকা:** First-run profile. Completing it lands on first-time Home.
- **সম্ভাব্য স্টেটসমূহ (States):** `empty`, `filled`, `saving`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Enter your name সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Guest home (`guest`)
- **উদ্দেশ্য ও ভূমিকা:** Health Guide + medicine search only; gated actions raise the login sheet.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • লগইন ছাড়া গেস্টদের জন্য ড্রাইভ স্ক্রিন। শুধু হেলথ গাইড ও ওষুধ সার্চের সুবিধা পাওয়া যায়। কোনো সংরক্ষিত অ্যাকশনে চাপ দিলে Login Sheet পপআপ করে।

#### 🖥️ Policy summary (`summary`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 the \u201Cread the summary\u201D page: plain-language summary of each policy, monochrome.
- **সম্ভাব্য স্টেটসমূহ (States):** `terms`, `privacy`, `data`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Policy summary সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Terms summary (`terms`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 \u201CAgree to all\u201D with a plain-language summary of each policy.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Terms summary সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Replay feature tour (`replay`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 dedicated place to re-run the splash/feature tour.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Replay feature tour সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Login required sheet (`gate`)
- **উদ্দেশ্য ও ভূমিকা:** Raised by any gated action in guest mode.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Login required sheet সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Demo: All Prescriptions (`demorx`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 guest landing page: sample prescriptions shown read-only, with a login-required banner and gated actions.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Demo: All Prescriptions সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Demo: Health Data (`demohealth`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 guest landing page for Health Data with sample patient records, read-only.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Demo: Health Data সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Demo: Vitals (`demovitals`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 guest landing page for Vitals with sample readings and trend, read-only.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Demo: Vitals সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।


### 📂 মডিউল: Home & shell (9টি স্ক্রিন)

#### 🖥️ Home (`home`)
- **উদ্দেশ্য ও ভূমিকা:** Care / Health Literacy mode switch under the header. Care keeps search, quick tiles, offers, rewards and recent activity; Health Literacy shows the points-to-next-level strip, lesson rail (Continue, Topic, FAQ, Myth vs Fact, Challenge) and the Academic Content explainer. FAB opens Add RX. EN / \u09AC\u09BE\u0982 switch sits left of the bell: Home is fully bilingual; Prescriptions, Prescription details, Patients, Vitals, Notifications, Menu, Rewards and Spending have their headers and primary controls translated \u2014 deeper body copy is still English pending the Bangla content pass.
- **সম্ভাব্য স্টেটসমূহ (States):** `returning`, `first-time`, `loading`, `offline`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • প্রধান ড্যাশবোর্ড। দুটি মোডে টগলযোগ্য: Care Mode (সার্চ, সাম্প্রতিক প্রেসক্রিপশন, কুইক অ্যাকশন) এবং Health Literacy Mode (দৈনিক চ্যালেঞ্জ, লেসন ট্রেইল)। উপরে পেশেন্ট সুইচ পিল, নোটিফিকেশন বেল এবং EN/বাংলা ভাষা টগল।

#### 🖥️ Notifications (`notif`)
- **উদ্দেশ্য ও ভূমিকা:** Redesigned near-monochrome. Two alternatives: List (grouped by time, unread dot) and Grouped (by purpose, inline actions).
- **সম্ভাব্য স্টেটসমূহ (States):** `minimal`, `grouped`, `empty`, `loading`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Notifications সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Menu drawer (`menu`)
- **উদ্দেশ্য ও ভূমিকা:** Full navigation drawer with profile summary and logout.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Menu drawer সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Search medicines (`search`)
- **উদ্দেশ্য ও ভূমিকা:** Recent + suggestion chips, then result list.
- **সম্ভাব্য স্টেটসমূহ (States):** `idle`, `loading`, `results`, `no-results`, `offline`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Search medicines সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ AI search (`aisearch`)
- **উদ্দেশ্য ও ভূমিকা:** Natural-language health question with sourced answer.
- **সম্ভাব্য স্টেটসমূহ (States):** `idle`, `thinking`, `answer`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে AI search সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Health Insights (`insights`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 missing from Health Data; trends across vitals, cost and adherence.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `empty`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Health Insights সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Promotions (`promo`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 diagnostic / pharmacy / govt-health placements (revenue model).
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Promotions সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Rewards (logged out) (`rewardintro`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 explains the programme to guests before login.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Rewards (logged out) সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Invite & earn (`invite`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 enter the recipient\u2019s number (or pick a contact), agree to the referral terms, then send; point award on their first upload.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `invalid`, `terms`, `terms-required`, `sent`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Invite & earn সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।


### 📂 মডিউল: Upload prescription (9টি স্ক্রিন)

#### 🖥️ Add prescription sheet (`addrx`)
- **উদ্দেশ্য ও ভূমিকা:** Camera or gallery. Entry from FAB, Home tile and empty states.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • প্রেসক্রিপশন আপলোডের বটম শিট: লাইভ ক্যামেরা দিয়ে তোলা অথবা ফোন গ্যালারি থেকে সিলেক্ট করার বিকল্প।

#### 🖥️ Camera permission (`perm`)
- **উদ্দেশ্য ও ভূমিকা:** Pre-permission rationale and the blocked recovery path.
- **সম্ভাব্য স্টেটসমূহ (States):** `ask`, `denied`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Camera permission সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Capture (`capture`)
- **উদ্দেশ্য ও ভূমিকা:** Live guide frame with edge-detection hint.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `poor-light`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • লাইভ ক্যামেরা ভিউফাইন্ডার যাতে এজ-ডিটেকশন গাইড ফ্রেম থাকে। প্রেসক্রিপশনের বর্ডার ঠিকমতো ধরে ছবি তোলার নির্দেশ দেয়; কম আলো থাকলে লাইট ওয়ার্নিং প্রদর্শন করে।

#### 🖥️ Crop & enhance (`crop`)
- **উদ্দেশ্য ও ভূমিকা:** Rotate, auto-enhance, retake.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ছবি তোলার পর রোটেট (৯০ ডিগ্রি), অটো-কনট্রাস্ট এনহ্যান্সমেন্ট এবং ক্রপ অপশন যাতে লেখা সর্বোচ্চ স্পষ্ট হয়।

#### 🖥️ Images selected (`selected`)
- **উদ্দেশ্য ও ভূমিকা:** Existing screen; adds the 10-image limit warning and an authorization tick gating Save.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `limit`, `unauthorized`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • একাধিক পেজের প্রেসক্রিপশন রিভিউ (সর্বোচ্চ ১০টি ছবি অনুমোদিত)। বৈধ প্রেসক্রিপশনের টিকমার্ক দিয়ে কনফার্ম করার নিয়ম।

#### 🖥️ Uploading (`upload`)
- **উদ্দেশ্য ও ভূমিকা:** Per-file progress, cancel, retry.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `failed`, `no-network`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Uploading সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Saved successfully (`saved`)
- **উদ্দেশ্য ও ভূমিকা:** Success with points earned and next actions.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Saved successfully সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Confirm upload (`confirmrx`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 confirmation modal with declared processing time.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Confirm upload সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Unsupported file (`badformat`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 wrong format / oversized file modal.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Unsupported file সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।


### 📂 মডিউল: Prescriptions (31টি স্ক্রিন)

#### 🖥️ All prescriptions (`rxlist`)
- **উদ্দেশ্য ও ভূমিকা:** Tabs, period filter, sort, grouped by month.
- **সম্ভাব্য স্টেটসমূহ (States):** `all`, `pending`, `smartrx`, `rxonly`, `empty`, `loading`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে All prescriptions সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Prescription details (`rxdetail`)
- **উদ্দেশ্য ও ভূমিকা:** Accordion sections: overview → health advice.
- **সম্ভাব্য স্টেটসমূহ (States):** `in-review`, `completed`, `rx-only`, `sections`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ৮টি প্রধান একর্ডিয়ন সেকশন (Overview, Complaint, History, Doctor, Vitals, Medicine, Investigation, Advice)। বিস্তারিত ড্রাগ কম্প্যারিজন ও টেস্ট সেন্টারের লিঙ্ক।

#### 🖥️ Prescription actions (`rxactions`)
- **উদ্দেশ্য ও ভূমিকা:** Long-press / kebab sheet: share, download, re-analyse, delete.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Prescription actions সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Delete prescription (`rxdelete`)
- **উদ্দেশ্য ও ভূমিকা:** Destructive confirm with undo snackbar.
- **সম্ভাব্য স্টেটসমূহ (States):** `confirm`, `deleting`, `deleted`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Delete prescription সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Compare drug (`compare`)
- **উদ্দেশ্য ও ভূমিকা:** Alternatives sorted by price, with total toggle.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `loading`, `empty`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • প্রেসক্রাইবড ব্র্যান্ডের বিপরীতে কম মূল্যের জেনেরিক ড্রাগের তালিকা। প্রতি পিস ও পাতার দাম এবং 'Show Total' টগলে মোট কোর্সের সাশ্রয় ক্যালকুলেশন।

#### 🖥️ Select alternative (`pick`)
- **উদ্দেশ্য ও ভূমিকা:** Confirms swapping the prescribed brand for the chosen one.
- **সম্ভাব্য স্টেটসমূহ (States):** `confirm`, `saved`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Select alternative সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Diagnostic centres (`centres`)
- **উদ্দেশ্য ও ভূমিকা:** Per-test price comparison across centres.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `loading`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • প্রেসক্রিপশনের ল্যাব টেস্টগুলো বিভিন্ন অনুমোদিত ডায়াগনস্টিক সেন্টারে (Popular, Ibn Sina ইত্যাদি) করাতে কেমন খরচ হবে তার তুলনামূলক ভিউ।

#### 🖥️ Medicine FAQ (`medfaq`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 Bangla Q&A modal from the Medicine section: ingredients, other names, uses, dosing, side effects, precautions, interactions, missed dose, storage.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Medicine FAQ সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Investigation FAQ (`testfaq`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 accordion Q&A modal for a test, same pattern as Medicine FAQ. Placeholder Question 01\u201310 / Answer copy for the client to fill.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Investigation FAQ সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Add / change test center (`managecentres`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 pick-only flow: choose from backend-verified centers, tick which tests to compare, swap a picked center, suggest a missing one, remove confirm + undo. Users never enter center details or prices.
- **সম্ভাব্য স্টেটসমূহ (States):** `change`, `search`, `confirm-remove`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Add / change test center সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Medicine details (`medinfo`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 opened from a search result: hero card with name, generic and class chips, spec grid, then Compare price and FAQ actions.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Medicine details সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ FAQ hub: Medicine (`faqmed`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 medicine FAQ landing: search, topic chips, popular and browse-by-category list.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে FAQ hub: Medicine সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ FAQ hub: Investigation (`faqinv`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 test FAQ landing: search, abbreviation decoder, popular tests.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে FAQ hub: Investigation সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ FAQ hub: General Advice (`faqadv`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 everyday health guidance landing with search and topics.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে FAQ hub: General Advice সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ FAQ hub: Vitals (`faqvit`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 vital-sign FAQ landing: search, per-vital cards and normal ranges.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে FAQ hub: Vitals সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Chronic: Blood Pressure (`chrbp`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 hypertension learning module: numbers, warning signs, risk factors, daily five, 4 lessons.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Chronic: Blood Pressure সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Chronic: Diabetes (`chrdm`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 diabetes learning module: HbA1c, warning signs, plate method, foot care, 4 lessons.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Chronic: Diabetes সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Chronic: Asthma (`chras`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 asthma learning module: control targets, triggers, inhaler technique, action plan, 4 lessons.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Chronic: Asthma সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Doctor\u2019s Degrees (`acaddoc`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 academic page from Health Literacy: every medical degree explained, filter chips, expandable degree cards and general questions.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Doctor\u2019s Degrees সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Nursing degrees (`acadnurse`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 nursing qualifications, registration and scope of practice.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Nursing degrees সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Physiotherapy degrees (`acadphysio`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 physiotherapy degrees, specialities and when to see one.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Physiotherapy degrees সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Diagnosis experts (`acaddiag`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 pathologists, radiologists, microbiologists and lab technologists.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Diagnosis experts সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Pharmacy profiles (`pharmprof`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 ranked pharmacy directory with rating, branches, perks and profile links.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Pharmacy profiles সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Test centers (`testcenters`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 diagnostic centre directory with accreditation, branches, price range and booking.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Test centers সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ RX image viewer (`rxview`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 tap a prescription thumbnail to view / zoom / download the image.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `zoom`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে RX image viewer সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Starred medicines (`starredmed`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 saved comparisons and starred brands.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `empty`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Starred medicines সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Doctor profile (`docprof`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 profile, chamber and ratings from the Doctor section.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `ratings`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Doctor profile সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Pharmaceutical profile (`pharma`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 manufacturer profile from the Medicine section.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Pharmaceutical profile সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Diagnostic centre profile (`centreprof`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 branch, location and per-branch pricing.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Diagnostic centre profile সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Medical history (`history`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 visit timeline per doctor with vitals and reports.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Medical history সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Order medicine (`order`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 one-click order through a delivery partner.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `placed`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Order medicine সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।


### 📂 মডিউল: Patients & vitals (8টি স্ক্রিন)

#### 🖥️ All patients (`patients`)
- **উদ্দেশ্য ও ভূমিকা:** Family list with star filter and update-profile links.
- **সম্ভাব্য স্টেটসমূহ (States):** `all`, `starred`, `empty`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে All patients সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Patient hub (`patient`)
- **উদ্দেশ্য ও ভূমিকা:** Counters into prescriptions, labs, vitals, spending.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `all-patients`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Patient hub সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Switch patient (`switch`)
- **উদ্দেশ্য ও ভূমিকা:** Sheet with all-patients option.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `search-empty`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Switch patient সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Add / update profile (`profile`)
- **উদ্দেশ্য ও ভূমিকা:** Form with relation, DOB, sex, weight, blood group, BMI.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `saving`, `error`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Add / update profile সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Add new patient (`addpatient`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 create a patient profile, optionally as \u201CSelf\u201D.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Add new patient সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Patient vitals (`vitals`)
- **উদ্দেশ্য ও ভূমিকা:** Grouped by month, expandable readings.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `empty`, `loading`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • নির্বাচিত রোগীর মাসভিত্তিক ভাইটালস হিস্ট্রি (BP, Sugar, Pulse, Weight, BMI)। ট্রেন্ড অ্যানালাইসিস গ্রাফ।

#### 🖥️ Add vital (`addvital`)
- **উদ্দেশ্য ও ভূমিকা:** Type picker, value, date; warns on implausible values.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `out-of-range`, `saving`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • নতুন ভাইটাল রিডিং এন্ট্রি। অবাস্তব বা বিপজ্জনক মান ইনপুট দিলে সিস্টেম স্বয়ংক্রিয় সতর্কবার্তা দেখায়।

#### 🖥️ Advanced search (`vitsearch`)
- **উদ্দেশ্য ও ভূমিকা:** Date range, vital type, keywords.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `no-results`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Advanced search সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।


### 📂 মডিউল: Money & rewards (7টি স্ক্রিন)

#### 🖥️ Spending summary (`spend`)
- **উদ্দেশ্য ও ভূমিকা:** Probable vs real expenditure, category split, per-patient tagging on transactions.
- **সম্ভাব্য স্টেটসমূহ (States):** `summary`, `transactions`, `empty`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • আনুমানিক সম্ভাব্য খরচ বনাম বাস্তবে পরিশোধকৃত খরচের তুলনা। ডাক্তার, ওষুধ, ল্যাব ও যাতায়াতের খরচের ক্যাটাগরিভিত্তিক হিসাব।

#### 🖥️ Reward points (`reward`)
- **উদ্দেশ্য ও ভূমিকা:** Tier progress, earn actions, activity.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `first-time`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারীর মোট রিওয়ার্ড পয়েন্ট, পয়েন্টের নগদ মূল্য, টায়ার অগ্রগতি (Bronze to Platinum) এবং পয়েন্ট অর্জনের ইতিহাস।

#### 🖥️ Tier benefits (`tiers`)
- **উদ্দেশ্য ও ভূমিকা:** Locked / unlocked benefits per tier.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Tier benefits সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Convert & cash out (`convert`)
- **উদ্দেশ্য ও ভূমিকা:** Point conversion then payout.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `insufficient`, `processing`, `success`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • পয়েন্ট কনভার্ট করে bKash, Nagad বা Rocket অ্যাকাউন্টে টাকা উত্তোলনের নিরাপদ ইন্টারফেস।

#### 🖥️ Select payment method (`payout`)
- **উদ্দেশ্য ও ভূমিকা:** bKash / Rocket / Nagad modal.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Select payment method সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Point rankings (`ranks`)
- **উদ্দেশ্য ও ভূমিকা:** Leaderboard with your position pinned.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Point rankings সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Mobile recharge (`recharge`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 spend points on airtime as well as cash-out.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `done`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • রিওয়ার্ড পয়েন্ট ব্যবহার করে দেশের যেকোনো মোবাইল অপারেটরে সরাসরি টকটাইম বা এয়ারটাইম রিচার্জের ব্যবস্থা।


### 📂 মডিউল: Settings & system (9টি স্ক্রিন)

#### 🖥️ Settings (`settings`)
- **উদ্দেশ্য ও ভূমিকা:** Account, privacy, notifications, storage, danger zone.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Settings সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Password & security (`security`)
- **উদ্দেশ্য ও ভূমিকা:** Password, 2FA, biometrics, sessions.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `saved`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Password & security সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Storage (`storage`)
- **উদ্দেশ্য ও ভূমিকা:** Usage breakdown, backup, cache.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `full`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Storage সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Subscription (`sub`)
- **উদ্দেশ্য ও ভূমিকা:** Plan, benefits, billing history.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`, `cancel`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Subscription সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Log out (`logout`)
- **উদ্দেশ্য ও ভূমিকা:** Confirm sheet.
- **সম্ভাব্য স্টেটসমূহ (States):** `confirm`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে Log out সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ App settings (`appset`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 app-level preferences split from account settings.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে App settings সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ About SmartRX (`about`)
- **উদ্দেশ্য ও ভূমিকা:** NEW \u2014 version, licences, contact, policy links.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে About SmartRX সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

#### 🖥️ Phase 2 backlog (`backlog`)
- **উদ্দেশ্য ও ভূমিকা:** Documented, not designed: NID loan validation, appointments, blood-donor network.
- **সম্ভাব্য স্টেটসমূহ (States):** `normal`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ফেজ ২ ব্যাকলগ ফিচারসমূহ: NID ভিত্তিক হেলথ লোন, ডাক্তার অ্যাপয়েন্টমেন্ট বুকিং, ইমার্জেন্সি ব্লাড ডোনার নেটওয়ার্ক এবং মাল্টি-ভিজিট হিস্ট্রি লিঙ্কিং।

#### 🖥️ System states (`sys`)
- **উদ্দেশ্য ও ভূমিকা:** Global failure screens reachable from any request.
- **সম্ভাব্য স্টেটসমূহ (States):** `network`, `server`, `session`, `maintenance`
- **ইউজার অ্যাকশন ও ইন্টারঅ্যাকশন:**
  • ব্যবহারকারী এই স্ক্রিনের মাধ্যমে System states সংক্রান্ত তথ্য ব্রাউজ, ইনপুট বা কনফিগার করতে পারেন।

---

## 12. ডাটাবেজ স্কিমা ও ডাটা মডেলিং

সিস্টেমের ব্যাকএন্ড ও এপিআই আর্কিটেকচারের জন্য প্রস্তাবিত প্রধান ডাটা মডেলসমূহ (TypeScript Definitions):

```typescript
// ১. ইউজার অ্যাকাউন্ট মডেল
interface User {
  id: string;
  smartRxId: string; // 11-digit BD Phone or Email
  name: string;
  pinHash: string;
  rewardPoints: number;
  tier: 'BRONZE' | 'SILVER' | 'GOLD' | 'PLATINUM';
  preferredLanguage: 'en' | 'bn';
  patients: Patient[];
  createdAt: string;
}

// ২. রোগী প্রোফাইল মডেল
interface Patient {
  id: string;
  userId: string;
  fullName: string;
  relation: 'SELF' | 'FATHER' | 'MOTHER' | 'SPOUSE' | 'CHILD' | 'OTHER';
  gender: 'MALE' | 'FEMALE' | 'OTHER';
  dateOfBirth: string;
  bloodGroup: 'A+' | 'A-' | 'B+' | 'B-' | 'O+' | 'O-' | 'AB+' | 'AB-';
  heightCm: number;
  weightKg: number;
  isStarred: boolean;
}

// ৩. প্রেসক্রিপশন কোর মডেল
interface Prescription {
  id: string;
  patientId: string;
  doctorName: string;
  doctorDegrees: string[];
  chamberAddress?: string;
  visitDate: string;
  status: 'PENDING' | 'IN_REVIEW' | 'COMPLETED';
  images: string[];
  diagnosis: string[];
  chiefComplaints: string[];
  patientHistory: string[];
  vitals: {
    bloodPressure?: string;
    pulseRate?: number;
    bloodSugar?: string;
    weight?: number;
  };
  medicines: PrescribedMedicine[];
  investigations: PrescribedInvestigation[];
  healthAdvice: string[];
  estimatedCost: {
    doctorFee: number;
    medicineTotal: number;
    diagnosticTotal: number;
    transportFee: number;
    othersFee: number;
    total: number;
  };
}

// ৪. প্রেসক্রাইবড ওষুধ মডেল
interface PrescribedMedicine {
  id: string;
  brandName: string;
  genericName: string;
  manufacturer: string;
  strength: string; // e.g. "500 mg"
  dosageForm: 'TABLET' | 'CAPSULE' | 'SYRUP' | 'INJECTION' | 'DROPS';
  instruction: string; // e.g. "1 + 0 + 1 (খাওয়ার পর)"
  durationDays: number;
  unitPriceBdt: number;
  totalCourseCostBdt: number;
  hasCheaperGeneric: boolean;
}

// ৫. ল্যাব টেস্ট ও ডায়াগনস্টিক মডেল
interface PrescribedInvestigation {
  id: string;
  testName: string;
  clinicalIndication: string;
  preparationRequired?: string; // e.g. "12 hours fasting"
  averageCostBdt: number;
  diagnosticCenters: {
    centerName: string;
    branch: string;
    costBdt: number;
  }[];
}

// ৬. ভাইটাল রিডিং মডেল
interface VitalRecord {
  id: string;
  patientId: string;
  vitalType: 'BLOOD_PRESSURE' | 'BLOOD_SUGAR' | 'PULSE' | 'WEIGHT' | 'TEMPERATURE';
  value: {
    systolic?: number;
    diastolic?: number;
    sugarMmolL?: number;
    sugarContext?: 'FASTING' | 'AFTER_MEAL' | 'RANDOM';
    pulseBpm?: number;
    tempFahrenheit?: number;
  };
  recordedAt: string;
  isOutOfRangeWarning: boolean;
}

// ৭. রিওয়ার্ড ও ট্রানজ্যাকশন মডেল
interface RewardTransaction {
  id: string;
  userId: string;
  type: 'EARN_UPLOAD' | 'EARN_PACK_PHOTO' | 'EARN_REFERRAL' | 'CASHOUT_BKASH' | 'CASHOUT_RECHARGE';
  points: number;
  amountBdt?: number;
  status: 'PENDING' | 'PROCESSED' | 'FAILED';
  mfsProvider?: 'BKASH' | 'NAGAD' | 'ROCKET';
  accountNumber?: string;
  createdAt: string;
}
```

---

## 13. নিরাপত্তা, প্রাইভেসি ও কমপ্লায়েন্স নীতি

1. **রোগীর তথ্যের নিরাপত্তা (Patient Health Data Protection):**
   - প্রেসক্রিপশনের ছবি ও রিপোর্ট সম্পূর্ণ এনক্রিপ্টেড ক্লাউড স্টোরেজে সংরক্ষিত থাকে।
   - শুধুমাত্র রোগীর রেজিস্টার্ড পরিবারের সদস্য ব্যতীত অন্য কারও কাছে এই ডাটা উন্মুক্ত করা হয় না।
2. **স্পষ্ট মেডিকেল ডিসক্লেইমার (Legal Health Disclaimer):**
   - SmartRX কোনো লাইসেন্সপ্রাপ্ত চিকিৎসক নয়; এটি একটি তথ্য প্রযুক্তি সহায়তা প্ল্যাটফর্ম।
   - যেকোনো ওষুধ পরিবর্তন বা ডোজ পরিবর্তনের পূর্বে অবশ্যই রেজিস্টার্ড ডাক্তারের পরামর্শ নেওয়ার জন্য প্রতিটি স্ক্রিনে স্পষ্ট সতর্কতা রয়েছে।
3. **দ্ব্যর্থহীন ডাটা প্রসেসিং ভেরিফিকেশন:**
   - এআই ওসিআর দিয়ে কনভার্ট করার পর ক্লিনিক্যাল ডাটা ভেরিফিকেশন মেকানিজমে রাখা হয়, যাতে ভুল রিডিং থেকে রোগীরা বিভ্রান্ত না হন।

---

## 14. ভবিষ্যৎ রোডম্যাপ (Phase 2 Backlog)

ক্লাইন্ট মিটিংয়ে আলোচিত এবং পরবর্তীতে যুক্ত করার জন্য নির্ধারিত ৪টি বৈপ্লবিক ফিচার:

1. 💳 **NID ভিত্তিক ইনস্ট্যান্ট মেডিকেল লোন (Health Micro-Lending):**
   - বড় কোনো সার্জারি বা আইসিইউ খরচের জন্য শীর্ষ মাইক্রোফাইন্যান্স ও ব্যাংকিং পার্টনারদের সাথে সমন্বয় করে জাতীয় পরিচয়পত্র (NID) ভেরিফিকেশনের মাধ্যমে তাৎক্ষণিক জরুরি স্বাস্থ্য ঋণ সুবিধা।
2. 👨‍⚕️ **ডাক্তার চেম্বার অ্যাপয়েন্টমেন্ট ও লাইভ সিরিয়াল ট্র্যাকিং:**
   - চেম্বারের বর্তমান রোগীর সিরিয়াল নম্বর লাইভ দেখা, ডাক্তারের সময়সূচি চেক করা এবং অ্যাপ থেকেই ভিজিট ফি পরিশোধের ব্যবস্থা।
3. 🩸 **ইমার্জেন্সি ব্লাড ডোনার ম্যাচিং নেটওয়ার্ক:**
   - রক্তের গ্রুপ এবং জিপিএস লোকেশনের ভিত্তিতে নিকটস্থ সম্ভাব্য রক্তদাতাদের দ্রুত খুঁজে পাওয়া ও জরুরি রিকোয়েস্ট পাঠানোর কমিউনিটি নেটওয়ার্ক।
4. 📜 **ক্রস-ডক্টর ইউনিফাইড মেডিকেল হিস্ট্রি:**
   - একজন রোগী যত ডাক্তারের কাছেই যান না কেন, ওসিআর টেকনোলজির মাধ্যমে তাঁর বিগত ১০ বছরের সম্পূর্ণ ক্লিনিক্যাল ও ডায়াগনস্টিক ট্র্যাকিং একটি সিঙ্গেল ইন্টেলিজেন্ট টাইমলাইনে রূপান্তরিত করা।

---

### 🏁 উপসংহার
**SmartRX** হলো বাংলাদেশের ডিজিটাল স্বাস্থ্যসেবার ভবিষ্যতের একটি সুপরিকল্পিত রূপরেখা। এই প্ল্যাটফর্মটি রোগীর চিকিৎসার খরচ কমায়, স্বচ্ছতা আনে, সচেতনতা বাড়ায় এবং স্বাস্থ্য রেকর্ড সুরক্ষিত রাখে। এই মাস্টার স্পেসিফিকেশন ডকুমেন্টের মাধ্যমে যে কেউ প্রজেক্টের প্রতিটি স্ক্রিন, ডাটা লজিক ও ভবিষ্যৎ সম্ভাবনা খুব সহজেই আত্মস্থ করতে পারবেন।
