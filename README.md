# Skill Pack - 2026-12-14

Author: Aryanmouli Cherupalli

Fifty new skills, organised in five themed groups of ten. Built from current trends in AI agent reliability and observability, TikTok Shop and live social commerce, AI receptionist automation, AI interview prep for the 2027 job hunt, and household money automation.

## AI Agent Reliability and Observability

- `/agent-trace-reader` - Agent Trace Reader: Reads an agent trace log the user supplies and summarises each step, tool call, and decision point in plain order, flagging gaps where a step has no recorded reason.
- `/eval-drift-detector` - Eval Drift Detector: Compares two eval result sets the user supplies and flags which scores moved, by how much, and which test cases changed outcome, without inventing a cause.
- `/agent-latency-profiler` - Agent Latency Profiler: Profiles latency from timing data the user supplies, ranking the slowest steps and showing each step share of the total time with arithmetic shown.
- `/agent-failure-taxonomy` - Agent Failure Taxonomy: Sorts agent failures the user lists into a clear taxonomy with counts per type, examples quoted from the list, and the most common type highlighted.
- `/tool-call-auditor` - Tool Call Auditor: Audits a list of tool calls the user supplies for missing inputs, duplicate calls, and calls with no clear purpose, listed in call order.
- `/agent-slo-planner` - Agent SLO Planner: Drafts service level objectives for an agent from goals the user states, with a measure, a target the user sets, and a review cadence for each objective.
- `/prompt-regression-tracker` - Prompt Regression Tracker: Tracks prompt changes the user logs, linking each version to the test result the user recorded for it, so a regression can be traced to a version.
- `/agent-incident-timeline` - Agent Incident Timeline: Builds a timeline from incident notes the user supplies, in time order, with open questions listed separately where the notes give no answer.
- `/hallucination-incident-log` - Hallucination Incident Log: Logs a hallucination incident from details the user supplies, recording what was claimed, what was correct per the user, and a follow up check to add.
- `/agent-uptime-report-writer` - Agent Uptime Report Writer: Writes a short uptime report from availability figures the user supplies, with the period, the figures quoted exactly, and any gap in the data named.
## TikTok Shop and Live Social Commerce Operations

- `/tiktok-shop-listing-auditor` - TikTok Shop Listing Auditor: Audits a TikTok Shop listing the user pastes, checking title clarity, missing attributes, and claims that need proof, without inventing product facts.
- `/live-cart-abandon-rescue` - Live Cart Abandon Rescue: Writes a short rescue message sequence for live shoppers who left items in cart, using only the product and timing facts the user supplies.
- `/shop-live-countdown-planner` - Shop Live Countdown Planner: Plans a countdown sequence for a live shopping session, with timed prompts the host reads, built from the schedule the user supplies.
- `/creator-sample-tracker` - Creator Sample Tracker: Builds a tracker for product samples sent to creators, with creator, product, date sent and follow up date only where the user supplies them.
- `/tiktok-shop-return-triage` - TikTok Shop Return Triage: Triages return requests the user lists by reason, sorting them into refund, replace, or review groups with a reason quoted per request.
- `/live-price-drop-announcer` - Live Price Drop Announcer: Writes price drop announcement lines for a live session using only the old and new prices the user supplies, with the saving shown as arithmetic.
- `/shop-affiliate-brief-writer` - Shop Affiliate Brief Writer: Writes a brief for shop affiliates from product facts and terms the user supplies, covering what to show, what not to claim, and the disclosure line.
- `/live-stock-alert-planner` - Live Stock Alert Planner: Plans stock alert moments for a live sale from stock levels the user supplies, with alert wording that never claims stock the user did not state.
- `/tiktok-shop-review-miner` - TikTok Shop Review Miner: Mines shop reviews the user pastes for repeated praise and complaint themes, counting mentions and quoting short examples from the reviews.
- `/shop-live-replay-cutter` - Shop Live Replay Cutter: Plans cuts from a live replay using a moment log the user supplies, picking segments with start and end points taken only from that log.
## AI Receptionist and Front Desk Automation

