# ADNAN GALLERIES — Website + Admin Dashboard

This is a deployable starter project. It includes a responsive public portfolio and a private admin dashboard for uploading photos and videos. It is **not live yet**: it needs your Supabase project and a hosting account.

## Files
- `index.html` — public portfolio website
- `admin.html` — admin login, multi-file upload, gallery management and delete
- `config.js` — public Supabase project URL + anon key
- `supabase-setup.sql` — database, storage bucket and security policies

## 1. Create the backend (Supabase)
1. Create a project at https://supabase.com/ and save its database password securely.
2. In Project Settings → API, copy the Project URL and `anon` / publishable key.
3. Paste them into `config.js`. **Do not use the `service_role` / secret key in browser code.**
4. Open SQL Editor in Supabase, paste all of `supabase-setup.sql`, and run it.
5. Go to Authentication → Users and create an admin user with your chosen email and a strong password. Disable public sign-ups in Authentication settings.
6. In SQL Editor, replace the email in this command and run it:
   `insert into public.admins (user_id) select id from auth.users where email = 'YOUR_ADMIN_EMAIL';`
7. For video storage, check your Supabase storage quota and plan limits before uploading large files.

## 2. Publish the website
1. Create a private GitHub repository and upload these four files.
2. Import the repository into https://vercel.com/ or https://www.netlify.com/ and deploy it as a static site (no build command; publish/root directory is the repository root).
3. Add a custom domain in the hosting dashboard if you own one; otherwise use the host's temporary subdomain.
4. Test `admin.html` on your phone. Sign in with the admin email/password, select a category, choose photos/videos, and upload.
5. Open the public website. Uploaded work should appear under Portfolio.

## Admin URLs
- Public website: `/`
- Admin dashboard: `/admin.html`

## Security notes
- The admin dashboard uses Supabase Auth. Only user IDs inserted into `public.admins` can upload or delete.
- The anon key is designed to be public; Row Level Security policies protect the database and storage.
- Never publish a service-role key, database password, or admin password.
- Before using with paying clients, test sign-in, upload, playback, delete and public gallery display.
- This starter does not include payments, booking calendar, client proofing, or automatic backups.
