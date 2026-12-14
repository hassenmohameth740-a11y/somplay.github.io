
SOMPLAY Player Demo
Mobile-first SOMPLAY front-end demo inspired by the supplied reference screens.
Included
Dark navy player home with SOMPLAY green accents.
All Games / My Games tabs, featured Burning Ice 40 card, provider filters and game search.
Login and Register demo panel with Ethiopia +251 phone prefix, password visibility toggle and local-only demo session.
Monthly / Daily sample Top Winners.
Home, Sports, Deposit, Games and Popular bottom navigation.
Local simulated ETB wallet with saved demo balance, test-credit top-up, game sessions, BET / WIN / ROLLBACK ledger and API tests.
Working My Games favourites saved in the browser; login state is demo-only and stored locally.
Run
Open index.html in a browser or serve this folder with a local static web server. No build step is required.
Important limitations
This is a front-end/local API demonstration only. Login and registration do not create real accounts and do not contact a server. Wallet credits are virtual and have no cash value. The Add 500 Demo ETB control only adds test credits locally. Deposits, withdrawals, real-money play, live odds and live provider games are not implemented. The featured game artwork is illustrative. A real launch requires authorized provider credentials, server-side authentication, wallet callbacks, transaction security, compliance checks and production testing.
API tests
The local API can be tested from the browser console with SOMPLAY_RUN_TESTS() after the page loads. The suite checks the local catalogue, session creation, virtual BET/WIN, duplicate transaction handling, insufficient balance and rollback behavior.