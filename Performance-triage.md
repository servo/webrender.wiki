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



# CPU time

## Scene building
 - bug 1582621: scene building and motionmark Multiply.
 - bug 1508116: gmail slow scene building.




# Blob images

These bugs mostly affect SVG rendering.

## Blob layerizaion or invalidation
 - bug 1585781: changing the bounds of opacity containers invalidates the whole container.
 - bug 1477371: (https://creativecluster.lu/) bad layerization (lots of layers) + invalidation causing lots of texture uploads.
 - bug 1594768: Too many layers.
 - bug 1514047: Way too many layers.
 - bug 1519622: Too many layers, everything gets invalidated.
 - bug 1580864: Lots of invalidation.
 - bug 1450375: likely affected by container size change issue.

Action items:
 - Fix the invalidation from container bounds changes, no clear plan.

## Blob tiling issues
 - Bug 1599214: Large SVG pattern allocated/rendered for each tile.

## Slow blob recording
 - bug 1450402: Cache paths? No evidence we need it.
 - bug 1447839: we build both the skia path and the recorded path.
 - bug 1587827: Stop building display items for SVG elements.
 - bug 1557069

## blob rendering optimizations:
 - bug 1566942: Malloc contention while rasterizing the tiles because of nested filters.
 - bug 1567291: Malloc contention while rasterizing the tiles.
 - bug 1568027: Super slow rasterization, lots of filters.
 - bug 1590708: cargo build times output SVG - slow rasterization, UI freezes

## blob fallback
 - bug 1552405: Shadow filter causes elements to be blobs and scrolled synchronously.
 - bug 1551733: Large SVG filters as blobs.
 - bug 1555356: google docs - we use blobs even though we don't need to.
 - bug 1583545: Render gradient masks directly in wr.
 - bug 1578964: Expensive blur SVG filter.
 - bug 1415001: Native widget fallback (mac).
 - bug 1493466: Large expending circle.
 - bug 1606771: lots of slow blob fallback from "border-image-repeat: round"

Action items:
 - bug 1595799: Use regular display items when possible to render SVG elements.
 - Support more types of filters and primitives in WebRender.





# Frame/event scheduling

These bugs tend to only be problems when "something is slower than it should be" and have a tendency to have a multiplying effect on small issues. For example slow blob rasterization is kind of bad, and when it accidentally delays glyph rasterization and blocks frame building it becomes bad ten-fold.

 - bug 1487864: Frame scheduling (alias frame-scheduling)
 - bug 1497090: Sync hit testing blocks the main thread.
 - bug 1587713: Ensure blobs don't block hit testing by being rasterized on the backend thread.
 - bug 1494163: glyph rasterization blocks if rayon workers are busy.
 - bug 1595767: Don't use rayon to rasterize a small number of glyphs.
 - bug 1560579: Replace rayon.
 - bug 1600219: investigate not blocking on GPU work (or less).

Action items:
 - bug 1487864 - Figure out a better frame throttling/scheduling scheme.
 - Make hit testing more asynchronous.
 - Avoid using rayon on the render backend thread.




# Misc

## Inefficient display list
 - bug 1508116: invisible gradients and gradients with constant color

## Complex pages
 - 1527964: general render backend slowness, vector allocations.
 - 1512789
