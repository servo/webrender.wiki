The performance triage is moving to https://wiki.mozilla.org/Platform/GFX/perf_triage

# Meta bugs and aliases

- [wr-perf](https://bugzilla.mozilla.org/show_bug.cgi?id=wr-perf) - Main WebRender performance meta-bug.
- [wr-batching](https://bugzilla.mozilla.org/show_bug.cgi?id=wr-batching) - Batching efficiency/performance.
- [wr-frame-building](https://bugzilla.mozilla.org/show_bug.cgi?id=wr-frame-building) - Frame building performance.
- [wr-perf-tools](https://bugzilla.mozilla.org/show_bug.cgi?id=wr-perf-tools) - Tools to investigate WebRender performance.
- [qr-talos-perf](https://bugzilla.mozilla.org/show_bug.cgi?id=qr-talos-perf) - Talos performance regressions.
- [wr-perf-p1](https://bugzilla.mozilla.org/show_bug.cgi?id=1607452) - High priority items.
# GPU/Renderer time

A mix of different types of issues that lead to slow GPU times or command submission (renderer).

## render graph:
 - bug 1521015: Lots of redundant text shadows.
 - bug 1556166: Overdraw from first rendering an image into a render task instead of sampling from the texture cache. Would be fixed by being able to sample from arbitrary textures in all render tasks.


## picture caching and invalidation
 - bug 1589307: skip caching tiles when caching costs more than it helps.
 - bug 1594454: picture caching adds overdraw with full-screen video

## clipping
 - bug 1517940
 - bug 1518995
 - bug 1560671: Lots of large clips.
 - bug 1579977: Large gradient clips that could be optimized out, not cached.
 - bug 1583545: Segment large gradient masks.

    
## Render target allocation
 - bug 1561145: Bad jank while scrolling, I suspect caused by texture reallocation.

