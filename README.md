# AI Web Security Report Generator

This is a comprehensive, full-stack educational web application designed for analyzing and reporting security vulnerabilities of websites. The system checks SSL setup, critical security headers, and session cookie security flags, generates an AI explanation using the **Groq API**, and exports professional PDF reports.

Designed as a **UG Internship Project** with a dark, sleek cyber-themed UI dashboard.

---

## Features

1. **Endpoint Vulnerability Scanning**:
   - **HTTPS Check**: Verifies SSL certificate status and protocol handshakes.
   - **Header Guard Verification**: Audits protection policies against common web exploits (e.g., Cross-Site Scripting, Clickjacking, MIME sniffing) by scanning response headers (`CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`).
   - **Cookie Flag Check**: Evaluates cookie storage configuration parameters (`Secure`, `HttpOnly`, `SameSite`).
   
2. **AI-Driven Recommendation Engine**:
   - Integrated with Groq's high-speed LLM service (`llama-3.3-70b-versatile`) to generate clear, educational, and developer-friendly explanations of risks and remediation code snippets.
   - **Local Offline Fallback**: Generates template-based recommendations if the Groq API key is missing or the connection is offline.
   
3. **Structured Reporting & Auditing**:
   - Export downloadable **PDF reports** containing formatted scorecards and tables of findings.
   - Export raw **JSON logs** containing the scan details.
   - **Scan History Logging**: Retain history records inside a local SQLite database cache.

---

## Tech Stack

The application relies on a modular architecture divided into three tiers:

- **Frontend**:
  - **Structure**: HTML5 Semantic Layout ([index.html](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/templates/index.html)).
  - **Styling**: Vanilla CSS ([style.css](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/static/style.css)) using cyberpunk themes, glassmorphism panels, and clean animations.
  - **Typography**: Google Fonts (`Outfit` for display and headers, `Fira Code` for terminal & code blocks).
  - **Logic**: Vanilla JavaScript ([app.js](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/static/app.js)) handling console diagnostics simulation, state transitions, dynamic fetch APIs, and SVG scoring dials.
- **Backend**:
  - **Core Framework**: Flask (Python).
  - **Scanning Engine** ([scanner.py](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/backend/scanner.py)): Network checking and response header analysis via `requests` library.
  - **AI Recommendation Engine** ([ai.py](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/backend/ai.py)): Queries **Groq API Cloud** utilizing the `llama-3.3-70b-versatile` model.
  - **PDF Builder** ([report.py](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/backend/report.py)): Compiles custom security PDFs dynamically via **ReportLab**.
