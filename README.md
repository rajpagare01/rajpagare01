<!-- ANIMATED HERO BANNER -->
<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Raj Pagare — Java Backend Developer | Microservices, Distributed Systems & System Design" />
</div>

<br/>

<!-- DEVELOPER IDENTITY DASHBOARD -->
<div align="center">
  <img src="./assets/developer-dashboard.svg" width="100%" alt="Developer Identity Dashboard — B.Tech CSE 2027, Indore, Java & Backend Engineering" />
  <br/><br/>
  <a href="https://github.com/rajpagare01"><img src="https://img.shields.io/badge/-GitHub-0D152B?style=flat-square&logo=github&logoColor=F8FAFC&labelColor=070B19" alt="GitHub" /></a>
  <a href="https://linkedin.com/in/raj-pagare-b97788274"><img src="https://img.shields.io/badge/-LinkedIn-0D152B?style=flat-square&logo=linkedin&logoColor=38BDF8&labelColor=070B19" alt="LinkedIn" /></a>
  <a href="https://raj-pagare-portfolio-three.vercel.app/"><img src="https://img.shields.io/badge/-Portfolio-0D152B?style=flat-square&logo=vercel&logoColor=22D3EE&labelColor=070B19" alt="Portfolio" /></a>
  <a href="https://leetcode.com/u/rajpagare1/"><img src="https://img.shields.io/badge/-LeetCode-0D152B?style=flat-square&logo=leetcode&logoColor=F59E0B&labelColor=070B19" alt="LeetCode" /></a>
  <a href="mailto:rajpagare305@gmail.com"><img src="https://img.shields.io/badge/-rajpagare305@gmail.com-0D152B?style=flat-square&logo=gmail&logoColor=A78BFA&labelColor=070B19" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=rajpagare01&color=0D152B&style=flat-square&label=PROFILE+VIEWS" alt="Profile Views" />
</div>

<br/>

---

## Animated Technology Ecosystem

<div align="center">
  <img src="./assets/tech-ecosystem.svg" width="100%" alt="Animated Technology Ecosystem — Java 21, Spring Boot, Microservices, RabbitMQ, Redis, PostgreSQL, Docker, AWS S3" />
</div>

<br/>

---

## Flagship Project — ForgeAI

> **Autonomous Engineering Governance & Traceability Operating System**
> Tracing software requirements deterministically from specification and sprint tasks down to Git commits, pull requests, JUnit test suites, and AI blast-radius intelligence across a **10-container event-driven system**.

<div align="center">
  <img src="./assets/forgeai-architecture.svg" width="100%" alt="ForgeAI Event-Driven Microservices Architecture" />
</div>

<br/>

