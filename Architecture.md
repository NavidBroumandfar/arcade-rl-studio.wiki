# How an experiment stays traceable

The command starts a named profile in a separate process. A SQLite registry records events as they happen. The larger files, including checkpoints and frames, remain on disk. Identifiers and file digests connect an evaluation to the right model.

| Question | Record to inspect |
| --- | --- |
| Which experiment was requested? | Run identifier, profile and configuration. |
| What did the run produce? | Metrics and checkpoint tied to that run. |
| How was a checkpoint scored? | Evaluation protocol and individual episodes. |
| Can I replay this model? | Playback manifest and verified frames. |

## Comparing two checkpoints

The `checkpoint_evaluate` profile uses the CPU and ten fixed seeds from 1000 through 1009 with exploration turned off. Before comparing results, check the task, evaluation settings and model identifiers. Then look at the individual episodes alongside the aggregate. One unusually good episode can move an average.

The [named profiles](https://github.com/NavidBroumandfar/arcade-rl-studio#named-profiles) describe the training and evaluation runs. The [dashboard and API](https://github.com/NavidBroumandfar/arcade-rl-studio#dashboard-and-api) expose the linked records.

[Overview](https://github.com/NavidBroumandfar/arcade-rl-studio/wiki) · [Run walkthrough](https://github.com/NavidBroumandfar/arcade-rl-studio/wiki/Walkthrough)
