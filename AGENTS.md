# AGENTS.md — SimTuti

## Scope and working baseline

These instructions apply throughout the SimTuti repository. The project is **SimTuti – Meesters van het Water**, an educational isometric water-management simulation set in the Land van Maas en Waal. The starting historical setting is circa 1320; the long-term progression moves through medieval, wind, steam and electrification eras. The initial development baseline is v054, stored in `index.html` on `main`.

Always inspect the current repository and existing implementation before modifying anything. Do not rely on an older local copy. Preserve existing gameplay, assets and user-approved behavior unless the task explicitly changes them. Treat these guidelines as constraints, not as instructions to implement additional features unasked.

## Architecture and compatibility

- Preserve the standalone HTML/CSS/JavaScript game and its current entry point `index.html`. Avoid new build steps, external dependencies or backend services unless explicitly approved.
- Reuse existing rendering, state, navigation, input and asset-loading mechanisms where practical. Keep changes targeted and maintainable; avoid unrelated rewrites.
- Keep interface text and existing language support consistent. Preserve the official SimTuti branding, subtitle and existing logo proportions.
- Never commit secrets, credentials or personal data. Do not introduce tracking or external runtime dependencies without approval.

## Historical and geographical integrity

- Use circa 1320 as the reference for the medieval map, buildings, harbors, roads, dikes and technologies. Do not introduce later-period objects into this era unless explicitly requested.
- Verify historical claims against credible sources when feasible. Distinguish documented facts from plausible artistic reconstructions. Record uncertain assumptions in the change summary.
- Maintain the existing map orientation, geographic relationships, bounds and coordinates. Preserve historically grounded locations and avoid arbitrary shifts.
- Keep the Maas and Waal visually wide enough for two boats to pass. Water and wave movement on both rivers must follow the established east-to-west flow, not reverse direction.
- Preserve the north arrow to the left of the navigation buttons and its established compact scale. Preserve pan, zoom and map bounds; avoid accidental off-map navigation.

## Isometric assets and placement

- Use consistent isometric projection, perspective, ground-plane scale, lighting and subtle shadows. Keep backgrounds transparent and avoid white rectangular artifacts.
- Maintain consistent footprints, ground anchoring and visual scale across buildings. Prevent overlap of ground footprints with other buildings, roads or waterways where inappropriate; allow legitimate connections such as bridges and harbors.
- Reuse the existing randomized house variants and settlement diversity. Preserve the placement and scale of churches, castles, huts and harbors.
- Retain the moat and drawbridge at Batenburg castle and the wooden fence with an opening around the chapel at Bergharen unless intentionally changed.
- Optimize image sizes and formats without introducing visible quality loss or breaking transparency. Respect third-party asset rights.

## Performance and responsiveness

- Prioritize fast first render and responsive interaction on desktop, tablet and phone. Show the existing branded loading indicator during expensive initialization; never leave an unexplained blank screen.
- Profile actual bottlenecks before major architectural changes. Reuse cached assets, avoid redundant DOM/render updates and unnecessary allocations in animation loops, and minimize expensive per-frame work.
- Use animation scheduling appropriate to the existing renderer; pause unnecessary work when hidden. Preserve animation direction, timing and visual quality.
- Test both portrait and landscape layouts, mouse and touch input, zoom and pan. Ensure controls are accessible and not clipped or obscured by the map.

## Validation checklist

Before delivering a change, inspect the diff and run all applicable existing checks. Where available, perform browser smoke tests covering:

- Initial load, loading indicator, map rendering and absence of unexpected console errors.
- Pan, zoom, navigation, map boundaries, north arrow and correct water-flow direction.
- Transparent sprites, scale, placement, ground-footprint collisions and existing landmarks.
- Desktop, tablet and phone layouts in portrait and landscape as applicable.
- Existing gameplay and any directly affected mechanics.
- No significant regression in load time, responsiveness or file size.

If an environment cannot run a browser or other required tests, explicitly state which checks were not run. Never claim unperformed tests passed.

## Versioning and Git workflow

- Use the existing sequential vNNN version convention for gameplay changes; the next such version after v054 is v055 if no newer version exists. Keep displayed version identifiers consistent and update README when the release baseline changes. Documentation-only changes do not require a game-version increment.
- Use clear, focused commit messages. Prefer a separate branch and pull request for substantial changes; do not merge or deploy without the maintainer's instruction. A direct commit to main is appropriate when explicitly requested.
- Never force-push, rewrite history, overwrite unrelated files or silently remove features. Keep the existing playable baseline recoverable.
- Summarize changed files, version, tests performed, known limitations and any assumptions. Keep release and production deployment separate unless explicitly requested.

## Licensing

The project software is provided under PolyForm Noncommercial License 1.0.0. Preserve `LICENSE` and applicable notices. Do not relicense code or third-party assets without permission. Do not describe the project as OSI-approved open source.
