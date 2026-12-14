# RouteLogic Velocity · Future-State Journey

**Persona** · Fleet dispatcher at a mid-sized third-party logistics provider  
**Goal** · Get route changes to drivers in time to keep deliveries on track.

```mermaid
flowchart LR
    A["1. Find route"] --> B["2. Reassign driver"] --> C["3. Track delivery"] --> D["4. Confirm handoff"]
```

1. **Find the active route**
   - **User Action** · Open active routes → Find the route that needs attention.
   - **Internal State** · See the route and assigned driver → Feel oriented under pressure.
   - **Pain Point Addressed** · Keep enterprise tools in dedicated areas → Reduce clutter during live dispatch.

2. **Reassign the driver**
   - **User Action** · Select a driver and send → Update the assignment and notify the driver.
   - **Internal State** · Review the route and recipient → Feel confident sending the change.
   - **Pain Point Addressed** · Notify from the route screen → Remove the manual WhatsApp relay.

3. **Track update delivery**
   - **User Action** · Check delivery status → See whether the driver’s app received the revised route.
   - **Internal State** · Distinguish pending from delivered → Know whether the update is still in transit.
   - **Pain Point Addressed** · Push the update on reassignment → Reduce time driving the old route.

4. **Confirm the handoff**
   - **User Action** · Check driver acknowledgment → Confirm the driver has seen the change.
   - **Internal State** · See the acknowledgment → Move on confidently to the next dispatch decision.
   - **Pain Point Addressed** · Surface unacknowledged changes → Follow up on handoffs that still need attention.

**Competitive advantages over WhatsApp**

- Reassign and notify in one action → Save time on every route change.
- Open the revised route from the alert → Reduce conflicting instructions.
- Track delivery and acknowledgment on the dispatch board → Make pending handoffs visible.
