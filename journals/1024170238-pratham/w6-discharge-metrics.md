# Week 6 : Discharge History and Metrics

**Feature:** Added a discharge date to patients, and the queries behind the admin's metrics and the list of nurses on shift.

**Problem:** A discharged patient had no record of when they left, and nothing stopped a patient being marked discharged without a date.

**Solution:** Added a `discharged_at` column with a check constraint tying it to the status. Time-to-acknowledgement and the clean-accept rate are worked out from the stored handoff timestamps.
