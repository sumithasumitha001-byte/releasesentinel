# ReleaseSentinel

**Autonomous Software Release Risk Planner**

An AI-assisted system that intelligently analyzes software releases to estimate risk, identify failure modes, predict production impact, and recommend safe rollout strategies—without depending on external LLMs for core decision-making.

## Problem Statement

Software releases combine code changes, test results, dependencies, historical incidents, ownership information, and service criticality. A release can pass standard CI/CD checks and still cause production failures. Traditional CI/CD systems rely only on binary test pass/fail signals, missing nuanced risk signals:

- Large code changes to critical modules
- Dependency modifications
- Database schema changes
- Historical similarity to previous incidents
- Service criticality and blast radius
- Insufficient test coverage for changed code

## Solution

ReleaseSentinel provides explainable, deterministic release risk analysis with six intelligence components:

1. **Change-Risk Analysis** — Analyzes code churn, module criticality, dependency changes
2. **Test-Failure Prediction** — ML model predicts failure probability
3. **Affected-Module Prediction** — Identifies risky services and modules
4. **Historical Incident Similarity** — Finds similar past incidents using TF-IDF
5. **Production-Impact Estimation** — Predicts blast radius and business impact
6. **Rollout-Risk Optimization** — Compares 100%, 50%, and staged rollout strategies

## Features

✅ **No External LLM Dependency** — Core decisions use ML models and deterministic scoring
✅ **Explainable AI** — Every decision shows contributing factors and reasoning
✅ **Production Simulation** — Test rollout strategies with simulated metrics
✅ **Autonomous Workflow** — Evidence-gathering agent evaluates release holistically
✅ **Historical Context** — Learns from past incidents
✅ **Rollout Optimization** — Recommends safest deployment strategy
✅ **Professional Dashboard** — Real-time risk metrics and decision evidence

## Architecture

```
releasesentinel/
├── frontend/                 # React + TypeScript + Tailwind
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Page components
│   │   ├── services/        # API client
│   │   ├── types/           # TypeScript types
│   │   ├── utils/           # Utilities
│   │   └── App.tsx
│   ├── package.json
│   └── tailwind.config.js
├── backend/                  # FastAPI
│   ├── app/
│   │   ├── api/             # API routes
│   │   ├── models/          # Database models
│   │   ├── schemas/         # Pydantic schemas
│   │   ├── services/        # Business logic
│   │   ├── ml/              # ML pipelines
│   │   └── main.py
│   ├── models/              # Saved ML models
│   ├── requirements.txt
│   └── config.py
├── ml/                       # ML training & utilities
│   ├── train_models.py      # Train classifiers
│   ├── risk_engine.py       # Risk calculation logic
│   └── similarity.py        # Incident similarity
├── data/                     # Synthetic datasets
│   ├── releases.csv
│   ├── incidents.csv
│   ├── modules.csv
│   └── tests.csv
└── README.md
```

## AI/ML Components

### 1. Change-Risk Analysis
Scores release changes based on:
- Files and lines changed
- Critical module modifications
- Dependency changes
- Database schema changes
- Configuration changes

**Output:** 0-100 risk score with breakdown

### 2. Test-Failure Prediction
Random Forest classifier trained on historical data predicting failure probability.

**Features:**
- Tests run, passed, failed
- Integration test results
- Code churn metrics
- Dependency changes
- Historical module failure rates

**Output:** 0-100% failure probability + confidence

### 3. Affected-Module Prediction
Multivariate scoring identifying which services are at risk.

**For each module:**
- Risk score (0-100)
- Criticality (Low/Medium/High/Critical)
- Predicted failure mode
- Affected user estimate

### 4. Historical Incident Similarity
TF-IDF + cosine similarity matching new releases to past incidents.

**Shows:**
- Most similar incidents
- Similarity percentage
- Relevant patterns

### 5. Production-Impact Prediction
Estimates blast radius combining:
- Risk scores
- Service criticality
- Affected user count
- Historical severity
- Module dependencies

**Output:** LOW / MEDIUM / HIGH / CRITICAL with details

### 6. Rollout-Risk Optimization
Compares three strategies:
- **100% Full Rollout** — Immediate deployment
- **50% Partial Rollout** — Half user base
- **10% → 50% → 100% Staged** — Progressive deployment

**For each:**
- Failure probability
- Initial user exposure
- Recovery difficulty
- Expected downtime
- Rollback complexity

## Decision Engine

Final recommendation combines weighted scores:

```
Overall Risk = (w1 × Change Risk) + (w2 × Test Failure Risk) + (w3 × Module Risk) + (w4 × Historical Similarity) + (w5 × Production Impact)

Normalized to 0-100
```

