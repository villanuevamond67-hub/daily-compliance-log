# 9th Floor Daily Compliance Log — GitHub + Supabase

This is the online-ready version of the original HTML form. GitHub Pages hosts the website, while Supabase stores shared records and handles staff sign-in.

## What the online version does

- Staff members sign in with email and password.
- Save Shift stores the current AM, PM, or Night entry online.
- Load retrieves the selected area and date on any signed-in device.
- The Monthly Nurse Report reads all online records for the selected month.
- The same-shift data is cached in the browser as an offline fallback.
- Row Level Security prevents unauthenticated visitors from reading or editing records.

## Part 1 — Create the Supabase database

1. Go to [supabase.com](https://supabase.com), sign in, and select **New project**.
2. Enter a project name, database password, and region, then create the project.
3. In the project dashboard, open **SQL Editor** and select **New query**.
4. Open `supabase-schema.sql` from this folder, copy all of it into the query, and click **Run**.
5. Confirm that the result says **Success**. A table named `daily_compliance_logs` will appear in **Table Editor**.

## Part 2 — Create staff accounts

1. In Supabase, open **Authentication > Users**.
2. Click **Add user > Create new user**. If the dashboard only offers invitations, use **Send invitation** and follow Supabase's invitation flow.
3. Enter the staff member's email and a temporary password.
4. Repeat for every person who may use the system.
5. Recommended: open **Authentication > Providers > Email** and turn off public user sign-ups after all accounts are created. The website itself does not include a sign-up button.

## Part 3 — Connect the website to Supabase

1. Open the project's **Connect** dialog and copy the **Project URL**.
2. Open **Settings > API Keys**.
3. Copy the **Publishable key**. On older projects this may be labeled **anon public key**.
4. Open `config.js` and replace both placeholders:

```js
window.APP_CONFIG = {
  SUPABASE_URL: "https://YOUR-PROJECT.supabase.co",
  SUPABASE_ANON_KEY: "YOUR-PUBLISHABLE-OR-ANON-KEY"
};
```

Do not use the `service_role` or secret key. The publishable/anon key is designed for browser apps and is restricted by the SQL security policies.

## Part 4 — Put the website on GitHub Pages

1. Sign in at [github.com](https://github.com) and click **New repository**.
2. Name it, for example, `daily-compliance-log`.
3. Choose **Private** if your GitHub plan supports Pages for private repositories; otherwise understand that the website code is public even though the database remains protected by sign-in.
4. Create the repository without adding another README.
5. Click **uploading an existing file** and upload these files to the repository root:
   - `index.html`
   - `config.js`
   - `supabase-schema.sql`
   - `README.md`
   - `.nojekyll`
6. Click **Commit changes**.
7. Open **Settings > Pages**.
8. Under **Build and deployment**, select **Deploy from a branch**.
9. Choose branch **main**, folder **/(root)**, then click **Save**.
10. Publishing can take up to ten minutes. GitHub will show a link similar to:
    `https://YOUR-USERNAME.github.io/daily-compliance-log/`

## Part 5 — Test shared editing

1. Open the GitHub Pages link and sign in with a staff account.
2. Choose an area, date, and shift; enter a small test value; then click **Save Shift**.
3. Open the same link in another browser or device, sign in, select the same area/date, and click **Load**.
4. Confirm that the test value appears.
5. Delete the test row from Supabase **Table Editor** if it should not remain in the official records.

## Updating the website later

Edit the desired GitHub file and commit the change. GitHub Pages normally republishes it automatically within a few minutes. Changes to `supabase-schema.sql` do not update the live database automatically; run only the new SQL statements in Supabase SQL Editor.

## Privacy reminder

Use patient counts or room-level operational data only. Do not enter patient names, medical record numbers, diagnoses, or other identifying clinical information. Limit Supabase user accounts to authorized staff and remove accounts when access is no longer needed.
