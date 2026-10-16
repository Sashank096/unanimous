# ✨ U_NANI_MOUS — Unified Career Identity, AI-Engineered Resume Studio & Dynamic Portfolio Platform

<p align="center">
  <img src="docs/images/unanimous_hero_preview.jpg" alt="U_NANI_MOUS Career Workstation & Resume Studio UI" width="100%" style="border-radius: 14px; box-shadow: 0 20px 45px rgba(0,0,0,0.6);" />
</p>

<div align="center">

# ⚡ U_NANI_MOUS
### *Build once. Format with precision. Present everywhere.*

[![Production Deployment](https://img.shields.io/badge/Vercel-Live%20Demo-000000.svg?logo=vercel&logoColor=white)](https://unanimous-topaz.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0%2B-000000.svg?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Auth%20%7C%20Postgres%20%7C%20Storage-3ECF8E.svg?logo=supabase&logoColor=white)](https://supabase.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-2.0%20Flash-4285F4.svg?logo=google&logoColor=white)](https://ai.google.dev/)
[![ATS Compatibility](https://img.shields.io/badge/ATS-100%25%20Heuristic%20Engine-brightgreen.svg)](#-ats-precision-scoring-engine)
[![Print-to-PDF](https://img.shields.io/badge/Export-Pixel--Perfect%20PDF-red.svg)](#-16-ats-engineered-resume-templates)

**[🚀 Explore Live Web App](https://unanimous-topaz.vercel.app)** • **[🌐 GitHub Repository](https://github.com/Sashank096/unanimous)** • **[🎯 Test ATS Scanner](https://unanimous-topaz.vercel.app/ats)** • **[📑 Browse 16 Templates](https://unanimous-topaz.vercel.app/resume)** • **[✨ View Public Portfolio](https://unanimous-topaz.vercel.app/portfolio/sashank)**

</div>

---

## 📌 Executive Summary

> 🚀 **Live Production Application**: [https://unanimous-topaz.vercel.app](https://unanimous-topaz.vercel.app)  
> 👤 **Creator & Lead Architect**: **Sashank Reddy** ([@Sashank096](https://github.com/Sashank096))

**U_NANI_MOUS** is a full-stack career infrastructure and professional presence platform designed to solve the chronic fragmentation, ATS rejections, and manual overhead faced by modern software engineers, developers, and knowledge professionals.

Instead of endlessly maintaining disconnected Word documents, outdated PDF exports, unformatted GitHub readmes, and manual portfolio websites, **U_NANI_MOUS establishes a Single Source of Career Truth**. 

From one single profile foundation, the platform powers:
1. **16 Pixel-Perfect, ATS-Engineered Resume Formats** with live reactive split-screen customization.
2. **A Deterministic, 6-Pillar Heuristic ATS Resume Scanner** with real-time job description skill-gap extraction.
3. **An Instant Public Web Portfolio** (`/portfolio/<slug>`) with 12 designer themes across 3 architectural page layouts.
4. **Context-Aware Generative AI Enhancements** powered by Google Gemini 2.0 Flash to amplify quantifiable impact without fabricating experiences.

---

## 🚨 The Problem: Why Job Hunting & Career Presentation is Broken

Modern technical recruiting and hiring pipelines create severe friction for talented candidates:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    THE DIGITAL CAREER FRAGMENTATION CRISIS                   │
├──────────────────────────────────────────────────────────────────────────────┤
│ 1. The ATS Black Hole: 75%+ of resumes are rejected before human eyes        │
│ 2. Parsing Casualties: 2-column tables, text-in-images, & icons break parsers│
│ 3. Static PDF Lock-in: Sent resumes cannot be updated or tracked dynamically │
│ 4. Broken Link Previews: Social profiles & code repositories are omitted    │
│ 5. Portfolio Drift: Personal portfolios become obsolete after weeks of neglect│
│ 6. Black-Box AI Hallucinations: Generic AI tools invent fake job credentials │
└──────────────────────────────────────────────────────────────────────────────┘
```

- **The ATS Black Hole**: Most company recruitment platforms (Workday, Greenhouse, Lever, Taleo) use strict automated parsers. Fancy graphic resumes with multi-layer tables, canvas graphics, and non-standard headings are converted to unreadable garbage.
- **Maintenance Nightmare**: Updating a single project, promotion, or LeetCode milestone requires manually updating LinkedIn, re-exporting 3 different resume versions, and editing personal website source code.
- **The Generative AI Dilemma**: Typical AI resume generators hallucinate exaggerated claims and artificial buzzwords that collapse under technical interview scrutiny.

---

## 💡 What U_NANI_MOUS Solves

U_NANI_MOUS bridges candidate credibility with recruiter-optimized presentation through architectural rigor:

| Challenge | Traditional Approach | U_NANI_MOUS Solution |
| :--- | :--- | :--- |
| **ATS Compatibility** | Guesswork and blind hope | **Deterministic 6-Pillar Heuristic Engine**: Real-time scoring (0–100) analyzing contact details, hierarchy, action verbs, numbers, and red flags. |
| **Job Keyword Alignment** | Manual keyword hunting | **Keyword Gap Analyzer**: Compares candidate bullets against pasted target Job Descriptions and identifies missing terms. |
| **Resume Formatting** | Fragile Word/Canva templates | **16 Distinct Structural Templates**: Engineered for semantic readability, zero-margin parsing, and pure CSS `@media print` fidelity. |
| **Personal Branding** | Coding custom portfolios from scratch | **1-Click Published Web Portfolio**: Live vanity slug (`/portfolio/<slug>`) with 12 curated themes that auto-sync with resume data. |
| **AI Content Refinement** | Generic ChatGPT prompts that invent facts | **Grounded Gemini 2.0 Flash Integration**: Re-engineers passive sentences into high-impact action bullets while strictly preserving factual accuracy. |
| **Data Custody & Security** | Insecure cloud builders selling data | **Supabase Row Level Security (RLS)**: Cryptographically verified PostgreSQL tenant isolation; your data is strictly yours. |

---

## 🔬 Deep-Dive: Core Platform Capabilities

### 1. 🎯 ATS Precision Scoring & Keyword Matching Engine

<p align="center">
  <img src="docs/images/ats_engine_analytics.jpg" alt="U_NANI_MOUS ATS Resume Analyzer and Keyword Matching Engine" width="100%" style="border-radius: 12px; box-shadow: 0 15px 35px rgba(0,0,0,0.5);" />
</p>

Unlike black-box commercial tools that generate arbitrary percentage numbers, `ats.py` executes **deterministic, explainable algorithms** that reflect the actual parsing logic used by enterprise ATS systems:

$$\text{ATS Score} = \sum_{i=1}^{n} \left(\frac{\text{Score}_i}{\text{Max}_i}\right) \times 100$$

The 6 forensic evaluation pillars include:

1. **Contact Details Integrity (15 pts)**:
   - Validates RFC-compliant email, phone number regex patterns, and verified LinkedIn/GitHub URLs formatted as clean, clickable text (never embedded inside canvas or image elements).
2. **Standard Section Hierarchy (20 pts)**:
   - Enforces parser-standard headers: `Summary`, `Experience`, `Education`, `Skills`, and `Projects`. Flags ambiguous headers like *"My Journey"* or *"Things I Love"*.
3. **Action Verbs & Measurable Metrics (20 pts)**:
   - Scans bullet points against a dictionary of 30+ high-impact engineering action verbs (`architected`, `engineered`, `optimized`, `deployed`, `reduced`, `streamlined`).
   - Quantifies measurable business impact: detects percentages ($\%$, $10\times$), monetary impact ($\$$, revenue), scale factors, and team sizes.
4. **Length & Readability Density (10 pts)**:
   - Optimal reading band: 250–800 words for single-page high-retention recruiter scanning.
5. **Anti-Pattern & Red-Flag Detection (10 pts)**:
   - Deducts points for first-person pronouns (*"I did"*, *"my team"*), passive phrasing (*"responsible for"*, *"helped with"*), and parser-breaking unicode table borders.
6. **Job Description (JD) Keyword Gap Analysis (25 pts)**:
   - Extracts key skill nouns and technical terminology from any pasted job description using natural language frequency ranking.
   - Dynamically highlights **Matched Keywords** vs. **Missing Terminology** to guide targeted keyword incorporation.

---

### 2. 🎨 16 ATS-Engineered Resume Templates & Live Customizer

<p align="center">
  <img src="docs/images/resume_templates_themes.jpg" alt="U_NANI_MOUS 16 Resume Templates and 12 Portfolio Themes" width="100%" style="border-radius: 12px; box-shadow: 0 15px 35px rgba(0,0,0,0.5);" />
</p>

Each template in U_NANI_MOUS has a **genuinely distinct layout, structural hierarchy, and typographical cadence** defined in `resume-templates.css`—not just superficial color swaps:

| Template ID | Design Style | Best Suited For | Key Layout Feature |
| :--- | :--- | :--- | :--- |
| `basic` | Minimalist Single-Column | High-Volume Enterprise ATS | Pure linear vertical flow; zero parser failure points |
| `tech` | Terminal Monospace | Backend / DevOps / Systems Devs | Monospace typography, code-block aesthetics, compact skill chips |
| `modern` | High-Impact Dark Header | Full-Stack & Frontend Engineers | Prominent dark nameplate block with high-contrast accent callouts |
| `it` | High-Density 2-Column Split | Senior Developers & Tech Leads | Dedicated technical stack column alongside chronological career path |
| `college` | Education-First Flow | Students & New Graduates | Elevated education, coursework, and competitive programming links |
| `executive` | Understated Corporate | Engineering Managers & Directors | Sophisticated typography, leadership metrics, strategic emphasis |
| `creative` | Gradient Accent Banner | UI/UX Designers & DevRel | Subtle luminous gradient header with portfolio link prominence |
| `functional`| Skill-Centric Cluster | Career Pivots & Tech Transitioners | Groups experience by skill taxonomy rather than strict chronology |
| `hybrid` | Dark Sidebar + Main Column | Full-Cycle Engineers | Dark left sidebar for links/skills; airy right pane for achievements |
| `minimalist`| Generous Whitespace | Minimalists & Technical Writers | Ultra-clean thin hairline rules, airy breathing room, refined type |
| `simple` | Focused Single Accent | General Software Roles | Single dominant accent line with uncluttered content blocks |
| `combined` | Chronological + Matrix | Multi-Disciplinary Engineers | Reverse-chronological timeline matched with full skills breakdown |

#### Interactive Styling Suite:
- **7 Curated Accent Presets**: `#c9ff45` (Neon Lime), `#6fffd1` (Cyan), `#4d8bff` (Electric Blue), `#ff9d6f` (Coral), `#c96fff` (Purple), `#ff5a5a` (Crimson), `#ffd166` (Gold).
- **5 Premium Typography Systems**: `Manrope` (Modern Sans), `Inter` (Tech UI), `DM Mono` (Developer Monospace), `Georgia` (Classic Serif), `Poppins` (Geometric Sans).
- **Real-Time Live Split-Screen**: Edit on the left, watch instantaneous updates on the right via vanilla JavaScript reactive state binding.
- **Pixel-Perfect Print-to-PDF**: Custom CSS `@media print` rules remove UI chrome, fix margins to exact standard A4/US Letter dimensions, and preserve typography fidelity.

---

### 3. 🌐 Instant Multi-Theme Public Portfolios

Turn your career identity into a shareable personal brand with a single click:

- **Custom Vanity Slug**: `https://unanimous-topaz.vercel.app/portfolio/<your-slug>`
- **12 Curated Designer Themes**:
  - `Studio`: Editorial, spacious, magazine-style layout.
  - `Aurora`: Luminous multi-color gradients for creative developers.
  - `Mono`: High-contrast black-and-white aesthetic for makers.
  - `Terminal`: Cyberpunk green-on-black developer console aesthetic.
  - `Paper`: Warm, print-inspired serif elegance.
  - `Night`: Dark cinematic canvas with vivid neon accents.
  - Plus `Bold`, `Gallery`, `Signal`, `Soft`, `Executive`, and `Grid`.
- **3 Fundamental Layout Engines**: `editorial`, `sidebar`, and `showcase`.
- **Zero-Flicker Dark/Light Theme Switcher**: Evaluates `localStorage` and sets `data-theme` before the DOM renders to prevent flash-of-unstyled-theme.

---

### 4. 🧠 Grounded Gemini 2.0 Flash AI Assistant

Integrated via Google Generative AI (`gemini-2.0-flash`):

```python
# Context-aware bullet enhancement prompt ensures zero hallucination
prompt = f"""You are an elite technical resume editor. 
Enhance this resume bullet to start with a strong action verb, include measurable metrics where implied, 
and maximize ATS readability. Do NOT invent fake companies, technologies, or numbers.
Original bullet: "{user_bullet}"
Enhanced bullet:"""
```

- **One-Click Summary Polishing**: Refines raw summaries into punchy, recruiter-engaging elevator pitches.
- **Bullet-Point Impact Amplifier**: Replaces weak verbs (*"worked on APIs"*) with executive impact (*"Architected and deployed high-throughput REST APIs..."*).
- **Truth-Preserving Guardrails**: Explicit system instructions strictly prevent the AI from inventing credentials, skills, or fake employment history.

---

## 🏗️ System Architecture

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                  CLIENT APPLICATION                                    │
│   Semantic HTML5 • Jinja2 Templates • Pure CSS Variables • Vanilla Reactive JS        │
│   Zero-Bloat Bundle • Instant Load Times • Touch & Mobile Optimized • Dark/Light Mode   │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ HTTP / REST / Sessions
                                            ▼
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                              FLASK APPLICATION RUNTIME                                 │
│   app.py (Route Controller & Session Manager) • ats.py (Heuristic Parsing Engine)      │
│   Werkzeug ProxyFix (Reverse Proxy Handling) • Gemini 2.0 Flash REST Integration       │
└─────────────────────┬────────────────────────────────────────────┬─────────────────────┘
                      │                                            │
                      ▼                                            ▼
┌───────────────────────────────────────────┐    ┌───────────────────────────────────────┐
│              SUPABASE CLOUD               │    │            GOOGLE GEMINI API          │
│  - PostgreSQL with Row Level Security     │    │  - gemini-2.0-flash Model             │
│  - Supabase Auth (Email OTP + Sessions)   │    │  - Smart Summary Refinement           │
│  - Storage: "profile-images" Bucket       │    │  - Action Verb Impact Amplifier       │
│  - Edge Functions: send-auth-email        │    │  - Fact-Grounded Prompt Guardrails    │
└───────────────────────────────────────────┘    └───────────────────────────────────────┘
```

### Flow Sequence: Unified Career Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as Candidate / Developer
    participant UI as U_NANI_MOUS Frontend
    participant Flask as Flask Server (Vercel)
    participant ATS as ATS Heuristic Engine (ats.py)
    participant Gemini as Google Gemini AI
    participant DB as Supabase Postgres (RLS)

    User->>UI: Enter Career Details (Experience, Education, Skills, Links)
    UI->>Flask: POST /profile/edit (Session Cookie Token)
    Flask->>DB: Upsert Profile & Profile Links with RLS
    DB-->>Flask: Confirmation & Profile State
    Flask-->>UI: Profile Saved

    rect rgb(25, 35, 45)
        note over User, ATS: Real-Time Resume & ATS Workflow
        User->>UI: Select from 16 Templates + Custom Accent/Font
        UI->>UI: Reactive Live Preview in Split View
        User->>UI: Click "✦ Enhance with AI" on Bullet Point
        UI->>Flask: POST /api/enhance/bullets
        Flask->>Gemini: Prompt with Grounded Guardrails
        Gemini-->>Flask: Optimized Action Bullet
        Flask-->>UI: Updated Bullet in Builder
        User->>UI: Run ATS Check against Job Description
        UI->>Flask: POST /ats (Resume Text + Target JD)
        Flask->>ATS: analyze(resume_text, jd_text)
        ATS-->>Flask: Score (0-100), Verdict, Pillar Breakdown, Missing Keywords
        Flask-->>UI: Render ATS Radial Score Ring & Recommendations
    end

    rect rgb(30, 40, 30)
        note over User, DB: Instant Public Portfolio Publishing
        User->>UI: Toggle "Publish Portfolio" + Select Theme (e.g., Terminal)
        UI->>Flask: POST /portfolio (Slug + Selected Theme)
        Flask->>DB: Update public.profile (portfolio_published=True)
        User->>UI: Share link: unanimous-topaz.vercel.app/portfolio/sashank
    end
```

---

## 🗄️ Database Architecture & Row-Level Security (RLS)

The platform adheres to strict zero-trust database principles:

| Table / Bucket | Responsibility | RLS Security Policy |
| :--- | :--- | :--- |
| `auth.users` | Supabase managed authentication identities | Isolated by Supabase Auth engine |
| `public.profile` | Core identity: full name, headline, bio, location, phone, vanity slug | `auth.uid() = user_id` for mutations; public read ONLY if `portfolio_published = true` |
| `public.profile_links` | Multi-platform professional handles (GitHub, LinkedIn, LeetCode) | Linked via foreign key; write restricted to authenticated record owner |
| `public.resumes` | Stored JSON resume content, selected template, font, and accent | Strict owner-only access: `auth.uid() = user_id` |
| `profile-images` | Object storage bucket for avatars and headshots | Path partitioned by `{user_id}/profile.jpg`; authenticated upload |

---

## 🚀 Quickstart & Local Setup

### Prerequisites
- **Python**: `3.10` or higher
- **Node.js / npm** (optional, only if using Supabase CLI)
- **Supabase Account**: Free tier at [supabase.com](https://supabase.com)
- **Google Gemini API Key**: Free tier at [aistudio.google.com](https://aistudio.google.com)

### 1. Clone the Repository
```bash
git clone https://github.com/Sashank096/unanimous.git
cd unanimous
```

### 2. Set Up Virtual Environment & Dependencies

#### On Windows (PowerShell):
```powershell
# Create virtual environment
py -m venv .venv

# Activate virtual environment
.\.venv\Scripts\Activate.ps1

# Install required dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### On Linux / macOS:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Copy the template configuration file:
```bash
cp .env.example .env
```

Populate `.env` with your credentials:
```env
# Supabase Configuration
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-supabase-publishable-anon-key

# Flask Application Secret
SECRET_KEY=generate-a-long-secure-random-string-here

# Base URL for public portfolio links
PUBLIC_APP_URL=http://127.0.0.1:5000

# Optional Google Gemini AI Enhancement
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-2.0-flash
```

### 4. Database Migrations
Execute the SQL migration scripts in order inside your Supabase SQL Editor:
1. `supabase/migrations/20261002000000_profile_portfolio_tables.sql`
2. `supabase/migrations/20261002124500_public_profile_image_urls.sql`

### 5. Launch the Local Development Server
```bash
python app.py
```
Open your browser and navigate to:  
👉 **`http://127.0.0.1:5000`**

---

## ⚙️ Environment Variables Reference

| Variable Name | Required? | Default / Example | Purpose |
| :--- | :---: | :--- | :--- |
| `SUPABASE_URL` | **Yes** | `https://xyz.supabase.co` | Endpoint URL of your Supabase project |
| `SUPABASE_ANON_KEY` | **Yes** | `sb_publishable_...` | Public anon key for client-side queries & Auth |
| `SECRET_KEY` | **Yes** | *(random 64-char string)* | Signs Flask session cookies; prevents tampering |
| `PUBLIC_APP_URL` | Recommended | `https://unanimous-topaz.vercel.app` | Canonical root domain for shareable portfolio URLs |
| `GEMINI_API_KEY` | Optional | `AIzaSy...` | Enables Google Gemini 2.0 Flash AI enhancements |
| `GEMINI_MODEL` | Optional | `gemini-2.0-flash` | The specific Google Gemini model endpoint |
| `FLASK_ENV` | Optional | `production` / `development` | Toggles cookie security flags & debug logger |

---

## 🚢 Deploying to Production on Vercel

U_NANI_MOUS is engineered natively for the **Vercel Serverless Python Runtime**:

1. Fork or push this repository to your GitHub account.
2. In the **Vercel Dashboard**, click **"Add New Project"** and import the repository.
3. In **Project Settings -> Environment Variables**, add:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - `SECRET_KEY` (generate a cryptographic random string)
   - `PUBLIC_APP_URL` (set to your Vercel deployment URL)
   - `GEMINI_API_KEY` (if utilizing AI features)
4. Click **Deploy**. Vercel will build the Python runtime using `vercel.json`:
```json
{
  "builds": [
    {
      "src": "app.py",
      "use": "@vercel/python"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "app.py"
    }
  ]
}
```

---

## 📧 Optional Auth Email Delivery via Resend & Supabase Edge Functions

To deliver branded email OTP verification codes using Resend:

1. Deploy the included edge function:
   ```bash
   supabase link --project-ref YOUR_PROJECT_REF
   supabase functions deploy send-auth-email
   ```
2. Configure edge function secrets:
   ```bash
   supabase secrets set RESEND_API_KEY=re_xxxx RESEND_FROM_EMAIL=verify@yourdomain.com SEND_EMAIL_HOOK_SECRETS=your_webhook_secret
   ```
3. Set the Supabase Auth HTTP Email Hook to point to your deployed function.

---

## 👨‍💻 Author & Engineering Showcase

<div align="center">

### Built with passion, architectural precision, and craft by:
## **Sashank Reddy**
*Full-Stack Engineer & Applied AI Developer*

[![GitHub](https://img.shields.io/badge/GitHub-Sashank096-181717?style=for-the-badge&logo=github)](https://github.com/Sashank096)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sashank_Reddy-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com)
[![Live App](https://img.shields.io/badge/Live_App-U__NANI__MOUS-c9ff45?style=for-the-badge&logo=vercel&logoColor=black)](https://unanimous-topaz.vercel.app)

</div>

---

## 📄 License

This project is open-source and licensed under the **MIT License**. Feel free to use, customize, and extend it for your own career or community projects.

---

<div align="center">

**Give this repository a ⭐ if U_NANI_MOUS helped you build a standout resume or portfolio!**

</div>
