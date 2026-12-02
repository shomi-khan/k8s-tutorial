# Code থেকে Container: একটি Application কীভাবে চলে?

> Kubernetes শেখার আগে application কীভাবে computer-এ চলে, সেটি বোঝা দরকার। এই ছোট পাঠে আমরা code থেকে running application, server এবং container পর্যন্ত যাব। কোনো Kubernetes knowledge প্রয়োজন নেই।

[← Chapter 00](./README.md)

## 1. Code আর চলমান application এক জিনিস নয়

ধরো, তুমি Go, Python বা JavaScript দিয়ে একটি backend application লিখেছ। তোমার কাছে এখন source code আছে। কিন্তু source code নিজে থেকে request গ্রহণ করে না। Operating System-কে সেটি execute করতে হয়।

**Program** বলতে সাধারণভাবে সেই code বা executable-কে বুঝি, যা computer-কে কোনো কাজ করতে বলে। Program execute হওয়া শুরু করলে Operating System তার জন্য একটি **process** তৈরি করে।

সহজ করে:

- **Source code:** তুমি যে নির্দেশনা লিখেছ।
- **Program:** execute করার উপযোগী application।
- **Process:** Operating System-এ সেই program-এর চলমান instance।

তুমি একই application-এর একাধিক process চালাতে পারো। প্রতিটি process-এর নিজস্ব execution state থাকে এবং Operating System তাদের CPU time ও memory-এর মতো resource দেয়।

একটি API server চালালে সেটি process হিসেবে চলতে পারে। Process-টি network port-এ request শোনে, request-এর কাজ করে এবং response পাঠায়।

## 2. Operating System ও Server কী?

**Operating System (OS)** হলো computer-এর মূল system software। এটি CPU, memory, disk এবং network-এর মতো hardware resource পরিচালনা করে এবং application-কে সেগুলো ব্যবহার করতে দেয়। Linux, Windows এবং macOS হলো Operating System-এর উদাহরণ।

**Server** শব্দটি context অনুযায়ী দুই অর্থে ব্যবহার হয়:

1. যে computer বা virtual machine অন্য application-কে service দেয়।
2. যে software network request গ্রহণ করে service দেয়, যেমন web server বা API server।

এই chapter-এ যখন বলব “একটি server-এ application চালানো”, তখন সাধারণত একটি Linux-based virtual machine বা cloud instance বোঝাব।

Cloud provider-এর EC2 instance হলো virtual machine। অর্থাৎ physical server-এর hardware resource ভাগ করে তৈরি করা আলাদা computer environment। সেখানে Linux চালিয়ে তোমার application process চালানো যায়।

## 3. Application request কীভাবে পায়?

ধরো, একটি mobile app তোমার backend API-তে request পাঠায়।

1. Mobile app network দিয়ে request পাঠায়।
2. Server-এর Operating System request-টি সঠিক network port-এ চলা process-এর কাছে পৌঁছে দেয়।
3. API process request-এর কাজ করে।
4. Process response তৈরি করে client-কে পাঠায়।

এখানে **port** হলো network communication-এর একটি logical endpoint, যার মাধ্যমে একই machine-এ কোন application বা service request পাবে তা নির্ধারণ করা যায়। যেমন একটি API server port 8080-এ listen করতে পারে।

এখন একটি machine-এ একটি API process চলছে। User বেড়ে গেলে সেই process বা machine-এর capacity যথেষ্ট নাও হতে পারে। তখন বড় machine নিতে পারো, অথবা একাধিক machine-এ একই application চালাতে পারো। এই দুই ধারণার নাম vertical ও horizontal scaling।

## 4. Application চালাতে শুধু code যথেষ্ট নয়

একটি application চালানোর জন্য আরও কিছু জিনিস লাগে:

- **Language runtime:** যে software তোমার language-এর program execute করে। যেমন Python program চালাতে Python interpreter লাগে, Java program চালাতে JVM লাগে।
- **Library / dependency:** application যে reusable code বা package ব্যবহার করে। যেমন database driver, HTTP framework বা image processing library।
- **Configuration:** environment অনুযায়ী বদলাতে পারে এমন settings, যেমন database address, port বা feature flag।
- **Operating System resources:** CPU, memory, disk এবং network access।

