Lead Capture and Follow-Up Automation

A two-part automation built in Make.com that captures every website lead, replies to it instantly, notifies the business owner, and sends a reminder when it is time to follow up. No lead gets forgotten.

Built by Zayan, VA and Make.com Automation Portfolio: zayan-assist.is-a.dev

Demo
Scenario 1: Capture and reply	Scenario 2: Follow-up reminder
Scenario 1	Scenario 2

Video walkthrough: Watch the explanation

The problem

Small businesses lose leads because replies are slow and follow-ups are forgotten. A contact form message sits in an inbox, nobody tracks who was contacted, and the lead goes cold.

The solution

Two connected scenarios share one Supabase table:

Scenario 1 (leadfirst) runs the moment a form is submitted. It saves the lead, sends the customer a thank-you email, alerts the owner, and schedules a follow-up date two days out.
Scenario 2 (leadsecond) runs on a schedule. It finds every lead whose follow-up date has arrived, reminds the owner, and marks the lead as done.
How it works
Scenario 2: leadsecond (scheduled)
Scenario 1: leadfirst (instant)
yes
yes
shared table
Website form
Webhook
Save lead to Supabasestatus: New
Email valid?
Send thank-you emailto the lead
Set status: repliedfollow-up in 2 days
Notify ownerby email
Search leadsreplied and due datereached
Lead found?
Email ownerfollow-up reminder
Set status: followup_sent
Scenario 1: leadfirst.json
Webhook receives the form data (name, email, phone, message, submitted_at).
Supabase saves the lead in the leads-flow table with status New.
Gmail sends the lead a thank-you email (only if the email address contains @).
Supabase API call updates the lead to status replied and sets followup_due_at to two days from now.
Gmail emails the business owner the full lead details.
Scenario 2: leadsecond.json
Supabase search finds up to 10 leads with status replied whose followup_due_at is today or earlier.
Gmail emails the owner a reminder with the lead's name and email.
Supabase API call updates the lead to status followup_sent, so it is never reminded twice.
Lead status flow
New  →  replied  →  followup_sent
Tech stack
Tool	Purpose
Make.com	Workflow automation
Supabase	Database
Gmail	Customer replies and owner notifications
Webhooks	Receiving form submissions
Repository contents
.
├── leadfirst.json     # Scenario 1: capture, reply, notify
├── leadsecond.json    # Scenario 2: follow-up reminder
├── leadfirst.png      # Screenshot of scenario 1
├── leadsecond.png     # Screenshot of scenario 2
└── README.md
Setup
1. Create the Supabase table

Create a table named leads-flow with these columns:

Column	Type
id	primary key
created_at	text
name	text
email	text
phone	text
message	text
status	text
followup_due_at	text
2. Import the blueprints
In Make, create a new scenario.
Click the ... menu at the bottom, then Import Blueprint.
Select leadfirst.json.
Repeat in a second scenario with leadsecond.json.
3. Reconnect your accounts

Blueprints do not contain credentials. After importing, open each module and:

Connect your Supabase and Gmail accounts
Replace YOUR_NOTIFICATION_EMAIL with the address that should receive alerts
Replace YOUR_NAME in the thank-you email signature
4. Create the webhook

In scenario 1, open the Webhook module, click Add, and copy the URL. Point your website's contact form at this URL.

5. Schedule scenario 2

Set scenario 2 to run on a schedule, for example once a day in the morning.

Usage

Send a POST request to your webhook URL to test:

bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Ali Khan",
    "email": "ali@example.com",
    "phone": "03001234567",
    "message": "I would like a quote",
    "submitted_at": "2026-11-28T10:00:00Z"
  }'

Expected result: a new row in leads-flow, a thank-you email to the lead, and an alert email to the owner. Two days later, scenario 2 sends the follow-up reminder.

Security notes
Credentials are not stored in the blueprints. Connection IDs, webhook IDs and email addresses were removed before publishing.
Keep your webhook URL private. Anyone with it can create leads.
Never commit API keys or the Supabase service role key to this repo.
Possible improvements
Move the email check so leads without an email address still get saved, scheduled and sent to the owner
Use HTML line breaks (<br>) in the reminder email so it formats cleanly
Add a second follow-up after 5 or 7 days
Add a Google Sheet or Slack alert as another notification channel
Add a secret token check on the webhook
Author

Zayan, VA and Make.com Automation Portfolio: zayan-assist.is-a.dev GitHub: @zayan123ahm
