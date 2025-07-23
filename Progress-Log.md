## Day 1: 
- Understanding RSE role and expectations. 
- logistics
- meeting team and supervisor

## Day 2: 
- meeting with project leader
- understanding project and expectations

Meeting notes: 
#Key Points & Action Items

**1. Project Format: App or Web App**
- Decide between developing a mobile app or a web app, depending on feasibility.
- Consider:
   - Platform accessibility
   - Ease of development and deployment
   - User testing environment

**Action:**
Weigh the pros and cons of each format and decide early based on what can be realistically delivered within the timeframe.

**2. Time Constraints and Practical Considerations**
- Timeline: 6 weeks total
- Key factors to assess:
   - Development time vs. feature complexity
   - Ease of deployment: web apps may be faster and easier to share
   - User accessibility: web apps can be accessed instantly via browser without installation

**Action:**
Choose the format that balances functionality and speed of delivery, keeping the 6-week window in mind.

**3. Research Previous Work**
- Review past technical documentation from previous students or research efforts involving similar tools.
- Use this to guide:
   - Tech stack choices
   - Frontend/backend design structure
   - Data management approaches and best practices

**Action:**
Go through the shared documents and analyse any relevant technical documentation to inform your planning.

**Areas and questions covered in the meeting:**

Subject | Questions to Cover | Responses
-- | -- | --
Required Skills | What specific skills and expertise does the researcher expect to be necessary for the project? | HTML, CSS, (basic programming)
Time Constraints | What is their timeline, including any deadlines or milestones? How much are they willing to invest in terms of time and resources? | 8 weeks, 28 hours per week
Tools and Technologies | Which tools or technologies does the researcher prefer or consider essential for the project's success? | No preference upto me
Project Goals & Success | What does success look like for this project? Are there specific outcomes or deliverables expected? | To have a minimum viable product
Data & Privacy | Will real data be used or just mock data? Are there any ethical, anonymisation, or privacy considerations I need to account for? | Dummy data will be used, john will take care of all the ethical and legal scenarios
Design & Accessibility | Are there any preferred design standards, branding guidelines, or accessibility requirements (e.g. WCAG) I should follow? | Just a very simple layout
Testing & Evaluation | Will the project involve testing or validation? Should I plan to include usability testing, performance checks, or other evaluation metrics? | Not at this point 
Supervision & Feedback | How often can I check in for feedback or support? Are regular progress meetings or reviews expected throughout the project duration? | Once weekly

## Day 3
1.Created a wireframe for the web application based on elements from John’s personal website to loosely resemble the original WardSonar interface.

2. Reviewed the technical documentation provided by the company that originally developed WardSonar to better understand the architecture, tools used, and data flow.



## Day 4
1. Finalised the programming languages and tech stack for the project:

Layer | Tool | Why
-- | -- | --
Frontend | React + Vite| Fast, matches original stack
Styling | CSS | For ease
Backend | Flask | Lightweight alternative to Laravel
Database | PostgreSQL (prod) | Easier than MySQL for quick setup
API Hosting | Render | Easy to deploy small APIs
Frontend Hosting | Netlify | Auto-deploy from GitHub, HTTPS, fast


2. Planned a project timeline outlining key phases:

   - Development milestones

   - Testing period

   - Deployment and final review

## Day 5 

- **Deployed frontend** successfully using Netlify.
- **Created core pages**:
  - Home page (`/`)
  - Patient pages structure (`/patient`, `/patient/step2`, `/patient/step3`)
- **Patient Step 1** page development:
  - Implemented mood selection interface with clickable SVG options.
  - State and navigation logic wired.
**Patient Step 2** page development:
  - Implemented direction selection interface with clickable SVG options.
  - State and navigation logic wired.
**Patient Step 3** page development:
  - Implemented component impacting the mood selection interface with clickable SVG options.
  - State and navigation logic wired.
