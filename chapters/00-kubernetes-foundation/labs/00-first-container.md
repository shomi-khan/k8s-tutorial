# Lab 00: ByteBistro-এর প্রথম Container

এই lab-এ Kubernetes ব্যবহার করব না। প্রথমে application image থেকে container চালানো, container-এর process ও port inspect করা এবং cleanup করা শিখব। পরের chapter-গুলোতে একই ধারণার ওপর Kubernetes-এর layer যোগ হবে।

> **Prerequisite:** Docker Engine/ Docker Desktop install করা এবং daemon চালু থাকা দরকার। এই lab-এর command local machine-এ চালাও।

[← Chapter 00](../README.md)

## 1. Docker কাজ করছে কি না যাচাই

```bash
docker version
docker info
```

Client ও Server section দুটোই দেখতে পাওয়া উচিত। Server section না এলে Docker daemon চালু করো।

## 2. একটি image download করো

আমরা NGINX ব্যবহার করব। এটি একটি web server, তাই HTTP response দিয়ে container চলছে কি না দেখা যাবে।

```bash
docker pull nginx:1.27
docker image ls nginx
```

Image হলো container তৈরির template/package। Image নিজে চলমান process নয়।

## 3. Image থেকে container চালাও

```bash
docker run -d --name bytebistro-web -p 8080:80 nginx:1.27
docker ps
```

এখানে -d container-কে background-এ চালায়, --name সহজ নাম দেয়, -p 8080:80 host-এর port 8080-কে container-এর port 80-এর সঙ্গে map করে।

এবার host machine থেকে request পাঠাও:

```bash
curl -i http://localhost:8080
```

NGINX-এর HTTP response পাওয়া উচিত। Browser-এ http://localhost:8080 খুললেও একই page দেখতে পারো।

## 4. Host port আর container port

```mermaid
flowchart LR
  U[Browser / curl] -->|localhost:8080| H[Host machine]
  H -->|Port mapping| C[Container port 80]
  C --> N[NGINX process]
```

NGINX container-এর ভিতরে port 80-এ listen করছে। Docker host-এর port 8080-কে সেই port-এর দিকে forward করছে।

## 5. Container-এর ভিতরে কী চলছে দেখো

```bash
docker inspect bytebistro-web
docker logs bytebistro-web
docker exec bytebistro-web nginx -v
docker top bytebistro-web
```

inspect configuration ও runtime metadata দেখায়, logs stdout/stderr output দেখায়, exec container-এর ভিতরে command চালায়, top process দেখায়।

Container কোনো পূর্ণ Virtual Machine নয়। এটি host-এর kernel share করে, কিন্তু process/filesystem/network isolation পায়।

## 6. Stop, start, remove

```bash
docker stop bytebistro-web
docker ps -a --filter name=bytebistro-web
docker start bytebistro-web
curl -I http://localhost:8080
docker rm -f bytebistro-web
```

Container stop করলে সেটি remove হয় না। আবার start করলে একই container object চালু হয়। Remove করলে object মুছে যায়। Image আলাদা resource, তাই container remove করলেও image থেকে যায়।

## 7. Experiment

আগে অনুমান করো, তারপর পরীক্ষা করো:
1. docker stop করার পর docker ps-এ container দেখা যাবে?
2. Container stop থাকলে localhost:8080 request-এর কী হবে?
3. Container remove করার পর image কি মুছে যায়?
4. -p 8080:80 বাদ দিয়ে container চালালে host port 8080-এ request পৌঁছাবে?
5. একই host port 8080-এ দ্বিতীয় container publish করতে গেলে কী হবে?

দ্বিতীয় container তৈরি করলে experiment শেষে সেটিও remove করো।

## 8. Cleanup যাচাই

```bash
docker ps -a --filter name=bytebistro-web
```

কোনো container result না এলে lab-এর container cleanup হয়েছে। Image রেখে দিতে পারো; disk space দরকার হলে আলাদাভাবে remove করো:

```bash
docker image rm nginx:1.27
```

## Checkpoint

- Image আর Container-এর পার্থক্য কী?
- Container-এর main process বন্ধ হলে সাধারণত কী ঘটে?
- Port mapping-এর দুই পাশের port কোন machine-এর?
- Container আর Virtual Machine এক জিনিস নয় কেন?
- Container চালাতে পারা আর অনেক container পরিচালনা করতে পারা কেন আলাদা সমস্যা?

**পরের ধাপ:** [Chapter 01-এ Minikube cluster-এ প্রথম workload চালাও](../../01-kubernetes-architecture/README.md)।
