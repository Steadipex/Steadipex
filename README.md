<p align="center">
  <img src="./assets/engineering-banner.svg" width="100%" alt="Aditya Mondal — Building software from the inside out." />
</p>

<p align="center">
  <a href="https://steadipex.github.io"><img src="https://img.shields.io/badge/Portfolio-203D34?style=for-the-badge&logo=googlechrome&logoColor=D9ED9B" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/aditya-mondal007/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/Steadipex/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="mailto:adityamondal.cps@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

### About me

I'm Aditya, a Computer Science student at **VIT-AP University**, interested in the engineering behind reliable software — from database internals and networking protocols to intelligent systems and mobile applications.

I like understanding what happens beneath an abstraction, building prototypes to test those ideas, and turning them into usable products. I am particularly interested in how systems behave when networks fail, data needs to survive a crash, or sensor inputs become unreliable.

```yaml
focus:
  - Systems engineering & database internals
  - Distributed networking & resilient software
  - Applied AI & computer vision
  - Backend architecture & mobile development

exploring:
  - Carbon-aware computing
  - Efficient resource scheduling
  - Data structures & algorithms
```

---

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### NanoDB
**Database internals · Local prototype**

A relational database engine built from scratch in Python to explore the mechanics of durable storage.

- SQL parsing and query execution
- B+ tree indexing and persistent pages
- Write-ahead logging and transaction recovery

<img src="https://skillicons.dev/icons?i=python" height="34" alt="Python" />

[Project overview →](https://steadipex.github.io/#projects)

</td>
<td width="50%" valign="top">

### GhostMesh
**Peer-to-peer networking · Local prototype**

An offline-first messaging system designed to communicate over local networks without a central cloud service.

- Peer discovery and asynchronous transport
- Multi-hop and store-and-forward routing
- Encryption primitives and message queues

<img src="https://skillicons.dev/icons?i=python" height="34" alt="Python" />

[Project overview →](https://steadipex.github.io/#projects)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### AEROGUARD
**Applied AI · Public source**

An environment-adaptive drone detection and tracking prototype.

- YOLO detection and ByteTrack tracking
- Adaptive confidence weighting and health modes
- Simulated RF and radar inputs for fusion experiments

<img src="https://skillicons.dev/icons?i=python,opencv,pytorch" height="34" alt="Python, OpenCV, PyTorch" />

[View repository →](https://github.com/Steadipex/AEROGUARD)

</td>
<td width="50%" valign="top">

### Campus-OS
**Mobile and backend · Public source**

A campus companion for students to access academic information through an app.

- Flutter frontend and REST API
- FastAPI and PostgreSQL architecture
- Campus portal integration in development

<img src="https://skillicons.dev/icons?i=flutter,dart,fastapi,postgres" height="34" alt="Flutter, Dart, FastAPI, PostgreSQL" />

[View repository →](https://github.com/Steadipex/campus-os)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### MLC × ACS Hackathon
**Real-time backend · Public source**

A service for competition teams, scoring and live leaderboard updates.

- REST endpoints and administrative workflows
- Server-Sent Events for live updates
- Ranking and statistics

<img src="https://skillicons.dev/icons?i=nodejs,express,js" height="34" alt="Node.js, Express, JavaScript" />

[View repository →](https://github.com/Steadipex/MLC-x-ACS-hackathon)

</td>
<td width="50%" valign="top">

### Daam
**Price intelligence · In development**

A cross-marketplace shopping comparison concept focused on discovering relevant listings and identifying better value.

- Product matching and price normalization
- Ranking and retailer trust signals
- Web and mobile experience

<img src="https://skillicons.dev/icons?i=html,css,js" height="34" alt="HTML, CSS, JavaScript" />

[Project overview →](https://steadipex.github.io/#projects)

</td>
</tr>
</table>

> NanoDB and GhostMesh are recent prototypes awaiting public source uploads and further testing. AEROGUARD's RF/radar inputs are simulated; GhostMesh is not a production-audited secure messenger.

## Technical toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=python,java,c,cpp,js,dart&perline=6" height="42" alt="Python, Java, C, C++, JavaScript, Dart" /> |
| **Backend & storage** | <img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,postgres,sqlite&perline=5" height="42" alt="FastAPI, Node.js, Express, PostgreSQL, SQLite" /> |
| **AI & vision** | <img src="https://skillicons.dev/icons?i=pytorch,opencv" height="42" alt="PyTorch, OpenCV" /> &nbsp; YOLO · ByteTrack |
| **Mobile & web** | <img src="https://skillicons.dev/icons?i=flutter,html,css" height="42" alt="Flutter, HTML, CSS" /> |
| **Engineering tools** | <img src="https://skillicons.dev/icons?i=git,github,docker,vscode,androidstudio" height="42" alt="Git, GitHub, Docker, VS Code, Android Studio" /> |

## Under the hood

A glimpse into the architecture of **AEROGUARD**. Rather than treating every sensor input equally, the prototype adjusts confidence weights based on simulated environmental health.

```mermaid
flowchart LR
    A[Camera / YOLO] --> F{Adaptive fusion}
    B[Simulated RF] --> F
    C[Simulated radar] --> F
    H[Environmental health model] -. adjusts weights .-> F
    F --> T[Confidence gating]
    T --> D[Detection & tracking]
    classDef core fill:#203d34,stroke:#8db68e,color:#f4f2eb;
    class F,T core;
```

## Activity & problem solving

<p align="center">
  <img width="48%" src="https://github-readme-stats.vercel.app/api?username=Steadipex&show_icons=true&hide_border=true&bg_color=203d34&title_color=d9ed9b&icon_color=d9ed9b&text_color=f4f2eb" alt="GitHub activity statistics" />
  <img width="48%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Steadipex&layout=compact&hide_border=true&bg_color=203d34&title_color=d9ed9b&text_color=f4f2eb" alt="Repository language distribution" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Steadipex&hide_border=true&bg_color=203d34&color=f4f2eb&line=d9ed9b&point=d9ed9b" alt="GitHub contribution activity" />
</p>

<p align="center">
  <a href="https://leetcode.com/u/Steadipex/"><img width="460" src="https://leetcard.jacoblin.cool/Steadipex?theme=dark&font=JetBrains%20Mono&ext=heatmap" alt="LeetCode progress" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Steadipex/Steadipex/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Steadipex/Steadipex/output/github-snake.svg" />
    <img src="https://raw.githubusercontent.com/Steadipex/Steadipex/output/github-snake.svg" alt="Contribution snake animation" />
  </picture>
</p>

---

## Let's build something meaningful.

Open to software engineering internships, technical collaborations and hackathons.

**[Explore my portfolio](https://steadipex.github.io)** · **[Connect on LinkedIn](https://www.linkedin.com/in/aditya-mondal007/)** · **[Send an email](mailto:adityamondal.cps@gmail.com)**

<p align="center"><sub>Understand the problem. Design for failure. Keep building.</sub></p>
