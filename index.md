---
layout: default
---

# Privacy Policy for Magpie

**Effective 29 July 2026.**

Magpie is provided by Torus LLC ("Torus", "we", "us"). Magpie records what you say, turns it
into individual tasks, and ranks those tasks into a day's plan. Doing that requires sending
your words off your device.

This policy states what information Magpie collects, what leaves your device and who
receives it, how long it is kept, and how you can review or delete it. It covers the Magpie
iOS application and the Magpie web application, and nothing else.

Privacy enquiries: **torusllcbiz@gmail.com**

## 1. Terms used in this policy

**Capture.** One recording, or one block of typed text, that you submit to be turned into
tasks — together with its transcript and the list of tasks proposed from it.

**Task.** A single thing to do, held under a title in your own wording.

**Project.** A grouping of related tasks.

**Plan.** The ranked, time-budgeted list of tasks Magpie produces for a chosen day.

**AI processing.** The three operations that require an outside provider: converting a
recording to text, extracting tasks from that text, and ranking tasks into a plan.

## 2. Information we collect

### 2.1 Account information

Magpie offers two sign-in methods and uses no passwords.

**Email.** You enter an email address, Magpie emails a six-digit code, and you enter the
code. We hold the address and the dates and times of your sign-ins.

**Sign in with Apple** (iPhone only). Apple confirms your identity and returns a signed
token and an email address. Magpie does not request your name. If you select **Hide My
Email**, Apple supplies a forwarding address ending `@privaterelay.appleid.com`; that relay
address is the only address we hold, and your real address remains with Apple.

Our authentication provider additionally maintains its own session and audit records, which
include the IP address and browser or device user-agent of each sign-in. Magpie's
application code does not read those records; they are a function of the authentication
service.

If you use Sign in with Apple, we also store one token issued by Apple whose sole purpose is
to instruct Apple to revoke the connection when you delete your account. That token cannot
read information, cannot authenticate anyone, and cannot be used without a signing key held
on our server and never transmitted to your device. It is used once, at deletion, and is
deleted with the rest of your data. Signing in with Apple on more than one device may
produce one such token per device; all are deleted together.

Alongside it we keep a count of the times Magpie has requested such a token from Apple —
your account identifier and a timestamp, nothing further. Its purpose is rate limiting, and
it is deleted with the rest of your data.

### 2.2 Captures

For each capture we store the storage path of the audio file (if you recorded rather than
typed), the transcript, the list of tasks the model proposed before you edited it, and an
identifier for the version of the instructions that produced that list.

### 2.3 Tasks, projects and plans

**Tasks.** Title, your original wording of the title, notes, status, your time estimate,
energy and urgency labels, any hard deadline, the number of times you have deferred the
task, the project and the capture it came from, and the date you completed it.

**Projects.** Title, description, status, target date, and the date work last moved into it.

**Plans.** For each day: the date, the capacity you selected, the written rationale returned
for the day, the ranked tasks, the action you took on each, and any callouts raised about a
task.

### 2.4 Settings

Three preferences: whether Magpie may offer to break a large task into steps, whether Magpie
may split a large task into steps on its own, and whether you have consented to AI
processing. The consent preference is stored as the date and time you
gave consent — the moment your account was created, or a later moment if you withdrew consent
and then gave it again — or as no value at all if you have withdrawn it.

### 2.5 Service logs

We log each AI processing call: which operation ran, the provider and model used, the
instruction version, token counts, duration, cost, and whether it succeeded. The purpose is
cost and reliability monitoring.

These logs contain no task text, with one exception. When a call fails, the provider's error
response is logged with it, truncated to the first 300 characters. Providers commonly quote
part of the request back in an error response, so this field can contain a fragment of a
transcript, or of the tasks proposed from it.

### 2.6 Information held on your device

Magpie stores your sign-in session on your device. While a recording is being uploaded, it
also stores the audio file and a reference to the capture it belongs to; that file is
deleted from the device once the resulting tasks are returned. Signing out clears the
session.

### 2.7 Information we do not collect

Magpie contains no advertising network, no analytics software development kit and no crash
reporting service. None is installed, so no usage telemetry exists to be collected or
disclosed. We do not collect precise location, contacts, photos, health data, or any
identifier used for advertising or tracking.

Magpie does not track you across other websites or applications, and no other party collects
information about your activity across other websites or applications through Magpie. Because
Magpie collects no such information, browser Do Not Track and Global Privacy Control signals
have nothing in Magpie to act upon; we honour them by not collecting the information in the
first place.

## 3. How we use information

We use the information described above only to:

- operate the features you invoke — transcribing a capture, extracting tasks from it, and
  producing a plan for a day;
