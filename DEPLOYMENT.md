# Member registration deployment

The member page now uses a shared Neon database through Vercel serverless functions. Registration is public; viewing the member list and checking membership require the admin password. Database credentials and the admin password stay in Vercel environment variables and are never sent to the browser.

## Neon database (already prepared)

The `public.members` table and unique name/phone indexes have been created on the `members` database in branch `br-damp-king-bj4idzy7` (`production`) of project `floral-boat-46508283`. The table has no imported member records yet.

The app's `/api/members` Vercel function reads `DATABASE_URL`; set it to the pooled connection string for this exact Neon project, branch, and `members` database. Find it in Neon Console under **Connect** for that branch/database. Treat it as a secret and do not paste it into chat or commit it to the repository.

WRC reservations use the same Neon database. The shared 33-seat inventory, reservation table, and atomic booking function have been created on the same production branch. `/api/bookings` uses the existing `DATABASE_URL`. Successful bookings permanently reserve seats until an administrator changes the inventory or resets the event; there is no cancellation flow yet.

## Deploy to Vercel

1. Put this project in a Git repository and import it into Vercel as a project. Choose **Other** as the framework preset; no build command is required.
2. Add these environment variables in the Vercel project settings for Production (and Preview if needed):
   - `DATABASE_URL`: the Neon pooled connection string.
   - `ADMIN_PASSWORD`: a unique password with at least 16 characters. Use a password manager to generate and store it.
   - `ADMIN_SESSION_SECRET`: a randomly generated secret of at least 32 bytes. On Windows PowerShell, generate one with:

     ```powershell
     $rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
     $bytes = New-Object byte[] 48
     $rng.GetBytes($bytes)
     [Convert]::ToBase64String($bytes)
     $rng.Dispose()
     ```

     Save the output directly in Vercel; do not commit it or share it in chat.
3. Redeploy after setting environment variables.
4. Open `/members.html` on the deployed Vercel domain. Members can register there. Use **Admin sign in** to check membership or view the shared list.

Admin sessions are held in an HTTP-only, same-site cookie and expire after eight hours. Changing `ADMIN_SESSION_SECRET` invalidates existing sessions.

## Bring over registrations stored in the old browser

Local browser records are not automatically copied to Neon. Before switching away from the current local page, open `members.html` from this project folder and use its local export option to download a JSON export. After deployment, sign in on the Vercel page, select that export in the import section, and import it. Existing shared records with the same name or phone are skipped. The export contains personal information; store and delete it securely after import.
