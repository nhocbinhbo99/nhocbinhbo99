<div align="center">

  <!-- HERO IDENTITY -->
  <img src="./assets/matrix-banner.svg" width="100%" alt="Julian Hoang" />

  <br/>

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

Hey, I'm **Julian Hoang** (**Thành Công** / `nhocbinhbo99`) - a **Backend-focused Full-stack Developer** based in Ho Chi Minh City, Vietnam.

* **Enterprise Backend & Security (Production - Veron Group):** Implementing core RBAC/ABAC access control, 3-tier PII protection (AES-256 + HMAC-SHA256), and SHA-256 hash-chained audit logging modules in **CoreIam** on **vPlatform** (**Laravel 11**, **PostgreSQL**), supporting Decree 13/2023/ND-CP data-privacy controls.
* **Full-Stack & Java / Node.js Systems:** Building concurrent web backends with **Java 21 / Spring Boot 3.5** (JPA `@Version` optimistic locking, EMVCo VietQR, SSE), **Node.js / Express**, **Maven Multi-module** re-architectures, and **React / TypeScript** interfaces.
* **Mobile & Realtime Engineering:** Leading **HeartSync** - an Android-first **React Native (Expo 58)** app backed by **Supabase RLS** (14 tables), **LiveKit WebRTC** 1-on-1 calling, and quota-controlled **Gemini AI** Edge Functions.

---

## Industry Experience

<table width="100%">
  <tr>
    <td width="100%" valign="top">
      <p><strong>vPLATFORM - COREIAM (VERON GROUP)</strong> &nbsp; <code>[PRODUCTION · IN PROGRESS]</code> &bull; <code>10/2026 - Present</code></p>
      <p><sub>Backend / Full-stack Developer - Multi-Tenant RBAC/ABAC, PII Protection &amp; Audit Logging</sub></p>
      <p>
        Implementing and testing core modules in the <strong>CoreIam</strong> security package (<strong>11 governance sub-modules</strong>, <strong>16 migrations</strong>,
        <strong>27 PHPUnit tests / 207 assertions</strong> including adversarial fuzzing). Built <strong>3-tier Phone PII protection</strong>
        (<code>phone_masked</code>, AES-256 <code>phone_encrypted</code>, HMAC-SHA256 <code>phone_hash</code>) and PostgreSQL trigger-guarded
        <strong>SHA-256 hash-chained audit logs</strong> supporting Decree 13/2023/ND-CP data-privacy controls.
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
  </tr>
</table>

<br/>

## Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/nhocbinhbo99/HeartSync-Mobile">HEARTSYNC</a></strong> &nbsp; <code>[MOBILE · IN PROGRESS]</code> &bull; <code>09/2026 - 11/2026</code></p>
      <p><sub>Team Lead &amp; System Architect (Academic Capstone - Team of 3)</sub></p>
      <p>
        Android-first dating &amp; realtime communication app built with feature modules and strict repository contracts.
        Splits PII into <code>profile_private</code> across <strong>14 Supabase RLS tables</strong>, uses transactional
        <code>record_swipe</code> RPC, decoupled <strong>LiveKit WebRTC</strong> calling, quota-controlled <strong>Gemini AI</strong> Edge Functions,
        and <strong>30 Jest suites (117 tests)</strong>.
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
    <td width="50%" valign="top">
      <p><strong><a href="https://github.com/haobodoi/ThunderFood_WWW">THUNDERFOOD</a></strong> &nbsp; <code>[WEB · IN PROGRESS]</code> &bull; <code>09/2026 - 11/2026</code></p>
      <p><sub>Full-Stack Engineer &amp; Design System Lead (Academic Capstone)</sub></p>
      <p>
        Multi-vendor food ordering platform featuring concurrent cart management with <strong>JPA Optimistic Locking (<code>@Version</code>)</strong>,
        dynamic <strong>VietQR (EMVCo)</strong> payment automation, real-time order updates via <strong>Server-Sent Events (SSE &lt;200ms)</strong>,
        and a 66-token storefront design system.
      </p>
      <p>
        <img src="https://img.shields.io/badge/Java_21-000000?style=flat-square&logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/Spring_Boot_3.5-000000?style=flat-square&logo=springboot&logoColor=white" />
        <img src="https://img.shields.io/badge/MariaDB_12-000000?style=flat-square&logo=mariadb&logoColor=white" />
        <img src="https://img.shields.io/badge/React_18-000000?style=flat-square&logo=react&logoColor=white" />
        <img src="https://img.shields.io/badge/SSE-000000?style=flat-square" />
        <img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=white" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><strong><a href="https://ticketflix.me">TICKETFLIX</a></strong> &nbsp; <code>[WEB · LIVE]</code> &bull; <code>09/2025 - 12/2025</code></p>
      <p><sub>Full-stack Developer (Academic Project)</sub></p>
      <p>
        Online movie ticket booking platform featuring a real-time seat map (Standard, VIP, Double) with TTL locks,
        <strong>Google OAuth 2.0 + JWT</strong> authentication, and <strong>MoMo Sandbox</strong> checkout.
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
      <p><sub>Backend / Java Developer (Academic Re-architecture)</sub></p>
      <p>
        Migrated a legacy monolith into a clean <strong>Maven Multi-module</strong> architecture (<code>common</code>, <code>server</code>, <code>client</code>)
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
    <td width="20%" valign="middle"><strong>TESTING &amp; TOOLS</strong></td>
    <td width="80%" valign="middle">
      <img src="https://img.shields.io/badge/PHPUnit-000000?style=flat-square" />
      <img src="https://img.shields.io/badge/Jest-000000?style=flat-square&logo=jest&logoColor=white" />
      <img src="https://img.shields.io/badge/Docker-000000?style=flat-square&logo=docker&logoColor=white" />
      <img src="https://img.shields.io/badge/Git-000000?style=flat-square&logo=git&logoColor=white" />
      <img src="https://img.shields.io/badge/Postman-000000?style=flat-square&logo=postman&logoColor=white" />
      <br/>
      <img src="./assets/spacer.svg" width="950" height="1" alt="" />
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="https://julianhoang.is-a.dev/">Portfolio: julianhoang.is-a.dev</a> &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/julianhoang/">LinkedIn: linkedin.com/in/julianhoang</a> &nbsp;|&nbsp;
  <a href="mailto:thanhconghp.global@gmail.com">Email: thanhconghp.global@gmail.com</a> &nbsp;|&nbsp;
  <a href="https://zalo.me/0889285559">Zalo: 0889285559</a>
</p>
