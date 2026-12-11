# Background and setup details

This page holds the detail that used to sit at the top of the README: the preview requirements, what to do without Frontier access, a dated note on what broke at launch, and how the same files work elsewhere. The README now starts with the skills themselves. Step by step help with screenshots-level detail is in the [setup guide](SETUP-GUIDE.md).

[Back to the skill list](../README.md)

## What you need

Custom skills for declarative agents (the agents you set up in Agent Builder by describing their job, without code) are a preview feature. Microsoft Learn (pages dated 4 September 2026): "Custom skills in declarative agents are in preview for organizations that are part of the Microsoft Frontier Preview." You need a Microsoft 365 Copilot licence and your organisation must be in the Frontier program. If **Agents & Skills** does not appear in your Copilot chat, ask your admin to check three things: your Microsoft 365 Copilot licence, your Frontier access, and the agent settings for your account.

## Not in the Frontier program?

Then Agent Builder is closed to you, but custom skills are not. The same `SKILL.md` folder shape runs in [Copilot Cowork](https://github.com/kesslernity/awesome-copilot-cowork-skills), which needs no preview access, and [Copilot in Excel and PowerPoint](https://github.com/kesslernity/awesome-copilot-office-skills) read the same format in their own pane. The files here are written for declarative agents specifically, so start from those repositories rather than porting these by hand. Thirty seven of the skills below began as Cowork skills; the originals are still maintained there.

## What broke, dated

On launch day, 17 September 2026, GitHub dropped 738 placeholder tokens across 128 skill files and 15 pack pages, so lines read "as of ." and four descriptions went blank. I fixed it the same day and rebuilt the pages and zips. Every skill here is written to prepare a draft, not to approve.

## Works in Excel and PowerPoint too

Copilot in Excel and Copilot in PowerPoint take custom skills in the same `SKILL.md` format, outside any agent: personal skills uploaded in the Copilot pane or kept in a OneDrive Skills folder, and organization skills an admin deploys from the Microsoft 365 admin center. Twenty four app-native skills, twelve for each app, with personal zips, an organisation manifest template and pages for running the same files in Claude, ChatGPT, GitHub Copilot, Gemini CLI and Mistral Vibe, are in [awesome-copilot-office-skills](https://github.com/kesslernity/awesome-copilot-office-skills).

## What a skill is, in plain words

A skill is a folder with one plain text file called `SKILL.md`. The file says what the skill does, when to use it and how to do the job step by step. When you ask the agent something that matches, it reads that file and follows it. You can read the same file on GitHub before you upload anything, which is the point: every skill here is text you can check.
