# Module 5: No Code Automation Essential for everyday Work

- **Course:** [Digital Literacy for Workplace](../../README.md) (8 hrs total)
- **Estimated Time:** ~70 minutes
- **Official Resource Link:** `TBD` (not provided in source workbook)
- **Practice:** [mod-05-practice.md](../../practice/mod-05-practice.md) | **Solutions:** [mod-05-solutions.md](../../solutions/mod-05-solutions.md)

## Learning Objectives

- Spot repetitive manual tasks that are great candidates for no-code automation.
- Design simple workflows using the **Trigger → Condition → Action** pattern.
- Avoid common automation pitfalls (duplicate runs, bad input data, missing human review).

## Plain-English Concepts

### 1. What Is No-Code Automation?
No-code automation connects apps you already use (Forms, Email, Excel/Sheets, Calendar, Teams) using visual drag-and-drop blocks — **no programming needed**. If you copy-paste the same data between two apps every week, it's a candidate for automation.

Examples of no-code tools: Microsoft Power Automate, Microsoft Forms + Excel, email rules/filters, Zapier, Make, Google Forms add-ons.

### 2. The Core Mental Model: Trigger → Condition → Action
Every automation — simple or advanced — follows three steps:
1. **Trigger (WHEN it starts):** An event kicks off the workflow (e.g., *a student submits a registration form*, *every Monday at 9 AM*, *an email arrives with subject "Invoice"*).
2. **Condition (IF a rule is true):** Optional branching check (e.g., *if Department == "Commerce"*, or *if Amount > ₹5,000*).
3. **Action (WHAT happens next):** One or more automated steps (e.g., *save row to Excel*, *send confirmation email*, *create a calendar invite*, *alert coordinator on Teams*).

### 3. Good vs Bad Tasks to Automate
| Automate Now ✅ | Wait / Keep Human-in-the-Loop ⚠️ |
|---|---|
| Saving form responses into a tracker sheet | Sensitive disciplinary or empathetic student replies |
| Sending standard event reminders 24 hrs before | Approving large financial payouts without review |
| Sorting incoming emails into folders/labels | Brand-new processes that change every week |
| Creating weekly summary checklists on Monday | Anything relying on messy, inconsistent manual inputs |

### 4. Built-In Safety Habits
- **Fix the manual process first** (don't automate chaos).
- **Test with dummy data** (your own email) before turning it on for 200 classmates.
- **Keep a human check** for edge cases, refunds, or external communications.
- **Document what it does** in one short note so a teammate can turn it off or update it if you leave the club/job.

## Campus & Workplace Example

A college placement cell manually copies 150 student form responses into a spreadsheet and sends individual WhatsApp/email confirmations every evening (~2 hours/day). With a simple no-code flow:
- **Trigger:** When a Microsoft Form is submitted.
- **Condition:** Check if the student selected "Mock Interview."
- **Actions:** Append their details to the master Excel table, send an instant personalized confirmation email, and notify the coordinator if they requested a mock interview slot.

Result: 2 hours of copy-pasting drops to 5 minutes of spot-checking.

## Terms to Know

| Term | Meaning |
|---|---|
| Trigger | The event or schedule that starts an automated workflow |
| Condition | A Yes/No rule that decides which path the workflow takes |
| Action | A task the tool executes automatically (send email, add row, notify) |
| Connector | Pre-built bridge allowing two apps (like Forms and Outlook) to talk |
| Human-in-the-Loop | Keeping a person responsible for reviewing or approving key steps |

## Key Takeaways

- Look for **repetitive, rule-based, copy-paste tasks** to automate first.
- Sketch **Trigger → Condition → Action** on paper *before* touching any tool.
- Always **test with safe sample data** and document your live automations.
