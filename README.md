# ⚡ Streamlit Apps Keep-Alive & Automated Health Monitor

An enterprise-grade **DevOps Availability & Synthetic Browser Monitoring Pipeline** powered by **GitHub Actions**, **Python 3.11**, and **Headless Chromium (Playwright)** to keep deployed **Streamlit Community Cloud** AI & Machine Learning portfolio applications continuously awake, responsive, and ready for instant recruiter or stakeholder evaluation.

---

## 🎯 Problem Statement & Engineering Motivation

Free-tier cloud hosting platforms such as **Streamlit Community Cloud** automatically suspend inactive application containers into a hibernated sleep state (*"Zzzz / Yes, get this app back up!"*) after periods of zero active WebSocket sessions. When an evaluator, recruiter, or end user opens a sleeping URL, they experience a **30–60 second cold-boot delay** or must manually trigger a container restart.

Traditional HTTP pingers (`curl`, `wget`, or simple uptime monitors) fail to solve this problem because Streamlit's hibernation screen serves a static HTML wake-up page that returns an `HTTP 200 OK` status without executing client-side JavaScript or establishing a live WebSocket connection.

**Streamlit Apps Keep-Alive** solves this reliably by simulating a real end-user browser session every **4 hours**, detecting hibernation prompts automatically, triggering container recovery, and verifying full UI mount completion before terminating.

---

## 🌐 Monitored Production Endpoints

All five live AI & Machine Learning applications below are monitored and kept warm by this pipeline:

