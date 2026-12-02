# Code থেকে Container: একটি Application কীভাবে চলে?

> Kubernetes শেখার আগে বোঝা দরকার, computer-এ একটি application কীভাবে চলে। এই পাঠে source code থেকে running application, server এবং container পর্যন্ত ধাপে ধাপে এগোব। Kubernetes সম্পর্কে আগে থেকে কিছু জানা লাগবে না।

[← Chapter 00](./README.md)

## 1. Code আর চলমান application এক জিনিস নয়

ধরো, তুমি Go, Python বা JavaScript দিয়ে একটি backend application লিখেছ। তোমার কাছে source code আছে। কিন্তু source code নিজে থেকে network request গ্রহণ করে না। Operating System-কে program-টি execute করতে হয়।

কোন language-এর program কীভাবে execute হবে, তা language ও তার implementation-এর ওপর নির্ভর করে। Go-এর source code সাধারণত build করে executable তৈরি করা হয়। Python-এর ক্ষেত্রে Python interpreter source code বা bytecode execute করে।

**Program** হলো computer-কে কাজ করানোর নির্দেশনার সমষ্টি। Build করা program-এর executable file সরাসরি চালানো যায়; Python-এর মতো ক্ষেত্রে interpreter source code বা bytecode execute করে। Program execute হলে Operating System তার জন্য একটি **process** তৈরি করে।

সহজ করে:

- **Source code:** Developer-এর লেখা নির্দেশনা।
- **Executable / runnable program:** যে application execute করা যায়।
- **Process:** Operating System-এ চলমান program-এর instance।

একই application-এর একাধিক process চালানো সম্ভব। প্রতিটি process আলাদা execution state নিয়ে চলে। Operating System প্রতিটি process-কে CPU time, memory ও অন্যান্য প্রয়োজনীয় resource ব্যবহারের সুযোগ দেয়।

একটি API server process হিসেবে চলতে পারে। Process-টি network port-এ request শোনে, request-এর কাজ করে এবং response পাঠায়।

## 2. Operating System ও Server কী?

**Operating System (OS)** হলো computer-এর system software। এটি CPU, memory, disk এবং network-এর মতো hardware resource পরিচালনা করে এবং application-কে সেগুলো ব্যবহার করতে দেয়। Linux, Windows এবং macOS হলো Operating System-এর উদাহরণ।

**Server** শব্দটি context অনুযায়ী দুই অর্থে ব্যবহার হয়:

1. যে computer বা virtual machine অন্য application-কে service দেয়।
2. যে software network request গ্রহণ করে service দেয়, যেমন web server বা API server।

এই পাঠে “একটি server-এ application চালানো” বলতে সাধারণত একটি Linux-based Virtual Machine বা cloud instance-এ application চালানো বোঝাব।

Cloud provider-এর virtual machine একটি আলাদা computer environment। Physical server-এর hardware resource hypervisor-এর মাধ্যমে ভাগ করে একাধিক VM তৈরি করা যায়। প্রতিটি VM-এ আলাদা guest Operating System চালানো সম্ভব।

## 3. Application request কীভাবে পায়?

ধরো, একটি mobile app তোমার Backend API-তে request পাঠায়।

1. Mobile app network দিয়ে request পাঠায়।
2. Server-এর Operating System request-টি সঠিক network port-এ listen করা process-এর কাছে পৌঁছে দেয়।
3. API process request-এর কাজ করে।
4. Process response তৈরি করে client-কে পাঠায়।

এখানে **port** হলো network communication-এর logical endpoint। একই machine-এ একাধিক application network request নিতে পারে; port দিয়ে request কোন service-এর কাছে যাবে তা নির্ধারণে সাহায্য হয়। যেমন API server port 8080-এ listen করতে পারে।

এখন একটি machine-এ একটি API process চলছে। User বেড়ে গেলে process বা machine-এর capacity যথেষ্ট নাও হতে পারে। তখন বড় machine নিতে পারো, অথবা একাধিক machine-এ একই application চালাতে পারো। এই দুই ধারণার নাম vertical ও horizontal scaling।

## 4. Application চালাতে শুধু code যথেষ্ট নয়

একটি application চালানোর জন্য আরও কিছু জিনিস লাগে:

- **Language runtime:** যে software তোমার language-এর program execute করে। যেমন Python program চালাতে Python interpreter লাগে, Java program চালাতে JVM লাগে। Go executable চালাতে আলাদা Go runtime install করা সাধারণত লাগে না।
- **Library / dependency:** Application যে reusable code বা package ব্যবহার করে। যেমন database driver, HTTP framework বা image processing library।
- **Configuration:** Environment অনুযায়ী বদলাতে পারে এমন settings, যেমন database address, port বা feature flag।
- **Operating System resources:** CPU, memory, disk এবং network access।

ধরো, তোমার laptop-এ Python-এর একটি version এবং নির্দিষ্ট library install করা আছে। কিন্তু production server-এ অন্য version থাকলে application error দিতে পারে। এক machine-এ কাজ করা setup আরেক machine-এ হুবহু নাও মিলতে পারে।

এই সমস্যাকে environment inconsistency বলা যায়।

## 5. Container কেন এলো?

