# Turning on sign-in for Pocket OrgChem

Sign-in uses Google Firebase (free Spark plan, no billing needed). The app already has the sign-in code; it stays hidden until the Firebase settings below are added.

1. Go to https://console.firebase.google.com and create a project, for example "pocket-orgchem". Google Analytics can be left off.
2. Build > Authentication > Get started > Sign-in method:
   - Turn on **Google** and pick a support email.
   - Turn on **Email/Password**, then switch on **Email link (passwordless sign-in)**.
3. Authentication > Settings > Authorized domains > Add domain: `msmith222.github.io`
4. Build > Firestore Database > Create database. Pick a location near you and start in **production mode**.
   Then open the **Rules** tab, replace everything with the contents of `firestore.rules`, and press **Publish**.
5. Project settings (gear icon) > General > Your apps > the web icon `</>`. Register an app named "Pocket OrgChem" (no Firebase Hosting needed).
   Copy the `firebaseConfig = { ... }` block it shows. These values identify the project and are safe to share.
6. Put that block into `const FBCFG=` in index.html (or send it to Claude to add), then push. A "Save your progress across devices" card appears at the top of the path.

What is stored: each person's name, email address and lesson progress (XP, daily XP, streak, finished lessons and stars), in `users/{their id}`. Nothing else.
