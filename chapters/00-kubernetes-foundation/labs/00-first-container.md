# Lab 00: ByteBistro-এর প্রথম Container

এই lab-এ এখনো Kubernetes ব্যবহার করব না। প্রথমে image থেকে container চালাব, তার process ও port পরীক্ষা করব, তারপর container পরিষ্কারভাবে remove করব। পরের chapter-গুলোতে এই ভিত্তির ওপর Kubernetes-এর ধারণা যোগ হবে।

> **Prerequisite:** Docker Engine (Linux-এ) অথবা Docker Desktop (Windows/macOS-এ) install করা এবং চালু থাকা দরকার। Command local machine-এ চালাও। Docker Desktop ব্যবহার করলে সেটি Linux container environment সরবরাহ করে।

[← Chapter 00](../README.md)

## 1. Docker কীভাবে কাজ করে?

Docker-কে শুধু একটি command হিসেবে ভাবলে Lab-এর output বোঝা কঠিন হতে পারে। Docker-এর সাধারণ কাজের ধরনে দুটি গুরুত্বপূর্ণ অংশ আছে:

- **Docker Client:** তুমি terminal-এ যে `docker` command লেখো, সেটি client।
- **Docker Engine / daemon:** Background-এ চলা service, যেটি image download, container create, start, stop ও remove করার কাজ করে।

Docker Client তোমার command-টি Docker daemon-এর কাছে পাঠায়। তাই Docker daemon চালু না থাকলে terminal-এ `docker` command থাকলেও container তৈরি বা চালু করা যাবে না।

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

`docker version` চালালে output-এ Client ও Server, দুটি section থাকার কথা। Client section-এ command-line tool-এর version থাকে। Server section-এ Docker Engine-এর version দেখা যায়। Server section না থাকলে Docker daemon চালু আছে কি না পরীক্ষা করো।

`docker info`-তে Engine-এর configuration ও runtime information দেখা যায়।

## 3. একটি image download করো

আমরা whoami server ব্যবহার করব। এটি একটি web server, তাই HTTP response দিয়ে container চলছে কি না দেখা যাবে।

~~~bash
docker pull traefik/whoami:v1.11.0
docker image ls traefik/whoami
~~~

Image হলো container তৈরির read-only template বা package। Image নিজে কোনো চলমান process নয়। `docker pull` command registry থেকে image download করে তোমার local machine-এ রাখে।

## 4. Image থেকে container চালাও

~~~bash
docker run -d --name whoami-web -p 8080:80 traefik/whoami:v1.11.0
docker ps
~~~

এই command-এ:

- `docker run` image থেকে container তৈরি করে এবং সেটি start করে।
- `-d` container-কে background-এ চালায়।
- `--name whoami-web` container-কে সহজে চেনার নাম দেয়।
- `-p 8080:80` host-এর port 8080-কে container-এর port 80-এর সঙ্গে publish/map করে।
- `traefik/whoami:v1.11.0` হলো ব্যবহৃত image ও tag।

whoami server container-এর ভেতরে port 80-এ request-এর জন্য অপেক্ষা করছে (listen করছে)। Host machine-এর port 8080-এ request এলে Docker সেটি container-এর port 80-এ পাঠায়।

এবার host machine থেকে request পাঠাও:

~~~bash
curl -i http://localhost:8080
~~~

whoami server-এর HTTP response-এ request ও container-এর তথ্য পাওয়া উচিত। Browser-এ `http://localhost:8080` খুললেও request ও container information দেখতে পারো। `curl` install না থাকলে browser দিয়েই পরীক্ষা করো।

## 5. Host port আর container port

~~~mermaid
flowchart LR
  U["Browser / curl"] -->|"localhost:8080"| H["Host machine"]
  H -->|"Published port mapping"| C["Container port 80"]
  C --> N["whoami server process"]
~~~

এখানে `8080` হলো host machine-এর port। আর `80` হলো container-এর ভেতরে whoami server যে port-এ listen করছে। দুই port-এর নম্বর একই হওয়া জরুরি নয়।

