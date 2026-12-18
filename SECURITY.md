# Security policy

Found a security problem in [Shift](https://xshift.app)? Report it privately, not in a public issue, so it can be fixed before anyone else learns about it.

## How to report

- **On GitHub (preferred):** [report a vulnerability](https://github.com/ShiftCodeHQ/shift-issues/security/advisories/new). Only you and Shift's maintainer can see the report.
- **By email:** write to contact@arunbrahma.com with "Security" in the subject.

Include:

- What is affected: the page, feature or address
- The steps that show the problem
- What an attacker could do with it
- Any proof of concept, screenshots or request logs
- The name or handle you want listed in the Hall of Fame, and a link if you want one

## What happens next

You'll get a reply once the report has been read, and updates until it is fixed. If the problem is real, it gets fixed and you'll be told when the fix is live.

## No bug bounty, but credit

Shift doesn't pay for reports. If you report a real problem first and follow the rules below, your name goes in the [Hall of Fame](README.md#security-hall-of-fame), unless you'd rather stay anonymous.

## What's covered

- The Shift app at [xshift.app](https://xshift.app) and its pages
- Shift's servers: the relay, the sign-in and connection flows for other services, and the model catalogue
- How Shift handles your keys and connected accounts, for example a key leaving your browser or Shift getting more access to a service than you gave it

## What's not covered

- Apps that people build with Shift. Report those to the app's owner.
- Problems in other companies' services, such as OpenAI, Anthropic, Google, GitHub, Vercel, Cloudflare, Netlify, Supabase or Stripe. Report those to the company.
- Denial of service, spam, or heavy automated scanning
- Tricking people, such as phishing or social engineering
- Problems that need someone's unlocked device or a harmful browser extension already installed

## Rules for testing

- Test only with your own accounts, keys and projects.
- Don't open, change or delete anyone else's data. If you reach it by accident, stop, don't keep a copy, and say so in your report.
- Don't slow down or break Shift for other people.
- Give Shift a fair chance to fix the problem before you publish anything about it. Agree on a date in the report.

If you follow these rules in good faith, Shift won't take legal action against you over your research.
