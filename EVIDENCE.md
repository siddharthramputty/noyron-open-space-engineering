# First exhibit validation record

Maintainer replay, 2026-12-27. Exhibit revision [7235473](https://github.com/siddharthramputty/noyron-open-space-engineering/commit/72354730a20f726bd31c13ab0c38474f4de1713d). Clean public clone on Windows, Chromium 159.0.8154.113 via Playwright.

## Replay

1. Clone the project and check out the revision above.
2. Open index.html directly in the browser at 320 CSS pixels wide.
3. Focus **Rotate right**, press Enter, and confirm the model changes. Check that the page fits horizontally.
4. Select each part label and follow its source link to the matching entry. Repeat using keyboard controls.
5. Repeat with external requests disabled and record any failures. The external primary source pages will require connectivity when opened.

The maintainer clean-clone run produced a changed canvas after keyboard rotation, three source links, no horizontal overflow, and zero attempted external HTTPS requests while opening and rotating the exhibit. An earlier local run at the same source revision exercised all three label toggles and verified that each source anchor resolved. These checks establish browser behavior in the tested environment. Independent review and visitor comprehension remain pending.

## Public reference comparison

| Criterion | Observed in the exhibit | Public reference and limitation |
| --- | --- | --- |
| Traceability | Three component labels have separate source entries tied to named sections. | The [SpaceX Falcon 9 overview](https://www.spacex.com/vehicles/falcon-9/) supplies the terminology for the fairing and stages. The exhibit illustrates those concepts with original geometry. |
| Replay | A clean clone opened as a local HTML file and the tested interaction worked with external requests blocked. | The [LEAP 71 Noyron overview](https://leap71.com/Noyron/) describes a proprietary computational engineering model and its iteration process. This comparison concerns what can be replayed from our published exhibit. LEAP 71's internal workflow was outside the test. |
| Accessibility | Keyboard rotation and label selection were exercised. The exhibit fit at 320 CSS pixels in the clean replay. | The primary sources were used for annotation checks. A comparative accessibility test and an assistive-technology review remain pending. |
| Clarity | Each illustrated part can be highlighted separately and has a visible text explanation. | The [SpaceX overview](https://www.spacex.com/vehicles/falcon-9/) provides the public terminology. Visitor comprehension is an open test. |

Append independent results through the [first exhibit review](https://github.com/siddharthramputty/noyron-open-space-engineering/issues/1). Include the revision, environment, observed results, and discrepancies.
