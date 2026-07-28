---
layout: default
---

# Privacy policy for Magpie

**Effective 27 July 2026.**

Magpie records what you say, turns it into tasks, and ranks those tasks into a day. Doing
that means your voice leaves your phone. This page says exactly what leaves, who receives
it, how long it is kept, and how you get rid of it.

Magpie is run by Torus LLC. Privacy questions go to torusllcbiz@gmail.com.

## Who else is involved

Four companies other than us handle your data, and only these four.

| Who | What they receive | Why |
|---|---|---|
| **Groq** | Your recordings, your transcripts, and the titles of your tasks | Speech-to-text, and the models that turn speech into tasks and tasks into a day |
| **Supabase** | Everything Magpie stores: your email, recordings, transcripts, tasks, projects, plans | The database, the file storage and the sign-in service behind the app |
| **Brevo** | Your email address | Delivering your six-digit sign-in code |
| **Apple** | That you signed in to Magpie, and later that you deleted your account, if you use Sign in with Apple | Confirming who you are without a password, then cancelling that connection when you leave |

Brevo is the mail company that delivers the sign-in code, and it receives nothing but your
email address — no recording, no transcript, no task. Brevo is French and handles that
address in the European Union.

Apple is on the list in the opposite direction from the others: it does not receive
anything Magpie holds. It confirms who you are and passes an address back. Apple learns
that you have an account here, which it would learn anyway from the App Store. The one
thing that goes the other way is at the end — deleting your account sends Apple a signal to
cancel the connection, and that signal contains nothing but a token Apple issued itself. If
you never tap Sign in with Apple, it is not involved at all.

There are no advertising networks, no analytics SDK and no crash reporter in this app —
none is installed, so there is no usage telemetry for anyone to receive. Your data is not
sold, not rented, and not shared with anyone outside that table.

## What leaves your phone

Three things go out, in this order, each time you record a dump.

**1. The recording, to storage.** The audio file is uploaded to a private Supabase Storage
bucket under a folder named with your account ID. Only your account can read that folder;
signed-out visitors cannot reach it at all.

**2. The recording, to Groq, for transcription.** The whole audio file is sent to Groq's
speech-to-text endpoint, using the model `whisper-large-v3-turbo`. Nothing else goes with
it. Magpie does not tell the transcriber what language you speak, because guessing wrong
would mangle the dump.

**3. The transcript, to Groq, for parsing.** Your transcript is sent to Groq's
`openai/gpt-oss-120b` model, along with the titles of your active projects and today's
date, so the model can file a task under a project you already have. What comes back is a
proposed list of tasks, which you review and edit before anything is saved as a task.

Typing a dump instead of speaking it skips steps 1 and 2. Step 3 is the same.

**Planning your day sends a fourth thing.** When you ask Magpie to plan a day, it sends
Groq, for up to 200 of your open tasks: the task title, your time estimate, its energy and
urgency labels, any hard deadline, how many times you have put it off, whether it looks
like a project rather than a task, the title of the project it belongs to, and how long
that project has sat untouched. It also sends how many tasks you planned, finished,
deferred and dropped over the last 14 days, and how much capacity you said you have today.

### What is never sent

- **Task notes are never sent to the planner.** Only titles and the labels listed above.
- **Recordings are never sent to the planner.** Audio goes to the transcriber and nowhere
  else.
- **Your email address is never sent to Groq.** It goes to the sign-in service, and to Brevo
  so the code can reach your inbox — and if you sign in with Apple instead, not even to
  Brevo. Nowhere else.
- **Your internal IDs are never sent to Groq.** Tasks are relabelled `t1`, `t2`, `t3` for
  the model, and Magpie maps them back afterwards.

### What Groq does with it

Groq's published position is that it does not retain inference requests by default, and
that it may temporarily log inputs and outputs when investigating suspected abuse, keeping
those logs for up to 30 days. That is their policy, not ours, and it can change: read it
at <https://console.groq.com/docs/your-data>.

## Your permission, and taking it back

Two separate permissions, both yours to withdraw.

**The microphone.** iOS asks before Magpie can record, and the prompt says what the audio is
for: *"Magpie records your voice so it can turn what you say into tasks. Audio is uploaded
for transcription and nothing else."* You can revoke it in iOS Settings at any time.
Without it, Magpie shows a text field instead of a record button.

**Sending your words to Groq.** Before the first dump leaves your phone, Magpie asks you to
agree to that specifically, naming Groq. You can withdraw that agreement in the app's
settings. With it withdrawn, nothing goes to Groq: recording is off, dumps are not parsed,
and days are not planned. Magpie still works — you add and edit tasks by hand, and you work
from your Inbox, which lists every open task and lets you search and filter it. Every AI
feature in this app has a manual equivalent, by design.

Revoking either permission does not delete what was already sent. Use the deletion steps
below for that.

## What Magpie stores

**Your account.** There are two ways in and no password either way.

The first is email: you enter an address, Magpie emails you a six-digit code, you type it
back. The second, on iPhone only, is Sign in with Apple. Apple asks you to confirm, then
hands Magpie a signed token and your email address — nothing else. Magpie does not ask
Apple for your name, because it has nowhere to show one. If you choose **Hide My Email**,
Apple gives Magpie a forwarding address ending `@privaterelay.appleid.com`, and that
relay address is the only one Magpie ever holds; your real address stays with Apple.

