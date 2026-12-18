# TECoW Supabase setup

## Metrics
- Unique visitors: random first-party browser ID, deduplicated in the database. This is a unique-browser estimate, not a verified unique-human count; clearing storage or changing devices can create another ID.
- Form visits: one per browser ID when the registration section enters view. CTA clicks are stored separately.
- Confirmed registrations: only valid, signed Tally `FORM_RESPONSE` webhooks are counted.

## 1. Create Supabase project
Create a project at https://supabase.com. Copy the Project URL and publishable (or legacy anon) key from Project Settings → API. Replace `YOUR_SUPABASE_PROJECT_URL` and `YOUR_SUPABASE_PUBLISHABLE_KEY` in `index.html`. Never put the service-role key in the website.

## 2. Database
Run `supabase/schema.sql` in Supabase → SQL Editor.

## 3. Deploy Edge Functions
Install Supabase CLI, log in, then run from this project directory:
```bash
supabase link --project-ref YOUR_PROJECT_REF
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=YOUR_SERVICE_ROLE_KEY
supabase functions deploy track --no-verify-jwt
supabase functions deploy tally-webhook --no-verify-jwt
```
Keep the service-role key only in Supabase secrets.

## 4. Connect Tally webhook
In the published Tally form open Integrations → Webhooks → Connect. Endpoint:
`https://YOUR_PROJECT_REF.supabase.co/functions/v1/tally-webhook`
Enable its signing secret. In Supabase → Edge Functions → Secrets add `TALLY_SIGNING_SECRET` with that exact value and `TALLY_FORM_ID` with the Tally form ID. Submit a test entry and confirm a row appears in `tecow_registrations`. The form remains embedded on the TECoW page. Tally webhooks are available on its free plan.

## 5. Publish and test
Upload `index.html`, `assets/`, and `supabase/` to GitHub Pages. Visit once, reload (visitor total should remain unchanged), scroll to the form (form visit recorded once), and submit Tally (registration total increases after webhook delivery). Totals refresh every 60 seconds.

The registration count begins when the webhook is connected. To include earlier entries, backfill their unique Tally submission IDs. Do not manually type totals into the website.

Privacy: add a notice explaining first-party browser storage and anonymous analytics. Public visitor events can be manipulated by bots; the registration counter is protected by signed webhook verification and unique submission IDs.

Docs: https://tally.so/help/webhooks · https://supabase.com/docs/guides/functions · https://supabase.com/docs/guides/functions/secrets
