# Enterprise IT Support Lab Repository Guide

This document defines how the Enterprise IT Support portfolio is organized and maintained throughout the 30-day curriculum.

## Purpose

This repository documents hands-on preparation for entry-level Enterprise IT Support, Service Desk, Help Desk, Desktop Support, and Endpoint Support roles.

The repository should show:

- Technical knowledge
- Hands-on troubleshooting
- Professional documentation
- Consistent progress
- Job-relevant skills
- Clear communication

## Public Information

The following may be committed to GitHub:

- Completed labs
- Troubleshooting tickets
- Technical notes
- Screenshots with sensitive information removed
- PowerShell scripts
- Commands and explanations
- Daily portfolio write-ups
- Résumé evidence
- Progress updates
- Job-requirement tracking

## Private Information

The following must remain outside this repository:

- Interview practice answers
- Company-specific interview notes
- Salary negotiation notes
- Recruiter contact information
- Personal reflections
- Personal weaknesses
- Real passwords
- Private IP addresses when unnecessary
- Email addresses
- Phone numbers
- Personal account information
- API keys, tokens, or credentials

Private files belong in:

`~/private-notes`

## Folder Structure

### `days/`

Contains the chronological Day 01 through Day 30 portfolio.

Each completed day may contain:

- `README.md`
- `lab.md`
- `ticket.md`
- `screenshots/`

### `windows/`

Reusable Windows notes, troubleshooting guides, and reference material.

### `networking/`

Networking notes, commands, diagrams, and troubleshooting guides.

### `active-directory/`

Active Directory labs, account-management notes, and domain documentation.

### `microsoft-365/`

Microsoft 365, Outlook, Teams, OneDrive, Entra ID, and Intune documentation.

### `powershell/`

PowerShell notes and examples.

### `scripts/`

Reusable scripts created during the curriculum.

### `templates/`

Contains the reusable daily, lab, and ticket templates.

### `driving-resources/`

Contains links and notes for free driving-time reinforcement resources.

### `screenshots/`

Contains shared screenshots that do not belong to one specific day.

### `interview-prep/`

Contains public technical concepts that may help with interview preparation.

Private interview answers remain in `~/private-notes`.

## File Naming

Use lowercase letters and hyphens for files inside folders.

Examples:

- `windows-performance-troubleshooting.md`
- `dns-and-dhcp-notes.md`
- `password-reset-ticket.md`

Daily folders use two digits:

- `day-01`
- `day-02`
- `day-30`

## Screenshot Rules

Before committing a screenshot:

1. Check for passwords or credentials.
2. Check for personal email addresses.
3. Check for phone numbers.
4. Check for public IP addresses.
5. Check for personal files or browser tabs.
6. Crop the image when appropriate.
7. Give the file a descriptive name.

Example:

`task-manager-performance-review.png`

## Documentation Standard

Each technical write-up should explain:

- The objective
- The environment
- The steps performed
- The tools or commands used
- The result
- Problems encountered
- The solution
- What was learned

Documentation should be written clearly enough for a recruiter or another beginner to understand.

## Git Commit Format

Use clear commit messages.

Examples:

- `Complete Day 01 service desk foundations`
- `Add Windows performance troubleshooting lab`
- `Document DNS and DHCP ticket`
- `Add PowerShell diagnostic script`

Avoid vague messages such as:

- `update`
- `stuff`
- `changes`
- `fixed things`

## Daily Completion Checklist

Before marking a day complete:

- [ ] Complete the lesson
- [ ] Complete the hands-on lab
- [ ] Complete the troubleshooting ticket
- [ ] Save appropriate screenshots
- [ ] Finish the daily README
- [ ] Add résumé evidence
- [ ] Update `PROGRESS.md`
- [ ] Update `JOB_REQUIREMENTS.md` when appropriate
- [ ] Update `CHEATSHEET.md`
- [ ] Review the interview question privately
- [ ] Commit and push the work
- [ ] Confirm the Git working tree is clean

## Accuracy Rule

Do not claim professional employment experience that did not occur.

Use honest language such as:

- Built
- Configured
- Practiced
- Simulated
- Documented
- Troubleshot in a home lab

## Curriculum Rule

The August 1 through August 30 curriculum is focused on securing an entry-level IT support position.

DevOps, advanced cloud engineering, Kubernetes, Terraform, Docker, and CI/CD remain outside this sprint unless directly required for the target IT support role.
