# DataMind AI 🚀
### Premium Full-Stack AI-Powered BI & Predictive Analytics SaaS Dashboard

DataMind AI is an enterprise-grade, modern business intelligence platform. Users can upload Excel (.xlsx, .xls) and CSV files. The system automatically profiles the data (missing values, duplicates, outliers), compiles descriptive statistics, builds interactive dashboards (Sales, Revenues, Product and Customer split widgets), fits predictive forecasting models, provides natural language chat analysis, and streams PDF briefing summaries, multi-tab Excel reports, and PowerPoint slide decks.

---

## 🛠️ Tech Stack & Key Modules

*   **Frontend**: React.js SPA, Tailwind CSS (premium themes, dark/light modes, custom blurs), Recharts (responsive line, bar, area, pie configurations), Lucide Icons.
*   **Backend**: FastAPI, SQLAlchemy ORM (MySQL and SQLite support), Pydantic (data validations), JWT Session Security.
*   **AI & Forecasting Engine**: Pandas, NumPy, Scikit-learn, Statsmodels, Prophet, OpenAI API.
*   **Export Document Writers**: ReportLab (stylized PDFs), openpyxl (multi-sheet Excel files), python-pptx (PowerPoint slides).

---

## 📦 Project Structure

```text
datamind-ai/
├── backend/
│   ├── app/
│   │   ├── api/            # Authentication, Datasets, Dashboard, Forecasting, AI Chat, Reports, Admin routers
│   │   ├── core/           # Databases, Security, Config modules
│   │   ├── models/         # SQLAlchemy user and dataset schemas
│   │   ├── schemas/        # Pydantic input-output validators
│   │   ├── services/       # Dynamic AI Chat, Holt-Winters Forecasting, and report exporters
│   │   └── main.py         # FastAPI main application
│   ├── requirements.txt    # Python library requirements
│   └── .env                # Config variables
└── frontend/
    ├── src/
    │   ├── components/     # Side navigation structures, drag uploader, and charts wrappers
    │   ├── context/        # Session logins and light/dark theme providers
    │   ├── pages/          # Analytics Hub, Profiler, Forecasting AI, Chat, Admin panels
    │   ├── services/       # Axios network integrations
    │   └── App.jsx         # Routing orchestrations
    ├── tailwind.config.js
    ├── package.json
    └── vite.config.js
```

---

## 🚀 Running the Application

Follow these steps to run both the FastAPI server and Vite React development environment:

### **1. Launching the Backend (FastAPI)**

1.  Navigate into the `backend/` directory:
    ```bash
    cd backend
    ```
2.  Create and activate a Python virtual environment:
    ```bash
    python -m venv venv
    
    # On Windows (PowerShell):
    .\venv\Scripts\Activate.ps1
    
    # On macOS/Linux:
    source venv/bin/activate
    ```
3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
4.  Configure the `.env` variables:
    *   By default, the platform boots up on a fast, zero-config local **SQLite database** (`datamind.db`) that auto-generates tables on startup.
    *   To use **MySQL**, open `backend/.env` and update the `DATABASE_URL` line:
        ```env
        DATABASE_URL=mysql+pymysql://username:password@localhost:3306/datamind
        ```
    *   To enable premium GPT questions support, configure your **OpenAI API Key**:
        ```env
        # If left blank, DataMind automatically activates its offline Pandas analytical engine
        OPENAI_API_KEY=your_key_here
        ```
5.  Start the FastAPI server:
    ```bash
    uvicorn app.main:app --reload
    ```
    *The API will start at **`http://localhost:8000`** with standard Swagger documentation accessible at `http://localhost:8000/docs`.*

---

### **2. Launching the Frontend (React)**

1.  Navigate to the `frontend/` directory:
    ```bash
    cd ../frontend
    ```
2.  Install packages:
    ```bash
    npm install
    ```
3.  Start the Vite development compiler:
    ```bash
    npm run dev
    ```
    *The frontend dashboard will launch at **`http://localhost:5173`**.*

---

## 💡 Core Feature Highlights

### **1. Smart Offline Fallback Engine**
If you do not specify an OpenAI key inside `backend/.env`, **DataMind AI does not crash!** Instead, it boots up our local Pandas rule engine. When you ask queries like *"What are the top selling products?"* or *"Predict next month revenue"*, the server scans column structures, aggregates values, compiles trends, and returns **real data calculations and interactive charts** entirely offline.

### **2. Advanced Forecasting Horizon**
The system identifies date columns and numeric sales/revenue fields, groupings aggregates weekly or monthly, fits double/triple Exponential Smoothing models, and visualizes predictions along with shaded **1.96 * StdErr uncertainty bounds** (uncertainty grids) in Recharts.

### **3. Dynamic Executive Exporters**
*   **PDF Briefing**: Formats and styles ReportLab pages with dark header and footer bars, tables, suggestions, and page counts.
*   **Excel Exporter**: Compiles multi-tab files with calculated averages, percentiles, duplicate summaries, and raw records.
*   **PowerPoint Slide Deck**: Creates slides detailing row profiles, risks, opportunities, and roadmaps.

### **4. System Admin Hub**
The first user registered is automatically set as an `admin`. Admins can inspect active logs audit trail, total files footprint metrics, and enable/disable specific user profiles.
