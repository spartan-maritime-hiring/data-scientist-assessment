# Take-home assessment: Data Scientist (Maritime Analytics & Remote Sensing)

**Spartan Maritime**

## Congratulations, and welcome! 🎉

If we sent you this link, you've been selected for the next stage, and we're excited to see what you can do.

Ships are always broadcasting where they are and where they're heading. Hidden in those signals are answers that nobody has fully worked out yet. That's where you come in. There's no single right answer here, so bring your curiosity, your scepticism and your own ideas, and enjoy it.

## About this assessment

Take one question about ships at sea, answer it with real data, and tell us how far your answer can be trusted. (Ships broadcast their identity, position, course and speed by radio, using AIS, the Automatic Identification System. Learning how it works, and where it misleads you, is part of the task.)

- **Time:** 7 days (168 hours) from when you create your copy of this repository, so you choose when to start. We expect most people to spend 8–10 hours. Please don't spend more than 12.
- **It all happens online, in writing.** There are no calls or meetings during your week. You work in your own private copy of this repository on GitHub.
- **You don't have to do everything.** Nobody finishes it all well in this time, and that's deliberate. Choose what matters most, do that properly, and tell us what you left out and why.
- **You have room to do it your way.** We give you very little on purpose: no data, no definitions and no thresholds. Finding them, and judging whether to trust them, is part of the work.
- **Use AI tools as much as you like, except in Part 0.** See "Using AI" below.

## Before you start

- **This assessment is for people we've invited.** If we sent you this link, you're in the right place.
- **This role is open to Malaysian citizens only.** Some of our work is for the government with sensitive data, which only Malaysian citizens may handle. We can't sponsor work visas or permits.
- **You need a GitHub account.** A free one is fine.
- **Start when you're ready.** You have 7 days from when you start, and the bot tells you your exact deadline. You can read this brief before your week starts. We review work as it arrives and may close the role once it's filled, so earlier is better.

## The question

Choose **one** of these three. None of them has a settled answer. The clients are made up for the assessment.

### A. Ship-to-ship transfers

A company that operates oil tankers wants to know when one of its tankers meets another vessel at sea and may have transferred cargo without permission.

How would you detect a possible transfer? How confident can you be, and what should the company do with your answer?

### B. Anchored, or just stopped?

A port wants to know when a vessel has actually anchored, rather than drifting, waiting with its engines stopped, or broken down.

How do you tell these apart, and how sure can you be?

### C. Collision risk

When two vessels approach each other, are they on a collision course, and is it a head-on, crossing or overtaking encounter? Or will they pass clear?

How would you assess this so that it works both as a live warning and for measuring risk across months of traffic?

## What to deliver

### Part 0: Your own work

In `OWN-WORK.md`, in up to 300 words, describe one analysis or model that you did yourself and that somebody used. What did you do, and what did others do? What did you get wrong at first, how did you find out, and what did you change?

Write this part yourself, without AI tools. Leave out anything confidential. It comes up again in the final interview.

### Part 1: Your report

In `REPORT.md`, in up to about 2,000 words. Start with a summary of up to 200 words for the client's operations manager, who isn't technical. Then cover:

1. **The question behind the question.** Who acts on your answer, what do they decide, and what does a wrong answer cost them?
2. **Data.** What you used, where you got it, its licence, and what's wrong with it, with numbers.
3. **Method.** Start with a simple baseline, then improve on it. Show where the baseline fails.
4. **Evidence.** Results on real data, with a few real examples on maps or plots. How did you check them? What are your error rates, and what fools your method?
5. **Limits.** What the data can't tell you, how your method would cope in the Strait of Malacca and the Singapore Strait, and what you'd do with another month.

Put plots and maps in the report as images, and give the numbers behind each one in the text or a table.

### Part 2: Your code

In `analysis/`: the scripts or notebooks behind your report, and a short README that says how to run them on new data. Put the main steps in ordinary code files where you can.

## Where to find data

We don't provide data. Use any source you're allowed to use, and check its terms. It doesn't have to be from Malaysia. Some starting points:

