# AI-Healthcare

**AI-Healthcare** is an AI-powered healthcare education prototype for symptom guidance, patient education, medication safety information, and preventive health awareness. The application is built as a responsive frontend web app using **React**, **Vite**, **Tailwind CSS**, and optional **Google Gemini API** integration.

> **Medical Disclaimer**  
> AI-Healthcare is for general health education only. It is not a diagnosis tool, not a medical device, not a telemedicine service, and not a replacement for doctors, pharmacists, or licensed healthcare professionals. The app does not provide prescriptions, medication dosage, or emergency care.

---

## Project Overview

Many people search for health information online when they experience symptoms or have questions about medication. However, health information can be scattered, difficult to understand, or unsafe if interpreted as a diagnosis or personalized treatment instruction.

AI-Healthcare helps users:

- organize symptom information in a structured way;
- ask general health education questions through AI Chat;
- identify emergency red-flag symptoms;
- search general medication safety information without dosage advice;
- read health education articles;
- build small preventive health habits;
- understand the limitations of AI in healthcare.

The project is designed as a **localhost/demo prototype** and focuses on usability, patient education, and responsible AI safety guardrails.

---

## Key Features

| Feature | Description |
|---|---|
| **Home** | Landing page with project summary, quick actions, and feature cards. |
| **Symptom Guidance** | Structured symptom form with rule-based guidance, red-flag detection, health literacy mode, feedback, and prompt transparency. |
| **AI Chat** | General health education chat powered by optional Gemini API with local fallback and safety checks. |
| **Medication Safety** | General medication information for common medicines without dosage, prescription, or personal usage instructions. |
| **Health Library** | Searchable health education articles with category filters and literacy-mode support. |
| **Preventive Tips** | Preventive health topics, daily checklist, and simple habit-building reminders. |
| **Disclaimer** | Clear explanation of medical limitations and emergency guidance. |
| **Multilingual Support** | Bahasa Indonesia and English support for navigation, labels, safety messages, and feedback. |
| **Prompt Transparency** | Explains why a response appears without exposing the full internal system prompt. |
| **Feedback System** | Stores feedback metadata only, without storing symptom text or chat content. |

---

## Responsible AI & Medical Safety

AI-Healthcare includes safety mechanisms to reduce healthcare-related risks:

- does **not** provide definitive diagnosis;
- does **not** provide medication dosage;
- does **not** provide prescriptions;
- does **not** tell users to stop or replace medication;
- does **not** claim users do not need a doctor;
- detects emergency red-flag symptoms before AI calls;
- refuses dosage-related medication questions;
- displays medical disclaimers across relevant features;
- provides prompt transparency for AI-assisted outputs;
- stores feedback metadata only, not sensitive medical content.

### Emergency Red Flags

The app detects red-flag symptoms in Indonesian and English, including:

- chest pain / nyeri dada;
- shortness of breath / sesak napas;
- fainting / pingsan;
- severe bleeding / perdarahan berat;
- confusion / kebingungan;
- loss of consciousness / tidak sadar;
- seizure / kejang;
- coughing blood / batuk darah;
- vomiting blood / muntah darah;
- severe headache / sakit kepala hebat.

When detected, the app shows an emergency warning and avoids continuing with a normal AI-style explanation.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19 |
| Build Tool | Vite 6 |
| Styling | Tailwind CSS 3 |
| Icons | Lucide React |
| AI Integration | Google Gemini API (`gemini-2.5-flash`) |
| State / Persistence | React state + localStorage |
| Linting | ESLint |
| Testing | Vitest |
| Package Manager | npm |

---

## Folder Structure

