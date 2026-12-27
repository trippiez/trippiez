<h1 align="center">Hi, I'm Eric Ivanov 👋</h1>

<h3 align="center">QA Automation Engineer | Python</h3>

<p align="center">
  UI & API Automation • Integration Testing • Data Integrity • CI/CD
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/trippiez/">
    <img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" />
  </a>
  <a href="https://github.com/search?q=is%3Apr+author%3Atrippiez&type=pullrequests">
    <img src="https://img.shields.io/badge/Open%20Source%20Contributions-181717?style=for-the-badge&logo=github&logoColor=white" alt="Open Source Contributions" />
  </a>
  <a href="https://t.me/ssstqdm">
    <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
</p>

---

## 👨‍💻 About Me

I'm a Python QA Automation Engineer based in Moldova, with 2 years of background in Python web development.

I contribute automated tests and bug fixes to open-source applications across financial software, inventory management and customer support.

My primary focus is testing business-critical workflows, identifying edge cases and verifying data integrity across application layers.

- 🧪 Building automated UI, API and integration tests
- 🐘 Testing PostgreSQL transactions, concurrency and rollback behavior
- 🎭 Automating end-to-end workflows with Playwright
- 🔍 Investigating defects and writing regression tests
- ⚙️ Working with CI/CD pipelines, Docker and Linux

**Open to remote QA Automation opportunities.**

---

## 🚀 Featured Open Source Contributions

### 🏦 [Securo](https://github.com/securo-finance/securo) — Financial Management

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Stars](https://img.shields.io/github/stars/securo-finance/securo?style=flat-square&logo=github)

**Concurrency Testing • Transaction Management • Data Integrity**

- **Concurrent import recovery after rollback** — Added a PostgreSQL integration test verifying that a waiting import correctly processes overlapping transactions after the first import fails. Verified database locking, rollback cleanup and background task scheduling. [#2701](https://github.com/securo-finance/securo/pull/2701)

- **Duplicate detection in concurrent imports** — Added integration coverage for overlapping financial imports in both execution orders, verifying that shared transactions are imported exactly once and import logs remain consistent. [#2686](https://github.com/securo-finance/securo/pull/2686)

### 📦 [InvenTree](https://github.com/inventree/InvenTree) — Inventory Management

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=flat-square)
![Stars](https://img.shields.io/github/stars/inventree/InvenTree?style=flat-square&logo=github)

**API Testing • Regression Testing • Business Logic • Bug Fixes**

- **Fixed duplicate stock creation** — Fixed an import API defect that caused repeated row IDs to create duplicate inventory records. Added regression coverage verifying stock quantities and correct processing of distinct rows. [#13463](https://github.com/inventree/InvenTree/pull/13463)

- **Fixed CSV import validation errors** — Identified and fixed a defect that left rejected import rows with an incorrect validation status and missing error details. Added an API regression test. [#13406](https://github.com/inventree/InvenTree/pull/13406)

- **Stock allocation and availability** — Added API coverage for partial sales order shipments, verifying stock reservation, availability and subsequent reallocation. [#13649](https://github.com/inventree/InvenTree/pull/13649)

- **Import validation and error handling** — Added tests for mixed-validity import batches and manual correction of invalid rows. [#13450](https://github.com/inventree/InvenTree/pull/13450) · [#13260](https://github.com/inventree/InvenTree/pull/13260)

### 🎫 [django-helpdesk](https://github.com/django-helpdesk/django-helpdesk) — Customer Support

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Stars](https://img.shields.io/github/stars/django-helpdesk/django-helpdesk?style=flat-square&logo=github)

**End-to-End Testing • Role-Based Access • Integration Testing**

- **Private reply confidentiality** — Added Playwright E2E coverage verifying that internal staff replies remain hidden from customers, including after page reloads. [#1555](https://github.com/django-helpdesk/django-helpdesk/pull/1555)

- **Ticket escalation workflows** — Added integration tests verifying that escalation skips tickets on hold, processes active overdue tickets and resumes correctly after a hold is released. [#1561](https://github.com/django-helpdesk/django-helpdesk/pull/1561)

- **Multi-user browser testing** — Verified public staff reply visibility across separate browser sessions, including persistence after page reloads. [#1517](https://github.com/django-helpdesk/django-helpdesk/pull/1517)

- **Public ticket creation** — Added four Playwright E2E scenarios covering attachments, priority, due dates and input validation. [#1499](https://github.com/django-helpdesk/django-helpdesk/pull/1499)

<p align="center">
  <a href="https://github.com/search?q=is%3Apr+author%3Atrippiez&type=pullrequests">
    <img src="https://img.shields.io/badge/View%20All%20Pull%20Requests-24292F?style=for-the-badge&logo=github&logoColor=white" alt="View All Pull Requests" />
  </a>
  <a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3Atrippiez&type=pullrequests">
    <img src="https://img.shields.io/badge/Merged%20Pull%20Requests-8957E5?style=for-the-badge&logo=github&logoColor=white" alt="Merged Pull Requests" />
  </a>
</p>

---

## 🛠️ Technology Stack

### Test Automation

<p>
  <img width="42" title="Python" alt="Python" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Pytest" alt="Pytest" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytest/pytest-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Playwright" alt="Playwright" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/playwright/playwright-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Selenium" alt="Selenium" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/selenium/selenium-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Postman" alt="Postman" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postman/postman-original.svg" />
</p>

`Python` `Pytest` `Playwright` `Selenium` `Requests` `Postman`

### Backend & Databases

<p>
  <img width="42" title="Django" alt="Django" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/django/django-plain.svg" />&nbsp;&nbsp;
  <img width="42" title="PostgreSQL" alt="PostgreSQL" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" />&nbsp;&nbsp;
  <img width="42" title="SQLite" alt="SQLite" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/sqlite/sqlite-original.svg" />
</p>

`Django` `REST API` `SQL` `PostgreSQL` `SQLite`

### CI/CD & Infrastructure

<p>
  <img width="42" title="Docker" alt="Docker" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Linux" alt="Linux" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Bash" alt="Bash" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Git" alt="Git" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" />&nbsp;&nbsp;
  <img width="42" title="GitHub Actions" alt="GitHub Actions" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/githubactions/githubactions-original.svg" />&nbsp;&nbsp;
  <img width="42" title="Jenkins" alt="Jenkins" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jenkins/jenkins-original.svg" />
</p>

`Docker` `Linux` `Bash` `Git` `GitHub Actions` `Jenkins`

---

## 🧪 Testing Expertise

| Area | Focus |
|---|---|
| UI Automation | Browser automation, multi-user workflows, form validation |
| API Testing | REST APIs, request validation, error handling |
| Integration Testing | Database interactions, application workflows, service behavior |
| Database Testing | SQL, transactions, locking, rollback, data consistency |
| Concurrency Testing | Race conditions, synchronization, duplicate prevention |
| Regression Testing | Defect reproduction, bug fixes, regression coverage |
| Test Design | Boundary values, equivalence partitioning, state transitions |

---

## 🤝 Let's Connect

I'm always interested in discussing test automation, software quality and open-source collaboration.

For professional inquiries and remote opportunities, **LinkedIn is the best way to reach me.**

<p align="center">
  <a href="https://www.linkedin.com/in/trippiez/">
    <img src="https://img.shields.io/badge/Eric%20Ivanov%20%7C%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Eric Ivanov on LinkedIn" />
  </a>
  <a href="https://t.me/ssstqdm">
    <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
</p>

<p align="center">
  🌍 Moldova &nbsp;•&nbsp; Remote
</p>