| System Plane | Verified Implementation in [`rajpagare01/ForgeAI`](https://github.com/rajpagare01/ForgeAI) |
| :--- | :--- |
| **Edge & Multi-Tenant Security** | **Spring Cloud API Gateway** (`:8080`, WebFlux) strips forged identity headers, validates RS256 JWTs against **Identity Service** JWKS (`/.well-known/jwks.json`), enforces **Redis** sliding-window rate limits & token revocation, and injects `X-ForgeAI-Internal: attested`. |
| **Java 21 Microservice Mesh** | Four bounded-context **Spring Boot 3.2** services — **Identity** (`:8081`), **Source Control** (`:8082`), **Testing** (`:8083`), and **Project** (`:8085`) — backed by isolated **PostgreSQL 16** databases (`forgeai_identity`, `source_control_db`, `testing_db`, `forgeai_project`). |
| **Transactional Outbox & AMQP** | Domain changes and `outbox` rows commit atomically in PostgreSQL; `OutboxPublisherRelay` dual-dispatches events to the local Spring bus and **RabbitMQ 3.13** topic exchange (`forgeai.events.exchange`) with Dead-Letter Queue isolation (`forgeai.events.dlx` / `dlq`). |
| **AI Intelligence Engine** | Python **FastAPI** `ai-service` (`:8084`) indexes AST code chunks into **PostgreSQL `pgvector`** (`ai_db`) and orchestrates **Google Gemini** & **Groq Llama** for PR blast-radius scoring, secret scanning, and remediation PR proposals. |

<div align="center">
  <a href="https://github.com/rajpagare01/ForgeAI"><img src="https://img.shields.io/badge/Explore_ForgeAI_Source_Code-%E2%86%92-0D152B?style=flat-square&logo=github&logoColor=22D3EE&labelColor=070B19" alt="Explore ForgeAI Repository" /></a>
</div>

<br/>

---

## Featured Project Gallery

<div align="center">
  <table>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/rajpagare01/ForgeAI">
          <img src="./assets/projects/forgeai.svg" width="100%" alt="ForgeAI — Traceability Spine & Event Mesh" />
        </a>
        <h3><a href="https://github.com/rajpagare01/ForgeAI">ForgeAI</a></h3>
        <p>Autonomous engineering traceability platform linking requirements, tasks, Git activity, CI tests, and AI risk analysis.</p>
        <p><code>Java 21</code> <code>Spring Boot 3.2</code> <code>Spring Cloud Gateway</code> <code>RabbitMQ</code> <code>PostgreSQL pgvector</code> <code>Redis</code> <code>FastAPI</code> <code>Next.js 16</code> <code>Docker</code></p>
        <ul>
          <li>10-container event-driven mesh with isolated per-service PostgreSQL databases</li>
          <li>Transactional Outbox relay, AMQP topic exchange, DLQ isolation, and JWKS edge attestation</li>
        </ul>
        <p><a href="https://github.com/rajpagare01/ForgeAI">Repository →</a></p>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/rajpagare01/Campus-sync">
          <img src="./assets/projects/campussync.svg" width="100%" alt="CampusSync — Real-Time Campus Social & Event Hub" />
        </a>
        <h3><a href="https://github.com/rajpagare01/Campus-sync">CampusSync</a></h3>
        <p>Full-stack campus social, event management, and society platform with real-time notifications and check-in workflows.</p>
        <p><code>Java 21</code> <code>Spring Boot 3.5</code> <code>Spring Security</code> <code>WebSocket</code> <code>Redis</code> <code>RabbitMQ</code> <code>MySQL</code> <code>AWS S3</code> <code>React</code></p>
        <ul>
          <li>JWT + RBAC authorization, Redis token blocklist, rate limiting, and WebSocket presence updates</li>
          <li>Async RabbitMQ job consumers, Razorpay payments, QR check-ins, and Testcontainers + k6 testing</li>
        </ul>
        <p><a href="https://campusconnect-feed.vercel.app/">Live Demo ↗</a> · <a href="https://github.com/rajpagare01/Campus-sync">Repository →</a></p>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/rajpagare01/DevCommand">
          <img src="./assets/projects/devcommand.svg" width="100%" alt="DevCommand — Developer Command Center HUD" />
        </a>
        <h3><a href="https://github.com/rajpagare01/DevCommand">DevCommand</a></h3>
        <p>Personal developer command center for tracking DSA problems, interview pipelines, learning roadmaps, and daily execution.</p>
        <p><code>Java 23</code> <code>Spring Boot 3.5</code> <code>Spring AI</code> <code>PostgreSQL pgvector</code> <code>Flyway</code> <code>React 19</code> <code>TypeScript</code> <code>Docker</code> <code>k6</code></p>
        <ul>
          <li>Command dispatcher architecture with Gemini/Groq Spring AI integration and Telegram bot flow</li>
          <li>JPA Specifications filtering, Flyway schema migrations, JWT security, and DB-backed rate limiting</li>
        </ul>
        <p><a href="https://github.com/rajpagare01/DevCommand">Repository →</a></p>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/rajpagare01/JobShield">
          <img src="./assets/projects/jobshield.svg" width="100%" alt="JobShield — Security Shield & Application Tracking" />
        </a>
        <h3><a href="https://github.com/rajpagare01/JobShield">JobShield</a></h3>
        <p>Job application management backend streamlining candidate profiles, resume versioning, and pipeline tracking.</p>
        <p><code>Java 21</code> <code>Spring Boot 3.3</code> <code>Spring Security</code> <code>JJWT</code> <code>Spring Data JPA</code> <code>PostgreSQL</code> <code>Docker</code></p>
        <ul>
          <li>Stateless JJWT authentication filter with role-based access control and global exception handling</li>
          <li>Modular entity architecture covering candidate profiles, resumes, and application profiles</li>
        </ul>
        <p><a href="https://github.com/rajpagare01/JobShield">Repository →</a></p>
      </td>
    </tr>
    <tr>
      <td width="50%" valign="top">
        <a href="https://github.com/rajpagare01/SafeRoute">
          <img src="./assets/projects/saferoute.svg" width="100%" alt="SafeRoute — Geospatial SOS & Risk Radar" />
        </a>
        <h3><a href="https://github.com/rajpagare01/SafeRoute">SafeRoute</a></h3>
        <p>Women safety and emergency tracking ecosystem delivering instant SOS triggers, live tracking, and zone risk prediction.</p>
        <p><code>Java</code> <code>Spring Boot</code> <code>Python</code> <code>MySQL</code></p>
        <ul>
          <li>Real-time SOS trigger workflow, live location tracking, and automated emergency alert routing</li>
          <li>Admin analytics dashboard paired with Python-based unsafe-zone prediction</li>
        </ul>
        <p><a href="https://github.com/rajpagare01/SafeRoute">Repository →</a></p>
      </td>
      <td width="50%" valign="top">
        <a href="https://github.com/rajpagare01/SamvidhanSetu">
          <img src="./assets/projects/samvidhansetu.svg" width="100%" alt="Samvidhan Setu — Constitutional Knowledge Graph" />
        </a>
        <h3><a href="https://github.com/rajpagare01/SamvidhanSetu">Samvidhan Setu</a></h3>
        <p>Interactive web platform making the articles, schedules, and amendments of the Constitution of India accessible.</p>
        <p><code>Java</code> <code>JavaScript</code> <code>MySQL</code> <code>HTML5</code> <code>CSS3</code></p>
        <ul>
          <li>Structured relational schema indexing constitutional articles, parts, schedules, and amendments</li>
          <li>Interactive frontend exploration designed for fast lookup and accessible civic learning</li>
        </ul>
        <p><a href="https://github.com/rajpagare01/SamvidhanSetu">Repository →</a></p>
      </td>
    </tr>
  </table>

  <details>
    <summary><b>More Foundational Projects</b></summary>
    <br/>
    <p><code>Bank Management System</code> · <code>Bus Booking System</code> · <code>Brick Breaker Game</code> · <code>YouTube Frontend Clone</code> · <code>Swiggy Frontend Clone</code></p>
  </details>
</div>

<br/>

---

## Coding & GitHub Analytics Dashboard

<div align="center">
  <!-- LIVE GITHUB STATS & CONTRIBUTION STREAK -->
  <img height="175" src="https://github-stats-extended.vercel.app/api?username=rajpagare01&show_icons=true&bg_color=070B19&border_color=1E293B&title_color=38BDF8&text_color=CBD5E1&icon_color=8B5CF6&ring_color=22D3EE&border_radius=12" alt="GitHub statistics" />
  <img height="175" src="https://streak-stats.demolab.com?user=rajpagare01&theme=tokyonight&background=070B19&border=1E293B&stroke=1E293B&ring=22D3EE&fire=8B5CF6&currStreakLabel=38BDF8&currStreakNum=F8FAFC&sideNums=F8FAFC&sideLabels=94A3B8&dates=64748B&border_radius=12" alt="Contribution streak" />
  <br/><br/>

  <!-- LANGUAGE DISTRIBUTION & LEETCODE TELEMETRY -->
  <img height="185" src="https://github-stats-extended.vercel.app/api/top-langs/?username=rajpagare01&layout=compact&bg_color=070B19&border_color=1E293B&title_color=38BDF8&text_color=CBD5E1&border_radius=12" alt="Programming language distribution" />
  <a href="https://leetcode.com/u/rajpagare1/">
    <img height="185" src="https://leetcard.jacoblin.cool/rajpagare1?theme=dark&font=JetBrains%20Mono&ext=heatmap&border=0" alt="LeetCode statistics" />
  </a>
  <br/><br/>

  <!-- ANIMATED CONTRIBUTION SNAKE -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rajpagare01/rajpagare01/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rajpagare01/rajpagare01/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/rajpagare01/rajpagare01/output/github-contribution-grid-snake-dark.svg" alt="Animated contribution snake" width="96%" />
  </picture>
  <br/><br/>

  <!-- CONTRIBUTION ACTIVITY GRAPH -->
  <picture>
    <source srcset="https://raw.githubusercontent.com/rajpagare01/rajpagare01/output/activity-graph.svg" />
    <img src="./assets/activity-graph.svg" alt="Contribution activity graph" width="96%" />
  </picture>
</div>

<br/>

---

<!-- ANIMATED PORTFOLIO FOOTER -->
<div align="center">
  <img src="./assets/footer.svg" width="100%" alt="Raj Pagare — Let's build reliable distributed systems together." />
  <br/><br/>
  <a href="mailto:rajpagare305@gmail.com">Get in Touch</a> · <a href="https://linkedin.com/in/raj-pagare-b97788274">LinkedIn</a> · <a href="https://raj-pagare-portfolio-three.vercel.app/">Portfolio</a> · <a href="https://leetcode.com/u/rajpagare1/">LeetCode</a>
</div>
