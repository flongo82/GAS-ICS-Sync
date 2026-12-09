# GAS-ICS-Sync

## About this fork

This is a personal fork of [derekantrican/GAS-ICS-Sync](https://github.com/derekantrican/GAS-ICS-Sync), the Google Apps Script written by **Derek Antrican** and its contributors (see the credits in `Code.gs`), distributed under the GNU General Public License v3. All the credit for the script goes to them: everything below this section is the original README, unchanged.

**What is different here** (modified by Francesco Longo, 9 December 2026):

- The target calendar in `sourceCalendars` can be a **Google Calendar ID** as well as a name. The ID is looked up first, then the name, so a calendar can be chosen unambiguously even when several calendars (hidden ones included) share the same name.
- When a name matches more than one calendar, the log shows a warning listing all of them.
- A mistyped calendar ID stops the sync with a clear error instead of creating a new calendar named after it.
- The calendar list is read across all result pages, not just the first 250 entries.
- The settings in `Code.gs` document the new option, and the installation steps no longer refer to line numbers.

The change was designed and implemented with **Claude Code** (Anthropic). After developing it, we found that [pull request #531](https://github.com/derekantrican/GAS-ICS-Sync/pull/531) by pneedleman, opened in September 2026, independently proposes the same core idea: matching the target calendar by its ID. The version in this fork adds ID precedence, the duplicate-name warning, the guard against mistyped IDs and paging.

Note: the "copy the script" link in the original README below opens the upstream project, without these changes. To install this fork, follow the notes in [docs/manuale.md](docs/manuale.md) (in Italian).

---

### ⚠️⚠️ This project is looking for contributors and people to help answer questions! Please message @developers on the Discord! ⚠️⚠️

This is a standalone script (that consists of multiple files). The purpose is to sync ics/ical calendars to Google Calendar. Google Calendar *can* already do this, but updates only happen once every 12 or even 24 hrs. This script can be run much more frequently.

[If you want to use this, please copy the script from here](https://script.google.com/d/1BOk8MDLbLaHh6SwG1M1tsgNXjkcC-79LE0QoipRuTDxbO3fMVvqoROQD/edit?newcopy=true)

**To make a copy in the new Google Apps Script interface:**
1. Go to the project overview icon on the left (looks like this: ⓘ)
2. Click the "copy" icon on the top right (looks like two files on top of each other)

**NOTE:** If too many people are accessing the file at the same time, Google may lock you out. You can follow these instructions to set up the script: https://github.com/derekantrican/GAS-ICS-Sync/wiki/Setting-up-the-script-manually

---------------

### Questions? Comments? Anything else?
[Join the Discord!](https://discord.gg/DRBpb4k)

![Discord](https://img.shields.io/discord/612735135120490496)

----------------

### Contributing

If you would like to contribute to this repository, please fork the repository, make your changes, and start a pull request. If your pull request is approved, I will add you as a contributer directly to the repository


**If you would like to fund an issue, you can do that through here: https://issuehunt.io/repos/136078981/**
