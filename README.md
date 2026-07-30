# ABG ESPORTS — Official Telugu Free Fire Tournament Platform

A complete eSports tournament website — one self-contained `index.html`
(HTML + CSS + JS all inline), backed by Firebase (Auth + Firestore +
Storage). No frameworks, no build step. Just open the file.

## Files

| File                    | Purpose |
|--------------------------|---------|
| `index.html`             | The entire site — structure, styles, and app logic in one file. **Edit the `firebaseConfig` object near the top of the `<script>` block before use.** |
| `firestore.rules`         | Security rules enforcing the role model (owner/admin/player) |
| `storage.rules`           | Security rules for banner image uploads |
| `firestore.indexes.json`  | Composite indexes the app's queries need |

The only things NOT inlined are the Firebase SDK scripts themselves,
loaded from Google's CDN (`gstatic.com`) — those are Google's library
code, not part of the app, so they stay as external `<script src>` tags
same as any CDN library would in a plain HTML project.

## 1. Create a Firebase project

1. Go to the [Firebase Console](https://console.firebase.google.com) → **Add project**.
2. Add a **Web app** (`</>` icon) and copy the config object it gives you.
3. Open `index.html`, find `const firebaseConfig = { ... }` near the top
   of the big `<script>` block, and paste your values in.

## 2. Enable the services the app uses

In the Firebase Console:

- **Authentication** → Sign-in method → enable **Email/Password**.
- **Firestore Database** → Create database (start in production mode — the rules below lock it down properly).
- **Storage** → Get started (used for match banner uploads).

## 3. Deploy the security rules & indexes

Easiest with the [Firebase CLI](https://firebase.google.com/docs/cli):

```bash
npm install -g firebase-tools
firebase login
firebase init            # select Firestore + Storage, point at this folder's rules files
firebase deploy --only firestore:rules,firestore:indexes,storage
```

No CLI? Paste `firestore.rules` into **Firestore → Rules** and
`storage.rules` into **Storage → Rules** in the console manually.
Firebase will also offer composite indexes as a **clickable link in the
browser console** the first time each query runs, if you skip the
`firestore.indexes.json` file.

## 4. Create the Owner and Admin accounts

There's no self-registration for staff — accounts are provisioned by hand:

1. **Authentication → Users → Add user** — create `owner@abg.com` (or your
   preferred email) with a password. Repeat for `admin@abg.com`.
2. Copy each new user's **UID** from the Users table.
3. **Firestore → Start collection → `users`** → create one document per
   staff account, **using their UID as the document ID**, with fields:

   ```
   uid:   "<the same uid>"
   email: "owner@abg.com"
   role:  "owner"          // or "admin" for the admin account
   ```

Player accounts don't need this step — anyone who registers through the
site gets a `users/{uid}` doc with `role: "user"` created automatically.

## 5. (Optional) Seed support info

The footer and Support page read from `supportInfo/main`. It's created
automatically the first time the owner saves the **Support Contacts** form
on the dashboard — or you can create it manually in Firestore with fields
`gmail`, `telegram`, `discord`, `phone`.

## 6. Run it

Just double-click `index.html` and it opens in your browser — that's it,
one file. For the smoothest experience (some browsers restrict a few
things on `file://`), you can also serve it locally:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Swapping the background

Inside `index.html`, find `--bg-image` in the `<style>` block:

```css
--bg-image: url('your-image-url-or-local-path.jpg');
```

## How the roles work

- **Owner** (`role: "owner"`) — full control: create/edit/delete matches,
  accept/reject/remove registrations, publish results, edit support info.
- **Admin** (`role: "admin"`) — can view matches (read-only), accept/reject/
  remove registrations, and view (not publish) results.
- **Player** (`role: "user"`) — self-registers via the Player tab, browses
  matches, registers a squad per match, and sees their own status.

Firestore's `users/{uid}.role` field is the single source of truth for
permissions, and it's enforced server-side in `firestore.rules` — the UI
only reflects what the rules already allow.

## Known limitations / good next steps

- No email verification or password-reset flow (Firebase Auth supports
  both — straightforward to wire up if needed).
- Match banners are stored unprocessed; add a resize step (e.g. a Cloud
  Function) if you expect very large uploads.
- The "ongoing" view treats any upcoming match past its start time as live
  since the schema has no explicit match-end field — add one if you want
  a live countdown to end-of-match instead of a static LIVE badge.