Container এই সমস্যার কিছুটা সমাধান দেয়। Container হলো এক বা একাধিক process চালানোর জন্য তৈরি একটি isolated runtime environment। এতে application চালানোর প্রয়োজনীয় file ও dependency থাকে। Container runtime process isolation এবং network configuration পরিচালনা করে। ফলে compatible machine-এ একই image থেকে application তুলনামূলকভাবে একই পরিবেশে চালানো যায়। সাধারণত একটি প্রধান application process-কে কেন্দ্র করে container তৈরি করা হয়, তবে container-এর ভেতরে একাধিক process চলতে পারে।

Container-কে ছোটখাটো আলাদা computer ভাবলে ভুল ধারণা তৈরি হতে পারে। সাধারণ Linux container host-এর Linux kernel ব্যবহার করে। Linux-এ namespaces process-কে system-এর আলাদা view দেয়। অন্যদিকে, cgroups process বা process group-এর resource usage সীমিত ও monitor করতে সাহায্য করে। Container runtime এই isolation ও lifecycle পরিচালনায় সহায়তা করে।

সাধারণত container চালানোর আগে একটি **Container Image** তৈরি করা হয়। Image হলো read-only template বা package। এতে application চালানোর প্রয়োজনীয় file, dependency এবং metadata থাকে। এই image থেকেই container তৈরি হয়। Container চালু হলে image-এর ওপর একটি writable layer যুক্ত হয়। তাই container-এর ভেতরে file পরিবর্তন করলেও মূল image অপরিবর্তিত থাকে।

একটি image থেকে development, testing এবং production environment-এ একাধিক container চালানো যায়। তবে image-টি যে operating system kernel-এর উপর নির্ভর করে, host-কে তার সঙ্গে compatible হতে হয়। উদাহরণস্বরূপ, Linux container Linux kernel-এর উপর চলে। Windows বা macOS-এ Docker ব্যবহার করলে Linux container চালানোর জন্য Docker Desktop সাধারণত Linux VM ব্যবহার করে।

### Configuration image-এর ভিতরে রাখব?

Image-এ default configuration file থাকতে পারে। কিন্তু database password, production URL বা environment-specific setting image-এর মধ্যে bake করলে একই image বিভিন্ন environment-এ নিরাপদে ও সহজে ব্যবহার করা কঠিন হয়।

তাই সাধারণত image-কে environment-neutral রাখা হয় এবং runtime-এ environment অনুযায়ী configuration দেওয়া হয়। Docker-এ environment variable বা mounted file ব্যবহার করা যায়। Kubernetes-এ ConfigMap ও Secret-এর মাধ্যমে configuration সরবরাহ করার পদ্ধতি Chapter 05-এ শিখব।

### Container কী সমাধান করে, আর কী করে না?

Container সাহায্য করে:

- Application ও তার dependency-গুলোকে একসঙ্গে package করতে।
- Compatible environment-এ একই image চালাতে।
- Application release-কে image version দিয়ে চিহ্নিত করতে।
- Host-এর অনেক user-space configuration difference থেকে application-কে আলাদা রাখতে।

কিন্তু container নিজে থেকে এসব কাজের সম্পূর্ণ সমাধান নয়:

- কোন machine-এ container চালানো হবে?
- Container-এর main process crash করলে কে আবার চালাবে?
- একই application-এর ১০টি copy কীভাবে চালু রাখবে?
- User request কোন copy-তে পাঠাবে?
- নতুন version কীভাবে ধাপে ধাপে deploy করবে?
- Machine-এর capacity শেষ হলে কীভাবে নতুন machine যোগ করবে?

অর্থাৎ, container application চালানোর package ও isolated environment দেয়। অনেক container একসঙ্গে পরিচালনা করার জন্য আলাদা management system দরকার হতে পারে।

## 6. এখান থেকে Kubernetes-এর প্রয়োজনীয়তার গল্প শুরু

এখন আমাদের হাতে একটি repeatable Container Image আছে। সেটি থেকে অনেকগুলো container চালানো যায়, একাধিক machine-এ ছড়িয়ে দেওয়া যায়। কিন্তু container বাড়ার সঙ্গে সঙ্গে কোন machine-এ কী চলছে, কোনটি অচল, কতগুলো copy দরকার, এবং নতুন version কীভাবে release হবে, এসব operational কাজও বাড়ে।

এই জায়গাতেই container orchestration platform-এর প্রয়োজন দেখা দেয়। Kubernetes এমন একটি platform, যা containerized application deploy ও পরিচালনার কাজকে একটি consistent API এবং control system-এর মাধ্যমে করতে সাহায্য করে।

এখন [Chapter 00-তে ফিরে যাও](./README.md)। সেখানে আমরা দেখব traffic ও failure বাড়লে কী সমস্যা হয়, কেন container যথেষ্ট নয়, এবং Kubernetes সেই সমস্যার কোন অংশের সমাধান করে।

---

## শব্দগুলো একবার ঝালিয়ে নাও

| শব্দ | মনে রাখার সহজ অর্থ |
|---|---|
| Source code | Developer-এর লেখা নির্দেশনা |
| Executable | Execute করার উপযোগী file |
| Process | Operating System-এ চলমান program-এর instance |
| Operating System | Hardware resource ও application-এর মধ্যে ব্যবস্থাপক |
| Server | Service দেওয়া computer/VM অথবা server software |
| Runtime | নির্দিষ্ট language-এর program চালানোর software |
| Dependency | Application চালাতে প্রয়োজনীয় library/package |
| Container Image | Container তৈরির read-only package/template |
| Container | Isolated environment-এ এক বা একাধিক process চালানোর runtime instance |
