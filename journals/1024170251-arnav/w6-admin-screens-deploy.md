# Week 6 : Admin Screens and Deployment

**Feature:** Built the administrator's Overview, Staff and Patients screens, made End shift sign the nurse out, and put the frontend on Vercel.

**Problem:** End shift looked like it did nothing: right after closing the shift the app asked for the current shift, which opened a new one. The Vercel site is HTTPS, so it also couldn't call a backend on `localhost`.

**Solution:** End shift now signs the nurse out, and her next shift starts when she logs back in. The backend is reached through a Cloudflare HTTPS tunnel, with CORS allowing the Vercel domain.
