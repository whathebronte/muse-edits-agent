# Handoff: current run

The living state document for the run in flight. Updated at every checkpoint, so a disrupted run is picked up cold from the last completed checkpoint, without rebuilding or re-spending voice credits. One run at a time: when a run closes, its final state is copied into the run log and this file starts over.

## Run

- Run: [night or job name]
- Started: [date, time]
- Driver session: [chat or session name]
- Status: [scouting / building / parked / delivered]

## Checkpoints

- [ ] Scouted
- [ ] Planned
- [ ] v1 built
- [ ] Review in
- [ ] v2 built
- [ ] Exported
- [ ] Delivered

## Per set state

| Set | Slot | Clips staged | Voice | State | Notes |
| --- | --- | --- | --- | --- | --- |
| 1 | Benchmark | | | | |
| 2 | Fresh | | | | |
| 3 | Experiment | | | | |

## Park marker

- Parked: [no / yes]
- Parked for: [the real job that took the driver]
- Parked at checkpoint: [checkpoint name]
- Parked at: [time]

When practice parks for a real job, this marker is written before the app is yielded. The real job's delivery step checks this file as its final step: if a marker is present, it clears the marker and re-dispatches the practice run from the recorded checkpoint.

## Blockers and retries

- [blocker or transient failure, what was retried, outcome]