- store your tasks, projects and plans so they are available when you return;
- deliver sign-in codes and maintain your session;
- monitor the cost and reliability of AI processing; and
- respond to enquiries you send us.

We do not use your information to build advertising profiles, and we do not use your
captures, tasks or plans to train any model of our own. We hold no model of our own.

## 4. Disclosure to service providers

Four companies other than Torus process your information, and only these four.

| Provider | Information received | Purpose |
|---|---|---|
| **Groq, Inc.** | Recordings, transcripts, task titles and the labels listed in section 4.1 | Speech-to-text; extraction of tasks; ranking of tasks into a plan |
| **Supabase, Inc.** | All information Magpie stores: email address, recordings, transcripts, tasks, projects, plans, settings and logs | Database, file storage and authentication |
| **Brevo (Sendinblue SAS)** | Email address only | Delivery of six-digit sign-in codes |
| **Apple, Inc.** | Confirmation that you signed in to Magpie, and later that you deleted your account, if you use Sign in with Apple | Passwordless identity verification, and revocation of that connection on deletion |

We do not sell your personal information, we do not rent it, and we do not share it with any
party outside this table. We do not disclose it for cross-context behavioural advertising.
We may disclose information where we are legally required to do so.

### 4.1 What is sent to Groq, and when

**Transcription.** When you record, the audio file is first uploaded to private storage
under a folder named with your account identifier, readable only by your account. The audio
file is then sent in full to Groq's speech-to-text endpoint, using the model
`whisper-large-v3-turbo`. Only the file itself and the identifier of the capture it belongs
to accompany it — no name, no email address, no location. Magpie does not declare a language, as an
incorrect guess would corrupt the transcript.

**Task extraction.** The transcript is sent to Groq's `openai/gpt-oss-120b` model, together
with the titles of your active projects and the current date, so that a task can be filed
under a project you already have. What is returned is a proposed list of tasks, which you
review and may edit before any task is saved.

Typing a capture instead of recording it omits the two steps above that involve audio. Task
extraction is identical.

**Planning a day.** When you request a plan, Magpie sends Groq, for up to 200 of your open
tasks: the task title, your time estimate, the energy and urgency labels, any hard deadline,
the number of times you have deferred it, whether it appears to be a project rather than a
task, the title of the project it belongs to, and how long that project has been untouched.
It also sends counts of the tasks you planned, completed, deferred and dropped over the
preceding 14 days, and the capacity you selected for the day.

### 4.2 What is never sent to Groq

- **Task notes.** Only titles and the labels listed in section 4.1 are sent to the planner.
- **Recordings, for any purpose other than transcription.** Audio is sent to the
  speech-to-text endpoint and nowhere else.
- **Your email address.** It is sent to the authentication service, and to Brevo so that a
  sign-in code can reach you. If you use Sign in with Apple it is not sent to Brevo either.
- **Your internal identifiers.** Tasks are relabelled `t1`, `t2`, `t3` before being sent,
  and Magpie maps them back afterwards.

### 4.3 Groq's retention of what it receives

Groq's published position is that it does not retain inference requests by default, and that
it may temporarily log inputs and outputs while investigating suspected abuse, retaining
those logs for up to 30 days. That is Groq's policy rather than ours and is subject to change
by Groq; it is published at <https://console.groq.com/docs/your-data>.

### 4.4 Brevo and Apple

Brevo receives your email address and the sign-in code addressed to you, and nothing else —
no recording, no transcript, no task.
Brevo is established in France and processes that address in the European Union.

Apple's role runs in the opposite direction from the other providers: it receives nothing
that Magpie holds. It verifies your identity and returns an email address. Apple learns that
you have a Magpie account, which it would learn from the App Store in any event. The only
information passing the other way is at the end of the relationship: deleting your account
sends Apple an instruction to revoke the connection, and that instruction contains nothing
but a token Apple itself issued. If you do not use Sign in with Apple, Apple is not involved.

## 5. Consent, and withdrawing it

Two permissions are required, and each may be withdrawn independently.

**Microphone access.** iOS requests this before Magpie can record, and states the purpose:
*"Magpie records your voice so it can turn what you say into tasks. Audio is uploaded for
transcription and nothing else."* You may revoke it in iOS Settings at any time. Without it,
Magpie presents a text field in place of a record button.

**AI processing.** The sign-in screen carries a checkbox, above both sign-in buttons, reading
"Send what I record, and the tasks Magpie makes from it, to an outside AI provider, so they can
be turned into a list." Beside it is a link to this policy, which names that provider in
section 4. The box is empty when the screen opens, and ticking it is optional — you can create
an account either way, and Magpie works either way.

If you sign in without ticking it, nothing is sent to an AI provider. The first time you press
the record button, Magpie asks you then, naming Groq at that point. Nothing leaves your device
until you have agreed at one of those two moments.

