# Anurag

## A1 — FDE vs Ticket-Taker

### FDE
1. Responsible for the end-to-end outcome. Goes to the client, interviews and observes, asks *why* before building, and takes feedback while building.
2. Focuses on the real business problem, like trucks off road for 4.5 days and repeat repairs at 27%.
3. According to them, work done means finding the best solution and improving the business.

### Ticket-Taker
1. Simply receives reported problems and doesn't understand them. Works from a written ticket and builds exactly what it says.
2. Focuses on the request, like "capture a photo and upload it to WhatsApp or the app".
3. According to them, work done means features shipped.

---

## A2 — Business terms

1. **[Policy]** — Anything above ₹75,000 needs two quotes from garages. This is a rule given by the company that must be followed.
2. **[KPI]** (Key Performance Indicator) — Repeat repairs: 27%. It helps the business know whether things are getting better or worse. For example, Farah wants to reduce repeat repairs from 27% to 10%, or off-road days from 4.5 to 2.
3. **[Business-Process]** — Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck. It is a procedure, a sequence of steps done by different people in different roles.
4. **[Pain-Point]** — Garages get paid late, and two good garages in Nagpur have stopped taking our trucks. Because of late payments, two good garages stopped taking trucks from KFL. Another problem is the mismatch between estimated and actual invoice, which creates more delay in payments.
5. **[Value-Chain]** — Move customers' loads → collect freight charges. This is how KFL makes money.

---

## A3 — Weak questions

### 1. Weak: "Would a dashboard help?"
It is just a yes/no question. She politely said yes and told us nothing about the real need.

**Better:** "Tell me about the last time you needed to know where a truck was. What did you do, and what did you find out?"

### 2. Weak: "The process is really slow, isn't it?"
Again a yes/no question. She just said yes, not the reason for the delay.

**Better:** "Tell me about a truck in the workshop. Where did it wait, and how long did it take at each step?"

---

## A4 — Power-interest grid

| # | Stakeholder | Quadrant | Why |
|---|-------------|----------|-----|
| 1 | Internal Auditors | **Keep-satisfied** | They want to see who approved every rupee, and 15% of repairs had no approval recorded (Neha). Not involved day to day. |
| 2 | Drivers | **Keep-informed** | 520 users (Farah) who feel the change daily, but each has little power over the project. |
| 3 | Outside Tally partner | **Keep-satisfied** | Controls Tally changes and only takes requests in April (Farah). Little interest in FleetCare itself. |
| 4 | Farah | **Manage-closely** | She is the sponsor, sets the targets and approves above ₹1.5 lakh. |

---

## A5 — Domain events

| # | Trigger | Domain event |
|---|---------|--------------|
| 1 | Approve Estimate | Estimate Approved |
| 2 | WhatsApp photo sent | Defect Reported |
| 3 | Truck Released | None |
| 4 | Clicked Save on job card | Job Card Opened |
| 5 | Invoice Put On Hold | None |
| 6 | Row inserted into jobs table | Job Card Opened |

---

## A6 — Risk, Assumption or Open Question

1. **Drivers will use an Android phone app — [A]**
   There is no risk and no question in it. It is just an assumption that drivers use their own profile to report problems and get notifications for overdues.

2. **The GPS company's API may not return odometer readings reliably — [R]**
   It is a risk because not getting readings reliably is a big flag that something could go wrong.

3. **What price difference between invoice and estimate should accounts accept? — [Q]**
   It is a question about the difference between the actual and estimated price. In the case, 30% of invoices don't match the estimate. For example, a garage estimates ₹40,000, but adding different labour costs and extra parts makes it ₹45,000, which creates the discrepancy.

4. **Each garage will have one person who logs in — [A]**
   Because Farah only said "one login each, I suppose".

5. **Who approves when a depot manager is on leave? — [Q]**
   We still don't know who does. Farah said she sometimes approves on WhatsApp above ₹1.5 lakh, but we don't know exactly who approves below that.

6. **The Tally partner may not be able to make changes before next April — [R]**
   It is a risk because it could delay the Tally work, which is important for monitoring the trucks.

---

## A7 — Kinds of requirement

1. **A supervisor can see every past job card for a truck — [Functional]**
   It is an action someone can perform, a feature of the system.
2. **Vendor bank details are visible only to accounts — [NFR]**
   It is about security, so it is not functional.
3. **Tally remains the system for payments — [Constraint]**
   It is fixed; we cannot change it.
4. **Garages will email estimates as PDFs — [Assumption]**
   It is just an idea for the future, not stated in the case.

---

## A8 — INVEST / user story critique

### 1. "As a developer, I want a job_cards table so that I can store repairs."
- **V:** No value to a business user; it's a technical task.
- **N:** It dictates the solution (a table) instead of leaving room to discuss.
- **T:** A user can't check whether it works.

### 2. "As a user, I want a fast and easy app so that maintenance is better."
- **V:** "User" is vague and "maintenance is better" isn't tied to a KPI.
- **E:** The team can't size "fast and easy".
- **S:** It's too broad to finish in one sprint.
- **T:** "Fast" and "easy" have no pass/fail measure.

### 3. "As accounts, I want the full Tally integration with all vendor, invoice and payment flows."
- **I:** Depends on the Tally partner, who only takes changes in April (Farah).
- **E:** Too big and unclear to estimate.
- **S:** "All flows" can't fit in one sprint.
- **T:** There's no clear point where it counts as passed.

---

## A9 — Scrum, Kanban, Ready and Done

1. **A story's code is merged and its tests pass, but Farah hasn't seen it. Is it "done"?**
   **No.** Passing tests and merging is not enough. It is done only when it meets the client's acceptance criteria and the client has seen it working.

2. **After go-live, garages report issues at random times. Which fits better, Scrum or Kanban?**
   **Kanban.** Issues arrive at random times, and Scrum works in fixed sprints. Kanban has a continuous flow, and planning is done as needed rather than in sprint planning.

---

## A10 — Delivery models and slicing

1. **The Tally partner only takes change requests in April. Which delivery model fits the Tally integration, and why?**
   A fixed one, so **Waterfall**. It has a fixed date, and changes cannot be made until April.

2. **Definitions**
   - **Walking skeleton** — A blueprint or basic structure of the application that shows the outcome even though most features are not built yet, only the basic and important ones. Example: a structure or model of a car.
   - **MVP (Minimum Viable Product)** — A simple but usable version of the product. Instead of building the whole application with every feature at once, build only the most important features first, release them, and collect feedback to improve. Example: building an e-commerce clothing website where the client first wants the payment methods working and the home page with collections.