**Decision Thresholds:**
- **0-30:** PROCEED — Low risk, safe for immediate rollout
- **31-60:** STAGED ROLLOUT — Medium risk, recommend 10% → 50% → 100%
- **61-80:** DELAY — High risk, investigate before release
- **81-100:** ROLLBACK READY — Critical risk, prepare rollback

Every decision shows:
✓ Top risk factors
✓ Affected modules
✓ Recommended strategy
✓ Evidence and confidence

## Pages

1. **Dashboard** — Overview of current/recent releases
2. **New Release** — Upload and analyze a release
3. **AI Risk Analysis** — Detailed intelligence breakdown
4. **Module Risk** — Per-service risk table
5. **Historical Incidents** — Similar incident database
6. **Rollout Simulator** — Compare deployment strategies
7. **Production Feedback** — Simulate production metrics
8. **Release Decision** — Final recommendation with evidence
9. **Analytics** — Baseline comparison and accuracy metrics
10. **Settings** — Architecture, model info, thresholds

## Installation

### Prerequisites
- Python 3.9+
- Node.js 16+
- SQLite (included with Python)

### Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Train ML models
cd ../ml
python train_models.py
cd ../backend
```

### Frontend Setup

```bash
cd frontend
npm install
npm run build  # For production
```

## Running

### Start Backend

```bash
cd backend
source venv/bin/activate
python -m uvicorn app.main:app --reload --port 8000
```

Backend runs on `http://localhost:8000`
API docs: `http://localhost:8000/docs`

### Start Frontend

```bash
cd frontend
npm start
```

Frontend runs on `http://localhost:3000`

## Demo Mode

### Safe Release Demo

1. Open dashboard
2. Click **DEMO MODE** → **SAFE RELEASE**
3. System shows: Risk = 24/100, PROCEED
4. View details on each intelligence component

### Risky Release Demo

1. Open dashboard
2. Click **DEMO MODE** → **KNOWN RISKY RELEASE**
3. System shows: Risk = 82/100, STAGED ROLLOUT RECOMMENDED
4. View affected modules, similar incidents
5. Open **Rollout Simulator**
6. Click **SIMULATE 10% ROLLOUT**
7. Observe simulated metrics:
   - Error rate: 0.8% → 4.7% ✗
   - Latency: 210ms → 480ms ✗
8. System detects threshold violations
9. Recommendation: **ROLLBACK**

### Validation Flow

1. View **Analytics** page
2. Compare:
   - **Simple CI Baseline:** PASS (only checks test status)
   - **ReleaseSentinel:** HIGH RISK (detects hidden risk factors)
3. See metrics:
   - Risky releases detected: 34/50
   - Precision: 0.92
   - Recall: 0.88

## Dataset

### Releases (50+ records)
Including mix of:
- Safe releases (24 records)
- Risky releases (26 records)

Each includes:
- Version, description
- Files/lines changed
- Tests run/passed/failed
- Dependencies, database changes
- Service criticality
- Module affected
- Historical outcome

### Incidents (20+ records)
Each includes:
- ID, release ID, affected module
- Description, severity, root cause
- Resolution time, date
- Searchable and similarity-matched

### Modules (10 records)
- Name, criticality, historical failure rate
- Users affected, SLA

### Tests (100+ records)
- Test ID, release ID, type
- Pass/fail, execution time

## Technology Stack

**Frontend:**
- React 18
- TypeScript
- Tailwind CSS
- Recharts (charting)
- Axios (HTTP client)
- React Router (navigation)

**Backend:**
- FastAPI
- Pydantic (validation)
- SQLAlchemy (ORM)
- SQLite

**ML:**
- scikit-learn (Random Forest, TF-IDF)
- pandas (data processing)
- numpy (numerical computing)
- joblib (model persistence)

## Why No External LLM?

**ReleaseSentinel uses deterministic, explainable decision-making:**

1. **Risk scoring** — Weighted combination of measured factors
2. **ML predictions** — Trained classifiers on domain data
3. **Similarity matching** — TF-IDF cosine similarity to incidents
4. **Simulation** — Deterministic rollout outcome prediction
5. **Decision rules** — Threshold-based recommendations

An external LLM could assist with:
- Generating human-readable explanations
- Summarizing incidents
- Writing release notes

BUT the core risk score and final recommendation come from our own models and deterministic logic. This ensures:
- ✓ Reproducibility
- ✓ Explainability
- ✓ No hallucinations
- ✓ Consistency
- ✓ Regulatory compliance

## Future Improvements

- Continuous learning from production outcomes
- Integration with real CI/CD systems (GitHub Actions, GitLab CI)
- Advanced incident root-cause analysis
- Predictive rollback automation
- A/B test impact detection
- User segmentation and canary analysis
- Custom risk weights per team
- Multi-region deployment analysis

## License

MIT
