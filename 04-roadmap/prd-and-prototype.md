# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** Driver Alert Notifications: Instantly notify drivers of route reassignments, enable one-tap acknowledgment, and provide dispatchers with real-time, timestamped acknowledgment status.
- **My finalized Must-Haves (after overriding the AI):** 1. Instant push notifications triggered when an active route reassignment is saved.
2. Notifications sent to the correct assigned driver, with clear route change details.
3. One-tap driver acknowledgment within RouteLogic, when safe to interact.
4. Real-time acknowledgment status (Pending/Acknowledged) visible to dispatchers.
5. Timestamp tracking for every eligible reassignment, including those never acknowledged, to measure the two-minute primary metric.
- **What I demoted from Must → Should/Won’t, and why:** Must → Should: Direct navigation to the updated route from the push notification. The driver can still review the updated route through the existing RouteLogic interface and acknowledge it without a dedicated deep link. Removing this enhancement reduces implementation complexity without compromising the core feature goal.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** My PRD explicitly defines what counts as a successful acknowledgment: the assigned driver must confirm the route change in RouteLogic within 120 seconds of the dispatcher saving it. Simply receiving or opening a notification does not count, and unacknowledged reassignments remain in the denominator. A vague brief would have missed this distinction, potentially resulting in misleading success metrics.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The prototype revealed that my PRD did not explicitly define what happens when a driver comes back online after a failed notification. I clarified that reconnecting does not automatically mean the notification was received. The reassignment must remain Pending until a valid acknowledgment occurs, while notification retries remain a Should-Have. This prevents false confirmations and protects metric accuracy.
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://lovable.dev/preview/7MgeOOBVKxKR0pogeIUe6Pp5ablxI3Ny
