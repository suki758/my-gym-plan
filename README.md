# My Gym Plan v3.1 — Home C Family Circuit

This update is based directly on MyGymPlan-v3.0.zip. Install by copying **all files and directories** into the existing GitHub Pages repository, keeping the same HTTPS origin and path. Do not delete browser site storage. **Export a JSON backup before updating.**

## Schedule and workouts

- **Tuesday**: Gym B, unchanged.
- **Thursday**: Gym A, before badminton, unchanged.
- **Other days**: Activity recorder remains the automatic selection. **Home C** is an optional manual override, suggested for Saturday or Sunday, not automatically scheduled.
- **Home C**: a family-friendly, moderate workout capped at about 30 minutes. Four-minute warm-up; two or three rounds of seated band row, bodyweight squat, incline push-up and dead bug; four-minute play finisher. Optional adult-only doorway-bar hang if and only if the installation is verified. Short mode uses two rounds, standard mode three.
- **Family mode**: displays safe, child-friendly tasks alongside the adult workout, not child exercise prescriptions. The children should not use the pull-up bar, and do not need resistance bands or weights.

## Tracking

- Uses the unchanged `gymPlanV1` localStorage key with new `v3|YYYY-MM-DD|C` entries and stable exercise identifiers. Existing A/B entries and history are not deleted or migrated. Home C entries are saved in the same version-3 history format with `day: "C"`.
- Band selection is logged as a named color (yellow/purple/other), **not a numerical weight**. Band resistance is not calibrated; colors should not be assumed equivalent across manufacturers. Repetitions, seconds, completion, and RIR are recorded as appropriate. Progression recommendations do not automatically change resistance.
- The service worker precaches all existing assets plus twelve offline Home C pictogram and movement-guide SVGs. No third-party image service or GPS permission is required.

## Safety and limitations

- Inspect bands and keep them away from faces; keep feet firmly in place for seated rows. Children can pretend to row or count repetitions rather than use tensioned bands.
- Use only a stable fixed support for incline push-ups; avoid moving chairs and slippery floors.
- The photographed doorway bar is a potential fall hazard. **Only adults** should use a verified correctly installed and appropriately rated bar; there is no need to use the bar to complete Home C.
- The new Home C movement diagrams are original simplified SVG instructional sketches, not anatomically validated images. Full v3 anatomical guides for Gym A and B remain unchanged.
- The 30-minute cap is a target, not a timed lockout; exercise durations depend on effort and rest.

### Publish from Linux

Extract the ZIP into the existing `my-gym-plan` directory, then run:

```bash
git status
git add .
git commit -m "Add Home C family workout to My Gym Plan"
git push origin main
```

Open the installed app online, reload to allow the service worker to update, then test Home C and a backup export. Your existing GitHub Pages settings and URL do not need to change.
