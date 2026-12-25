---
title: "Letting Muse keep reading your health data: how to stop re-granting Google Health access every week"
published: true
tags: googlehealth, oauth, aiagents, healthdata
---

Letting an AI agent read your own health data makes daily condition records and preparation for doctor visits much easier. I have Muse read my Google Health data every day. I wrote about building my own dashboard in a separate article. (Link: [building your own health dashboard](https://dev.to/kaki/building-your-own-health-dashboard-two-ways-to-get-your-data-out-m9j))

Google turned off the legacy Fitbit Web API in November 2026 and moved to its successor, the Google Health API. To read your own health data through its successor, the Google Health API, you create a Google Cloud project and configure an OAuth consent screen. Your agent can do much of the work, but this gate is one you have to pass yourself.

The wall individual users hit is weekly re-consent. While the consent screen's publishing status is "Testing", the refresh token expires after 7 days. Every week you must open the consent link and grant access again.

The fix is to move the consent screen to "In production" while leaving it unverified. You do not need to pass verification review. In production, even unverified, the refresh token lasts until it is revoked or left unused for a long time. (In my own setup I am still confirming that it survives past 7 days; I will update this once I know.) There is a cap of about 100 users, which does not matter when the only user is you.

There is a prerequisite, though. The "Publish app" button stays disabled until the Branding page has an application home page URL and a privacy policy URL. Both must be public pages reachable from the internet.

This is where it clicked for me: a place to put a public page is already close at hand. GitHub. Create a small public repository containing only explanation text. The README says the tool is for personal use by its owner. A PRIVACY.md says the data is used only for the owner's own health management and is never shared with third parties. Put those two URLs into the consent screen, and that is enough. No health data and no credentials go on the public page; anyone who opens it reads only the explanation.

The steps:

1. Create a Google Cloud project and enable the Google Health API.
2. Configure the OAuth consent screen and create a desktop client.
3. Create a public GitHub repository with only explanation text (README as the home page, PRIVACY.md as the privacy policy).
4. Enter those two URLs on the Branding page of the consent screen and save.
5. On the Audience page, click "Publish app" to move to production. Do not apply for verification.
6. Grant consent once more. A token issued before the move still expires in 7 days; this fresh consent issues the long-lived one.

Two cautions. First, the consent redirect lands on 127.0.0.1. Unless a program on your own machine is waiting there, you end on a page that does not load, and you take the code from the address bar to exchange it. Second, you will see the "Google hasn't verified this app" warning. If it is your own app, continue past it.

Garmin offers a Personal API for individual use: you generate your own API key to access your own data. Google's machinery assumes an organisation that hands trackers to its members and manages their data. For an individual taking their own data back, some ingenuity is needed to pass through a gate built for organisations. But once you know how the gate works, you can pass.
