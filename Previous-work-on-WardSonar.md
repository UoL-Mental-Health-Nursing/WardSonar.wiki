## Key User Stories

1. **Service User (Patient):**

   * Wants to **report their ward experience anonymously** using a tablet interface.

2. **Staff Member:**

   * Needs to **access real-time patient feedback** via a secure dashboard and **intervene** when necessary.

3. **Researcher:**

   * Requires access to the **full data set** for analysis on how the digital tools were adopted and their impact.

---

## Usage Scenario

1. The app runs on a **tablet device** stored on the ward.
2. A **staff member carries the tablet** around the ward to gather patient feedback.
3. **Patients can opt in or out** of giving feedback.
4. Data is recorded **locally in offline mode**.
5. When internet is available, the data is **automatically uploaded** to a central database.
6. Staff with access permissions can view patient input **in real-time** via a **dashboard** on a desktop or laptop.

---

## Technical Approach

### Front-End (Recording Interface)

* **HTML/CSS:** Core layout and visual styling.
* **ReactJS 17+:** For building component-based interfaces.
* **Material UI 4.11:** For consistent and efficient UI development.

### Dashboard (Staff View)

* Built using **Looker (formerly Google Data Studio)**.
* Hosted on **Google Cloud Platform**, connected securely to internal database via:

  * A **read-replica MySQL database** for safe and efficient reporting.
  * **IP whitelisting** and **VPC** access to ensure secure connectivity.

### Back-End (API)

* **PHP 7.2:** Programming language for API development.
* **Laravel 8.12:** PHP framework for routing, validation, etc.
* **MySQL 5.7:** Core relational database engine.
* **PHPUnit 9.3:** For unit testing the API.

---

## Data Handling

* All data is stored in a **central MySQL database**.
* A **read-replica** is used for reporting to ensure live system performance is unaffected.
* Data is secured behind **multiple firewalls and network security layers**, with Google Looker access managed via **VPC and IP whitelisting**.

---

