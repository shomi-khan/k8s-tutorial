# Lab 00: ByteBistro-এর প্রথম Container

এই lab-এ Kubernetes ব্যবহার করব না। প্রথমে image থেকে container চালানো, container-এর process ও port inspect করা এবং container cleanup করা শিখব। পরের chapter-গুলোতে এই ধারণার ওপর Kubernetes-এর layer যোগ হবে।

> **Prerequisite:** Docker Engine (Linux-এ) অথবা Docker Desktop (Windows/macOS-এ) install করা এবং চালু থাকা দরকার। Command local machine-এ চালাও। Docker Desktop ব্যবহার করলে সেটি Linux container environment সরবরাহ করে।

[← Chapter 00](../README.md)

## 1. Docker কীভাবে কাজ করে?

Docker-কে শুধু একটি command হিসেবে ভাবলে Lab-এর output বোঝা কঠিন হতে পারে। Docker-এর সাধারণ workflow-এ দুটি গুরুত্বপূর্ণ অংশ আছে:

- **Docker Client:** তুমি terminal-এ যে `docker` command লেখো, সেটি client।
- **Docker Engine / daemon:** Background-এ চলা service, যেটি image download, container create, start, stop ও remove করার কাজ করে।

Client daemon-এর কাছে request পাঠায়। তাই Docker daemon চালু না থাকলে client command থাকলেও container চালানো যাবে না।

~~~mermaid
flowchart LR
  YOU["You: docker command"] --> CLI["Docker Client"]
  CLI --> API["Docker Engine API"]
  API --> D["Docker daemon"]
  D --> IMG["Image"]
  D --> C["Container"]
~~~

## 2. Docker কাজ করছে কি না যাচাই

~~~bash
docker version
docker info
~~~

`docker version`-এ Client এবং Server section দুটোই দেখতে পাওয়া উচিত। Client section command-line tool-এর version দেখায়; Server section Docker Engine-এর তথ্য দেখায়। Server section না এলে Docker daemon চালু করো।

`docker info`-তে Engine-এর configuration ও runtime information দেখা যায়।

## 3. একটি image download করো

আমরা NGINX ব্যবহার করব। এটি একটি web server, তাই HTTP response দিয়ে container চলছে কি না দেখা যাবে।

~~~bash
docker pull nginx:1.27
docker image ls nginx
~~~

Image হলো container তৈরির read-only template/package। Image নিজে চলমান process নয়। `docker pull` registry থেকে image local machine-এ download করে।

## 4. Image থেকে container চালাও

~~~bash
docker run -d --name bytebistro-web -p 8080:80 nginx:1.27
docker ps
~~~

এই command-এ:

- `docker run` image থেকে container তৈরি করে এবং চালু করে।
- `-d` container-কে background-এ চালায়।
- `--name bytebistro-web` container-কে সহজে চেনার নাম দেয়।
- `-p 8080:80` host-এর port 8080-কে container-এর port 80-এর সঙ্গে publish/map করে।
- `nginx:1.27` হলো ব্যবহৃত image ও tag।

NGINX container-এর ভিতরে port 80-এ listen করছে। Host-এর port 8080-এ request এলে Docker সেটি container-এর port 80-এ পাঠায়।

এবার host machine থেকে request পাঠাও:

~~~bash
curl -i http://localhost:8080
~~~

NGINX-এর HTTP response ও HTML পাওয়া উচিত। Browser-এ `http://localhost:8080` খুললেও default welcome page দেখতে পারো। `curl` install না থাকলে browser দিয়েই পরীক্ষা করো।

## 5. Host port আর container port

~~~mermaid
flowchart LR
  U["Browser / curl"] -->|"localhost:8080"| H["Host machine"]
  H -->|"Published port mapping"| C["Container port 80"]
  C --> N["NGINX process"]
~~~

এখানে 8080 হলো host-এর port, 80 হলো container-এর ভিতরে NGINX যে port-এ listen করছে। দুই port একই হওয়া বাধ্যতামূলক নয়।

`-p 8080:80` বাদ দিলে container তবুও চালু হতে পারে এবং NGINX container-এর port 80-এ listen করবে। কিন্তু Docker host-এর port 8080-এ mapping তৈরি হবে না। তাই এই lab-এর `localhost:8080` address দিয়ে service-এ পৌঁছানো যাবে না।

## 6. Container-এর ভিতরে কী চলছে দেখো

~~~bash
docker inspect bytebistro-web
docker logs bytebistro-web
docker exec bytebistro-web nginx -v
docker top bytebistro-web
~~~

প্রতিটি command আলাদা তথ্য দেয়:

- `docker inspect` container-এর detailed configuration ও runtime metadata দেখায়। Output অনেক বড় হতে পারে; প্রয়োজনীয় field পরে `--format` দিয়ে বেছে দেখা যায়।
- `docker logs` container-এর process-এর stdout/stderr output দেখায়।
- `docker exec` চলমান container-এর ভিতরে নতুন command চালায়। এখানে NGINX-এর version দেখছি।
- `docker top` container-এর process list দেখায়।

