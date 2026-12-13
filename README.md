<div align="center">

  <!-- HERO IDENTITY -->
  <img src="./assets/jh-banner.png" width="100%" alt="Julian Hoang - Software Engineer" />

  <br/><br/>

  <!-- BIO & IDENTITY -->
  <p align="center">
    <strong>Backend-focused Full-stack Developer</strong><br/>
    <sub>Engineering resilient backend systems, clean domain boundaries, and precision web &amp; mobile interfaces.</sub>
  </p>

  <br/>

  <!-- CONTACT & IDENTITY BAR -->
  <a href="https://julianhoang.is-a.dev/">
    <img src="https://img.shields.io/badge/PORTFOLIO-julianhoang.is--a.dev-050505?style=for-the-badge&labelColor=000000&color=ffffff" alt="Portfolio" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/julianhoang/">
    <img src="https://img.shields.io/badge/LINKEDIN-julianhoang-050505?style=for-the-badge&labelColor=000000&color=ffffff" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:thanhconghp.global@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-thanhconghp.global%40gmail.com-050505?style=for-the-badge&labelColor=000000&color=ffffff" alt="Email" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/LOCATION-HCMC%2C_VIETNAM-050505?style=for-the-badge&labelColor=000000&color=ffffff" alt="Location" />

</div>

---

## About

> *"Engineering resilient backend systems, clean domain boundaries, and precision web & mobile interfaces."*

Hey, I'm **Julian Hoang** (**Thành Công** / `nhocbinhbo99`) - a final-year Software Engineering student at **IUH** (High-Quality Program, GPA 3.22/4.0) and **Backend-focused Full-stack Developer** based in Ho Chi Minh City, Vietnam.

* **Enterprise Backend & Security (Veron Group):** Building multi-tenant RBAC/ABAC modules, 3-tier phone PII storage (masked, AES-256, HMAC-SHA256), and DB trigger-locked SHA-256 audit logs (`Laravel 11`, `PostgreSQL`), backed by `PHPUnit` feature & security tests.
* **Resilient AI & Concurrency Systems (UnionTek & Capstone):** Pairing schema-validated Gemini JSON routers with backend catalog executors, 3-state Circuit Breakers, and PII-safe LRU caching (`Node.js`), alongside `Java 21 / Spring Boot 3.5` systems with JPA `@Version` optimistic locking, EMVCo VietQR, SSE, and `GitHub Actions` CI/CD.
* **Mobile & Realtime Engineering (HeartSync Capstone):** Led a 3-developer team building a `React Native (Expo 58, TypeScript)` app with `Supabase` PostgreSQL RLS, transactional `record_swipe` RPC, `LiveKit` 1-on-1 WebRTC calls, and `Jest` unit/integration testing.

---

## Industry Experience

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <p><strong>VERON GROUP - vPLATFORM (COREIAM)</strong><br/><code>[PRODUCTION]</code> &bull; <code>10/2026 - Present</code></p>
      <p><sub>Backend / Full-stack Developer Intern</sub></p>
      <p>
        Solved multi-tenant data isolation and Decree 13/2023/ND-CP privacy compliance by implementing RBAC/ABAC modules,
        3-tier phone PII storage (masked, AES-256, HMAC-SHA256), and PostgreSQL trigger-locked SHA-256 audit logs.
        Authored <strong>PHPUnit</strong> feature and security tests covering cross-tenant IDOR isolation, boundary validation, and XSS/SQLi fuzzing.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Laravel_11-000000?style=flat-square&logo=laravel&logoColor=white" />
        <img src="https://img.shields.io/badge/PHP-000000?style=flat-square&logo=php&logoColor=white" />
        <img src="https://img.shields.io/badge/Inertia.js-000000?style=flat-square&logo=inertia&logoColor=white" />
        <img src="https://img.shields.io/badge/React-000000?style=flat-square&logo=react&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/PostgreSQL-000000?style=flat-square&logo=postgresql&logoColor=white" />
        <img src="https://img.shields.io/badge/PHPUnit-000000?style=flat-square" />
      </p>
    </td>
    <td width="50%" valign="top">
      <p><strong>UNIONTEK - SIEUMUA247 AI CHATBOT (PoC)</strong><br/><code>[COMPLETED]</code> &bull; <code>07/2026 - 08/2026</code></p>
      <p><sub>Backend / AI Chatbot Intern</sub></p>
      <p>
        Solved LLM price hallucination and API rate-limit outages by pairing a schema-validated <strong>Gemini AI</strong> JSON router
        with deterministic backend catalog executors, a 3-state Circuit Breaker, and a PII-safe LRU cache.
        Built automated <strong>Node.js</strong> regression suites (<code>npm test</code>) covering Vietnamese NLP disambiguation and fallback resilience.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=nodedotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
        <img src="https://img.shields.io/badge/Gemini_API-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/Fuse.js-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/Circuit_Breaker-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/LRU_Cache-000000?style=flat-square" />
      </p>
    </td>
  </tr>
