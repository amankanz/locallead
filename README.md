# 🚀 LocalLead

**LocalLead** is a local-first lead generation platform that scrapes Google Maps for businesses **without websites**, enriches their data, and automatically generates **preview websites**, no code required.

Enter a niche and location, grab a coffee ☕, and let LocalLead do the rest.

---

## ✨ What LocalLead Does

* 🔍 Scrapes Google Maps for businesses based on **niche + location**
* 🚫 Detects businesses **without existing websites**
* 🧠 Enriches business data (name, address, category, contact info)
* 🌐 Generates **ready-to-preview websites** for each business
* 📊 Shows real-time pipeline status and success metrics
* 🖥️ Fully local execution (no cloud dependency)

This is perfect for:

* Freelancers & agencies looking for **qualified local leads**
* Entrepreneurs selling websites to local businesses
* Business owners who want to generate a website for themselves

---

## ⚠️ Why This Project Runs Locally

LocalLead relies on **browser automation (Selenium)** to interact with Google Maps.

Most hosting platforms:

* ❌ Do not support Selenium
* ❌ Block browser automation
* ❌ Require expensive paid plans

For this reason, **LocalLead is intentionally designed to run locally** on your machine.

👉 This ensures:

* Maximum reliability
* No scraping restrictions
* Full control over the pipeline

---

## 🧩 Project Structure

```text
locallead/
├── Dental Clinic Website Template/   # Frontend (Vite + React + Tailwind)
├── LocalLead Automator/              # Backend (FastAPI + Selenium)
└── README.md
```

Each directory has its **own Git repository** and can be worked on independently.

---

## 🛠️ Tech Stack

### Frontend

* Vite
* React + TypeScript
* Tailwind CSS
* Motion (animations)

### Backend

* Python
* FastAPI
* Selenium
* CSV + JSON pipeline
* Google Maps scraping

---

## 🚀 How to Run Locally

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/locallead.git
cd locallead
```

---

### 2️⃣ Backend Setup (LocalLead Automator)

```bash
cd "LocalLead Automator"
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Run the API:

```bash
uvicorn api:app --reload
```

Backend runs on:

```
http://127.0.0.1:8000
```

---

### 3️⃣ Frontend Setup (Website Template)

```bash
cd "../Dental Clinic Website Template"
npm install
npm run dev
```

Frontend runs on:

```
http://localhost:5173
```

---

## 🧪 How to Use

1. Open the frontend in your browser
2. Enter:

   * Business niche (e.g. *Dental Clinic*)
   * Location (e.g. *Kampala*)
   * Max results
3. Start the pipeline
4. Watch real-time progress
5. View generated business previews
6. Export or pitch them to business owners

---

## 📌 Video
https://drive.google.com/file/d/1Lj7TGg5dtE5WoQlXCZ2qwzEzPHuQ5S7i/view?usp=sharing

## 📌 Important Notes

* ✅ A **good internet connection** improves scraping reliability
* ⚠️ Google Maps behavior may change over time
* ❌ Do not run multiple pipelines simultaneously
* 🖥️ Designed for **local execution only**

---

## 🧭 Roadmap (Optional)

* Cloud-safe scraping alternatives
* Multi-template website support
* CRM / export integrations
* Auth & multi-user support
* Self-hosted automation workers

---

## 🤝 Contributing

Contributions, ideas, and feedback are welcome!

If you have:

* Optimization ideas
* UI improvements
* Alternative scraping approaches

Feel free to open an issue or PR.

---

## 📜 Disclaimer

This project is for **educational and business research purposes**.
Users are responsible for complying with Google Maps’ terms and local regulations.

---

## ⭐ Final Note

LocalLead proves that **lead generation + website creation** can be automated locally, reliably, and without expensive infrastructure.

If you find this useful, give it a ⭐ and share it 🚀