```text
AI-Healthcare/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── EmergencyAlert.jsx
│   │   ├── FeedbackButtons.jsx
│   │   ├── HealthLiteracySelector.jsx
│   │   ├── LanguageToggle.jsx
│   │   ├── Layout.jsx
│   │   ├── MobileNav.jsx
│   │   ├── PromptTransparencyPanel.jsx
│   │   └── Sidebar.jsx
│   ├── contexts/
│   │   ├── LanguageContext.jsx
│   │   └── translations.js
│   ├── data/
│   │   ├── healthLibraryData.js
│   │   ├── medicationData.js
│   │   └── navigation.js
│   ├── pages/
│   │   ├── AIChat.jsx
│   │   ├── Disclaimer.jsx
│   │   ├── HealthLibrary.jsx
│   │   ├── Home.jsx
│   │   ├── MedicationInfo.jsx
│   │   ├── PreventiveTips.jsx
│   │   └── SymptomGuidance.jsx
│   ├── services/
│   │   └── gemini.js
│   ├── utils/
│   │   ├── medicationSafety.js
│   │   └── redFlags.js
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── .env.example
├── package.json
├── tailwind.config.js
├── vite.config.js
└── README.md
```

---

## Getting Started

### Prerequisites

Install the following tools:

- Node.js 18 or newer;
- npm;
- a modern browser such as Chrome, Edge, or Firefox.

### Installation

```bash
git clone https://github.com/Arsyacoo/AI-Healthcare.git
cd AI-Healthcare
npm install
```

### Environment Configuration

Copy the example environment file:

```bash
cp .env.example .env.local
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Then fill in your Gemini API key if you want to enable AI features:

```env
VITE_GEMINI_API_KEY=your_gemini_api_key_here
```

If the key is empty, the app still displays local rule-based guidance and fallback responses.

### Run Locally

```bash
npm run dev
```

Open the app in your browser:

```text
http://localhost:5173
```

---

## Quality Checks

Run linting:

```bash
npm run lint
```

Run tests:

```bash
npm run test
```

Create a production build:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

---

## Test Coverage

The current test suite focuses on safety-critical logic:

- emergency red-flag detection;
- medication dosage refusal detection;
- feedback metadata storage behavior.

These tests help verify that the prototype avoids unsafe healthcare behavior in key flows.

---

## Environment & Secret Hygiene

This repository includes `.env.example` only. Real environment files must not be committed.

Ignored environment files include:

```text
.env
.env.local
.env.*
.env.*.local
```

### Important Security Notes

- Do not commit `.env.local` or any real API key.
- If a Gemini API key was ever exposed, revoke it immediately and create a new one.
- `VITE_GEMINI_API_KEY` is exposed to the browser in frontend-only Vite apps.
- This setup is acceptable only for localhost prototype/demo use.
- For production, move Gemini API calls to a backend or serverless proxy.

---

## LocalStorage & Privacy

AI-Healthcare uses localStorage only for limited prototype data such as:

- active language preference (`careguide_language`);
- feedback metadata (`careguide_feedback`).

The feedback system stores metadata such as `id`, `page`, `type`, and `timestamp`. It does not store symptom text, chat messages, or detailed medical content.

---

## Known Limitations

- Frontend-only prototype; no backend is implemented.
- No database or authentication.
- Gemini API key is frontend-based and should not be used this way in production.
- No clinical validation has been performed.
- Health Library content is educational and may not cover all medical cases.
- The app does not provide emergency services.
- The app does not replace professional medical advice.

---

## Recommended Production Improvements

Before any real-world deployment, the following improvements are required:

- move Gemini API calls to a secure backend or serverless proxy;
- implement stronger privacy controls and data deletion options;
- add clinical content review by qualified healthcare professionals;
- add accessibility testing and broader responsive testing;
- add monitoring, rate limiting, and abuse prevention;
- improve automated test coverage for UI and safety flows.

---

## Author

**Lavina Arsya Aryanto**  
NIM: `23.11.5723`  
Email: `arsyalavina@gmail.com`  
Course: Gemini AI Developer  
Institution: Universitas Amikom Yogyakarta

---

## Repository

GitHub: [Arsyacoo/AI-Healthcare](https://github.com/Arsyacoo/AI-Healthcare)

---

## Final Medical Disclaimer

AI-Healthcare provides general health education only. Information may be incomplete, outdated, or not suitable for a user's personal condition. For severe, worsening, or emergency symptoms such as chest pain, breathing difficulty, fainting, severe bleeding, confusion, seizure, coughing blood, vomiting blood, or loss of consciousness, seek urgent medical help immediately.
