# Trace one run from training to playback

Use a local checkout with the dependencies in the [quick start](https://github.com/NavidBroumandfar/arcade-rl-studio#quick-start). These commands assume that the repository’s environment has already been prepared with uv.

```bash
uv run arcade-rl run --profile smoke_pipeline
uv run arcade-rl serve --host 127.0.0.1 --port 8000
```

The second command starts a local service. Keep it on your own machine and open the dashboard on port 8000.

## What to inspect

1. Locate the new run by its identifier. The short profile covers 256 transitions.
2. Follow the run to its saved checkpoint, then open the linked evaluation. This profile uses one greedy episode, where the model takes the action it scores highest.
3. Look at the 24 recorded frames. Check that they belong to the same model you just inspected.
4. Compare this with an older run whose original files are unavailable. A missing replay should remain unavailable wherever the underlying frames cannot be verified.

The alternative `pixel_catch_pipeline` uses a different environment to exercise the same workflow. Its score belongs to a different task, so comparing the two raw scores would be misleading.

[Overview](https://github.com/NavidBroumandfar/arcade-rl-studio/wiki) · [Reading a model comparison](https://github.com/NavidBroumandfar/arcade-rl-studio/wiki/Architecture)