</table>

---

## Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/haobodoi/ThunderFood_WWW">THUNDERFOOD</a></strong> &nbsp; <code>[WEB · COMPLETED]</code> &bull; <code>09/2026 - 11/2026</code></p>
      <p><sub>Backend &amp; Integration Developer (Final Capstone)</sub></p>
      <p>
        Solved concurrent cart race conditions and manual payment reconciliation via <strong>JPA Optimistic Locking (<code>@Version</code>)</strong>,
        live unit-price checks, dynamic EMVCo <strong>VietQR</strong> flows, and <strong>Server-Sent Events (SSE)</strong> order updates to React 18.
        Backed by <strong>JUnit / <code>@WebMvcTest</code></strong> tests and <strong>GitHub Actions CI/CD</strong> (PR test &amp; Vite build checks; Docker + SSH/rsync VPS deploy + smoke checks on <code>main</code>).
      </p>
      <p>
        <img src="https://img.shields.io/badge/Java_21-000000?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Spring_Boot_3.5-000000?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/MariaDB_12-000000?style=flat-square&logo=mariadb&logoColor=white" />
        <img src="https://img.shields.io/badge/React_18-000000?style=flat-square&logo=react&logoColor=white" />
        <img src="https://img.shields.io/badge/JUnit-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/GitHub_Actions-000000?style=flat-square&logo=githubactions&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/nhocbinhbo99/HeartSync-Mobile">HEARTSYNC</a></strong> &nbsp; <code>[MOBILE · COMPLETED]</code> &bull; <code>09/2026 - 11/2026</code></p>
      <p><sub>Team Lead (Team of 3) - Architecture, Auth &amp; Integration (Final Capstone)</sub></p>
      <p>
        Solved sensitive PII exposure and duplicate-match bugs in an Android-first dating &amp; realtime communication app.
        Isolated PII into <code>profile_private</code> via <strong>Supabase PostgreSQL RLS</strong>, built transactional <code>record_swipe</code> RPC,
        1-on-1 <strong>LiveKit WebRTC</strong> calling, JWT-secured <strong>Gemini AI</strong> Edge Functions, and <strong>Jest</strong> unit/integration tests alongside PR reviews.
      </p>
      <p>
        <img src="https://img.shields.io/badge/React_Native-000000?style=flat-square&logo=react&logoColor=white" />
        <img src="https://img.shields.io/badge/Expo_58-000000?style=flat-square&logo=expo&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/Supabase_RLS-000000?style=flat-square&logo=supabase&logoColor=white" />
        <img src="https://img.shields.io/badge/LiveKit_WebRTC-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/Jest-000000?style=flat-square&logo=jest&logoColor=white" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://ticketflix.me">TICKETFLIX</a></strong> &nbsp; <code>[WEB · LIVE]</code> &bull; <code>09/2025 - 12/2025</code></p>
      <p><sub>Full-stack Developer (Academic Project)</sub></p>
      <p>
        Prevented concurrent double-booking on an interactive seat map (Standard, VIP, Double) using TTL temporary seat locks,
        <strong>Google OAuth 2.0 + JWT</strong> authentication, and atomic <strong>MoMo Sandbox</strong> checkout, deployed live at <code>ticketflix.me</code>.
      </p>
      <p>
        <img src="https://img.shields.io/badge/React_19-000000?style=flat-square&logo=react&logoColor=white" />
        <img src="https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=nodedotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
        <img src="https://img.shields.io/badge/MongoDB-000000?style=flat-square&logo=mongodb&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/nhocbinhbo99/PharmacyManagementSystem-Re-architecture">PHARMACY MANAGEMENT SYSTEM</a></strong> &nbsp; <code>[JAVA · COMPLETED]</code> &bull; <code>08/2025 - 11/2025</code></p>
      <p><sub>Backend / Java Developer (Re-architecture)</sub></p>
      <p>
        Re-architected a legacy monolithic desktop app into a clean 3-module <strong>Maven</strong> architecture (<code>common</code>, <code>server</code>, <code>client</code>)
        with <strong>JPA / Hibernate</strong> ACID persistence for catalog, billing, inventory, and sales reporting.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Java-000000?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Maven_Multi--module-000000?style=flat-square&logo=apachemaven&logoColor=white" />
        <img src="https://img.shields.io/badge/JPA_%2F_Hibernate-000000?style=flat-square&logo=hibernate&logoColor=white" />
        <img src="https://img.shields.io/badge/JavaFX-000000?style=flat-square&logo=openjdk&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

## Technical Stack

