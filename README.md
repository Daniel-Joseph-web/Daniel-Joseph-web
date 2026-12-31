<div align="center">

<img src="assets/banner.svg" alt="Banner for Joseph (Oluwafemi) Daniel: Computer Engineering, embedded systems, IoT and software" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=900&color=FF6B35&center=true&vCenter=true&width=860&height=70&lines=Hey%2C+I%27m+Joseph.;Computer+Engineering+Student+%7C+Software+Developer;Embedded+Systems+%26+IoT+Enthusiast+%7C+AI+Explorer" alt="Animated introduction: Hey, I'm Joseph. Computer Engineering Student, Software Developer. Embedded Systems and IoT Enthusiast, AI Explorer." />

<p>
I build practical systems at the boundary of hardware and software: microcontroller firmware, IoT dashboards, full-stack web apps and AI-assisted tools.
</p>

<a href="https://daniel-joseph-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-FF6B35?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio website" /></a>
<a href="https://www.linkedin.com/in/joseph-daniel-104b14296"><img src="https://img.shields.io/badge/LinkedIn-FF6B35?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn profile" /></a>
<a href="#connect"><img src="https://img.shields.io/badge/Contact-FF6B35?style=flat-square&logo=gmail&logoColor=white" alt="Contact section" /></a>

</div>

---

## About

I am a **Computer Engineering student (Part 4) at Obafemi Awolowo University**, based in Ile-Ife, Osun State. I am interested in how a sensor reading becomes a decision, how that decision becomes a physical action, and how the software around it stays reliable.

My repositories cover an Arduino parking barrier driven by ultrasonic sensors and a servo, an MQTT air-quality dashboard, a Gemini-powered CCTV analysis app, a payments prototype with AI-assisted bill verification, and multi-service backends built with Express, Prisma, Redis and Socket.IO. I work across the stack, and I am most useful where those layers meet.

I try to understand the problem first, design the architecture around real constraints, test it, and document the result. I am still building experience, so I aim to be clear about what is finished, what is a prototype and what I am still learning.

**Currently learning**

- ESP32 and Wi-Fi-connected sensor nodes
- MQTT and device-to-cloud telemetry
- Control logic and feedback loops for robotics and automation
- Applied AI: structured outputs, verification and evaluation of model responses
- PostgreSQL schema design and API architecture

---

## Areas of engineering interest

| Area | What I have built or practised | Status |
| :--- | :--- | :--- |
| **Embedded systems** | Arduino firmware for sensor polling, servo control, LCD, LED and buzzer feedback, and non-blocking timing with `millis()` | Built |
| **Internet of Things** | MQTT telemetry dashboard reading JSON sensor payloads from a broker | Built, prototype |
| **Robotics & automation** | Sensor-driven actuator control with state logic (the parking barrier); circuit simulation | Early practice |
| **Software engineering** | TypeScript services with typed APIs, background job queues, authentication and role-based access | Built |
| **AI-powered applications** | Gemini multimodal analysis of video, images and documents; perceptual image hashing | Built |
| **Full-stack web** | Next.js App Router apps with server actions, Supabase and Firebase integrations | Built |

---

## Featured projects

Grouped by engineering type. Each card is based on the repository's README, code and manifests. Live demos are linked where a public deployment exists.

### Embedded systems and hardware

#### Smart Parking System