- **Plan for Day 6–7**:
  - Day 6: improve logic and UI for **Patient Step**.
  - Day 7: Complete **styling/CSS** for patient interface and polish accessibility.

## Day 6
- **Added all staff pages**:  
  - Staff dashboard (`/staff/dashboard`)  
  - Stats pages for each user input category (`/staff/details/mood`, `/staff/details/direction`, `/staff/details/factors`)  
- **Implemented staff login system** with protected route access.  
- **Integrated visual elements**:  
  - Bar charts for mood and direction data  
  - Pie charts for contributing factors  
  - Data fetched and updated via local storage.  
- **Plan for Day 7**:  
  - Focus on CSS styling and UI polish.  
  - Conduct thorough testing.

## Day 7
- **Fixed CSS**
  - removed inconsistencies
  - made it more stable overall
- **Added accessibility settings**
  - Font Size
  - Contrast
- **Completed Javascript files Testing using ESLint**  
- **Improved filter logic**
  - For staff dashboard the filter logic was improved to work better
-**Completed CSS testing using W3validator**

## Day 8
- **Updated color contrast for graphs**
- **Changed the direction meter for ease of understanding**
- ** fixed backend connection issues**
- **Added basic manager side login and dashboard**

## Day 9

### Staff System
- Introduced ward-based login system  
  - Staff can now only access data specific to their ward
- Completed dashboard update  
  - Dashboard now filters data using the ward stored in `localStorage`

### Manager System
- Started building the manager side
  - Created `Manager` model using `Flask-SQLAlchemy`
  - Manager accounts can only be created by the admin (no self-registration)
- To do: connect with NeonDB to store and manage manager credentials

### Manager Dashboard
- Planned: Add ward-based filtering so managers can view data from specific wards

---

## Upcoming Tasks

### Database
- [ ] Set up NeonDB and integrate with Flask
- [ ] Migrate models (`Manager`, `Responses`, etc.) to NeonDB
- [ ] Seed the database with at least one initial manager account

### Manager Authentication
- [ ] Implement backend route for secure manager login
- [ ] Create manager login UI in React
- [ ] Optional: Add session/token-based authentication

### Bugs to Investigate
- Data refresh issue after logout
  - After logout and login, data sometimes appears missing
  - Possible causes:
    - `localStorage` is being cleared on logout
    - Component does not re-fetch data after login
    - Backend not returning correct filtered data for the ward
  - Actions:
    - Ensure `ward` is being properly set after login
    - Confirm fetch logic is triggered on mount or login
    - Test backend endpoint with a known ward manually

---
## Day 10  

Completed Tasks

- **Fixed Manager Login Flow**
  - Ensured secure username and password authentication for managers.
  - Improved error handling and feedback for invalid logins.

- 📊 **Manager Dashboard Functionality**
  - Fully implemented dynamic ward selection to view feedback data.
  - Resolved issue with data not persisting or displaying post-login.
  - Adjusted direction meter logic for better visual accuracy.

- **Backend Deployment**
  - Successfully deployed the Flask backend using **Render**.
  - Handled dependency issues by modifying `requirements.txt` and Python version compatibility.
  - Verified all API routes function correctly on the deployed endpoint.

- **Hamburger Menu Fixes**
  - Centered the hamburger icon properly within its wrapper on the top-right.
  - Increased icon size for better accessibility and visual balance.
  - Tidied up alignment and layout to match overall UI design.

### Next Steps

- Finalize multi-ward view logic for manager dashboard (if needed).
- Add custom help text/instructions for patients and staff.
- Continue refining responsiveness and accessibility across pages.

---
# Day 11
# Day 12
# Day 13
- fixed connection issues with deployed backend and frontend
# Day 14
- Set up NeonDB and integrated with Flask
- Migrate models (Manager, Responses, etc.) to NeonDB
- Seed the database with at least one initial manager account
- fixing connection issues

#Day 15
#Day 16
- attempted fixing the database issue
- need to recreate the tables and seed them with values