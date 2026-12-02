<div align="center">

<img src="docs/banner.svg" alt="Thee Social - a full-stack social media platform" width="100%">

<br>

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Django](https://img.shields.io/badge/Django-4.2-092E20?style=for-the-badge&logo=django&logoColor=white)](https://djangoproject.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![SQLite](https://img.shields.io/badge/SQLite-local-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)

[![Pytest-Django](https://img.shields.io/badge/tested%20with-pytest--django-0A9EDC?style=flat-square&logo=pytest&logoColor=white)](https://pytest-django.readthedocs.io/)
[![Paper](https://img.shields.io/badge/paper-PACC2026%20%2F%20IMITEC2026-B31B1B?style=flat-square)](#paper)
[![Live](https://img.shields.io/badge/demo-live%20on%20PythonAnywhere-2ea44f?style=flat-square)](https://thesocial.pythonanywhere.com)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

**[🚀 Live Demo](https://thesocial.pythonanywhere.com)** &nbsp;•&nbsp; **[✨ Features](#features)** &nbsp;•&nbsp; **[🏗️ Architecture](#architecture)** &nbsp;•&nbsp; **[⚙️ Quick Start](#quick-start)** &nbsp;•&nbsp; **[🛡️ Security](#security)** &nbsp;•&nbsp; **[📄 Paper](#paper)**

</div>

<br>

> 🏆 **Paper accepted.** *TheeSocial: Design and Evaluation of a Secure Full-Stack Social Media Web Application Using Django and Hybrid Client-Server Scripting* will be presented at **PACC2026 / IMITEC2026** (26–27 November 2026). [Jump to the paper ↓](#paper)

---

<a id="at-a-glance"></a>
## 🔭 At a Glance

<div align="center">

| 🗄️ **9** | 🎯 **16** | 👥 **3** | 🧪 **138** | ⚡ **−85.4%** | 🔁 **31 → 3** |
|:---:|:---:|:---:|:---:|:---:|:---:|
| tables in 3NF | use cases | user roles | attack vectors tested¹ | news-feed latency | queries per feed load |

</div>

<sub>¹ None succeeded within the tested scope. See [Evaluation](#evaluation).</sub>

---

<a id="about"></a>
## 🌐 About

**Thee Social** is a full-stack social media web application built as a capstone project for **Advanced Software Development V (SOD517C)** at the **Central University of Technology, Free State**. It brings together the ideas that usually get taught separately:

- 🧱 **Model-View-Template (MVT)** structure, split into four Django apps
- 🛡️ **Dual-layer validation**: client-side regex for instant feedback, plus independent server-side Django form validation
- ⚡ **AJAX everywhere it matters**: likes, comments, follows, search and messaging update the page without a reload
- 🔐 **Session management** with a 30-minute inactivity timeout
- 🚄 **Query optimisation** that took the news feed from 31 queries to 3

It was later extended into an engineering case study of the platform's security and performance, reported in the [research paper](#paper).

---

<a id="live-demo"></a>
## 🚀 Live Demo

> **https://thesocial.pythonanywhere.com**

Register a new account and explore. Please don't upload sensitive personal information to the demo.

<!--
<a id="screenshots"></a>
## 📸 Screenshots
Add screenshots to docs/screenshots/ and uncomment this block:

<div align="center">
<img src="docs/screenshots/feed.png" width="32%" alt="News feed">
<img src="docs/screenshots/profile.png" width="32%" alt="Profile">
<img src="docs/screenshots/chat.png" width="32%" alt="Direct messages">
</div>
-->

---

<a id="features"></a>
## ✨ Features

<table>
<tr>
<td width="33%" valign="top">

### 👤 Accounts
- Registration with dual-layer validation
- Secure login and logout
- Profiles with bio, avatar, follower counts and post grid
- Role-based access (User / Admin)

</td>
<td width="33%" valign="top">

### 📝 Posts
- Text and image posts
- Visibility: Public / Followers / Private
- Clickable hashtags
- Edit and delete your own posts
- Paginated news feed

</td>
<td width="33%" valign="top">

### ❤️ Social (all AJAX)
- Like and unlike with instant counts
- Real-time comment rendering
- One-click follow and unfollow
- Suggested-users sidebar

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🔔 Notifications
- Auto-created for likes, comments and follows via **Django Signals**
- Unread badge refreshed every 30 s
- Marked as read on visit

</td>
<td width="33%" valign="top">

### 💬 Messaging
- Inbox with latest-message preview
- Chat interface with AJAX sending
- Read receipts when a conversation is opened

</td>
<td width="33%" valign="top">

### 🔍 Search and Admin
- Live search dropdown after 2 characters
- Finds users (name, bio) and posts (content, hashtags)
- Django admin: moderate posts, manage users and tags

</td>
</tr>
</table>

---

<a id="architecture"></a>
## 🏗️ Architecture

A three-tier design: every request passes through Django's security middleware before reaching the app code, and all database access goes through the ORM.

```mermaid
flowchart TB
    subgraph Client["🌐 Browser"]
        UI["Django templates · HTML5 · Bootstrap 5"]
        JS["JavaScript Fetch (AJAX) · client-side regex validation"]
    end
    subgraph App["🐍 Django application (MVT)"]
        MW["Middleware: Security · Session · CSRF · Auth / RBAC"]
        APPS["accounts · posts · social · messaging"]
        VAL["Views + Forms.clean(): server-side validation"]
        SIG["Signals create notifications"]
    end
    subgraph Data["🗄️ Data tier"]
        ORM["Django ORM (parameterised queries)"]
        DB[("SQLite or MySQL · 9 tables · 3NF")]
    end
    UI -- HTTPS --> MW
    JS -- "JSON + CSRF token" --> MW
    MW --> APPS --> VAL --> ORM --> DB
    APPS -.-> SIG -.-> ORM
```

### What happens when you click ❤️

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser (Fetch)
    participant D as Django view
    participant O as ORM / DB
    U->>B: Click the heart
    B->>D: POST /like/:id/ with X-CSRFToken header
    D->>D: CSRF and login checks
    D->>O: get_or_create Like, or delete it
    O-->>D: Like state
    D-->>B: JSON with liked and likes_count
    B-->>U: Count and icon update, no page reload
    Note over D,O: A signal creates a Notification for the post owner
```

<details>
<summary><b>🗃️ Database schema (9 tables, 3NF)</b></summary>

<br>

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER ||--o{ COMMENT : writes
    USER ||--o{ LIKE : gives
    USER ||--o{ FOLLOW : follower
    USER ||--o{ FOLLOW : following
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ MESSAGE : sends
    USER ||--o{ MESSAGE : receives
    POST ||--o{ COMMENT : has
    POST ||--o{ LIKE : receives
    POST ||--o{ POSTTAG : tagged
    TAG ||--o{ POSTTAG : used_in
```

| Table | Purpose |
|---|---|
| `User` | Extended AbstractUser with bio, avatar, role |
| `Post` | Text/image posts with visibility settings |
| `Comment` | Post comment threads |
| `Like` | Toggle-based post likes (UNIQUE constraint) |
| `Follow` | Directed follow relationships (UNIQUE constraint) |
| `Notification` | Social event alerts (like, comment, follow, message) |
| `Message` | Direct user-to-user messages |
| `Tag` | Unique hashtag definitions |
| `PostTag` | Many-to-many post–tag junction table |

</details>

---

<a id="tech-stack"></a>
## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | HTML5, CSS3, JavaScript (ES6+) | Structure, styling, interactivity |
| **UI** | Bootstrap 5.3 | Responsive dark-themed design |
| **Dynamic content** | AJAX Fetch API | Likes, comments, follows, search |
| **Backend** | Python 3.11+ · Django 4.2 | MVT architecture, routing, business logic |
| **Database** | SQLite (local default) · MySQL 8.0 (evaluated deployment) | Relational storage |
| **ORM** | Django ORM | Parameterised query generation |
| **Auth** | Django Auth + PBKDF2-SHA256 | Sessions, password hashing |
| **Validation** | Django Forms + regex | CSRF protection, input sanitisation |
| **Images** | Pillow | Avatars and post images |
| **Notifications** | Django Signals | Auto-trigger on social events |
| **Testing** | Pytest-Django | Unit and integration tests |
| **Hosting** | PythonAnywhere | Live demo |
| **Collaboration** | Git + GitHub | Source control, pull-request reviews |

🔬 **Evaluation tooling** (used for the study in the paper): OWASP ZAP · SonarQube · OWASP Dependency-Check · Locust · Apache JMeter

---

<a id="quick-start"></a>
## ⚙️ Quick Start

```bash
# 1. Clone
git clone https://github.com/TriggahRay/Social-Media-Lite.git
cd Social-Media-Lite

# 2. Virtual environment
python -m venv venv
venv\Scripts\activate            # macOS / Linux: source venv/bin/activate

# 3. Install and set up
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser

# 4. Folder for uploaded avatars
python -c "import os; os.makedirs('media/profile_pics', exist_ok=True)"

# 5. Run
python manage.py runserver
```

Then open:

| URL | Page |
|---|---|
| `http://127.0.0.1:8000/register/` | Create an account |
| `http://127.0.0.1:8000/login/` | Log in |
| `http://127.0.0.1:8000/` | News feed |
| `http://127.0.0.1:8000/admin/` | Admin panel |

> [!TIP]
> **Prerequisites:** [Python 3.11+](https://python.org/downloads/) and [Git](https://git-scm.com/). [VS Code](https://code.visualstudio.com/) is recommended.

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```
Social-Media-Lite/
│
├── socialmedia/              # Project settings and root URL config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── accounts/                 # User auth, profiles, registration
│   ├── models.py             # Custom User model
│   ├── views.py              # Register, login, logout, profile
│   ├── forms.py              # RegisterForm, LoginForm, ProfileEditForm
│   ├── urls.py
│   └── tests.py
│
├── posts/                    # Post creation, feed, detail
│   ├── models.py             # Post, Tag, PostTag
│   ├── views.py              # Feed, create, edit, delete
│   ├── forms.py              # PostForm
│   ├── urls.py
│   └── tests.py
│
├── social/                   # Likes, comments, follows, notifications
│   ├── models.py             # Like, Comment, Follow, Notification
│   ├── views.py              # AJAX like, comment, follow, notifications
│   ├── signals.py            # Auto-create notifications on social events
│   ├── urls.py
│   └── tests.py
│
├── messaging/                # Direct messages, inbox, search
│   ├── models.py             # Message
│   ├── views.py              # Inbox, conversation, send, search
│   ├── urls.py
│   └── tests.py
│
├── templates/                # base.html plus one folder per app
├── static/css/style.css      # Dark theme stylesheet
├── media/                    # User uploads (gitignored)
├── docs/                     # README assets
├── conftest.py               # Pytest fixtures
├── pytest.ini                # Pytest configuration
├── manage.py
└── requirements.txt
```

</details>

---

<a id="security"></a>
## 🛡️ Security

> [!NOTE]
> Security was designed in layers: client-side checks for fast feedback, server-side checks for the actual guarantee, and the ORM as a final backstop.

### 🔒 Application-level controls (in this repository)

| Threat | Mitigation |
|---|---|
| 💉 SQL injection | Django ORM parameterised queries, no raw SQL |
| 📜 Cross-site scripting | Template auto-escaping; input validated on client and server |
| 🎭 CSRF | CSRF middleware; token sent in the header of every AJAX POST |
| 🚪 Authentication bypass | `@login_required` on protected views |
| 🔑 Insecure direct object references | Ownership checks on edit and delete (`get_object_or_404(..., user=request.user)`) |
| 🔐 Weak passwords | PBKDF2-SHA256 hashing + strength validation |
| 📎 Malicious uploads | Server-side image validation with Pillow |
| 🍪 Session hijacking | HttpOnly session cookies, 30-minute idle timeout, Secure flag in production settings |

<details>
<summary><b>🌍 Deployment-level controls (evaluation environment described in the paper)</b></summary>

<br>

These are configured at the reverse proxy and server, **not** in the application code:

| Control | Configuration |
|---|---|
| HTTPS | TLS 1.3 terminated at Nginx; HTTP redirected to HTTPS; HSTS with a one-year max-age |
| Content Security Policy | Restrictive CSP response header |
| Rate limiting | Nginx `limit_req` on authentication endpoints (5 requests per minute per IP) |
| Logging | Nginx connection logs plus Django application security events, 90-day retention |

</details>

---

<a id="evaluation"></a>
## 📊 Evaluation

The paper evaluates the platform as an engineering case study. Results are reported **within the tested scope**.

| | |
|---|---|
| 🧭 **Threat model** | STRIDE, with controls mapped to each category |
| 🧪 **Manual testing** | 138 attack vectors from the OWASP Web Security Testing Guide; none succeeded |
| 🤖 **Automated scans** | SonarQube (SAST), OWASP ZAP (DAST), OWASP Dependency-Check. Three Low-severity findings (CVSS v3.1 3.1–3.7) found and resolved; no vulnerable dependencies reported |
| 🚦 **Load testing** | Locust, cross-checked with JMeter; methodology and results are in the paper |
| ⚖️ **Comparison** | Against Node.js/Express and React implementations; see the paper |

### ⚡ Query optimisation

`select_related`, `prefetch_related`, aggregation and indexing:

```
News-feed latency (mean)
  Before   ████████████████████  792 ms     31 queries
  After    ███                   116 ms      3 queries      −85.4%
```

Indexing the username lookup cut its latency by **63.4%**.

> [!IMPORTANT]
> Automated scanners cannot prove the absence of vulnerabilities. These results apply to the tested components, tools and configurations. See the limitations section of the paper.

---

<a id="testing"></a>
## 🧪 Testing

```bash
py -m pytest -v                       # run everything
py -m pytest accounts/tests.py -v     # one app at a time
py -m pytest --cov=. --cov-report=term-missing   # with coverage (pip install pytest-cov)
```

| App | Covers |
|---|---|
| `accounts` | Registration, login, logout, profile, session handling |
| `posts` | Feed, create, detail, edit, delete, ownership |
| `social` | Likes, comments, follows, notifications, signals |
| `messaging` | Inbox, conversation, send message, search |

---

<a id="paper"></a>
## 📄 Paper

> ### TheeSocial: Design and Evaluation of a Secure Full-Stack Social Media Web Application Using Django and Hybrid Client-Server Scripting
> Accepted for oral presentation at **PACC2026 / IMITEC2026**, 26–27 November 2026, Muldersdrift, South Africa. Proceedings are to be submitted to IEEE Xplore.

**Authors:** Olipelwe Daniel Msuthwana · Tumello Phage · Nelisiwe Gwinya · Kananelo Thuto Mokoena · Khulumani Sibanda · Ntima Mabanza

<details>
<summary><b>📋 Cite this work</b></summary>

<br>

```
O. D. Msuthwana, T. Phage, N. Gwinya, K. T. Mokoena, K. Sibanda, and N. Mabanza,
"TheeSocial: Design and Evaluation of a Secure Full-Stack Social Media Web
Application Using Django and Hybrid Client-Server Scripting," accepted for
presentation at PACC2026/IMITEC2026, Muldersdrift, South Africa, Nov. 2026.
```

</details>

---

<a id="team"></a>
## 👥 Team

Built by a group of 4 students as part of SOD517C at CUT Free State, working on one Django app each (accounts, posts, social, messaging) with Git feature branches and pull-request reviews.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 🙏 Acknowledgements

[Django](https://docs.djangoproject.com/) · [Bootstrap 5](https://getbootstrap.com/) · [Bootstrap Icons](https://icons.getbootstrap.com/) · [Pytest-Django](https://pytest-django.readthedocs.io/) · [OWASP Top Ten](https://owasp.org/www-project-top-ten/) · [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/) · OWASP ZAP · SonarQube · OWASP Dependency-Check · Locust · Apache JMeter · Central University of Technology, Free State

---

<div align="center">

**⭐ If you found this project interesting, consider starring the repo.**

<sub>Made at CUT Free State · SOD517C Advanced Software Development V · 2026</sub>

</div>
