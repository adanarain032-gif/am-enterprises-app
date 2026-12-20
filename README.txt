AM ENTERPRISES GODOWN MANAGEMENT APP — MOBILE DEPLOYMENT GUIDE

FILES
- index.html: Web app (Firebase Authentication + Firestore)
- firestore.rules: Firestore security rules

IMPORTANT STATUS
This is the first deployable working build, not a fully audited enterprise release. Test with sample records before entering real business data. The app is designed for owner/manager data entry. Salesman self-service login screens and strict per-salesman filtering are not yet enabled in this first build. Do not create salesman logins yet.

FIREBASE SETUP
1. Firebase Console > Authentication > Sign-in method > Email/Password: enable.
2. Authentication > Users > Add user: create the owner's email/password.
3. Firestore Database > Rules: paste firestore.rules and Publish.
4. Firestore Database > Data: create collection users.
5. Add document with Document ID exactly equal to the owner's Firebase Authentication UID.
6. Add fields:
   email (string) = owner's login email
   role (string) = owner
   name (string) = Owner
7. Create the manager's Firebase Authentication user. Add users document with document ID equal to manager UID and fields email, role=manager, name.
8. Add initial salesman records through the app's Salesmen tab (Qayoom, Sunil, Mumtaz).

PUBLISH WITH GITHUB PAGES (mobile-friendly)
1. Open your GitHub repository am-enterprises-app.
2. Add file > Upload files. Upload index.html and firestore.rules (README.txt optional).
3. Commit changes.
4. Repository Settings > Pages.
5. Under Build and deployment choose Deploy from a branch.
6. Branch: main; folder: /(root); Save.
7. Wait for GitHub Pages to publish. The website address will look like:
   https://YOUR-GITHUB-USERNAME.github.io/am-enterprises-app/

FIREBASE AUTHORIZED DOMAIN
Firebase Console > Authentication > Settings > Authorized domains > Add domain.
Add only the hostname, e.g. YOUR-GITHUB-USERNAME.github.io (no https and no path).

SCHEME LOGIC
Scheme Outer per CTN is configured in Scheme Settings. Scheme earned = floor(sale Outer * schemeOuterPerCtn / 50).
Examples: SKTX 5 per CTN => 10 sold Outer earns 1 scheme Outer; LM20 2.5 per CTN => 20 sold Outer earns 1 scheme Outer. Fractional scheme Outer is discarded per each sale entry; it is not carried forward.

BUSINESS LOGIC IN THIS BUILD
- 1 CTN = 50 Outer; quantities entered in Outer.
- Godown receive, issue, return, sale/DSR, deposit, claim, expense, salary entries.
- Sale value = sale Outer * wholesale rate per CTN / 50; rate and scheme are snapshotted in each sale transaction.
- Deposit and claim reduce salesman market balance. Expenses/salary are stored as separate records and are not currently added to market balance.
- Stock and balances are calculated from the transaction history.

BEFORE REAL USE
- Confirm the intended treatment of scheme rewards (whether to add them as free stock to salesman, deduct from godown, or only record scheme entitlement).
- Confirm whether salesman balances should include claims as credit and whether expenses/salary need a separate salary ledger.
- Add backups/export and test all role permissions with separate test accounts.
- Never publish private customer or business records in the GitHub repository. Only app source files belong there.
