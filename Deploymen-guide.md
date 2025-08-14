# Netlify Deployment Guide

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
