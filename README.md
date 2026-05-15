# 💸 SpendSmart — Personal Finance Analyzer

> **Final Year B.Tech CSIT Project** — An AI-powered personal finance analyzer that helps users understand their spending patterns, visualize monthly trends, and get personalized financial advice using Claude AI.

![SpendSmart Banner](https://img.shields.io/badge/SpendSmart-Personal%20Finance%20AI-7c6aff?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)
![Claude AI](https://img.shields.io/badge/Claude%20AI-D97757?style=flat&logo=anthropic&logoColor=white)

---

## 🎯 Problem Statement

Most people don't know where their money goes. Bank statements are confusing and raw. SpendSmart solves this by automatically parsing bank statements (CSV/PDF), categorizing transactions using smart keyword matching, and delivering clear visual insights — plus an AI advisor to answer personal finance questions in plain language.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📂 **File Upload** | Upload CSV or PDF bank statements — processed 100% in-browser |
| 📊 **Category Breakdown** | Auto-categorizes transactions into Food, Transport, Shopping, etc. |
| 📈 **Monthly Trends** | Bar chart showing income vs expenses over the last 6 months |
| 💬 **AI Financial Advisor** | Chat with Claude AI for personalized advice based on YOUR data |
| 🔒 **Privacy First** | Zero server uploads — all processing happens locally in your browser |
| 🎭 **Demo Mode** | Try instantly with realistic generated data — no file needed |

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Charts**: [Chart.js](https://www.chartjs.org/)
- **CSV Parsing**: [PapaParse](https://www.papaparse.com/)
- **PDF Parsing**: [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla
- **AI**: [Anthropic Claude API](https://www.anthropic.com/) (claude-sonnet)
- **Fonts**: Syne + DM Sans (Google Fonts)

---

## 🚀 Getting Started

### Option 1: Open Directly (No Setup)
Just double-click `index.html` — it works without any server!

### Option 2: Local Dev Server (Recommended)
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/spendsmart.git
cd spendsmart

# Serve with Python (no install needed)
python -m http.server 8000

# OR with Node.js
npx serve .
```
Open `http://localhost:8000` in your browser.

---

## 🤖 Setting Up the AI Advisor

The AI advisor uses the **Anthropic Claude API**. To enable it:

1. Sign up at [console.anthropic.com](https://console.anthropic.com)
2. Create an API key
3. Open `js/ai.js` and find this line:
   ```javascript
   // The API is called via fetch — add your key in a .env or backend proxy
   ```
4. For production, always call the API through a backend to keep your key safe.

> **Note:** Without an API key, the app uses a built-in local advisor that still gives useful insights based on your data — no API needed for basic functionality.

---

## 📁 Project Structure

```
spendsmart/
├── index.html              # Main HTML — app entry point
├── css/
│   └── style.css           # All styles — dark luxury fintech theme
├── js/
│   ├── app.js              # UI controller & state management
│   ├── data.js             # CSV/PDF parsing & transaction categorization
│   ├── charts.js           # Chart.js rendering (trend + donut charts)
│   └── ai.js               # Claude AI integration & fallback advisor
├── sample_data/
│   └── sample_statement.csv  # Sample bank statement for testing
└── README.md
```

---

## 📄 Sample CSV Format

SpendSmart auto-detects column names. Supported formats:

```csv
Date,Description,Debit,Credit
01-01-2025,Swiggy Order,450,
02-01-2025,Salary Credit NEFT,,45000
03-01-2025,Amazon Shopping,1299,
04-01-2025,Uber Cab,180,
05-01-2025,Netflix Subscription,499,
```

Also works with standard SBI, HDFC, ICICI exported CSVs.

---

## 🎓 Academic Details

| Field | Details |
|---|---|
| **Degree** | B.Tech in Computer Science & Information Technology (CSIT) |
| **Year** | Final Year (4th Year) |
| **Domain** | Data Analytics + AI |
| **Problem Domain** | Personal Finance Management |

### Key Concepts Demonstrated
- **Data Parsing & Cleaning** — handling real-world messy CSV/PDF data
- **Data Visualization** — interactive charts with Chart.js
- **NLP-based Categorization** — keyword matching for transaction classification
- **API Integration** — consuming the Claude AI REST API
- **Privacy-first Architecture** — client-side only processing

---

## 🔮 Future Enhancements

- [ ] Budget goal setting with alerts
- [ ] Investment portfolio tracker
- [ ] UPI QR code scanner integration
- [ ] Multi-account aggregation
- [ ] Export reports as PDF
- [ ] WhatsApp bot integration

---

## 📸 Screenshots

> Add screenshots of your running app here once deployed.

---

## 👤 Author

**[Your Name]**  
B.Tech CSIT — [Your College Name]  
[Your LinkedIn] | [Your Email]

---

## 📜 License

MIT License — free to use for academic and personal projects.

---

*Built with ❤️ as a Final Year Project | SpendSmart — Know where your money goes.*
