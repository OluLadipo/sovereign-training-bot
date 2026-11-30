
# Sovereign Training Bot

A playable de-escalation simulator for conversational design and trust and safety training, by Olu Ladipo.

You answer a call from Marcus, a landscaping business owner whose phone line was disconnected by a billing glitch. Calm him down, fix the line and offer fair compensation without breaking company policy.

**Play it:** https://oluladipo.github.io/sovereign-training-bot/

## What's inside

- A persona with a background, an emotional state and a goal
- Six call goals, a policy check and a reply-by-reply debrief
- Tap-to-fill sentence starters
- A small code card where players change Marcus's frustration and patience, with a line that unlocks after one call
- Missed calls, a reply timer and four collectible endings, with a relaxed pace option
- An original soundtrack generated with the Web Audio API, with separate music and effects volume
- A one-tap result summary players can copy and share

## A peek at the code

Marcus rewards help that stays inside policy. In practice mode, this check flags credits that go too far:

```js
const approved = /(supervisor|manager|approv)/.test(t);
if (months > 3.01) f.violation = "Offered more than the 3 month maximum.";
else if (months > 1.01 && !approved) f.violation = "Offered more than 1 month without supervisor approval.";
else f.hits.push("compensation");
```

`t` is the player's reply in lowercase, and `months` is the size of the credit they offered.

## How Marcus replies

This GitHub Pages version runs in practice mode, with scripted responses and keyword matching. It can misread unusual phrasing. The version published on Claude can write Marcus's replies live with AI.

## Built with

HTML, CSS and JavaScript in a single file, with fonts from Google Fonts. Built with Claude as an AI build partner.

## Run it locally

Download `index.html` and open it in a browser.

Northline Business Phone, its policy, the callers and all account details are fictional.
