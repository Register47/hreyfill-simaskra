# Símaskrá v2.0 — setup (Firebase + SMS login)

The page on GitHub now contains **no driver data**. Names, phones and emails live in Firebase and are only
sent to someone who has proven they own a listed phone number (6-digit SMS code).

## What goes where

| Upload to GitHub (public or private repo) | NEVER upload |
|---|---|
| `index.html`, `firebase-config.js` (after you fill it in), `manifest.json`, `service-worker.js`, `logo.png`, `CNAME`, `icons/` | **`PRIVATE-import/`** — it holds all 368 drivers' data. Keep it on your computer only. |

`firestore.rules` is pasted into Firebase (step 4); it may also sit in the repo, it contains no secrets.

## One-time setup

**1. Create the Firebase project** — console.firebase.google.com → Add project → then *Add app → Web (`</>`)*.
Copy the config values into `firebase-config.js` (replace the `PASTE_...` values). These values are not secret.

**2. Switch the project to the Blaze (pay-as-you-go) plan.** Firebase requires a linked billing account to send SMS.
Everything except SMS stays inside the free quota. Then set a **budget alert** (e.g. $30/month) in Google Cloud Billing.
Budget alerts only e-mail you; they do not stop spending — step 3's region limit is the real brake.

**3. Authentication**
- *Build → Authentication → Sign-in method* → enable **Phone**.
- *Settings → Authorized domains* → add `bilstjorar.hreyfill.is` (and `<your-github-name>.github.io` if you test there first).
- *Settings → SMS region policy* → **Allow** only **Iceland**. This blocks SMS-pumping abuse from abroad.
- Optional: *Phone numbers for testing* lets you test with a fixed code and no SMS cost.

**4. Firestore** — *Build → Firestore Database → Create database* (production mode, a European region).
Open the **Rules** tab, replace everything with the contents of `firestore.rules`, press **Publish**.

**5. Create yourself as the first admin** (the app can't do this for you, on purpose). In Firestore → *Start collection*:
- collection `allowed`, document ID = your number as `+354` + 7 digits (e.g. `+354XXXXXXX`), one field `ok` = `true` (the console wants at least one field);
- collection `admins`, same document ID, one field `admin` = `true`.

**6. Deploy** — upload the files above to GitHub, enable Pages, set the custom domain and DNS CNAME exactly as before
(`bilstjorar.hreyfill.is` → `<your-github-name>.github.io`), tick *Enforce HTTPS*.

**7. Load the drivers** — open the site, sign in with your number (you get an SMS), open the **Umsjón** tab →
*Velja skrá og flytja inn* → pick `PRIVATE-import/drivers-import.json` → confirm. 368 drivers + 51 codes are loaded
and every driver can now sign in with his own phone number.

## Check it works (5 minutes)
1. Open the site logged out → *View page source*: you must see **no names or phone numbers**.
2. Type a number that is not a driver → "ekki skráð", and **no SMS is sent**.
3. Sign in as a normal driver → no Breyta/Eyða buttons, no Umsjón tab.
4. On a real **iPhone**: Safari → Add to Home Screen → open the icon → sign in. (Phone sign-in uses an invisible
   reCAPTCHA; I could not test the installed-app mode on an iPhone from here, so please try it.)
5. In Umsjón delete a test driver → he loses access immediately.
6. **Rules Playground** (Firestore → Rules tab → *Rules playground*): a *get* on `/phonebook/main` with no
   authentication must be **denied**; a *get* on `/allowed/+3541111111` unauthenticated must be **allowed**.

## Running costs (Iceland SMS rate $0.06 per message; first 10 SMS per day are free)
- Everyone signing in once ≈ 368 × $0.06 ≈ **$22**. Rollout costs that once.
- A login lasts **90 days** (`SESSION_DAYS` in `index.html`), then a new code is needed ≈ **$7/month** on average.
  Set it to 30 for ≈ $22/month or 180 for ≈ $4/month.
- Firestore: each app open is ~2 reads; far below the 50,000 free reads/day.

## Day-to-day
- Add / edit / remove a driver: **Umsjón** (add) or search the driver → **Breyta / Eyða** (admins only). Removal cuts access at once.
- Make another admin: add their number to `admins` in the Firebase console (not possible from the app).
- New spreadsheet: send it to me and I'll produce a new `drivers-import.json`; importing replaces the list, and drivers
  not in it lose access.

## Honest limits
- Anyone can test whether a *specific* number is a driver (this is what stops SMS being sent to strangers). They cannot
  list the drivers or see any details.
- The 90-day re-login is enforced by the app, not by the server. Removing a driver is enforced by the server.
- The station number is no longer part of login (the SMS code replaces it). Tell me if you want it as an extra step.
- Data does not work offline (nothing is stored on the phone, on purpose); the page shell still opens.
- The security rules were reviewed by hand and the app was tested against a simulated Firebase, but the rules were not
  run in Google's emulator (blocked in my environment) — hence test 6 above.