Container পূর্ণ Virtual Machine নয়। এটি host-এর kernel share করে, তবে process, filesystem ও network isolation পায়। Container-এর filesystem-এ লিখলেই data স্থায়ী storage-এ নিরাপদে সংরক্ষিত হয় না। Container remove করলে তার writable layer-ও মুছে যায়। Persistent data রাখার উপায় Chapter 06-এ শিখব।

## 7. Stop, start, remove

~~~bash
docker stop bytebistro-web
docker ps -a --filter name=bytebistro-web
docker start bytebistro-web
curl -I http://localhost:8080
docker rm -f bytebistro-web
~~~

- `docker stop` container-এর main process বন্ধ করে। Container object কিন্তু থেকে যায়।
- `docker ps` শুধু running container দেখায়। `docker ps -a` stopped container-ও দেখায়।
- Container বন্ধ থাকা অবস্থায় request পাঠিয়ে দেখো:

  ```bash
  curl -i --max-time 3 http://localhost:8080
  ```

  Request সফল হবে না, কারণ container-এর NGINX process তখন চলছে না। Published port mapping থাকলেই বন্ধ application response দিতে পারে না।
- `docker start` একই container object আবার চালু করে। Container-এর writable layer-এ আগে করা পরিবর্তন stop/start-এর পরও থাকে। NGINX ready হতে কয়েক মুহূর্ত লাগতে পারে; request খুব তাড়াতাড়ি পাঠালে retry করো।
- `docker rm -f` container stop করে remove করে। Container remove হলে তার writable layer-ও মুছে যায়।
- Container remove করলেও image থেকে যায়। Image আলাদা resource।

## 8. Experiment: আগে অনুমান করো, তারপর পরীক্ষা করো

প্রতিটি প্রশ্নের উত্তর আগে নিজের মতো লিখে নাও। তারপর command চালিয়ে মিলিয়ে দেখো।

এই section-এ প্রথম container-টি আবার চালু করব। আগের section-এ সেটি remove করা হয়েছিল, তাই experiment শুরু করার আগে নতুন করে তৈরি করা জরুরি।

```bash
docker run -d --name bytebistro-web -p 8080:80 nginx:1.27
docker ps --filter name=bytebistro-web
```

প্রথম command-এ container চালু হবে। দ্বিতীয় command-এর output-এ `bytebistro-web` running অবস্থায় আছে কি না নিশ্চিত হও।

1. `docker stop` করার পর `docker ps`-এ container দেখা যাবে? `docker ps -a`-তে কী দেখাবে?
2. Container stop থাকলে `localhost:8080`-এ request পাঠালে কী হবে? কেন?
3. Container remove করার পর `nginx:1.27` image কি মুছে যায়?
4. `-p 8080:80` বাদ দিয়ে container চালালে host-এর `localhost:8080` দিয়ে NGINX-এ পৌঁছানো যাবে?
5. প্রথম container চলমান থাকা অবস্থায় একই host port 8080-এ দ্বিতীয় container publish করতে গেলে কী হবে?

পঞ্চম experiment করতে চাইলে প্রথম container চালু থাকা অবস্থায় এই command চালাও:

~~~bash
docker run -d --name bytebistro-web-2 -p 8080:80 nginx:1.27
~~~

দ্বিতীয় container একই host port 8080 publish করতে চাইছে, তাই Docker port conflict-এর error দেবে। Container object তৈরি হয়ে থাকলে আগে খুঁজে দেখো:

~~~bash
docker ps -a --filter name=bytebistro-web-2
~~~

Output-এ container থাকলে remove করো:

~~~bash
docker rm -f bytebistro-web-2
~~~

এখানে conflict container-এর ভিতরের port 80 নিয়ে নয়; একই host IP ও protocol-এ port 8080 একাধিক container একসঙ্গে bind করতে পারে না।

## 9. Cleanup যাচাই

Section 8-এর experiment-এর জন্য প্রথম container-টি আবার তৈরি করা হয়েছিল। তাই lab শেষ করার আগে সেটিও remove করো:

~~~bash
docker rm -f bytebistro-web
docker ps -a --filter name=bytebistro-web
~~~

কোনো container result না এলে lab-এর container cleanup হয়েছে। Image রেখে দিতে পারো; disk space দরকার হলে আলাদাভাবে remove করো:

~~~bash
docker image rm nginx:1.27
~~~

Image remove করতে গেলে অন্য কোনো container সেটি ব্যবহার করছে কি না Docker জানাবে। প্রয়োজন না থাকলেই কেবল image remove করো।

## Checkpoint

- Image আর Container-এর পার্থক্য কী?
- Docker Client ও Docker daemon-এর দায়িত্ব কীভাবে আলাদা?
- Container-এর main process বন্ধ হলে সাধারণত কী ঘটে?
- Port mapping-এর দুই পাশের port কোন machine-এর?
- Container remove করলে image এবং writable layer-এর কী হয়?
- Container আর Virtual Machine এক জিনিস নয় কেন?
- Container চালাতে পারা আর অনেক container পরিচালনা করতে পারা কেন আলাদা সমস্যা?

**পরের ধাপ:** [Chapter 01-এ Minikube cluster-এ প্রথম workload চালাও](../../01-kubernetes-architecture/README.md)।
