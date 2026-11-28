# Cell profiles

One file per robot cell: `<cell>.md`. List:

- the robot, cameras and runtimes, with the state frame each runtime logs and where each starts the robot;
- the real datasets, with their recording period or room;
- where the twin's configs, calibration docs and scripts live, mapped to each skill;
- cluster caveats (link the autohpc cluster profile, and add only what's twin-specific);
- the facts that cost time once.

Never store secrets. A profile that names private datasets, models or tools belongs in the twin's own (private)
repo, not here: point to it, for example `<twin repo>/docs/AUTOTWIN_PROFILE.md`.