`-p 8080:80` বাদ দিলে container তবুও চালু হতে পারে এবং whoami server container-এর port 80-এ listen করবে। কিন্তু Docker host-এর port 8080-এ mapping তৈরি হবে না। তাই এই lab-এর `localhost:8080` address দিয়ে service-এ পৌঁছানো যাবে না।

## 6. Container-এর ভিতরে কী চলছে দেখো

~~~bash
docker inspect whoami-web
docker logs whoami-web
docker inspect --format '{{.Config.Image}}' whoami-web
docker top whoami-web
~~~

প্রতিটি command আলাদা তথ্য দেয়:

- `docker inspect` container-এর configuration ও runtime metadata দেখায়। Output অনেক বড় হতে পারে। তাই `--format` ব্যবহার করে প্রয়োজনীয় field-টি আলাদা করে দেখা যায়।
- `docker logs` container-এর main process-এর stdout ও stderr output দেখায়। whoami server request-এর তথ্য সাধারণত HTTP response-এ দেয়। তাই log ফাঁকা থাকলেই server নষ্ট, এমন সিদ্ধান্তে যেও না।
- `docker inspect --format '{{.Config.Image}}' whoami-web` container-টি কোন image থেকে তৈরি হয়েছে, তা দেখায়। whoami image-টি ছোট ও minimal; এতে shell বা সাধারণ Linux command নাও থাকতে পারে। তাই এই lab-এ container-এর ভেতরে shell খোলার চেষ্টা করব না।
- `docker top` container-এর ভেতরে চলমান process-গুলোর তালিকা দেখায়।

Container পূর্ণাঙ্গ Virtual Machine নয়। এটি host-এর kernel share করে, তবে process, filesystem ও network-এর জন্য isolation পায়। Container-এর filesystem-এ file লিখলেই data স্থায়ীভাবে সংরক্ষিত হয় না। Container remove করলে তার writable layer-ও মুছে যায়। Persistent data রাখার পদ্ধতি Chapter 06-এ শিখব।

## 7. Stop, start, remove

~~~bash
docker stop whoami-web
docker ps -a --filter name=whoami-web
docker start whoami-web
curl -I http://localhost:8080
docker rm -f whoami-web
~~~

- `docker stop` container-এর main process বন্ধ করে। Container object কিন্তু থেকে যায়।
- `docker ps` শুধু running container দেখায়। `docker ps -a` stopped container-ও দেখায়।
- Container বন্ধ থাকা অবস্থায় request পাঠিয়ে দেখো:

  ```bash
  curl -i --max-time 3 http://localhost:8080
  ```

  Request সফল হবে না, কারণ container-এর whoami server process তখন চলছে না। Published port mapping থাকলেই বন্ধ application response দিতে পারে না।
- `docker start` একই container object আবার চালু করে। Container-এর writable layer-এ আগে করা পরিবর্তন stop/start-এর পরও থাকে। whoami server ready হতে কয়েক মুহূর্ত লাগতে পারে; request খুব তাড়াতাড়ি পাঠালে retry করো।
- `docker rm -f` container stop করে remove করে। Container remove হলে তার writable layer-ও মুছে যায়।
- Container remove করলেও image থেকে যায়। Image আলাদা resource।

## 8. Experiment: আগে অনুমান করো, তারপর পরীক্ষা করো

প্রতিটি প্রশ্নের উত্তর command চালানোর আগে অনুমান করে লিখে রাখো। এরপর ধাপগুলো অনুসরণ করে পরীক্ষা করো। এই lab-এ বারবার host port `8080` ব্যবহার করা হবে, তাই পরের experiment শুরুর আগে আগের container remove করার নির্দেশনা মেনে চলো।

### Experiment 1: Container বন্ধ করলে কী হয়?

Section 7-এ lifecycle দেখার পর আমরা container-টি remove করেছি। তাই এই experiment-এর শুরুতে একই image থেকে container-টি আবার তৈরি করো:

~~~bash
docker run -d --name whoami-web -p 8080:80 traefik/whoami:v1.11.0
docker ps --filter name=whoami-web
~~~

