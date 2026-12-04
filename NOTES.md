# Serova patient portal

A patient portal for Gordon Freeman, built from the supplied case.

Live: https://serova-patient-portal.vercel.app/

## Stack

Figma / Next.js / React / TypeScript / Tailwind / d3 / Vitest / Claude / Cursor

## Trying both paths

1. You can respond to the scan report request from three places: the main notification on Overview, the calendar, and the scan section on Results. After you send a response, all three show it's awaiting review.
2. Reset, then answer "No, I need help getting it" and send. The same sections will say help was requested.

To reset, use Reset demo in the footer. It clears the draft, the uploaded file and the submission. The test files (scan-report.pdf, earlier-report.pdf, unsupported.txt) are linked in the footer too.

## Approach

Some patients read everything, some are too tired to. Each page starts with a plain sentence, and the details behind each chart are one click away.

- Overview goes in order of urgency: what's needed from me, what my team said, three figures, a calendar of care so far and what's planned, then my case so far. Care team is at the end of the page. I wasn't sure about contact or messaging, so I left it out.
- Results holds the blood, immune and scan results. Charts are open here, since anyone on this page came for the measurements.
- Molecular profile is different enough from the other results that I gave it its own page. Gene activity and the cell map sit behind a toggle. Gene activity is the default because the T cell charts link to it. I tried a 3D cell map with the samples layered on top of each other, but the data is a 2D map, so the depth would have been made up. One map per sample shows which sample had what more clearly. Happy to show you if you're curious.
- The scan report is a task instead of a dedicated tab. It sits at the top of Overview in orange to show it needs attention, and opens a short flow: one question, that path's fields, a check screen, and a confirmation. Once it's sent, the status changes everywhere it appears.
- The data rules from the README (below detection isn't zero, not measured isn't zero, sample D is enriched, and so on) are written next to each chart.
- One font weight, and no red or green on results, so no number reads as good, bad or alarming.
- The palette starts from the brand's slate and warm off-white, and I added to it instead of using the brand's ochre and coral. Orange is the main addition: it says "this needs you" without the alarm of red, and it sits well beside the slate. It only appears while the request is open. Each measure also keeps one color: plum for tumor DNA, blue for immune response.

## Tradeoffs

- Overview shows one measurement, the latest blood result. It's the number a patient looks for first (an assumption I'd want to confirm), but it's seen without its chart, so Dr. Kleiner's note sits right above it.
- Mobile got less attention because of time. It works, but it isn't as refined as the desktop version.
- Only the seven largest cell types get a filter button on the cell map. The rest are still on the map and in the table.

## What I'd do next / Considerations

- Spend time with the team on the science and the clinical workflow, so the explanations are clear. I want to be able to explain the science to a 5-year-old.
- Full lab reports for each blood panel and immune test or the ability to export raw data.
- A history of requests from Serova and messages from the team, so a patient can look back at what they were asked and what they sent.
- A way to contact the care team that isn't a request.
- Test the copy with patients and a clinician, especially the lines about what a result doesn't mean.
- A warm brand color to convey care and move away from a clinical feel.