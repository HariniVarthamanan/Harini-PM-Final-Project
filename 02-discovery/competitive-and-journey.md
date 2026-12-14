# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** A fleet dispatcher at a mid-sized third-party logistics provider who coordinates active delivery routes and reassigns drivers as conditions change.
- **Goal, what is this user ultimately trying to achieve?:** Get route changes to drivers in time for them to act and keep deliveries on track.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** The dispatcher reassigns a route, but the driver sees the change 10–15 minutes later, after they’ve already driven the wrong way. The dispatch team relies on WhatsApp to coordinate changes. UXR-02 · BUG-2044
- **External tools, the outside platforms or tools the user is forced to use:** A WhatsApp group shared by dispatchers and drivers for communicating route changes.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** 1. . Reassign the route in the fleet platform.
2. Relay the change to the driver through the WhatsApp group.
3. The driver follows the updated instructions from WhatsApp while the app can still show the old route. The interview confirms use of the group. Steps 2 and 3 describe the inferred handoff.
- **Core frustration, the exact moment the process feels most “broken”:** The dispatcher has already reassigned the route, but the driver is heading the wrong way before the change appears in the app. Dispatch has to relay the same change through a second channel to keep deliveries on track.
- **The evidence, a specific quote or behavior from the research that proves this:** I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system.” UXR-02. The bug report records an 8–15 minute delay and no push notification for route changes. BUG-2044
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/HariniVarthamanan/Harini-PM-Final-Project/blob/main/02-discovery/route-logic-velocity-journey-map.md