Container running দেখা গেলে এবার সেটি বন্ধ করো:

~~~bash
docker stop whoami-web
docker ps --filter name=whoami-web
docker ps -a --filter name=whoami-web
~~~

প্রথম `docker ps`-এ container দেখা যাবে না, কারণ সেটি আর running নয়। `docker ps -a`-তে stopped container দেখা যাবে।

এবার request পাঠাও:

~~~bash
curl -i --max-time 3 http://localhost:8080
~~~

Request সফল হবে না। Container-এর whoami server process বন্ধ, তাই host-এর published port দিয়ে response দেওয়ার মতো application চলছে না।

### Experiment 2: একই Container আবার চালু করলে কী হয়?

একই container আবার চালু করো:

~~~bash
docker start whoami-web
~~~

`docker start` সফল হলেও server process request নেওয়ার জন্য প্রস্তুত হতে কয়েক মুহূর্ত লাগতে পারে। তাই সঙ্গে সঙ্গে request ব্যর্থ হলে একটু অপেক্ষা করে আবার চেষ্টা করো:

~~~bash
curl -I http://localhost:8080
~~~

HTTP response পেলে বুঝবে, `docker start` নতুন container তৈরি করেনি; আগের container object-টিই আবার চালু করেছে।

### Experiment 3: Container remove করলে Image কি মুছে যায়?

এবার container remove করো এবং image-এর তালিকা দেখো:

~~~bash
docker rm -f whoami-web
docker image ls traefik/whoami
~~~

Container আর থাকবে না, কিন্তু `traefik/whoami:v1.11.0` image local machine-এ থেকে যাবে। কারণ image ও container আলাদা resource।

### Experiment 4: Port publish না করলে কী হয়?

এবার host port publish না করে নতুন container চালাও:

~~~bash
docker run -d --name whoami-no-publish traefik/whoami:v1.11.0
docker ps --filter name=whoami-no-publish
curl -i --max-time 3 http://localhost:8080
~~~

Container-এর ভিতরে whoami server চলছে, কিন্তু `-p` option দিইনি। তাই Docker host-এর port 8080-এ এই container-এর জন্য কোনো published port mapping তৈরি করেনি। `localhost:8080` দিয়ে এই container-এ পৌঁছানো যাবে না। (তোমার machine-এ অন্য কোনো service port 8080 ব্যবহার করলে curl-এর ফল আলাদা হতে পারে।)

পরের experiment-এর আগে এই container সরিয়ে ফেলো:

~~~bash
docker rm -f whoami-no-publish
~~~

### Experiment 5: একই Host port দ্বিতীয়বার publish করা যায়?

প্রথম container-টি আবার host port 8080-এ publish করে চালাও:

~~~bash
docker run -d --name whoami-web -p 8080:80 traefik/whoami:v1.11.0
~~~

এবার একই host port ব্যবহার করে দ্বিতীয় container চালানোর চেষ্টা করো:

~~~bash
docker run -d --name whoami-web-2 -p 8080:80 traefik/whoami:v1.11.0
~~~

Docker port conflict-এর error দেবে। কারণ প্রথম container ইতিমধ্যে host-এর port 8080 publish করেছে। একই host IP ও protocol-এ একই port একই সময়ে একাধিক container-এর জন্য এভাবে bind করা যায় না।

কোনো failed container object তৈরি হয়ে থাকলে সেটিও সরিয়ে ফেলো:

~~~bash
docker rm -f whoami-web-2
~~~

## 9. Cleanup যাচাই

Experiment-এর শেষে প্রথম container-টিও remove করো:

~~~bash
docker rm -f whoami-web
docker ps -a --filter name=whoami-web
docker ps -a --filter name=whoami-no-publish
~~~

দুই filter-এই কোনো container result না এলে lab-এর container cleanup হয়েছে। Image রেখে দিতে পারো; disk space দরকার হলে আলাদাভাবে remove করো:

~~~bash
docker image rm traefik/whoami:v1.11.0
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
