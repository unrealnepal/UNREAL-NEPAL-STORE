UNREAL NEPAL STORE update
- Visible website branding updated to UNREAL NEPAL STORE.
- Admin password default changed to SADIYA (an ADMIN_PASSWORD environment variable can override it).
- Community contact links updated to WhatsApp at +977 9707697980.
- Buy Credits prices displayed as 1 Credit = NRP 190 and Premium Pack (2 Credits) = NRP 380.
- Existing guest access, user login, account creation, admin functions, and all other application features are retained.

## UNREAL NEPAL STORE — Elite UI and account separation update
- Added animated black-and-gold login experience with ambient glow, moving grid/particles, logo pulse, and button/input micro-interactions.
- Admin signs in through the same login form using the configured admin username and server-side ADMIN_PASSWORD; admin sessions route to the protected Admin Dashboard.
- Normal users route to the User Dashboard. Admin panel navigation/embed was removed from the user dashboard.
- New user signup credit bonus is now 0. Existing balances are not changed.
- Removed the Home dashboard Buy Credits banner. Buy Credits is available only in the Credits tab.
- Credits tab now lists only 1 Credit = NRP 120 and 2 Credits = NRP 200; Premium Pack and old prices were removed.
- Added black-and-gold visual refresh and motion polish to both user and admin dashboards while retaining their existing feature sections.
- Admin password is not hard-coded. Configure ADMIN_PASSWORD in the hosting environment; ADMIN_USERNAME defaults to admin@faiz.com.


## Password-only admin login
- The dedicated `/admin-panel` login accepts only the admin password.
- The server validates it against the Railway `ADMIN_PASSWORD` variable.
- No admin username is needed on the admin login screen.
