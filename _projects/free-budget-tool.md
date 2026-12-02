---
layout: project
title: "Free Budget Tool: Know What's Left"
channel: ai
also: [design]   # extra channels this project also shows up under
year: 2026
featured: false   # true = shows in Now Playing on the homepage
summary: "A free budgeting tool for your phone. Set your month up once, log spending in a couple of taps, and always know what's left."
role: "Idea, design, testing"
tools: "Claude"
link: /budget/
link_label: "Open the Free Budget Tool"
image: /images/free-budget-tool/cover.jpg
image_alt: "The Free Budget Tool on a computer: the money left this month, four envelope gauges, this month's purchases and the bills set aside"
---

## The idea

Most budgeting apps want you to connect your bank, or pay before you can really use them. I don't trust a bank connection to be secure enough, and I'd never want to hold anyone's money data myself. I also don't need a look back at the end of the month. That's easy to ignore. What I want is to check in the moment: how much do I have left for food right now?

[**Open the Free Budget Tool →**](/budget/)

## What it does

<div class="steps-row">
  <figure><img src="/images/free-budget-tool/step-1-setup.jpg" alt="Setup screen with grocery levels for one adult and the envelope amounts" loading="lazy"><figcaption>1. Set up</figcaption></figure>
  <figure><img src="/images/free-budget-tool/step-2-envelopes.jpg" alt="Home screen showing what's left this month and a gauge for each envelope" loading="lazy"><figcaption>2. See what's left</figcaption></figure>
  <figure><img src="/images/free-budget-tool/step-3-log.jpg" alt="Logging a $14.25 burrito to the Eating out envelope" loading="lazy"><figcaption>3. Log it</figcaption></figure>
</div>

*The screens show sample numbers.*

1. **Set up once.** Enter your paycheck, your rent and your other bills, and who you're budgeting for. It splits the rest into envelopes using the 50/30/20 rule, with grocery amounts based on the USDA's cost-of-food plans so they stay realistic.
2. **See what's left.** Each envelope is a gauge, with roughly how much you can spend per day for the rest of the month.
3. **Log spending.** Tap an envelope, type the amount, done.
4. **Copy for AI.** One button copies your month's budget and purchases so you can paste them into whatever AI you already use and ask where your money went. Nothing is sent anywhere until you paste it yourself.

## Your data stays with you

There's no account and no bank login. Your budget lives in your browser on your device. To move between your phone and your computer, you save a backup file and open it on the other device. Purchases logged on either one get merged, so nothing is lost. On a phone you can add it to your home screen and use it like an app, even offline.

## How AI was used

I built the Free Budget Tool with Claude. I came up with the idea and the rules it follows: no bank connections, no accounts, phone-first, and logging in the moment instead of month-end check-ins. I also asked for the realistic grocery amounts so the envelopes don't balloon. Claude wrote the code and looked up the USDA grocery numbers, through rounds of my feedback.
