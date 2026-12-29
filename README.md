# How Hey Kiu works

[Hey Kiu](https://heykiu.com) is an app for rehearsing job interviews out loud. It asks you a question, listens to your answer, scores it, gives you one tip and moves on to the next one. I had an interview in another language and I wanted to shine, so I built the app I needed.

The code is private. This page explains how it's put together and why, and I can open the code with you on a call.

![One practice round: the app writes a question, the browser says it out loud, you answer out loud, each sentence becomes text and you get a score and one tip. Then comes the next question.](practice-round.svg)

## One practice round

1. **The app writes the question.** It has read your CV, the job you want and your answers so far. If you were vague, it can ask again.
2. **The browser says it out loud.** It picks the most natural voice your browser has, so this step costs nothing.
3. **You answer out loud.** The app cuts the audio every time you pause and transcribes each sentence while you keep talking.
4. **You get a score and one tip.** Gemini scores the answer from 1 to 10, tells you what worked and what to change, and asks the next question. The reply always comes with the same fields, so the screen knows what to expect.
5. **At the end you get a report** with a better version of each answer. The model is told to use only facts from your profile.

## Five decisions

### If one AI model fails, another one takes over

The final report uses a slower and more careful model. If that model is out of quota, overloaded or takes too long, a faster one writes the report, and the first one gets a break before the app tries it again.

### The server keeps the time

Live sessions are paid by the minute. While one is open, the browser checks in every 30 seconds and the server charges the time that really passed between one check-in and the next. The balance never depends on what the browser says.

### A payment can arrive twice and count once

The app and PayPal both report the same payment, and either one can arrive first. Each payment is stored under its own number, in the same operation that adds the minutes. When the second report arrives, the number is already there and nothing changes.

### You can see your balance and only the server can change it

The database rules let each person read their own data. Balances, payments and commissions can't be edited from the app at all.

### Whatever touches money has tests

Hey Kiu has an affiliate program, and that's where a small mistake becomes a debt. There are 33 automated tests for commissions, refunds, limits and permissions. Ten check the math by itself and 23 run against a simulated database.

## The extension

A Chrome extension reads a job application form, fills in what it knows about you and drafts the open questions. It's told to leave blank whatever it doesn't know and never to accept terms for you. You read everything and you are the one who clicks send.

## The first day

The first version took one day: October 6, 2026, Quito time.

| Time | What happened |
|---|---|
| 10:59 | I write down the idea |
| 11:13 | First version written |
| 11:59 | I add Firebase |
| 12:19 | First screen |
| 12:30 | I test it and it works |
| 14:43 | I publish it online |

Payments, the extension and the tests came later.

## What it's made with

React 19, TypeScript and Vite. Firebase for accounts, database, hosting and server functions. Gemini for the AI and PayPal for the payments. It adds up to about 13,000 lines of TypeScript, and I built it with Claude Code.

[My portfolio](https://pedro-aulestia.web.app) · [LinkedIn](https://www.linkedin.com/in/pedro-aulestia-391b03183)
