# Day 4 - Evidence-Based Enterprise Troubleshooting

**Date:** August 5, 2026  
**Role:** Junior Enterprise IT Support Analyst  
**Company:** Northstar Solutions  
**Status:** Completed

---

## Shift Summary

Today's focus was selecting the correct troubleshooting tool based on the user's symptom and using evidence to decide what to investigate next.

I practiced moving through a structured troubleshooting workflow:

1. Identify the symptom
2. Select the appropriate tool
3. Gather evidence
4. Form a hypothesis
5. Ask focused questions
6. Test the hypothesis
7. Use the least disruptive action first
8. Verify the result
9. Document or escalate the ticket

The two primary scenarios involved a computer experiencing poor performance and Microsoft Outlook failing to open.

---

## Tickets Worked

### INC-1004 - Computer Performance Issue

**User:** Michael Brown  
**Department:** Finance  
**Priority:** Medium  
**Affected Area:** Windows performance  
**Status:** Resolved in simulation

#### User Report

Michael reported that Outlook, Excel, and Chrome had become slow that morning, although the computer worked normally the previous day.

#### Evidence Gathered

Task Manager showed:

- CPU: 8%
- Memory: 97%
- Disk: 1%
- Network: 2%

After sorting the Processes tab by memory usage, the following usage was observed:

- Google Chrome: 4.8 GB
- Microsoft Excel: 1.2 GB
- Microsoft Outlook: 350 MB
- Other processes: Under 200 MB each

Michael advised that he had approximately 42 Chrome tabs open along with Excel, Outlook, Adobe Acrobat, and Microsoft Teams.

#### Hypothesis

Chrome and the other open applications were consuming most of the available RAM. The high memory usage was likely contributing to poor performance across multiple applications.

#### Recommended Action

The least disruptive first action was to ask the user to close Chrome tabs and applications that were not immediately required.

#### Resolution

After unnecessary tabs and applications were closed, memory usage was expected to decrease and application performance to improve.

In a real ticket, the analyst would verify the updated memory usage and ask the user to confirm that performance had returned to normal before closing the ticket.

---

### INC-1005 - Microsoft Outlook Will Not Open

**User:** Sarah Mitchell  
**Department:** Human Resources  
**Priority:** High  
**Affected Area:** Microsoft Outlook  
**Status:** Escalated in simulation

#### User Report

Sarah reported that Outlook displayed a loading indicator briefly and then closed without opening her mailbox.

#### Evidence Gathered

- Outlook was installed on the workstation.
- Outlook was not already running in Task Manager.
- The issue was reproduced.
- Outlook displayed the following error:

```text
Cannot start Microsoft Outlook.
Cannot open the Outlook window.
```

#### Tests Performed

- Checked Task Manager to confirm Outlook was not already running or hung in the background.
- Attempted to start Outlook normally and observed the error.
- Attempted to start Outlook in Safe Mode using:

```text
outlook.exe /safe
```

#### Result

Outlook also failed to open in Safe Mode.

Because Outlook Safe Mode disables add-ins and some customizations, the failed Safe Mode test made an Outlook add-in less likely to be the cause.

#### Next Step

Escalate for further investigation of:

- A potentially corrupted Outlook profile
- A damaged Microsoft Office installation
- Microsoft 365 licensing or authentication
- Mailbox or Exchange connectivity

No unverified root cause or resolution was recorded.

---

## Choosing the Correct Tool

The first troubleshooting tool should be selected based on the symptom and the question that needs to be answered.

| User Symptom | First Tool or Location | Question It Helps Answer |
|---|---|---|
| Computer is slow | Task Manager | Which resource or process is under pressure? |
| File cannot be found | File Explorer | Where is the file stored? |
| Outlook will not open | Task Manager | Is Outlook already running or not responding? |
| Printer will not print | Printers & Scanners or Devices and Printers | Is the printer offline, paused, or stuck in the print queue? |
| Password was forgotten | Active Directory or Microsoft Entra ID | Does the account require a reset or unlock? |
| Internet is unavailable | Command Prompt and network settings | Is the computer connected, configured, and communicating? |

---

## Outlook Safe Mode

Outlook Safe Mode starts Outlook with essential components while disabling add-ins and certain customizations.

The Run command is:

```text
outlook.exe /safe
```

### What the Test Tells Us

If Outlook opens in Safe Mode but not normally:

- An add-in or customization may be causing the problem.

If Outlook also fails in Safe Mode:

- Add-ins become less likely.
- The investigation may move toward the Outlook profile, Office installation, authentication, licensing, or mailbox connectivity.

Safe Mode is a diagnostic test. It does not automatically resolve the underlying issue.

---

## Common Causes of Outlook Startup Problems

Common possibilities include:

1. Outlook is already running or hung in the background.
2. An Outlook add-in is preventing startup.
3. The Outlook profile is corrupted.
4. The Microsoft Office installation is damaged.
5. Microsoft 365 authentication or licensing has failed.
6. The mailbox or Exchange connection has a problem.