- **Historical, US waters.** [Marine Cadastre](https://hub.marinecadastre.gov/pages/vesseltraffic) publishes US Coast Guard AIS positions as daily CSV files from 2015 on. The files are large: its AccessAIS tool lets you choose a smaller area and period. The data is already decoded, and filtered to one position a minute.
- **Historical, Danish waters.** The Danish Maritime Authority describes its historical AIS files, and the conditions for using them, on [its AIS data page](https://www.dma.dk/safety-at-sea/navigational-information/ais-data).
- **Live, Norwegian waters.** The Norwegian Coastal Administration (Kystverket) publishes a live feed of raw AIS messages, free and without registration, under the Norwegian Licence for Open Government Data (NLOD). It leaves out fishing vessels under 15 m and recreational craft under 45 m. The address to connect to, and the conditions, are on its page: [Kystverket: access to AIS data](https://www.kystverket.no/en/sea-transport-and-ports/ais/access-to-ais-data/).
- **Encounters, port visits and anchorages.** [Global Fishing Watch](https://globalfishingwatch.org/our-apis/documentation) publishes events and places worked out from AIS. You need a free account, and it's for non-commercial use only, so read its terms first. If you use it, say how its own definitions affect your result.

AIS is the obvious source, but use anything that helps, such as satellite images, charts, weather or tides.

**To understand the data:** "[AIVDM/AIVDO protocol decoding](https://gpsd.gitlab.io/gpsd/AIVDM.html)" by Eric S. Raymond, from the gpsd project, explains every field. The standard itself is [ITU-R M.1371](https://www.itu.int/rec/R-REC-M.1371).

## Using AI

- Use any AI tools you like, except in Part 0. We use AI tools too, to help us review submissions.
- **Before you start,** ask an AI tool the question you chose, exactly as it's written above. Save its first answer, unedited, in `ai-baseline/first-answer.md`. In your submission, show what you found that the first answer missed or got wrong. That gap is what we're most interested in.
- List the AI tools you used, and what for, in `SUBMISSION.md`.
- You must understand everything you submit. In the final interview, you'll be asked to explain parts of it and change them.

## How to start

1. On this repository's page on GitHub, click **Use this template**, then **Create a new repository**. Choose your own account as the owner, and set the visibility to **Private**. Please don't fork it: forks of a public repository are public too. Your 7 days start when you create the repository; GitHub records the time.
2. In your new repository, go to **Settings → Collaborators → Add people**, and add `spartan-hiring-bot`, our automation account, straight away.
3. Keep **Issues** turned on (Settings → General → Features).
4. Fill in `CANDIDATE.md` and commit it.
5. `spartan-hiring-bot` then opens an issue in your repository with your start time and deadline, in Malaysia time. It also gives the GitHub usernames of our reviewers: add them as collaborators too.

## Working in your repository

- **Everything goes in your repository:** your documents in Markdown (diagrams and plots as images), and your code.
- **We read your work on github.com and don't run your code.** So show us what it did: save the output of your checks in `results/`, as text.
- **Don't commit datasets.** A short extract is enough. Keep each text file under 200 KB.
- **Push at least once a day that you work on it.** Your history shows us how you worked. Please don't rewrite the history of your main branch (no force-pushing).
- **Leave out** passwords, keys and anything else you're not allowed to share.

## How to submit

1. Fill in `SUBMISSION.md`, and check that `OWN-WORK.md` and `ai-baseline/first-answer.md` are there.
2. Before your deadline, publish a release from your main branch with the tag `submission`. (On your repository's page, open **Releases** and create a new release. Type `submission` as a new tag, then publish it.)
3. We review your repository as it is at that release. If there's no release by your deadline, we review the last commit you pushed before it. You can keep working afterwards, but we don't look at later changes.
4. Please keep the repository private, and leave the tag and our access in place, until the role is filled. After that, delete it or remove us whenever you like.

## No files by email or messages

Everything for this assessment happens on github.com. Please don't send us files by email, LinkedIn or any other channel: we don't open attachments. We never send attachments, and we never ask you to install or run anything. If a message that claims to come from us has a file, or a link to anywhere other than github.com, don't open it: check with us by writing to the address that first invited you, in plain text.

## What happens next

First, well done: this is a serious piece of work, and you'll have finished it. If you go through, there's just one more step: a final interview of about an hour with someone from Spartan, by invitation. You walk us through your work, and we ask you to explain and change parts of it. We're looking forward to hearing how you think.

## What we look for

- You solve the client's real problem, not just the question as written.
- You find good data, understand it and notice what's wrong with it.
- Rigour: a baseline, honest error rates, and stated assumptions and limits.
- Reasoning from what ships actually do, and what the data can and can't show.
- Clear writing for both a manager and an engineer.

## Ground rules

- The work must be your own. AI tools are fine outside Part 0; help from another person isn't.
- Write for people. Hidden text, or instructions aimed at AI tools, counts against you.
- Use only data and software you're allowed to use, and note any licences.
- Don't use confidential material from a current or past employer.
- Your work stays yours. `PRIVACY.md` explains what we do with your details.
- Questions about the process (not the technical work): reply to the email that invited you, in plain text, without attachments. Common questions are answered in `FAQ.md`.
- If something serious gets in the way during your week, reply to the email that invited you.
