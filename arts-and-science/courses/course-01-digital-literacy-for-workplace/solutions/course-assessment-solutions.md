# Solutions & Rubric — Course 1 Mini-Project: Campus Event Digital Toolkit

Back to assessment: [`../practice/course-assessment.md`](../practice/course-assessment.md)

## Model Answer Outline

### 1. Folder & Naming Plan (Module 1)
```text
2026-Careers-Workshop/
├── planning/
│   └── 2026-10-01_Workshop-Agenda_v2.docx
├── comms/
│   └── 2026-10-04_Careers-Workshop-Poster_v1.png
├── registrations/
│   └── 2026-10-10_Registrations-Tracker_v1.xlsx
└── report/
    └── 2026-10-20_Post-Event-Summary_v1.pdf
```

### 2. Source Verification (Module 2)
- **Reliable sources:** Official government labor statistics (e.g., PLFS / National Career Service `.gov.in`) and official company/speaker LinkedIn or university profile pages.
- **Two CRAAP checks:** *Currency* (use salary/hiring trends from the last 1–2 years, not pre-2020 figures) and *Authority* (verify speakers directly with their institution/official bio rather than third-party blogs).

### 3. Collaboration Setup (Module 3)
- **Single Source of Truth:** One shared cloud folder `2026-Careers-Workshop/`.
- **Permissions:** Faculty Advisor = *Commenter* (or *Editor* on final approvals only); Core Student Volunteers = *Editor*; General Attendees = *Viewer* (only final agenda PDF/poster, **never** the registration sheet).
- **Sample Task Table:**

| Task | Owner | Status | Due Date |
|---|---|---|---|
| Confirm 3 alumni speakers | Karthik | In Progress | 2026-10-05 |
| Design accessible poster + alt text | Divya | Done | 2026-10-04 |
| Test registration form & flow | Arjun | Pending | 2026-10-06 |
| Book auditorium & projector | Meera | Done | 2026-10-03 |

### 4. Accessible Announcement Email (Module 4)
> **Subject:** Register by Oct 12: Careers for Arts & Science Graduates Workshop (Oct 15, Main Auditorium)
>
> Dear Students,
>
> You are invited to our 1-day workshop, **"Careers for Arts & Science Graduates — 2026,"** on **Thursday, October 15, from 9:30 AM to 4:00 PM** in the **Main Auditorium**. Seats are capped at 120 students.
>
> Learn resume strategy, interview practice, and real career paths across HR, media, finance, public policy, and analytics from alumni speakers.
>
> Please submit the form by **Monday, October 12, at 5:00 PM**: **Register for the 2026 Careers Workshop (Online Form)**.
>
> Best regards,
> *[Your Name]*, Student Coordinator | *[Department]*

- **Alt text:** *"Poster for Careers for Arts & Science Graduates 2026 workshop on Thursday, October 15, 9:30 AM to 4:00 PM, Main Auditorium, featuring three alumni speakers and registration deadline October 12."*

### 5. No-Code Workflow Blueprint (Module 5)
- **Trigger:** When a student submits the workshop registration form.
- **Action 1:** Add row to `Registrations-Tracker.xlsx`.
- **Condition:** If `Mock Interview Requested == "Yes"` → Add student to *Mock Interview Queue* tab and notify coordinator via Teams/email.
- **Action 2:** Send confirmation email with date, venue, and reminder to bring 2 copies of their resume.
- **Safety / Test step:** Test both `Yes` and `No` branches with coordinator test emails before opening the link to students.

### 6. Security & Privacy Guardrails (Module 6)
1. Restrict the 120-student sheet strictly to named faculty & coordinator accounts with **MFA enabled** (no public link).
2. Share only from the official college email/domain so students can distinguish real links from phishing lookalikes.
3. Delete or archive raw phone numbers/IDs once certificates are issued (minimize unnecessary retained personal data).

### 7. Post-Event Measurement Plan (Module 7)
- **Metrics:** (a) Attendance rate target: **≥ 80%** of registered students (`Attended / Registered`); (b) Feedback rating target: **≥ 4.2 / 5.0**.
- **Formula:** `=AVERAGE(F2:F121)` for average rating, and `=COUNTIF(D2:D121, "Attended")` for headcount.
- **Chart:** **Bar chart** comparing registrations vs attendance by department (shows which departments engaged most cleanly).

## Scoring Rubric (10 Points)

| Criteria | Points |
|---|---:|
| Clean 3-level folder structure & `YYYY-MM-DD` naming | 1 |
| Credible sources + CRAAP checks | 1 |
| Least-privilege permissions + complete 4-column task table | 2 |
| Clear, concise email + alt text + descriptive link | 2 |
| Valid Trigger → Condition → Action + test step | 2 |
| Practical privacy/anti-phishing controls | 1 |
| Measurable targets + valid spreadsheet formula + suitable chart | 1 |
