### App Structure Overview

#### Home Page

* `/` → Options:

  * `I'm a Patient` → `/patient/start`
  * `I'm Staff` → `/staff/choose-role`

---

### Patient Flow

1. `/patient/start`

   * Input ward number (simple form)
   * Save to `localStorage` or URL param

2. `/patient/step1`, `/patient/step2`, `/patient/step3`

   * Collect mood, direction, contributing factors

3. On submission:

   * POST to `/api/submit` with:

     ```json
     {
       "ward": "Ward A",
       "mood": "...",
       "direction": "...",
       ...
     }
     ```

---

### Staff Flow

#### Choose Role Page

* `/staff/choose-role`

  * Two buttons:

    * `Manager` → `/manager/login`
    * `Ward Staff` → `/staff/login`

---

### Manager Flow

1. `/manager/login`

   * Username/password form
   * POST to `/api/manager-login`

2. `/manager/dashboard`

   * List of all wards (fetched from `/api/all-wards`)
   * Select a ward → show stats
   * Details pages just like staff

---

### Staff Flow

1. `/staff/login`

   * Enter `ward number` + `PIN`
   * POST to `/api/staff-login`

     ```json
     {
       "ward": "Ward A",
       "pin": "1234"
     }
     ```
   * Validate from a dict like:

     ```python
     WARD_PINS = {
       "Ward A": "1234",
       "Ward B": "4321"
     }
     ```

2. `/staff/dashboard`

   * Fetch data from `/api/responses/Ward%20A`

---

### Backend Structure

* ✅ `/api/submit` → accepts ward data + stores in-memory/DB
* ✅ `/api/responses/<ward>` → fetch for staff dashboard
* ✅ `/api/all-wards` → list all wards for manager
* ✅ `/api/manager-login` → simple manager login
* ✅ `/api/staff-login` → validate ward + pin combo

---

### Optional Enhancements (later)

* Use **JWT tokens** to manage sessions for manager/staff
* Save data to **PostgreSQL/Neon** instead of memory
* Restrict frontend views based on role (e.g., hide manager dashboard from staff)