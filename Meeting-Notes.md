# Week-1 Meeting Notes  
**Date:** 24.06.25  

---

## Key Points & Action Items

---

### 1. Project Format: App or Web App  
Decide between developing a **mobile app** or a **web app**, depending on feasibility.

**Considerations:**  
- Platform accessibility  
- Ease of development and deployment  
- Suitability for user testing  

**Action:**  
Weigh the pros and cons of each format and decide early based on what can be realistically delivered within the 6-week timeframe.

---

### 2. Time Constraints and Practical Considerations  
**Timeline:** 6 weeks total  

**Key factors to assess:**  
- Development time vs. feature complexity  
- Ease of deployment: web apps may be faster and easier to share  
- User accessibility: web apps can be accessed instantly via browser without installation  

**Action:**  
Choose the format that balances functionality and speed of delivery, keeping deadlines in mind.

---

### 3. Research Previous Work  
Review previous technical documentation from students or research teams with similar projects.

**Use this to guide:**  
- Tech stack decisions  
- Frontend/backend architecture  
- Data storage and handling best practices  

**Action:**  
Go through shared resources and document any relevant insights to help shape your design choices.

---

### 4. Weekly Meetings  
Arrange recurring **weekly check-ins** with the supervisor to:  
- Discuss progress  
- Receive feedback  
- Resolve blockers or issues  

**Action:**  
Set a fixed weekly meeting slot and prepare a brief progress update or demo for each session.

---



# Week-2 Meeting Notes  
**Date:** 01.07.25  

---

## Key Points & Action Items

---

### 1. Replace "Staff Login" with "Ward Login"  
- Allow login based on **ward-level access**, not individual staff accounts.  
- Any staff member on shift should be able to log in to their assigned ward.  
- Data access must be **restricted to that ward only**.

**Action:**  
Update login terminology across the app and implement ward-level data scoping in the backend.

---

### 2. Add Customisation Support for Trusts/Organisations  
- Enable trusts and healthcare organisations to customise the app:  
  - Upload their **logos**  
  - Change **welcome messages** and **UI text**  
  - Optionally modify **colors/branding**

**Action:**  
Add configuration settings and provide documentation for client-side customisation.

---

### 3. Make Direction Meter Clearer  
- Current visuals don’t clearly show whether things are improving or getting worse.  
- Suggestions:  
  - Add **labels** (“Getting better”, “Same”, “Getting worse”)  
  - Use **color gradients** or a **directional arrow**

**Action:**  
Improve visual clarity and test with users for better understanding.

---

### 4. Improve Graph Contrast & Accessibility  
- Graphs need better visibility for users with visual impairments.  
- Suggestions:  
  - Use **high-contrast color palettes**  
  - Include **patterns or texture fills** for colorblind users  
  - Follow **WCAG** guidelines

**Action:**  
Refactor graph components and test them for accessibility.

---

### 5. Add Explanation / About Section  
- Add an “About” section for both staff and patients.  
- Should include:  
  - Clear **instructions**  
  - **Data privacy** and collection explanation  
  - Contact/support info

**Action:**  
Design and implement help/about sections in both interfaces.

---

### 6. Check Readability Index  
- Make sure all app content is easy to read and accessible.  
- Use tools like **Flesch-Kincaid** or **Hemingway Editor**.

**Action:**  
Audit content and revise to meet minimum readability standards.

---

### 7. Write a User Manual  
- Create a concise user guide for all roles.  
- Include:  
  - Navigation steps  
  - Screenshots  
  - FAQs or help tips

**Action:**  
Write and publish a user manual (in PDF and in-app formats).

---

### 8. Create Manager Dashboard  
- New view for senior staff to manage across wards.  
- Should include:  
  - **Ward selector**  
  - Access to **all ward statistics**  
  - **Permissions** management (if needed)

**Action:**  
Develop a secure manager interface with broader data visibility.

---