- `/receptionist-greeting-script` - Receptionist Greeting Script: Writes greeting and opening scripts for an AI or human receptionist from the business facts the user supplies, in warm, short, and formal variants.
- `/appointment-no-show-rescue` - Appointment No Show Rescue: Writes a polite no show follow up message and a rebooking prompt, using only the appointment details the user supplies.
- `/front-desk-faq-builder` - Front Desk FAQ Builder: Builds a front desk FAQ from facts the user supplies, turning each fact into a question and a short answer a receptionist can read aloud.
- `/call-transfer-map-planner` - Call Transfer Map Planner: Maps call topics to the right person or team from a directory the user supplies, with a fallback line when a topic is not in the directory.
- `/receptionist-handoff-note` - Receptionist Handoff Note: Turns shift notes the user supplies into a clean handoff note for the next receptionist, keeping open items and promised callbacks separate.
- `/waiting-room-update-writer` - Waiting Room Update Writer: Writes short waiting room update messages from delay facts the user supplies, calm in tone and never promising a time the user did not state.
- `/after-hours-intake-form-builder` - After Hours Intake Form Builder: Designs an after hours intake form from the information a business needs, listing each field, why it is asked, and what happens next for the caller.
- `/visitor-checkin-flow-planner` - Visitor Checkin Flow Planner: Plans a visitor check in flow from site rules the user supplies, step by step from arrival to host notification, with an exception path.
- `/front-desk-escalation-script` - Front Desk Escalation Script: Writes calm escalation scripts for front desk moments the user describes, with opening, listening, and handover lines for each moment.
- `/phone-menu-redesign-planner` - Phone Menu Redesign Planner: Redesigns a phone menu from the current menu and call reasons the user supplies, keeping it to a short tree with a human option early.
## AI Interview Prep and 2027 Job Hunt Tactics

- `/interview-panel-simulator` - Interview Panel Simulator: Simulates a panel interview using a role and panel makeup the user supplies, asking one question at a time and noting what each answer should prove.
- `/behavioural-answer-scorer` - Behavioural Answer Scorer: Scores a behavioural answer the user pastes against situation, task, action, and result, quoting the answer to show what is present and what is missing.
- `/technical-briefing-prep` - Technical Briefing Prep: Prepares a one page technical briefing before an interview from topics the user lists, with a plain summary prompt and a likely follow up per topic.
- `/interview-week-sprint-planner` - Interview Week Sprint Planner: Plans a focused interview week from interviews and free time the user supplies, spreading prep, rest, and logistics across the days without overloading any day.
- `/questions-to-ask-employer-builder` - Questions To Ask Employer Builder: Builds thoughtful questions to ask an employer from the role and company facts the user supplies, grouped by team, role, and growth, avoiding generic filler.
- `/portfolio-demo-script-writer` - Portfolio Demo Script Writer: Writes a short demo script for walking an interviewer through a project the user describes, with timing, talking points, and a closing line.
- `/application-tailoring-checklist` - Application Tailoring Checklist: Builds a tailoring checklist for one application from a job posting the user pastes, listing keywords and requirements quoted from the posting to cover honestly.
- `/reference-check-prep-planner` - Reference Check Prep Planner: Prepares a reference check brief from facts the user supplies, listing who may be contacted, what role they saw, and what to share with each referee beforehand.
- `/remote-interview-setup-checker` - Remote Interview Setup Checker: Checks a remote interview setup from details the user supplies, covering camera, sound, lighting, backup plan, and a pre call test list.
- `/probation-goal-planner` - Probation Goal Planner: Plans first probation period goals from a new role description the user supplies, with weekly milestones and a review conversation outline.
## Household Money Automation and Subscription Defence

- `/subscription-price-hike-detector` - Subscription Price Hike Detector: Compares old and new subscription prices the user supplies and flags hikes, showing the change and the yearly difference as arithmetic from those prices.
- `/free-trial-expiry-guard` - Free Trial Expiry Guard: Builds a trial expiry guard list from trials the user lists, with end dates only where supplied, a reminder point before each end date, and a cancel checklist.
- `/utility-rate-switch-checker` - Utility Rate Switch Checker: Checks whether switching a utility rate looks worth exploring, using only the current and quoted rates and usage the user supplies, with costs shown as arithmetic.
- `/grocery-price-creep-tracker` - Grocery Price Creep Tracker: Tracks grocery price creep from price lists the user supplies over time, flagging items that rose and showing each change as arithmetic.
- `/auto-renewal-optout-planner` - Auto Renewal Optout Planner: Plans how to turn off auto renewal for services the user lists, with a step checklist per service type and a confirmation note to save after each change.
- `/household-savings-autopilot-planner` - Household Savings Autopilot Planner: Drafts a simple savings autopilot plan from income timing and a savings amount the user sets, never setting an amount for them.
- `/duplicate-charge-hunter` - Duplicate Charge Hunter: Hunts duplicate charges in a statement list the user supplies, grouping identical amounts and dates and flagging likely duplicates for the user to verify.
- `/family-budget-meeting-agenda` - Family Budget Meeting Agenda: Builds a calm family budget meeting agenda from topics and figures the user supplies, with time boxes and a decision list at the end.
- `/subscription-cancellation-script` - Subscription Cancellation Script: Writes a firm and polite cancellation script for a call or chat from service details the user supplies, including a line asking for written confirmation.
- `/daily-skills-help-5` - Daily Skills Help 5: Lists every command in the 2026-12-14 fifty skill pack grouped by theme, with one line per skill, so the user can find the right skill fast.

A Claude skill by Aryanmouli Cherupalli.