Either way, the sign-in service stores the address and the times you signed in. It also
keeps its own session and audit records, which include the IP address and the device
user-agent of each sign-in. Magpie's own code never reads those; they are how the sign-in
service works.

If you sign in with Apple, Magpie also keeps one thing from Apple that is worth naming: a
token whose only purpose is to let Magpie tell Apple to cancel the connection when you
delete your account. It cannot read anything, it cannot sign anyone in, and Apple will not
act on it without a key that is kept on the server and never sent to your phone. Magpie
uses it exactly once, at deletion, and it is deleted along with everything else. If you sign
in with Apple on more than one device, there may be one of these per device, and all of them
go the same way.

Beside it, Magpie keeps a count of the times it has asked Apple for that token — your
account ID and a timestamp, nothing more. It exists so nobody can use the app to hammer
Apple, and it is deleted with everything else too.

**Your dumps.** For each dump: the path to the audio file, the transcript, the tasks the
model proposed before you edited them, and which version of the prompt produced them.

**Your tasks.** Title, your original wording of the title, notes, status, time estimate,
energy, urgency, any hard deadline, how many times you deferred it, which project and
which dump it came from, and when you finished it.

**Your projects.** Title, description, status, target date, and when work last moved into
it.

**Your plans.** For each day: the date, the capacity you chose, the model's written
rationale for the day as a whole, the ranked tasks, what you did with each one, and any
callouts the planner raised about a task.

**Your settings.** Two switches controlling whether Magpie may offer to break a large task
down, and the moment you agreed to send your words to Groq — or nothing at all there, if
you never agreed or have since withdrawn.

**A log of every AI call.** Which function ran, which provider and model, the prompt
version, token counts, how long it took, what it cost, and whether it succeeded. This
exists so the cost of running the app is visible. It holds no task text — with one
exception: when a call fails, the provider's error response is logged with it, cut to the
first 300 characters. Providers often quote the request back in an error, so that one field
can contain a fragment of a transcript.

Everything above is stored in a database hosted by Supabase in central Canada (the
`ca-central-1` region). Every table is protected by a row-level rule that ties each row to
the account that owns it, so one account cannot read another's rows even if it asks the
database directly.

**On the phone itself,** Magpie keeps your sign-in session, and — while a recording is on its
way to the server — the audio file and a note of which dump it belongs to. That file is
deleted from the phone as soon as the tasks come back. Signing out clears the session.

## How long it is kept

Your dumps, tasks, projects and plans are kept until you delete them. Nothing expires on
its own and nothing is deleted on a schedule. That is deliberate: a dump from March is how
you find out you have been putting the same thing off since March.

The audio recording is kept too. Transcription does not consume it — the file stays in
storage until you delete the dump or your account.

## Deleting your data

**A task or a project:** open it and delete it. It is gone from the database immediately.
Deleting a project does not delete its tasks; they become unfiled.

**A dump:** the review screen that opens after you dump has a "Delete this dump" button,
offered whether the dump worked or not. It removes the recording, the transcript and the
proposed tasks, for good. That screen closes once you add the tasks and does not reopen, so
a dump you have already filed goes when your account does rather than on its own. Tasks you
added from a dump stay either way — they are yours now, not the dump's.

**Your whole account:** Settings → Delete account. This deletes your account and everything
attached to it: every dump, recording, transcript, task, project, plan and log line, plus
the account record itself. It is immediate and it cannot be undone. You do not have to
email anyone and there is no waiting period.

If you signed in with Apple, deleting your account also tells Apple to cancel the
connection, so Magpie stops appearing under iOS Settings → your name → Sign in with Apple.
Apple does not send back a confirmation that it worked, so if you want to be certain, that
same screen is where you can check and remove it yourself.

Deletion removes your data from Magpie's database and storage. It does not reach into Groq's
abuse-investigation logs, if a request of yours happened to land in one; those age out on
Groq's own 30-day schedule.

## Security

Everything the app sends travels over HTTPS. The provider API keys live on the server and
are never included in the app you download. The audio bucket is private and readable only
by the account that owns the folder. Every database table is protected by a row-level rule
written in the same migration that created the table.

No system is perfect, and this one is run by an individual, not a security team. If you
find a problem, torusllcbiz@gmail.com is the fastest way to reach us.

## Children

Magpie is not directed at children and is not designed for them. We do not knowingly collect
data from anyone under 13. If you believe a child has an account, email
torusllcbiz@gmail.com and we will delete it.

## Your rights

Depending on where you live, you may have the right to see your data, correct it, export
it, or have it erased. Magpie already gives you all of that in the app: everything stored
about you is visible on the screen it belongs to, editable there, and deletable there. For
anything the app does not cover — an export in a particular format, a question about what
a specific record contains — email torusllcbiz@gmail.com and you will get an answer within
30 days.

## Changes to this policy

If what Magpie sends, or who it sends it to, ever changes, this page changes first and the
effective date at the top moves. Material changes — a new provider, a new category of data
leaving your phone — will be announced in the app before they take effect, not published
quietly here.

## Contact

torusllcbiz@gmail.com
