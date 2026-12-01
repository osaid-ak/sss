# Support Orbit sign-in gate (Cloudflare Worker)

Puts "Sign in with Google" in front of the calendar and keeps the shared team plan inside the worker, with two roles:

- **Member**: can view the calendar. No Access button, no lead tools.
- **Admin**: lead access (no PIN), plus a Users list under Access where they can add people as Members, remove Members and change Members' roles.
- **Super Admin** (one or more people): everything an Admin can do, and the only one who can add an Admin or change or remove another Admin. Always allowed in and always Super Admin.

How it works: the worker serves the calendar page itself and stores the shared plan in a Durable Object (one strongly consistent copy, free plan). Nothing is served until the person has signed in with Google and their email is on the allowed list. The calendar file is copied in at deploy time (`deploy.ps1`) and is never committed. Roles are checked by the server on every request. There is no third-party plan store and no public plan address.

## One-time setup

1. **Google sign-in**: in console.cloud.google.com create a project, then APIs & Services -> OAuth consent screen (choose Internal if you use Google Workspace, so only your company can sign in), then Credentials -> Create credentials -> OAuth client ID -> Web application. Under Authorized redirect URIs add `https://<worker-address>/auth/callback`. Copy the Client ID and Client secret.
2. **Cloudflare**: `npx wrangler@4 login` in this folder.
3. **Secrets**: run each command, then paste the value at the hidden prompt (the command takes only the name, never `name:value`):

   ```
   npx wrangler@4 secret put GOOGLE_CLIENT_ID
   npx wrangler@4 secret put GOOGLE_CLIENT_SECRET
   npx wrangler@4 secret put SESSION_SECRET      # a long random string
   npx wrangler@4 secret put ALLOWED_EMAILS      # comma separated: everyone who may sign in
   npx wrangler@4 secret put ADMIN_EMAILS        # comma separated: who starts as an Admin
   npx wrangler@4 secret put SUPER_ADMIN         # one or more emails, comma separated
   ```
   `PLAN_BASE` (the old plan address) is no longer used. Remove it with `npx wrangler@4 secret delete PLAN_BASE`.
4. **Deploy**: `.\deploy.ps1`. The first deploy creates the ROLES store (roles, added and removed people, activity log) and the plan store. If wrangler asks for a KV namespace id instead, run `npx wrangler@4 kv namespace create ROLES` and add the printed `id = "..."` under `[[kv_namespaces]]` in `wrangler.toml`.

## Putting the team plan in

The plan store starts empty. A browser that has no plan of its own shows "No team plan yet" instead of the starter data, so nothing can overwrite it. To start it:

1. Sign in as an Admin.
2. Click **Import plan file** on that card and choose the plan file. Export JSON no longer exists in the page; use `seed-plan.json` in this folder, a copy of the plan from 13 Nov 2026 (not committed).
3. Confirm. Everyone else's browser picks it up within about 20 seconds, and browsers that have a local copy merge it as usual.

If a browser that already has a plan connects to the empty store first, it pushes its own copy, which also starts it.

## Closing the public copy

The old page at https://osaid-ak.github.io/sss/ and the old plan address (mantledb) are public, and both are in the public git history. Once the worker has the plan:

- Replace `index.html` on GitHub Pages with the stub (`stub-index.html`, with the worker address filled in) so the old link only points to the new one.
- Ask everyone to reload, then overwrite the old mantledb plan with an empty placeholder so nothing is left there.
- The lead PIN stops mattering: the gated site ignores it.
- Making the GitHub repo private is optional once the above is done.

## Changing who is allowed or who starts as an Admin

`npx wrangler@4 secret put ALLOWED_EMAILS` (or `ADMIN_EMAILS`) with the new list, or use Users inside the calendar. It takes effect on the next request, and removed people are locked out even if already signed in. Role changes made in the app are stored separately and win over `ADMIN_EMAILS`. Sessions last 7 days, and every `.\deploy.ps1` signs everyone out (a new `BUILD_ID` is part of the cookie), so people sign in again after each deploy.

## Activity log

Admins and the Super Admin see the latest 500 sign-ins, refused sign-ins, sign-outs and user changes under Access -> Activity log. Each entry has the email, event, time, country, IP address and browser, so sign-ins from a future mobile app can be told apart. Let the team know these are recorded. Sessions are signed cookies that last 7 days; to cut someone off at once, remove them in the Users panel.

## Read API for automations

`GET /api/v1/intercom-plan?from=YYYY-MM-DD&days=N` returns, per shift day, the people a lead moved between Phase 1 and VIP in the calendar. It uses an API key instead of a Google sign-in: `npx wrangler@4 secret put API_KEYS` with `label:key` pairs (`intercom:<64 random hex characters>`, several separated by commas; remove a pair to revoke it). Send `Authorization: Bearer <key>`. Read only, never cached; a refused call is logged once every 10 minutes. The full contract, the Python module and the rollout plan are in `../handoff/intercom/README.md`.

## Commands that change the calendar (Slack)

`POST /api/v1/calendar/command` (preview by default, `dryRun: false` plus a `commandId` to apply) and `POST /api/v1/calendar/undo`. They use a separate secret, `WRITE_KEYS` (`npx wrangler@4 secret put WRITE_KEYS`, `slack:<64 random hex characters>`; remove an entry to revoke it), and the asker's email in `actor.email`, who must be on the allowed list and an Admin or the Super Admin. A read key cannot write and a write key cannot read. Details, the operations and the Slack brief are in `../handoff/slack-calendar/README.md`. Nothing here ever writes to the Google Sheet.

## Limits

- Admin and Member are enforced by the server for the user list and role changes. Inside the calendar, lead tools follow the role, but a Member's browser can still send schedule edits to the shared plan, because Members must be able to sync it.
- The shared plan is one document, last write wins, as before: browsers merge on their side. The server only checks that a write is a plan and is under 1.9 MB.
- The Google Sheet is read straight from each person's browser, so its own sharing settings apply.

## Checks

`node test.mjs` runs the sign-in, role and plan-store logic offline (mocked Google, an in-memory plan store).

## Who is viewing

`POST /api/presence` (signed in, body `{tab, state}`) is the page's heartbeat for the avatar strip in the header. The worker keeps it in memory in the Durable Object only (no storage, no log) and returns `{people: [{name, email, state}]}`; entries expire after 150 seconds; the page posts every 30 seconds while active and every 60 while idle or hidden, to keep inside the free plan's daily limits (see AGENTS.md, Cost). The allowed list and roles read from KV are kept in memory for 30 seconds (`KV_CACHE_MS` overrides it).