| # | Application | Domain & Core Capability | Repository | Live Deployment |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **DocuMind AI** | Enterprise Multi-PDF RAG Document Assistant (`LangChain`, `FAISS`, `Gemini 3.5`) | [DocuMind-RAG-Assistant](https://github.com/Jeffrin-I/DocuMind-RAG-Assistant) | [documind-ai-rag-assistant.streamlit.app](https://documind-ai-rag-assistant.streamlit.app/) |
| **2** | **RadiaSense** | Explainable Brain Tumor MRI Diagnostic Screening (`TensorFlow CNN`, `Grad-CAM`) | [RadiaSense-Diagnostic-Imaging](https://github.com/Jeffrin-I/RadiaSense-Diagnostic-Imaging) | [radiasense-diagnostic-imaging.streamlit.app](https://radiasense-diagnostic-imaging.streamlit.app/) |
| **3** | **DemandCast** | Multi-Horizon Retail Demand Forecasting Dashboard (`PyTorch TFT`) | [DemandCast-Demand-Forecasting](https://github.com/Jeffrin-I/DemandCast-Demand-Forecasting) | [demandcast-demand-forecasting.streamlit.app](https://demandcast-demand-forecasting.streamlit.app/) |
| **4** | **PricePulse** | Dynamic Pricing & Revenue Optimization Engine (`Scikit-Learn`, `Python`) | [PricePulse-Dynamic-Pricing](https://github.com/Jeffrin-I/PricePulse-Dynamic-Pricing) | [pricepulse-dynamic-pricing.streamlit.app](https://pricepulse-dynamic-pricing.streamlit.app/) |
| **5** | **SentinelGuard** | Real-Time Fraud Intelligence & Risk Scoring (`Machine Learning`, `Python`) | [SentinelGuard-Fraud-Intelligence](https://github.com/Jeffrin-I/SentinelGuard-Fraud-Intelligence) | [sentinelguard-fraud-intelligence.streamlit.app](https://sentinelguard-fraud-intelligence.streamlit.app/) |

---

## 🏗️ System Architecture & Execution Lifecycle

    +-----------------------------------------------------------------------------------+
    |                        1. SCHEDULER & TRIGGER LAYER (GITHUB ACTIONS)              |
    |   Cron Trigger: "17 */4 * * *" (Every 4 Hours, Offset :17)  OR  workflow_dispatch |
    +-----------------------------------------+-----------------------------------------+
                                              |
                                              v
    +-----------------------------------------------------------------------------------+
    |                       2. HEADLESS BROWSER PROVISIONING LAYER                      |
    |   Ubuntu Runner ─▶ Python 3.11 ─▶ Playwright + Headless Chromium (1280x800)       |
    +-----------------------------------------+-----------------------------------------+
                                              |
                                              v
    +-----------------------------------------------------------------------------------+
    |                    3. SYNTHETIC VISIT & HIBERNATION RECOVERY LAYER                |
    |   Navigate to *.streamlit.app ─▶ Inspect DOM for "Yes, get this app back up!"     |
    |        ├── [If Sleeping] ─▶ Click Wake Button ─▶ Trigger Linux Container Boot     |
    |        └── [If Awake]    ─▶ Maintain Active WebSocket Session                     |
    +-----------------------------------------+-----------------------------------------+
                                              |
                                              v
    +-----------------------------------------------------------------------------------+
    |                       4. DOM MOUNT & HEALTH VERIFICATION LAYER                    |
    |   Wait up to 90s for [data-testid="stAppViewContainer"] ─▶ Log AWAKE & VERIFIED   |
    +-----------------------------------------------------------------------------------+

---

## ✨ Key Engineering Highlights

### 1. Queue-Optimized Cron Scheduling (`17 */4 * * *`)
* Runs every **4 hours**—well inside Streamlit Cloud's inactivity sleep window—to prevent cold starts before they occur.
* Scheduled at minute **`:17`** rather than `:00` to bypass top-of-the-hour GitHub Actions runner queue congestion and ensure punctual execution.
* Supports instant manual execution via **`workflow_dispatch`** from the GitHub Actions UI.

### 2. True WebSocket & JavaScript Session Simulation
* Uses **Playwright with Chromium** instead of lightweight HTTP clients (`curl`/`requests`), ensuring full JavaScript execution and real WebSocket handshake telemetry so Streamlit Cloud registers genuine user traffic.

### 3. Automated Cold-Boot Recovery & DOM Verification
* Automatically detects Streamlit's hibernation button (`page.get_by_role("button", name="Yes, get this app back up!")`) if a container was rebooted during platform maintenance.
* Waits up to **90 seconds** for `[data-testid="stAppViewContainer"]` to render completely, guaranteeing the Python backend and UI finish booting before closing the browser session.

### 4. Centralized Multi-App Control Plane
* Manages all five production portfolio applications from a single YAML configuration—eliminating duplicate workflow files across individual project repositories.

---

## 🛠️ Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| **CI/CD Orchestration** | GitHub Actions (`ubuntu-latest`) | Serverless cron scheduler and manual workflow runner |
| **Browser Automation** | Playwright (`playwright.sync_api`) | Headless Chromium control, DOM inspection, and click automation |
| **Runtime** | Python 3.11 | Scripting, URL iteration, timeout handling, and status logging |
| **Target Hosting** | Streamlit Community Cloud | Cloud runtime hosting the 5 AI & ML portfolio applications |

---

## 📂 Repository Structure

    streamlit-apps-keep-alive/
    ├── .github/
    │   └── workflows/
    │       └── keep_alive.yml   # Automated 4-hour Playwright browser health-check & wake workflow
    └── README.md                # System architecture, monitored endpoints, and setup guide

---

## 🚀 Setup & Customization Guide

### Adding or Updating Monitored Applications
1. Open `.github/workflows/keep_alive.yml`.
2. Add or modify any Streamlit URL inside the `URLS` list:

       URLS = [
           "https://demandcast-demand-forecasting.streamlit.app/",
           "https://documind-ai-rag-assistant.streamlit.app/",
           "https://pricepulse-dynamic-pricing.streamlit.app/",
           "https://radiasense-diagnostic-imaging.streamlit.app/",
           "https://sentinelguard-fraud-intelligence.streamlit.app/",
       ]

3. Commit the changes to `main`.

### Running an On-Demand Health Check
1. Navigate to the **Actions** tab in this repository.
2. Select **Keep All 5 Streamlit Portfolio Apps Awake** from the left workflow menu.
3. Click **Run workflow → Run workflow** and inspect the step logs to confirm `AWAKE & VERIFIED` for all endpoints.

---

## ⚠️ Platform Operational Notes

* **GitHub Actions 60-Day Inactivity Policy:** GitHub automatically pauses scheduled `cron` workflows in repositories with no git commits for 60 consecutive days. If paused, click **Re-enable workflow** in the **Actions** tab or push a minor commit to reset the timer.
* **Scheduled Maintenance Reboots:** If Streamlit Cloud restarts a container for infrastructure updates, the next 4-hour Playwright run automatically clicks the wake-up prompt and restores active status.

---

## 👨‍💻 Author

**Jeffrin I** — AI & ML Engineer  
* **Portfolio:** [jeffrin-portfolio-dev.vercel.app](https://jeffrin-portfolio-dev.vercel.app/)  
* **GitHub:** [@Jeffrin-I](https://github.com/Jeffrin-I)  
* **LinkedIn:** [linkedin.com/in/jeffrin-i](https://www.linkedin.com/in/jeffrin-i)  
* **Institution:** B.Tech in Artificial Intelligence & Machine Learning, Saveetha Engineering College, Chennai