- **Database**:
  - **SQLite**: Local persistence ([app.db](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/database/app.db)) managed through [database.py](file:///C:/Users/shaik/OneDrive/Documents/Desktop/cyber/database/database.py).

---

## Complete Application Flow

The data flow within the application follows a request-response cycle connecting all modules:

```mermaid
flowchart TD
    A[User Web Browser] -->|1. Configures Target URL & Initiates Scan| B(Frontend: app.js)
    B -->|2. Transitions to Loading Console & POSTs to /api/scan| C[Flask Server: app.py]
    C -->|3. Dispatches Scan Event| D[Scan Engine: scanner.py]
    D -->|4. Checks Port 443 SSL Handshake| D
    D -->|5. Performs HTTP GET to fetch Target Headers & Cookies| D
    D -->|6. Evaluates Deductions & Computes Total Score| C
    C -->|7. Queries AI Recommendations| E[Groq AI Agent: ai.py]
    E -->|8. POST Payload to Groq endpoint| F(Groq Cloud API: Llama 3.3)
    F -->|9. Returns Markdown Security Explanation| E
    E -->|10. Falls back to offline rules if API is offline| E
    C -->|11. Writes Record to database/app.db| G[(SQLite Database: database.py)]
    C -->|12. Initiates PDF Compile| H[PDF Engine: report.py]
    H -->|13. Generates and Styles report via ReportLab| H
    C -->|14. Responds with complete Scan JSON| B
    B -->|15. Animates SVG gauge & updates dashboard metrics| A
    B -->|16. Updates History Table & provides PDF/JSON download links| A
```

### Detailed Execution Steps:
1. **User Action**: The user enters a target URL (e.g. `google.com`), sets the scan mode (basic vs advanced), selects which auditing metrics to execute (HTTPS, Headers, Cookies, or AI advice), and clicks "Launch Security Scan".
2. **UI Transition**: `app.js` captures the click, hides the main panel, opens the terminal console, and initiates a simulated print loop showcasing security diagnostic logs. Simultaneously, it sends an asynchronous fetch POST request to `/api/scan`.
3. **Target Validation & Scan Check**: `app.py` passes the target URL to `scanner.py`, which normalizes it. The Scanner triggers:
   - **HTTPS Check**: Connects to the URL over HTTPS. A successful connection indicates valid SSL. An `SSLError` flags self-signed/expired certs. Other exceptions mark the port as unreachable.
   - **Connection Fetch**: Connects without verifying certificates (to prevent scan failures on invalid sites) and collects response headers and `Set-Cookie` directives.
4. **Scoring Engine**: The scores start at 100. Points are deducted based on missing security headers or insecure cookie flags. The final score determines the risk classification: **Low** (85+), **Medium** (50-84), or **High** (<50).
5. **AI Synthesis**: If enabled, the findings summary is sent to the Groq LLM API. The model provides developer-focused remediation advice. If the Groq key is absent, local rule-based templates produce local fixes.
6. **Data Storage & Document Compile**:
   - The Flask app generates a unique scan UUID.
   - The ReportLab engine in `report.py` creates a styled PDF report inside the `/reports` directory.
   - The scan details, including timestamps and the raw JSON data, are saved to the local SQLite database.
7. **Response & Rendering**: The frontend receives the JSON response, halts the scanner animation, renders the dashboard view, draws the circular SVG score dial, and updates the tabs with the findings. Download links for the generated PDF and raw JSON are updated.

---

## Project Structure

```
cyber/
│
├── backend/
│   ├── app.py          # Flask controller & API routes
│   ├── scanner.py      # HTTPS and security header checks
│   ├── ai.py           # Groq API prompt delivery logic
│   └── report.py       # PDF styling via ReportLab
│
├── database/
│   ├── database.py     # SQLite schema and records management
│   └── app.db          # Database file (generated at runtime)
│
├── static/
│   ├── style.css       # Neon dark tech theme design sheet
│   └── app.js          # Interactive dashboard controller
│
├── templates/
│   └── index.html      # Central Single-Page template UI
│
├── reports/            # Output folder for generated PDFs
│
├── 文档/
│   └── detailed_documentation.md  # Detailed technical document
│
├── requirements.txt    # Application package list
└── README.md           # Documentation guide
```

---

## Installation & Setup

Follow these steps to run the application locally on Windows (PowerShell/CMD) or Linux:

### 1. Prerequisite Packages
Make sure you have **Python 3.8+** installed. You can verify your version by running:
```powershell
python --version
```

### 2. Open the Project
Navigate to the project workspace directory:
```powershell
cd "C:\Users\shaik\OneDrive\Documents\Desktop\cyber"
```

### 3. Setup Virtual Environment (Recommended)
Create and activate a Python virtual environment to isolate the project packages:
```powershell
# Create environment
python -m venv venv

# Activate on Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# Activate on Windows (CMD)
.\venv\Scripts\activate.bat

# Activate on Linux / macOS
source venv/bin/activate
```

### 4. Install Dependencies
Install all required libraries listed in `requirements.txt`:
```powershell
pip install -r requirements.txt
```

### 5. Set Environment Variables
The application queries Groq for recommendations. You must specify your API Key as an environment variable:
```powershell
# On Windows PowerShell
$env:GROQ_API_KEY="your_api_key_here"

# On Windows CMD
set GROQ_API_KEY=your_api_key_here

# On Linux / macOS
export GROQ_API_KEY="your_api_key_here"
```
*Note: If no API key is specified, the application falls back to local rule-based configurations.*

### 6. Run the Flask Server
Launch the development server:
```powershell
python backend/app.py
```

Open your browser and navigate to:
[http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## Educational Value
This project is built to demonstrate:
- **HTTP Protocol knowledge**: Understanding security indicators inside headers.
- **RESTful API Architecture**: Connecting a frontend client to Flask routes.
- **AI Tool Integration**: Crafting precise prompt queries for structured LLM execution.
- **Database operations**: Basic CRUD functions inside SQLite database structures.
- **Dynamic PDF Compilation**: Programmatic PDF document layout design via ReportLab.
