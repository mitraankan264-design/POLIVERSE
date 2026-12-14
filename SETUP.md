# POLIVERSE — setup guide

This is the starter frontend project for the POLIVERSE notes website. The supplied reference image is the design direction. It includes the responsive public website, semester browsing, search, student email/password registration/login, and an admin notes manager UI. Persistent accounts and note changes require your own Supabase project.

## 1) Install and run

1. Install Node.js (LTS) on your computer.
2. Extract this project folder.
3. In this folder run:

   ```bash
   npm install
   cp .env.example .env
   npm run dev
   ```

4. Open the local URL printed by Vite.

## 2) Connect Supabase (required for real accounts and permanent admin edits)

1. Create a Supabase project.
2. In Supabase SQL Editor, run all contents of `supabase-schema.sql`.
3. In Supabase Project Settings → API, copy the Project URL and anon/public key.
4. Put them in `.env` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
5. Restart the dev server.
6. Register using your intended Admin Email from the website.
7. In Supabase SQL Editor, run this admin promotion statement for your confirmed admin email:

   ```sql
   update public.profiles
   set role = 'admin'
   where id = (select id from auth.users where email = 'mitraankan264@gmail.com');
   ```

   Run it only after registering that email on the website. Then sign out and sign in again.
8. Sign in again. The account menu will show the Admin Dashboard.

Only the anon/public key belongs in the browser. Never put the Supabase `service_role` key, passwords, OTPs, or payment secrets in frontend code or share them in chat.

## 3) Admin use

Open My Account → Admin Dashboard. Add a note with title, subject, semester, description, Google Drive URL, price and Free Note setting. Edit and delete notes from the existing notes list. These changes are stored in Supabase and are available after refresh and from other devices.

## 4) Before public launch

- Add your real notes and Drive links from the Admin Dashboard.
- Configure a domain and deploy the project to Vercel (or another static frontend host).
- Add a server-side payment integration (for example, Razorpay) before selling paid notes. Do not mark an order as paid based only on a browser redirect. Payment verification must happen on a trusted server/Edge Function using the provider's signature verification.
- Add and test purchase entitlement checks before exposing paid Drive links. Payment is intentionally left disabled for now; the database includes a purchases table so a verified server-side payment flow can be added later. Free Drive link opening and admin link management are present.
- Admin/contact email supplied for this setup: `mitraankan264@gmail.com`. Add your preferred public contact details before launch.

## 5) Deployment

Push this folder to a private/public GitHub repository. Import the repository into Vercel, set the same two `VITE_SUPABASE_*` environment variables in Vercel Project Settings, then deploy. Every code update can be deployed through GitHub; notes, prices and Drive links are changed from the website's Admin Dashboard without editing code.
