UNREAL NEPAL STORE — Python web application.

Users must create an account or sign in before opening the dashboard or using protected APIs. The application no longer creates anonymous website guest sessions. The existing in-app game account generator and other existing project functions remain in the source.

Credit purchase and support requests open WhatsApp at +977 9707697980. Credit packages: 1 Credit = NRP 120; 2 Credits = NRP 200. New user signup bonus is 0 credits. A successful squad launch costs 1 credit. The default squad size remains 4 bots; the existing squad-size selector remains available.

The Credits section shows credit top-ups, coupon redemption count/history, and successful squad-launch charges. Admin credit additions are recorded as top-ups in the user's ledger.

The application uses its existing JSON-file data storage. Firebase is not required. For public deployment, configure ADMIN_PASSWORD (required), ADMIN_USERNAME (defaults to admin@faiz.com), and DATA_DIR as private service environment variables and attach persistent storage. Do not commit real passwords, API secrets, or private user data to a public repository.


Admin sign-in uses the shared /login page. Set ADMIN_PASSWORD to the administrator password in the hosting service environment; do not put the password in source code. The admin username defaults to admin@faiz.com. Admin sessions are routed to /admin-panel; regular users are routed to /dashboard.
