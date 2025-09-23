# Running WardSonar Locally

When testing WardSonar locally, you need to replace the deployed URLs with your local server addresses.  

---

## 1. Update Backend (Flask)

Open `backend/app.py` and make the following changes:

**Line 25** – Replace frontend URL in the `CORS` config:  

```python
CORS(app,
     origins=["http://127.0.0.1:5173"],  # <-- replace Netlify URL
     methods=["GET", "POST", "OPTIONS"],
     allow_headers=["Content-Type", "Authorization"],
     supports_credentials=True)
```

**Line 33** – Replace frontend URL in the response headers:

```python
@app.after_request
def apply_cors_headers(response):
    response.headers["Access-Control-Allow-Origin"] = "http://127.0.0.1:5173"  # <-- replace Netlify URL
    response.headers["Access-Control-Allow-Credentials"] = "true"
    response.headers["Access-Control-Allow-Headers"] = "Content-Type,Authorization"
    response.headers["Access-Control-Allow-Methods"] = "GET,POST,OPTIONS"
    return response
```
## 2. Update Frontend (React)
Update the fetch requests to point to the local backend (http://127.0.0.1:5000 instead of Render).

**frontend/WardLogin.jsx**
**Line 14:**

```javascript
fetch('http://127.0.0.1:5000/api/wards')
```
**Line 23:**

```javascript
const res = await fetch('http://127.0.0.1:5000/api/staff-login', {
```

**frontend/WardDashboard.jsx**
**Line 47:**

```javascript
fetch(`http://127.0.0.1:5000/api/responses/${encodeURIComponent(ward)}`)
frontend/Step3Stats.jsx and frontend/Step2Stats.jsx
```

**Line 29:**

```javascript
fetch(`http://127.0.0.1:5000/api/responses/${encodeURIComponent(ward)}`)
frontend/Step1Stats.jsx
```
**Line 33:**

```javascript
fetch(`http://127.0.0.1:5000/api/responses/${encodeURIComponent(ward)}`)
```

**frontend/PatientWardEntry.jsx**
**Line 12:**

```javascript
fetch('http://127.0.0.1:5000/api/wards')
```
**frontend/PatientStep3.jsx**

Line 55 → Replace with local backend URL.

**frontend/ManagerLogin.jsx**

Line 15 → Replace with local backend URL.

**frontend/ManagerDashboard.jsx**

Line 39 and Line 47 → Replace with local backend URL.

## 3. Run Locally
**Start backend:**

```bash
cd backend
flask run
```

**Start frontend:**

```bash
cd frontend
npm run dev
```

Your frontend will run at http://127.0.0.1:5173

Your backend will run at http://127.0.0.1:5000