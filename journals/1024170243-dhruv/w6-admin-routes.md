# Week 6 : Admin Routes

**Feature:** Built the administrator endpoints for staff accounts, patient assignment, admitting and discharging patients, and handoff metrics.

**Problem:** Admin actions could leave a patient without a nurse: deactivating a nurse who still had patients, or reassigning or discharging a patient while a handoff was waiting for a reply.

**Solution:** Those actions return HTTP 409 and list the affected patients. If creating an account fails halfway, the login that was already made is removed.