<table width="100%">
  <tr>
    <td width="20%" valign="middle"><strong>LANGUAGES</strong></td>
    <td width="80%" valign="middle">
      <img src="https://img.shields.io/badge/Java_21-000000?style=flat-square&logo=openjdk&logoColor=white" />
      <img src="https://img.shields.io/badge/PHP-000000?style=flat-square&logo=php&logoColor=white" />
      <img src="https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=white" />
      <img src="https://img.shields.io/badge/JavaScript_ES6+-000000?style=flat-square&logo=javascript&logoColor=white" />
      <img src="https://img.shields.io/badge/SQL-000000?style=flat-square&logo=postgresql&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="20%" valign="middle"><strong>BACKEND</strong></td>
    <td width="80%" valign="middle">
      <img src="https://img.shields.io/badge/Spring_Boot_3.5-000000?style=flat-square&logo=springboot&logoColor=white" />
      <img src="https://img.shields.io/badge/Laravel_11-000000?style=flat-square&logo=laravel&logoColor=white" />
      <img src="https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=nodedotjs&logoColor=white" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
      <img src="https://img.shields.io/badge/JPA_%2F_Hibernate-000000?style=flat-square&logo=hibernate&logoColor=white" />
      <img src="https://img.shields.io/badge/Maven-000000?style=flat-square&logo=apachemaven&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="20%" valign="middle"><strong>FRONTEND &amp; MOBILE</strong></td>
    <td width="80%" valign="middle">
      <img src="https://img.shields.io/badge/React_19-000000?style=flat-square&logo=react&logoColor=white" />
      <img src="https://img.shields.io/badge/React_Native_(Expo)-000000?style=flat-square&logo=expo&logoColor=white" />
      <img src="https://img.shields.io/badge/HTML5_%2F_CSS3-000000?style=flat-square&logo=html5&logoColor=white" />
      <img src="https://img.shields.io/badge/Inertia.js-000000?style=flat-square&logo=inertia&logoColor=white" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-000000?style=flat-square&logo=tailwindcss&logoColor=white" />
      <img src="https://img.shields.io/badge/Vite-000000?style=flat-square&logo=vite&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="20%" valign="middle"><strong>DATA &amp; REALTIME</strong></td>
    <td width="80%" valign="middle">
      <img src="https://img.shields.io/badge/PostgreSQL-000000?style=flat-square&logo=postgresql&logoColor=white" />
      <img src="https://img.shields.io/badge/MariaDB-000000?style=flat-square&logo=mariadb&logoColor=white" />
      <img src="https://img.shields.io/badge/MongoDB-000000?style=flat-square&logo=mongodb&logoColor=white" />
      <img src="https://img.shields.io/badge/Supabase_(RLS_%26_RPC)-000000?style=flat-square&logo=supabase&logoColor=white" />
      <img src="https://img.shields.io/badge/LiveKit_WebRTC-000000?style=flat-square" />
      <img src="https://img.shields.io/badge/OAuth2_%2F_JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="20%" valign="middle"><strong>TESTING &amp; CI/CD</strong></td>
    <td width="80%" valign="middle">
      <img src="https://img.shields.io/badge/PHPUnit-000000?style=flat-square" />
      <img src="https://img.shields.io/badge/JUnit_%2F_@WebMvcTest-000000?style=flat-square" />
      <img src="https://img.shields.io/badge/Jest-000000?style=flat-square&logo=jest&logoColor=white" />
      <img src="https://img.shields.io/badge/GitHub_Actions-000000?style=flat-square&logo=githubactions&logoColor=white" />
      <img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=white" />
      <img src="https://img.shields.io/badge/Git-000000?style=flat-square&logo=git&logoColor=white" />
      <img src="https://img.shields.io/badge/Postman-000000?style=flat-square&logo=postman&logoColor=white" />
      <br/>
      <img src="./assets/spacer.svg" width="950" height="1" alt="" />
    </td>
  </tr>
</table>

---

## Contact

<p align="center">
  <a href="https://julianhoang.is-a.dev/">
    <img src="https://img.shields.io/badge/PORTFOLIO-julianhoang.is--a.dev-050505?style=for-the-badge&labelColor=000000&color=ffffff&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/julianhoang/">
    <img src="https://img.shields.io/badge/LINKEDIN-julianhoang-050505?style=for-the-badge&labelColor=000000&color=ffffff&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:thanhconghp.global@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-thanhconghp.global%40gmail.com-050505?style=for-the-badge&labelColor=000000&color=ffffff&logo=gmail&logoColor=white" alt="Email" />
  </a>
  &nbsp;
  <a href="https://zalo.me/0889285559">
    <img src="https://img.shields.io/badge/ZALO-0889285559-050505?style=for-the-badge&labelColor=000000&color=ffffff&logo=zalo&logoColor=white" alt="Zalo" />
  </a>
</p>
