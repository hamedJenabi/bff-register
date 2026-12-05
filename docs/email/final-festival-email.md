# Final festival email

Use the existing SendGrid dynamic template `d-faecb94e7a544674883c69bc2421b9ec`.

## Subject

Your Blues Fever weekend is almost here!

## Preview text

Open your personal festival app and check your booking before you arrive.

## HTML

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Your Blues Fever weekend is almost here!</title>
</head>
<body style="margin:0; background:#fff; color:#222; font-family:Arial,sans-serif; font-size:16px; line-height:1.55;">
  <div style="max-width:600px; margin:0 auto; padding:24px;">
    <p>Hey there {{firstname}},</p>
    <p>Are you ready to blues with us? Blues Fever is right around the corner, and we can’t wait to see you in Vienna!</p>

    <h2 style="margin:24px 0 8px; font-size:22px;">Important info</h2>
    <p>Open your personal link and tap “Open my weekend” to see your booked classes, your festival pass, and the full schedule of classes, talks, and parties.</p>
    <p><a href="{{appAccessUrl}}" style="display:inline-block; padding:12px 18px; border-radius:6px; background:#174480; color:#fff; font-weight:bold; text-decoration:none;">Open my festival app</a></p>
    <p>Keep this email handy for the festival. Your personal links are just for you, so please keep them to yourself. You can also add the app to your phone’s home screen.</p>

    {{#if regi2026link}}
    <p>If you haven’t registered for your classes or competitions yet, please <a href="{{regi2026link}}" style="color:#174480; font-weight:bold;">click here</a>.</p>
    {{/if}}

    <p>You can also find the latest <a href="https://www.bluesfever.eu/schedule-venue/" style="color:#174480;">schedule and venue details</a> on our website.</p>
    <p><a href="https://www.bluesfever.eu/booklet-2026/" style="color:#174480;">Read the Blues Fever 2026 festival booklet</a>.</p>

    <h2 style="margin:24px 0 8px; font-size:22px;">Your booking</h2>
    <p><strong>Ticket</strong> {{ticket}}{{#if level}} · {{level}}{{/if}}</p>

    <h3 style="margin:18px 0 6px; font-size:18px;">Classes</h3>
    {{#if classes}}
    <table style="width:100%; border-collapse:collapse; font-size:15px; line-height:1.4;">
      <thead>
        <tr style="background:#edf3fa;">
          <th scope="col" style="width:55%; padding:8px; text-align:left;">Class</th>
          <th scope="col" style="padding:8px; text-align:left;">Time and room</th>
        </tr>
      </thead>
      <tbody>
        {{#each classes}}
        <tr>
          <td style="padding:8px; border-bottom:1px solid #dce3eb; vertical-align:top;">
            <strong>{{title}}</strong>
            {{#if teachers}}<div style="color:#454b52;">{{teachers}}</div>{{/if}}
          </td>
          <td style="padding:8px; border-bottom:1px solid #dce3eb; vertical-align:top;">
            {{#if day}}<div>{{day}}{{#if start}}, {{start}}{{#if end}}–{{end}}{{/if}}{{/if}}</div>{{/if}}
            {{#if room}}<div>{{room}}</div>{{/if}}
            {{#if role}}<div>Role: {{role}}</div>{{/if}}
          </td>
        </tr>
        {{/each}}
      </tbody>
    </table>
    {{else}}
    <p>No classes booked.</p>
    {{/if}}

    <h3 style="margin:18px 0 6px; font-size:18px;">Competitions</h3>
    {{#if competitions}}
    <p>Competition divisions: {{competitions}}
      {{#if open_mixnmatch_role}}<br>Open Mix &amp; Match role: {{open_mixnmatch_role}}{{/if}}
      {{#if newcomers_mixnmatch_role}}<br>Newcomers Mix &amp; Match role: {{newcomers_mixnmatch_role}}{{/if}}
      {{#if strictly_role}}<br>Strictly role: {{strictly_role}}{{/if}}
    </p>
    {{else}}
    <p>No competitions booked.</p>
    {{/if}}

    {{#if lunch}}<p><strong>Lunch</strong> {{lunch}}</p>{{/if}}
    {{#if tshirt}}<p><strong>T-shirt</strong> {{tshirt}}</p>{{/if}}

    <p>If you have questions about your booking or need help opening the app, write to us at <a href="mailto:registration@bluesfever.eu" style="color:#174480;">registration@bluesfever.eu</a>.</p>
    <p>See you on the dance floor in Vienna!</p>
    <p>Dance on,<br>Your BFFs</p>
  </div>
</body>
</html>
```

## Plain text

```text
Hey there {{{firstname}}},

Are you ready to blues with us? Blues Fever is right around the corner, and we can’t wait to see you in Vienna!

IMPORTANT INFO

Open your personal link and tap “Open my weekend” to see your booked classes, your festival pass, and the full schedule of classes, talks, and parties.

Open my festival app
{{{appAccessUrl}}}

Keep this email handy for the festival. Your personal links are just for you, so please keep them to yourself. You can also add the app to your phone’s home screen.

{{#if regi2026link}}
If you haven’t registered for your classes or competitions yet, please click here:
{{{regi2026link}}}

{{/if}}
You can also find the latest schedule and venue details on our website.
https://www.bluesfever.eu/schedule-venue/

Read the Blues Fever 2026 festival booklet.
https://www.bluesfever.eu/booklet-2026/

YOUR BOOKING

Ticket: {{{ticket}}}{{#if level}} · {{{level}}}{{/if}}

CLASSES
{{#if classes}}{{#each classes}}• {{{title}}}{{#if day}}
  {{{day}}}{{#if start}}, {{{start}}}{{#if end}}–{{{end}}}{{/if}}{{/if}}{{/if}}{{#if room}} · {{{room}}}{{/if}}{{#if role}} · {{{role}}}{{/if}}{{#if teachers}}
  Teachers: {{{teachers}}}{{/if}}

{{/each}}{{else}}No classes booked.

{{/if}}COMPETITIONS
{{#if competitions}}Divisions: {{{competitions}}}{{#if open_mixnmatch_role}}
  Open Mix & Match: {{{open_mixnmatch_role}}}{{/if}}{{#if newcomers_mixnmatch_role}}
  Newcomers Mix & Match: {{{newcomers_mixnmatch_role}}}{{/if}}{{#if strictly_role}}
  Strictly: {{{strictly_role}}}{{/if}}{{else}}No competitions booked.{{/if}}{{#if lunch}}
Lunch: {{{lunch}}}{{/if}}{{#if tshirt}}
T-shirt: {{{tshirt}}}{{/if}}

If you have questions about your booking or need help opening the app, write to us at registration@bluesfever.eu.

See you on the dance floor in Vienna!

Dance on,
Your BFFs
```

## Before sending

Deploy the backend and activate this version of the final email template. Verify the attendee access and final email migrations and the app link origin, signing secret, and expiry. The signed registration links use `REG2026_ORIGIN` and `REG2026_SIGNING_SECRET`. Live sending requires a configured SendGrid API key.

Select the checkbox for an organizer-controlled registration and use **Send final email to selected confirmed participants** next to the bulk send button. Check that the app link opens the correct booking and keeps its `#token=…` fragment. If the registration link is present, check that it opens the same person’s `/reg2026` registration. The backend disables SendGrid click tracking for both links.

Use **Send Email to All confirmed** for the bulk send. Each new send includes attendees in the chosen audience who previously received the final email. If the dashboard reports a shared registration-link identity, correct the duplicate and retry that registration. Review uncertain attempts in SendGrid activity before trying again.
