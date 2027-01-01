# Solutions — Module 5: No Code Automation Essential for everyday Work

Back to practice: [`../practice/mod-05-practice.md`](../practice/mod-05-practice.md)

## Part A — MCQ Answer Key

| # | Answer | Explanation |
|---|---|---|
| 1 | **B** | A trigger is the event (form submitted, email received) or schedule (every Monday 9 AM) that starts the flow. |
| 2 | **B** | Repetitive, rule-based copy-paste + standard confirmation emails deliver fast, safe time savings. |
| 3 | **B** | Keeping human judgment for approvals, exceptions, and sensitive messages prevents costly mistakes. |
| 4 | **A** | Testing safely with dummy submissions catches typos or wrong recipients before real users are hit. |
| 5 | **B** | Automating an unclear or broken process only creates mistakes faster. |

## Part B — Model Workflow Blueprint (Eco Club)

- **Trigger:** When a new response is submitted in the *Eco Club Monthly Clean-Up* form.
- **Step 1 (Always):** Append the volunteer's row (`Name, Email, Zone, Phone, Timestamp`) to the `Eco-Club-Volunteers.xlsx` table.
- **Condition 1 (Zone routing):**
  - If `Zone == "North"` → Send confirmation email with **North Gate assembly point (7:30 AM)** and coordinator contact.
  - If `Zone == "South"` → Send confirmation email with **South Library lawn point (7:30 AM)**.
  - Else (`Hostel`) → Send confirmation email with **Hostel Courtyard point (7:30 AM)**.
- **Condition 2 (Capacity alert):**
  - Count total rows for this month's drive. If `Count > 30` → Notify Club President on Teams/Email: *"Clean-up drive passed 30 volunteers — please arrange extra gloves/bags."*
- **Safety / Test step:** Test all 3 zone branches using your own email address first and have the club secretary review the headcount email before ordering supplies (**human-in-the-loop**). Add a 2-line note inside the tracker sheet describing how to pause the flow after the event.

## Part C — Lab Rubric

- Real repetitive task picked and clearly mapped to Trigger → Condition → Action? (**Pass**)
- Live automation tested with sample data and documented with turn-off instructions? (**Pass**)