[**Repository**](https://github.com/Daniel-Joseph-web/Smart-Parking-System) · [**Live circuit simulation**](https://mokxi.com/p/APXWzouKcLyUz02o) · `C++ (Arduino)`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | Drivers cannot see whether a single bay is free before reaching the entrance, and manual gate control lets cars in when the bay is full. |
| **Approach** | An Arduino Uno runs one polling loop. Two HC-SR04 ultrasonic sensors watch the entrance and the bay, and a servo barrier opens only when the bay is free. A three-state machine (`IDLE`, `OPEN`, `FULL`) controls the gate. Bay occupancy uses hysteresis (35 cm and 45 cm thresholds) to avoid flicker. |
| **Demonstrates** | Sensor interfacing, GPIO, PWM servo control, I2C display output, state-machine design, and hardware documentation (bill of materials, pin map, flowchart). |
| **Status** | Bench prototype with full documentation. MIT licensed. |

<details>
<summary><b>Implemented features</b></summary>

- Opens the barrier when a car is at the entrance and the bay is free, then closes 1.5 s after the entrance clears.
- Denies entry with an `ACCESS DENIED` message and a longer tone when the bay is occupied.
- 16x2 I2C LCD shows `Parking: FREE` or `FULL` and the gate state.
- Red, yellow and green LEDs and a buzzer give status feedback.
- Serial log at 9600 baud, once per second.

**Known limitations (documented):** one bay only, no payment or queue logic, and the gate can close early if the entrance reading drops while a car is still passing.

</details>

<p align="center">
  <img src="https://raw.githubusercontent.com/Daniel-Joseph-web/Smart-Parking-System/main/media/parking-system-front.jpg" alt="Smart parking prototype on the bench. The LCD shows Parking FREE and Gate OPEN, with the yellow LED on." width="480" />
</p>

### Internet of Things

#### Air Pollution Monitor

[**Repository**](https://github.com/Daniel-Joseph-web/air-pollution-monitor-web) · `JavaScript · Next.js · MQTT`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | Readings from an environmental sensor are only useful if they reach a dashboard live, and the dashboard should be access-controlled. |
| **Approach** | A Next.js and React dashboard subscribes to the `env/telemetry` MQTT topic on a HiveMQ broker, parses JSON payloads (AQI, temperature, humidity) and shows live readings with hazard alerts. Access is handled through Supabase Auth sign-up and sign-in helpers. |
| **Demonstrates** | MQTT publish and subscribe, device-to-dashboard telemetry, authentication flows and session handling. |
| **Status** | Dashboard code is in place. No public deployment is linked, and the README is still the default Next.js template. |

### AI and intelligent systems

#### EstateVision

[**Repository**](https://github.com/Daniel-Joseph-web/estatevision) · [**Live demo**](https://estatevision-indol.vercel.app) · `TypeScript · Next.js · Gemini`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | Reviewing hours of CCTV footage by hand is slow, and property owners need answers with exact timestamps. |
| **Approach** | Uploads go straight to Cloudflare R2 through short-lived presigned URLs scoped to each user. Gemini answers natural-language questions about a full video with structured results and event timestamps. A single-frame endpoint produces one-sentence scene descriptions and flags concerning activity. Firebase Auth verifies ID tokens on the server, and Firestore stores chat history and events. |
| **Demonstrates** | Multimodal AI integration, structured model outputs, per-user storage isolation, server-side authentication, and cascading deletes in a non-relational store. |
| **Status** | Working web app with a live demo, Vitest tests for formatting, fixtures and security helpers, and a mock mode that runs without cloud services. Originally built for a hackathon. |

<details>
<summary><b>Implemented features</b></summary>

- Upload, stream and delete recordings, scoped to the signed-in owner.
- Full-video AI chat with timestamps and optional screenshot reference.
- Live-frame analysis for an operations view.
- Multi-key Gemini failover so one rate-limited key does not stop the app.
- Mock fixtures for demonstrations without a Firebase project or bucket.

</details>

### Backend and full-stack development

#### Verapay

[**Repository**](https://github.com/Daniel-Joseph-web/Vera-pay) · [**Live demo**](https://frontend-pied-six-34.vercel.app) · `TypeScript · Next.js · Express · Prisma`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | Families and project sponsors sending school fees or construction money need evidence that funds reach the intended provider. |
| **Approach** | A sender uploads a bill or invoice. Gemini Flash reads it, and perceptual hashing (`sharp` dHash) flags re-used photos. Paystack resolves bank account details and handles payouts. PayPal sandbox orders cover escrow, and an approval flow is being built for releasing payments. The current approval handler still uses a fixed payee and amount, so it is not yet a general payment flow. The frontend is Next.js 14 with Zustand state. The backend is Express with Prisma on PostgreSQL, with idempotency middleware and webhook routes. |
| **Demonstrates** | Payment-flow architecture, third-party API integration, AI-assisted document verification, and full-stack data modelling. |
| **Status** | Prototype. The live site states its fees are for the prototype. Product requirements, functional requirements and engineering guides are included as Markdown and PDF. |

#### LASUSTECH CBT Platform

[**Repository**](https://github.com/Daniel-Joseph-web/BACKEND-LASUSTECH) · `TypeScript · Express · Prisma · Socket.IO · BullMQ`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | Institutions need secure computer-based testing with role-based access, bulk question import and live invigilation. |
| **Approach** | A pnpm monorepo with three services. An Express 5 REST API handles JWT authentication, role-based access (Admin, Lecturer, Student), Redis-backed rate limiting with a circuit breaker, and an audit log. A BullMQ worker imports questions from PDF, DOCX and XLSX files, with optional Cloudflare AI extraction. A Socket.IO gateway handles live invigilation. Data lives in PostgreSQL through Prisma. |
| **Demonstrates** | Service decomposition, queue-based background processing, realtime events, security controls and containerisation. |
| **Status** | Substantial codebase. Docker Compose and Dockerfiles are included, and there is an OpenAPI specification and an architecture document. There is no unit test suite yet, only a smoke-test script. |

<details>
<summary><b>Implemented features</b></summary>

- Exam scheduling, access codes and public exam entry routes.
- Lecturer authoring with question import, moderation and results.
- Student exam sessions, scoring and appeals.
- Live invigilation controls and camera streaming.
- Admin dashboards, user management and audit trails.

</details>

#### Byte Craft

[**Repository**](https://github.com/Daniel-Joseph-web/BYTE-CRAFT) · [**Live demo**](https://bytecraft-kappa.vercel.app) · `TypeScript · Next.js · Express · Socket.IO`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | Learning groups such as study circles and bootcamps need timed quizzes without a full school management system. |
| **Approach** | A second product that shares the LASUSTECH CBT backend architecture. The Next.js 16 frontend is a PWA with a manifest, a service worker and an offline notice. The backend keeps the same Express, Socket.IO, BullMQ and PostgreSQL architecture. Media is stored in Cloudflare R2 with a local fallback. |
| **Demonstrates** | Adapting a monorepo into a new product, PWA development, storage abstraction and role-based workflows. |
| **Status** | Deployed. Includes an R2 storage test. |

<details>
<summary><b>Implemented features</b></summary>

- Question bank with versioned questions and background import of CSV, XLSX, DOCX and PDF files.
- Scheduled quizzes, access codes, retakes, time extensions and open or close controls.
- Grade bands, result slips, student appeals and an audit log.
- Text-based integrity signals: heartbeats, tab-switch flags and admin broadcasts.

</details>

#### Portfolio and CMS

[**Repository**](https://github.com/Daniel-Joseph-web/my-portfolio) · [**Live site**](https://daniel-joseph-portfolio.vercel.app) · `TypeScript · Next.js · Supabase · Firebase`

| Aspect | Detail |
| :--- | :--- |
| **Problem** | A portfolio should be updated without code changes and should show real engineering activity. |
| **Approach** | Next.js 16 App Router and React 19 with Supabase (Postgres, Auth, Storage) and row-level security. Firebase Admin verifies Google sign-in for the owner and issues httpOnly session cookies. A private `/admin` area manages projects, media, settings and a messages inbox. A contact form validates input on the server with Zod. A GitHub dashboard reads the public GitHub REST API and caches responses for 30 minutes. |
| **Demonstrates** | Two auth providers working together, row-level security, server actions, API caching and a content-managed site. |
| **Status** | Deployed. Scripts for lint, typecheck and build are included. |

### Other repositories

| Repository | What it is | Live demo |
| :--- | :--- | :--- |
| [estate-vision](https://github.com/Daniel-Joseph-web/estate-vision) | Earlier iteration of EstateVision | [Demo](https://estate-vision-eight.vercel.app) |
| [NIFEMI](https://github.com/Daniel-Joseph-web/NIFEMI) | Next.js and Tailwind portfolio website built for another person (Nifemi Osadare) | [Demo](https://nifemi-livid.vercel.app/) |

---

## Technology stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,arduino,typescript,javascript,react,nextjs,tailwind,nodejs,express,postgres,prisma,firebase,supabase,docker,git,github,vercel,python" alt="Technology icons: C++, Arduino, TypeScript, JavaScript, React, Next.js, Tailwind CSS, Node.js, Express, PostgreSQL, Prisma, Firebase, Supabase, Docker, Git, GitHub, Vercel and Python" />
</p>

These technologies appear in the repositories above.

| Category | Technologies |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript, C++ (Arduino), SQL (Prisma and Supabase migrations), Python (documentation build scripts) |
| **Frontend** | React, Next.js 14 to 16 (App Router, server actions), Tailwind CSS, Zustand, AG Grid, Recharts, PWA (manifest and service worker), Framer Motion |
| **Backend** | Node.js, Express, REST APIs, Socket.IO, BullMQ with Redis, Prisma ORM, PostgreSQL, JWT authentication, Zod validation, role-based access control |
| **Document processing** | pdf-parse, mammoth (DOCX), xlsx, sharp (perceptual image hashing) |
| **Embedded and IoT** | Arduino Uno (ATmega328P), HC-SR04 ultrasonic sensors, SG90 servo, 16x2 I2C LCD, LEDs, buzzers, I2C, PWM and GPIO, MQTT (HiveMQ), Mokxi circuit simulation |
| **AI and intelligent systems** | Google Gemini (multimodal video, image and document analysis), Cloudflare AI extraction, structured JSON outputs |
| **Cloud and data services** | Supabase (Postgres, Auth, Storage, row-level security), Firebase (Auth, Firestore, Admin SDK), Cloudflare R2, Paystack, PayPal |
| **Tools and platforms** | Git, GitHub, GitHub Actions, Docker and Docker Compose, Vercel, Render, pnpm workspaces, Vitest, ESLint, Postman, Arduino IDE |

**Learning now:** ESP32 and Wi-Fi sensor nodes, MQTT telemetry, robotics control loops, and applied AI evaluation.

**Exploring:** computer vision on embedded hardware, edge AI, and simulation-first hardware testing.

---

## Current focus

This is an ongoing engineering journey, not a list of finished achievements.

- **Embedded systems:** moving from Arduino bench builds to ESP32, so sensor nodes can report over Wi-Fi.
- **Hardware and software integration:** making the path from a sensor to a dashboard reliable, covering timing, retries and state handling.
- **Robotics and automation:** extending single-actuator control into multi-step control logic with feedback.
- **Software architecture:** applying queues, realtime events and clear API boundaries, which I have worked on in the LASUSTECH and Byte Craft backends.
- **AI-powered applications:** constraining model output with schemas and verification, as in Verapay and EstateVision.
- **Finishing the basics:** adding documentation and tests to the repositories that still lack them, starting with the air monitor and the CBT backend.

---

## GitHub statistics

<table>
<tr>
<td align="center" width="50%">

<img src="https://github-readme-stats.vercel.app/api?username=Daniel-Joseph-web&show_icons=true&hide_border=true&bg_color=0D1117&title_color=FF6B35&icon_color=FF6B35&text_color=E6EDF3&rank_icon=github" alt="GitHub statistics for Daniel-Joseph-web: public repositories, stars, commits and contributions" height="170" />

</td>
<td align="center" width="50%">

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Daniel-Joseph-web&layout=compact&hide_border=true&bg_color=0D1117&title_color=FF6B35&text_color=E6EDF3&langs_count=8" alt="Most-used programming languages across Daniel-Joseph-web's public repositories" height="170" />

</td>
</tr>
</table>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Daniel-Joseph-web&theme=dark&hide_border=true&ring=FF6B35&fire=FF6B35&currStreakLabel=FF6B35" alt="Contribution streak for Daniel-Joseph-web" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Daniel-Joseph-web&theme=github-dark&hide_border=true&custom_title=Contribution%20activity&line=FF6B35&point=E6EDF3&area=true" alt="Contribution activity graph for Daniel-Joseph-web over the past year" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Daniel-Joseph-web&label=Profile%20views&color=FF6B35&style=flat-square" alt="Profile view counter" />
</p>

---

## Connect

| Channel | Link |
| :--- | :--- |
| Portfolio | [daniel-joseph-portfolio.vercel.app](https://daniel-joseph-portfolio.vercel.app) |
| LinkedIn | [linkedin.com/in/joseph-daniel-104b14296](https://www.linkedin.com/in/joseph-daniel-104b14296) |
| GitHub | [github.com/Daniel-Joseph-web](https://github.com/Daniel-Joseph-web) |
| Contact form | Available on the [portfolio](https://daniel-joseph-portfolio.vercel.app) |

I am open to conversations about internships, collaboration on embedded, IoT, AI and full-stack projects, and practical engineering problems.

---

<p align="center"><i>Engineering is where ideas meet constraints. I am building the habit of solving them carefully.</i></p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=FF6B35&height=100&section=footer" alt="Decorative orange footer" width="100%" />
