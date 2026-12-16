# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A fleet dispatcher at a mid-sized third-party logistics provider who coordinates active delivery routes and reassigns drivers as conditions change.
- **Primary success metric (M3), your leading indicator:** Percentage of active route reassignments acknowledged by the assigned driver in RouteLogic within 2 minutes, measured from the moment the dispatcher saves the change. Include every eligible reassignment in the denominator, including those never acknowledged.
- **Moment of misery (M2), the specific friction blocking the goal:** The dispatcher reassigns a route, but the driver sees the change 10–15 minutes later, after they’ve already driven the wrong way. The dispatch team relies on WhatsApp to coordinate changes.
- **Guardrail metric (M3), what must not drop or break:** Manager Reporting CSAT stays at or above 4.5/5. Managers use Financial Reporting heavily (86% of manager daily active users in Snapshot 1), so this protects a capability they already value.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** 1. B1 - I’d pre-fill the fields RouteLogic already has data for and let coordinators review them before submitting. Compliance takes 14.6 minutes versus a 3-minute benchmark, the largest time gap in the daily workflow.
2. B6 - I’d start with alerts for live route changes. Drivers sometimes see reassignments 10–15 minutes late, so dispatchers use WhatsApp to relay them. I’d pair the alert with an in-app acknowledgment so dispatchers can see when drivers have received the change.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I increased B1's value from 2 to 3 based on the 11.6-minute compliance time gap and B2's value from 1 to 2 based on the 18% daily reporting completion rate. I reduced B4's value from 3 to 2 because the M2 interviews indicate that the critical friction occurs after route reassignment, not during dashboard navigation.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. The AI correctly assigned the Sales-driven B8 Fleet Analytics Manager View a value of 1. My available M2 findings do not establish a need for additional manager analytics to solve the dispatcher's problem. I retained existing Financial Reporting as a guardrail rather than expanding its scope. No explicitly Engineering-driven request was identified in the backlog.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The AI underweighted B1. Compliance checks have a 48% workflow completion rate and take 14.6 minutes against a 3-minute benchmark. This warrants greater consideration as a secondary opportunity, although B6 remains the highest priority because it directly addresses the primary metric.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** Break B6 into three focused deliverables: 1. Instant push notifications for route reassignments, 2. One-tap driver acknowledgment, and 3. Real-time acknowledgment status for dispatchers, including timestamp tracking.
- **What I cut, and the “no” I’m protecting the scope from:** I cut Smart Daily Report Auto-Fill (B2), Mobile-First Coordinator Dashboard (B4), Contextual AI ETA Display (B7), and Fleet Analytics Manager View (B8). I am saying no to unnecessary AI complexity, broad UI redesigns, and Sales-driven scope creep that do not directly improve driver acknowledgment within two minutes.
- **Prototype/roadmap screenshot link (paste into your deliverables):** file:///Users/harini/Downloads/Education/Product%20School/PM%20Foundations/RouteLogic-Velocity-Roadmap.html