These are possible causes to investigate, not conclusions to record without evidence.

---

## Evidence, Hypothesis, and Next Action

### Evidence

Facts that have been observed or verified.

Example:

```text
Memory usage is 97%, and Chrome is using 4.8 GB of RAM.
```

### Hypothesis

A possible explanation supported by the available evidence.

Example:

```text
Chrome and other open applications may be consuming most of the available memory and contributing to poor performance.
```

### Next Action

The next test or low-risk action that will provide more evidence or reduce the impact.

Example:

```text
Ask the user to close unnecessary Chrome tabs, then verify whether memory usage and performance improve.
```

A hypothesis is not the same as a confirmed root cause.

---

## Least Disruptive First Principle

Troubleshooting should normally begin with the safest and least disruptive reasonable action.

Examples include:

- Closing unnecessary browser tabs
- Closing applications that are not currently required
- Observing an issue before making changes
- Checking whether an application is already running
- Starting an application in Safe Mode
- Asking the user to save their work before restarting an application

More disruptive actions, such as restarting Windows, reinstalling software, resetting profiles, or replacing hardware, should normally require stronger evidence or escalation.

---

## Eliminating Possibilities

Strong troubleshooting is not based on immediately knowing the answer.

It involves:

1. Gathering evidence
2. Eliminating unlikely causes
3. Narrowing the list of possible causes
4. Selecting the next test
5. Confirming the root cause before applying a major change

A failed test is still useful because it can eliminate one possible cause.

---

## Common Wi-Fi Connection Causes Introduced

Possible causes of an office Wi-Fi connection problem include:

- The computer is not connected to the correct wireless network.
- The user entered an incorrect password.
- Airplane mode is enabled.
- The wireless adapter is disabled.
- The Wi-Fi driver is missing, damaged, or malfunctioning.
- The office wireless network is experiencing an outage.

The first steps should focus on quick, low-risk checks before reinstalling drivers or replacing hardware.

---

## Hands-On Skills Practiced

- Selecting Task Manager for a performance issue
- Interpreting CPU, memory, disk, and network usage
- Sorting Task Manager by memory consumption
- Forming a hypothesis from observed resource usage
- Asking focused, evidence-driven questions
- Recommending the least disruptive first action
- Checking whether Outlook was running in Task Manager
- Understanding the purpose of Outlook Safe Mode
- Building a basic troubleshooting decision tree
- Writing professional ticket notes
- Identifying when escalation is appropriate

---

## Lessons That Changed How I Think

- Choose a tool based on the question that needs to be answered.
- Evidence should guide the hypothesis.
- A hypothesis is not a confirmed root cause.
- Do not investigate a theory until the evidence points toward it.
- Every troubleshooting step should answer a specific question.
- A failed diagnostic test can still eliminate a possible cause.
- Use the least disruptive reasonable action first.
- Great troubleshooting is often about eliminating possibilities.
- Document observations and tests instead of writing vague notes such as “fixed.”
- Escalation is appropriate when the issue exceeds the current analyst's access, tools, knowledge, or support scope.

---

## Why Companies Care

Choosing the correct tool and following a structured process reduces downtime and prevents unnecessary changes.

Companies also depend on clear ticket documentation. Accurate notes allow other technicians to understand what was reported, what was tested, what was ruled out, and what should happen next.

Outlook and general performance issues can interrupt communication, meetings, reporting, and customer service. Efficient troubleshooting helps restore productivity while protecting the user's work.

---

## Interview Preparation

### Question

A user reports that their computer is slow. How would you begin troubleshooting?

### Answer

I would first clarify what the user means by slow, when the issue began, and whether it affects the entire computer or one application.

Because the symptom involves performance, I would open Task Manager and check CPU, memory, disk, and network usage. I would identify which resource stands out and sort the related column to determine which processes are consuming it.

I would then form a hypothesis based on the evidence, ask focused follow-up questions, and try the least disruptive reasonable action first. I would verify the result with the user before documenting and closing the ticket.

---

### Question

A user says Outlook will not open. What would you check first?

### Answer

I would first reproduce the issue and check Task Manager to determine whether Outlook is already running or not responding in the background.

If Outlook is not running, I would observe exactly what happens when it is launched and record any error message. One diagnostic step would be starting Outlook in Safe Mode using `outlook.exe /safe` to determine whether an add-in or customization is involved.

The result of that test would determine the next troubleshooting step.

---

## Reflection

Today I learned how to move beyond simply knowing what a tool does and begin selecting tools based on the user's symptom.

The most important lesson was that every troubleshooting step should answer a question. Task Manager can show whether the computer is under resource pressure, while Outlook Safe Mode can help determine whether add-ins are involved.

I also learned that I should not be expected to guess technical causes that have not yet been taught. A strong training process first explains common causes and the tools used to investigate them, then provides scenarios where that knowledge can be applied.
