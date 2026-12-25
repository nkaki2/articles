---
title: "Building your own health dashboard: two ways to get your data out"
published: true
tags: googlehealth, aiagents, dashboard, healthdata
---

You can have an AI agent build a dashboard for looking at your own health data. I had Muse build one showing 90-day trends in resting heart rate, HRV, SpO2, sleep, and steps.

There are two ways to get the data out.

One is the API. The Google Health API lets you pull data regularly, but you must pass the consent gate, and you need a trick to stop re-granting access every week. I wrote that procedure in a separate article. (Link: [how to stop re-granting Google Health access every week](https://dev.to/kaki/letting-muse-keep-reading-your-health-data-how-to-stop-re-granting-google-health-access-every-week-4g61))

The other is exporting CSV files through Google Takeout. It is manual work, but it brings out the past in bulk. Programs for analysing those CSVs are published, and they make a good entry point for examining your own trends.

Looking at data over the long term matters. Daily values fluctuate, but at the scale of months and years, the timing of a change becomes visible. In a conversation with a doctor, being able to show when something changed makes a difference to how the conversation goes.

The dashboard itself is easy: tell your agent what trends you want to see. What matters is keeping the data flowing, and connecting what you notice to your conversations with your doctor. It does not replace a doctor's judgement, but it is a tool for noticing changes in your own body yourself.
