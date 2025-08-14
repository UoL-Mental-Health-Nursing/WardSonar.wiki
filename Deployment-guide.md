# Netlify

This guide details the process of deploying **WardSonar** to Netlify using a GitHub repository.  
Netlify provides features like continuous deployment, a global CDN, and automated SSL.

---

## Step 1: Log in or Sign up for Netlify
A Netlify account is required.  
Sign up for free using **GitHub**, **GitLab**, **Bitbucket**, or an email address.  
Using an existing **GitHub account** is recommended for seamless integration.

---

## Step 2: Connect to a Git Provider
1. From the dashboard, click **"Add new site"** → **"Import an existing project"**.
2. Netlify will prompt for a Git provider.  
   Choose the one hosting the project’s code (e.g., GitHub, GitLab).
3. Authorize Netlify to access your repositories.

---

## Step 3: Select the Repository
- After connecting to the Git provider, search for and select the repository for deployment.  
  For WardSonar, this would be:

"UoL-Mental-Health-Nursing/WardSonar"
> **Note:**
> Currently, it is not possible to deploy directly from the **UoL-Mental-Health-Nursing** organization due to its private status.  
> The quickest workaround is:
> 1. Download all project files.
> 2. Upload them to your **personal GitHub repository**.
> 3. Deploy from there.

---

## Step 4: Configure the Build Settings
Netlify will auto-detect most settings, but confirm or adjust them:

- **Owner:** Your Netlify account.
- **Branch to deploy:** The branch monitored for new commits (`main` or `master`).
- **Base directory:** Leave blank unless your code is in a subfolder (e.g., `frontend/`).
- **Build command:** 

# Render

This guide details the process of deploying the **WardSonar backend** to **Render**.  
Render is a modern cloud platform that simplifies hosting web services and databases.

---

## Step 1: Log in or Sign Up for Render

- Sign up at [render.com](https://render.com) using:
  - **GitHub** (recommended for smoother setup)
  - GitLab
  - Email

---

## Step 2: Connect to a Git Provider

1. From the dashboard, click **"New"** → **"Web Service"**.
2. Choose your Git provider (e.g., GitHub).
3. Authorize Render to access your repositories.

---

## Step 3: Select the Repository

1. After connecting, your repositories will appear.
2. Click **"Connect"** next to your WardSonar repository.

> **Important:**  
> As with Netlify, you cannot directly deploy from the private **UoL-Mental-Health-Nursing** GitHub organization.  
> **Workaround:** Download the project files → Upload them to your **personal repository** → Deploy from there.

---

## Step 4: Configure the Web Service

Render will detect some settings automatically, but confirm these:

- **Name:** Unique service name (e.g., `wardsonar-backend`)
- **Region:** Nearest to your users
- **Branch:** Deployment branch (e.g., `main`)
- **Root Directory:**  
  If `app.py` and `requirements.txt` are in a subdirectory, specify it (e.g., `backend/`)
- **Build Command:**  
  ```bash
  pip install -r requirements.txt

- **Start Command:**
  ```
  gunicorn app:app

This tells Render to use gunicorn to run the Flask app defined in app.py.

## Step 5: Add Environment Variables & Configure CORS

- Edit CORS settings in backend/app.py: Replace the placeholder URL with your deployed Netlify frontend URL:

```
 CORS(app,
     origins=["https://glowing-cassata-16954e.netlify.app"], <--- change this
     methods=["GET", "POST", "OPTIONS"],
     allow_headers=["Content-Type", "Authorization"],
     supports_credentials=True)
```
- Add environment variables in Render's Environment section:
```
SQLALCHEMY_DATABASE_URI → Your NeonDB connection string
SECRET_KEY → A long, random string for the Flask secret key
```

## Step 6: Deploy the Service

- Click "Create Web Service". Render will:

- Clone your repository

- Install dependencies

- Start the web server

- You can monitor progress in the Render logs.

**Note:** Continuous Deployment is enabled by default — pushing new commits to your branch triggers a rebuild and redeploy.

***
