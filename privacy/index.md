---
title: LifeLab Privacy Policy
---

# LifeLab Privacy Policy


**Effective date:** December 26, 2026

LifeLab is a simulation of origin-of-life chemistry, made by Kenneth Karakotsios. This policy explains
what happens to your information when you use it.

## The short version

LifeLab does not collect, sell or share your personal information. It has no accounts, no
advertising, no analytics and no tracking. The developer receives no data from the app.

## What stays on your device

- **Your simulations and settings.** Simulations you save, autosaves and your preferences are stored
  on your device. If you use iCloud Drive, saved simulations are also kept in LifeLab's folder in
  *your* iCloud Drive. Apple runs that storage under its own privacy policy. The developer cannot see
  it.
- **Your API keys** for the optional Ask feature are kept in your device's Keychain. They are not synced to
  iCloud and they are not written into saved simulations.
- **Your Ask conversations** are kept only in the app's memory while the window or world they belong to is open.
  They are not written to a file.

## The optional Ask feature

Ask lets you put questions about a simulated world, and about how LifeLab works, to an AI model from
**Anthropic** (Claude) or **OpenAI** (the models behind ChatGPT). You choose the company. It works only if you
enter your own API key from that company.

When you send a question, LifeLab sends the company you chose:

- your question and the earlier questions and answers in that conversation;
- the parts of LifeLab's own user guide and model reference that the AI model looks up;
- when Ask is opened from a world, a one-line description of that world (its name, preset, simulated time,
  cycle and whether it is running), and the settings and summary figures the AI model asks for.

It does not send your saved files, individual strands from your world, or anything else from your device.

This goes straight from your device to that company (`api.anthropic.com` or `api.openai.com`), over an encrypted
connection, using your own key. It does not pass through the developer, who never sees it. Your key goes only to
the company it came from. That company handles what it receives under its own terms and privacy policy, which you
agreed to when you got your API key. LifeLab asks OpenAI not to store these conversations; OpenAI says it may
still keep them for up to 30 days to check for abuse.

Before the first question to each company, LifeLab shows you what will be sent and asks you to choose "Allow" or
"Not now". Nothing is sent unless you choose Allow. Allowing one company does not allow the other, and changing
company starts a new conversation. You can withdraw permission at any time with "Withdraw consent" in Ask's
settings (the gear button).

If you don't use Ask, LifeLab itself sends nothing over the network. iCloud Drive syncing, if you use it, is handled by Apple.

## TestFlight

If you are testing a beta through Apple's TestFlight, Apple may share some information with the
developer: your name and email (if you were invited by email), crash reports, and any feedback you
choose to send. Apple's TestFlight terms and privacy policy cover this.

## Children

LifeLab is not directed at children under 13 and does not knowingly collect information from anyone.

## Changes

If this policy changes, the new version will be posted at this address with a new effective date.

## Contact

Questions about this policy: support@lifelabsim.com.