ধরো, তোমার laptop-এ Python-এর একটি version এবং নির্দিষ্ট library install করা আছে। কিন্তু production server-এ অন্য version থাকলে application error দিতে পারে। এক machine-এ কাজ করা setup আরেক machine-এ হুবহু নাও মিলতে পারে।

এই সমস্যাকে environment inconsistency বলা যায়।

## 5. Container কেন এলো?

Container এই সমস্যার কিছুটা সমাধান দেয়। Container হলো application process চালানোর জন্য একটি isolated environment। এর মধ্যে application-এর প্রয়োজনীয় filesystem, dependency এবং configuration রাখা যায়, যাতে একই application বিভিন্ন machine-এ আরও consistent ভাবে চালানো যায়।

Container-কে ছোট আলাদা computer ভাবার দরকার নেই। এটি একই host Operating System-এর kernel ব্যবহার করে, কিন্তু process, filesystem, network এবং resource ব্যবহারের ক্ষেত্রে isolation তৈরি করে।

Container তৈরি করার আগে সাধারণত একটি **Container Image** বানানো হয়। Image হলো read-only template বা package, যার মধ্যে application চালানোর প্রয়োজনীয় file ও dependency থাকে। সেই image থেকে container তৈরি হয়।

একটি image থেকে development, testing এবং production environment-এ একাধিক container চালানো যায়। Environment-specific configuration আলাদা করে দেওয়া সম্ভব।

### Container কী সমাধান করে, আর কী করে না?

Container সাহায্য করে:

- Application ও তার dependency-গুলোকে একসঙ্গে package করতে।
- বিভিন্ন environment-এ একই image চালাতে।
- Application release-কে image version দিয়ে চিহ্নিত করতে।
- Host machine-এর অনেক configuration difference থেকে application-কে আলাদা রাখতে।

কিন্তু container নিজে থেকে এসব কাজের সম্পূর্ণ সমাধান নয়:

- কোন machine-এ container চালানো হবে?
- Container crash করলে কে আবার চালাবে?
- একই application-এর 10টি copy কীভাবে চালু রাখবে?
- User request কোন copy-তে পাঠাবে?
- নতুন version কীভাবে ধাপে ধাপে deploy করবে?
- Machine-এর capacity শেষ হলে কীভাবে নতুন machine যোগ করবে?

অর্থাৎ, container application চালানোর package ও environment দেয়। অনেক container একসঙ্গে পরিচালনা করার জন্য আলাদা management system দরকার হতে পারে।

## 6. এখান থেকে Kubernetes-এর প্রয়োজনীয়তার গল্প শুরু

এখন আমাদের হাতে একটি repeatable Container Image আছে। আমরা চাইলে সেটি থেকে অনেকগুলো container চালাতে পারি, একাধিক machine-এ ছড়িয়ে দিতে পারি। কিন্তু যত container বাড়বে, সেগুলো চালানো ও সুস্থ রাখা তত operational কাজ তৈরি করবে।

এই জায়গাতেই container orchestration platform-এর প্রয়োজন দেখা দেয়। Kubernetes এমন একটি platform, যা containerized application deploy ও পরিচালনার এই কাজগুলোকে একটি consistent API এবং control system-এর মাধ্যমে করতে সাহায্য করে।

এখন [Chapter 00-তে ফিরে যাও](./README.md)। সেখানে আমরা দেখব traffic ও failure বাড়লে কী সমস্যা হয়, কেন container যথেষ্ট নয়, এবং Kubernetes সেই সমস্যার কোন অংশের সমাধান করে।

---

## শব্দগুলো একবার ঝালিয়ে নাও

| শব্দ | মনে রাখার সহজ অর্থ |
|---|---|
| Source code | Developer-এর লেখা নির্দেশনা |
| Program | Execute করার উপযোগী application |
| Process | Operating System-এ চলমান program-এর instance |
| Operating System | Hardware resource ও application-এর মধ্যে ব্যবস্থাপক |
| Server | Service দেওয়া computer/VM অথবা server software |
| Runtime | নির্দিষ্ট language-এর program চালানোর software |
| Dependency | Application চালাতে প্রয়োজনীয় library/package |
| Container Image | Container তৈরির version করা package/template |
| Container | Isolated environment-এ চলা application process |
