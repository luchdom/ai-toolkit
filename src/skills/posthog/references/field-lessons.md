# PostHog field lessons

Lessons from production work with PostHog that the official skills don't cover. They apply to any project.
Each project keeps its own facts, such as the project ID, event names, and test markers, in its analytics doc.

## Access and approvals

- Read a tool's input schema before you call it. Never guess argument names.
- Reads such as SQL, report reads, and replay listings are safe to run. A write changes the live project:
  an Inbox report state, a feature flag, a survey, an alert, or a setting. Ask the owner first.
- When the client pauses a write for approval, show the request to the owner and let them answer it in
  that client. An approval relayed by another agent or session doesn't replace theirs.
- Resume a paused call. Running it again creates a duplicate request, which the owner then has to decline.
- For several queries or a large result, run them in one script and return only the rows you need.

## Separate real traffic from tests and bots

- Give every internal test a marker the project can filter, such as `utm_source=test` and a test campaign,
  and send an `environment` property from each deployment. Exclude both from every metric you report.
- PostHog classifies traffic at query time from `$raw_user_agent` (`$virt_traffic_type`, `$virt_is_bot`).
  An event without it counts as `Automation`. `$user_agent` alone isn't read by the classifier.
- Right after an ad goes live, expect a short burst of one-page visits from the ad network's review and link
  preview, often from another country. Treat those as bots.
- Count people with `uniq(distinct_id)`, not events. Report counts and patterns for small samples, not
  averages. Don't publish a pattern from fewer than 3 people when events carry personal data.

## Server-side capture

When events go through your own server instead of `posthog-js`, the server must forward what the browser
SDK would have added:

| Property | Why |
| --- | --- |
| `$raw_user_agent` | Traffic class and bot filtering. Clean control characters and cap the length |
| `$session_id` | Sessions in Web Analytics. It must be a UUIDv7 that the browser keeps |
| `$current_url`, `$pathname`, `$host` | Web Analytics pages. Use fixed route paths, never private IDs or tokens |
| `$device_type` | `Mobile`, `Tablet`, or `Desktop`, the values PostHog uses. It isn't derived from a server-sent user agent |
| `utm_*`, `$referring_domain` | Campaign attribution. Keep them on every event of the session |
| `$geoip_country_code` | Only if you resolve the country yourself and disable PostHog's GeoIP |

Also set `$process_person_profile: false` when you don't need person profiles. Validate every property on
the server against an allowlist. Name each property you add in the privacy policy, in every language the
site supports.

## Campaigns and sources

- Links you send yourself, such as share links and emails, need their own `utm_source`. Without one, people
  who open them from a chat app count as direct traffic and hide your real acquisition.
- Ad clicks on Meta open inside the Instagram or Facebook in-app browser. Record that (for example from
  `Instagram` or `FBAN`/`FBAV` in the user agent) before you judge a social campaign.
- Compare channels by completed outcomes, such as signups or purchases, and their cost, not by visits.
- When a channel converts poorly, check first that the step's event fires at all in that browser. Then watch
  a few replays before you blame the audience.

## HogQL queries

- Write times as `toDateTime('YYYY-MM-DD HH:MM:SS')` in UTC and convert to the owner's time zone when you
  report.
- A taxonomy warning in the result means a name isn't in the project yet. Check the spelling, or expect it
  for a property that no event has sent so far.
- After a failed query, read `system.information_schema.columns` (`column_name`) instead of guessing.
- `session_replay_events` has per-session `start_time`, `click_count`, `keypress_count`,
  `active_milliseconds`, and `first_url`. Raw replay tables hold aggregate states that need `-Merge`
  functions. The API returns activity, not the video, so ask the owner to watch the replays that matter.
- Ingestion takes from seconds to a few minutes. Survey responses can take a few minutes to show.

## After each release

1. Open the changed flow in a real browser with the test markers, on desktop and on a phone viewport.
2. Query the new events and check names, properties, `$virt_traffic_type`, and the test markers.
3. Expect older events to keep their old shape. Note the release time so reports can split before and after.
4. Report anything you couldn't verify, such as a property that only real traffic produces.

## Other products

- **Session replay:** mask all text and inputs, block private result areas, and discard client IP when
  privacy matters. A minimum duration means short visits leave no replay.
- **Error Tracking:** send the exception type, a safe code, the stack, and the route template. Leave out
  messages, real paths, headers, and IPs.
- **Alerts:** PostHog sends log alerts to a webhook. A small relay, such as a Cloudflare Worker, can forward
  them to a chat app that PostHog doesn't support directly.
- **Feature flags:** a flag change is a production change. Ask the owner before you toggle one.
- **Surveys:** an API-type survey can receive responses that your server sends. The Surveys screen only
  counts responses after the survey's start date.

## Inbox reports

PostHog's scouts write reports with a diagnosis and a suggested fix. Treat them as leads. Read the report and
its work log, then check every claim against the data and the code, excluding tests and bots. Give the owner
a verdict for each point (real, false alarm, or already fixed), the fix, its risk, and its size. Reports can
be right about the cause and wrong about the fix, so check the suggested property names against the docs.
After the fix ships and you verify it, resolve the report with the owner's approval.