You may withdraw your agreement at any time in Magpie's settings, under "Send my words to the
AI". If you withdraw it and later press the record button, Magpie asks you again rather than
switching it back on for you.

With consent withdrawn, nothing is sent to Groq: recording is disabled, captures are not
processed, and plans are not generated. Magpie remains functional — you add and edit tasks
by hand and work from your Inbox, which lists every open task and can be searched and
filtered. Every AI feature in Magpie has a manual equivalent, by design.

Withdrawing either permission does not delete information already sent. Section 7 covers
deletion.

## 6. Retention

Your captures, tasks, projects and plans are retained until you delete them. Nothing expires
automatically and nothing is deleted on a schedule. Historical records are what allow Magpie
to show you that a task has been deferred repeatedly over a long period, which is a feature
of the product.

Audio recordings are retained on the same basis. Transcription does not consume the file; it
remains in storage until you delete the capture or your account.

Service logs (section 2.5) are retained for the life of the account and are deleted with it.

## 7. Deletion, and your choices

**A task or a project.** Open it and delete it. It is removed from the database immediately.
Deleting a project does not delete its tasks; those tasks become unfiled.

**A capture.** The review screen that opens after you submit a capture carries a **Delete
and start over** button, available whether the capture succeeded or not. It removes the
recording, the transcript and the proposed tasks permanently. That screen closes once you add
the tasks and does not reopen, so a capture you have already filed is deleted when your
account is deleted rather than on its own. Tasks you added from a capture are unaffected
either way; they are yours independently of the capture.

**Your entire account.** Settings → **Delete account** → **Delete everything**. This deletes
your account and everything attached to it: every capture, recording, transcript, task,
project, plan, setting and log entry, together with the account record itself. It takes
effect immediately and cannot be reversed. No email to us is required and there is no
waiting period.

If you used Sign in with Apple, deleting your account also instructs Apple to revoke the
connection, so that Magpie no longer appears under iOS Settings → your name → Sign in with
Apple. Apple does not return a confirmation, so if you wish to be certain, that same iOS
screen allows you to check and remove it yourself.

Two things are outside its reach. Deletion does not reach Groq's abuse-investigation logs,
should a request of yours have been captured in one; those expire on Groq's own 30-day
schedule (section 4.3). Nor does it reach the sign-in records held by the authentication
service itself (section 2.1) — the timestamps, IP addresses and browser or device
descriptions of sign-in attempts — which are retained on that service's own schedule. Those
records contain nothing you recorded, typed or planned.

## 8. Security

All traffic between the application and our servers uses HTTPS. Provider API keys are held
on the server and are not included in the application you download. The audio storage bucket
is private and readable only by the account that owns the folder within it. Every database
table is subject to a row-level access rule, written in the same database migration that
created the table, so that no table can be read without one. The tables holding records you
create tie each row to the account that owns it, so that one account cannot read another's
rows even by querying the database directly. The two tables described in section 2.1 that
record Apple sign-in linking are stricter still: they carry an access rule that permits no
reading at all from the application, and are reachable only by our servers.

No security measure is absolute. If you identify a vulnerability, please report it to
torusllcbiz@gmail.com, which is the fastest route to us.

## 9. Where information is held

Magpie's database and file storage are hosted by Supabase in central Canada (the
`ca-central-1` region). Groq processes requests in the United States. Brevo processes email
addresses in the European Union. If you use Magpie from outside those regions, your
information is transferred to and processed in them.

## 10. Children

Magpie is not directed to children and is not designed for them. We do not knowingly collect
information from anyone under 13. If you believe a child has created an account, email
torusllcbiz@gmail.com and we will delete it.

## 11. Your rights

Depending on where you live, you may have the right to access the personal information we
hold about you, to correct it, to obtain a copy of it, to have it deleted, and not to be
discriminated against for exercising any of those rights.

Magpie provides most of that within the application. Everything you create — your captures,
tasks, projects and plans — is visible on the screen it belongs to, editable there and
deletable there, except a capture you have already filed, which section 7 explains. Section 7
describes deletion of your account in full.

Two kinds of record are not shown on any screen: the AI processing logs described in section
2.5, and the Apple sign-in linking records described in section 2.1. For a copy of either, for
an export in a particular format, or for a question about the contents of a specific record,
email torusllcbiz@gmail.com and you will receive a response within 30 days.

## 12. Changes to this policy

If what Magpie sends, or who receives it, changes, this page is updated before the change
takes effect and the effective date above is revised. Material changes — a new provider, or a
new category of information leaving your device — will be announced in the application before
they take effect rather than published quietly here.

## 13. Contact

Torus LLC
torusllcbiz@gmail.com
