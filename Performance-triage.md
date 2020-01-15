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

## caching (GPU): 
 - bug 1463318: (flow.org) 1400 instances of the same text shadow rendered in the alpha pass). Probably also need some caching on the CPU side to avoid traversing the items every time.
 - bug 1528376: Expensive blur and blend not cached.
 - bug 1550796: Big image with various filters not cached.
 - bug 1552318
 - bug 1579977: Clipped off-screen pictures not cached.
 - bug 1529103: Gradients are not cached.
 - bug 1519718: Picture caching doesn't seem help much and even adds more overhead than it saves.

Action items:
 - bug 1548396: Support picture caching on child pictures.
 - Improve picture-caching invalidation.

## picture caching and invalidation
 - bug 1589307: skip caching tiles when caching costs more than it helps.
 - bug 1594454: picture caching adds overdraw with full-screen video

## Too many render targets
 - bug 1517926:
 - bug 1560671
 - bug 1568877
 - bug 1577337
 - bug 1580864
 - bug 1549734: reduce render task resolution when we use too much memory
 - bug 1518995: preverve-3d and clipping causing a lot of intermediate targets
 - bug 1562369: 17 color targets
 - bug 1455346: 19 color targets
 - bug 1522262: 20 color targets
 - bug 1580264: 12 color targets
 - bug 1520217: google maps, 20 color targets
 - bug 1451112: 30 color targets
 - bug 1597326: Only allocated dedicated surfaces for children of a preserve-3d context if they intersect


Note: Some of these could be seen as caching issues since we don't always have a choice but to use a lot of intermediate surfaces to render certain things, and we don't necessarily cache them today.

Action items:
 - Caching child picture would likely help.
 - We don't have a general solution for this at the moment. Is that an architectureal flaw?

## Batching (alias: wr-batching)
 - bug 1480945: poor batching, interleaved text run and image draw calls that don't overlap.
 - bug 1530511: 2k draw calls.
 - bug 1585716: use a geometry shader to avoid breaking batches between picture caching tiles.
 - bug 1457806: 650 draw calls.
 - bug 1457683: 8k draw calls (moire demo).

Action items:
 - Add a "multi-brush" shader that can render at least text and images.

## clipping
 - bug 1517940
 - bug 1518995
 - bug 1560671: Lots of large clips.
 - bug 1579977: Large gradient clips that could be optimized out, not cached.
 - bug 1583545: Segment large gradient masks.

## Texture uploads
 - bug 1521265
 - bug 1558677
 - bug 1567511: noisy gpu times because of uploads.
 - bug 1598789 - long lines of text in taskcluster log, slow uploads
 - bug 1599558 - pixel format conversion on upload (video)
 - bug 1599502 - slow instance data upload

    
## Render target allocation
 - bug 1561145: Bad jank while scrolling, I suspect caused by texture reallocation.

## GPU times misc / overdraw
 - bug 1504590
 - bug 1558133: Potential optimization for large semi-transparent images.
 - bug 1485534: We lose some opacity info along the way and miss opaque pass optimization.
 - bug 1457683: (Moire demo).
 - bug 1596634: bad GPU times with large blurred video.
 - bug 1598972: opque gradients in alpha pass





# CPU time

## Frame building / incremental computation (alias: wr-frame-building)
 - bug 1501545: Lots of items.
 - bug 1512789: Lots of items.
 - bug 1525061: The baseline CPU cost of animating anything is high.
 - bug 1562433: After scene building we re-do a lot of work.
 - bug 1596046: Too many vector allocations/reallocations during frame building.
 - bug 1596054: picture::TileNode::update_dirty_rects can take 10% of frame build times
 - bug 1604670: use SIMD.

Action items:
 - Profile and fix some of the thousand cuts.

## Display list building
 - bug 1480964: 70% of the content MT time spent building the DL, frame building is also rather expensive.
 - bug 1501545: (lots of items)
 - bug 1533135:
 - bug 1416082: nsIFrame::IsThemed is expensive to build
 - bug 1605155: picture-in-pitcure over-invalidation

Action items:
 - bug 1558926 - Display list interning.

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

## Tooling (alias: wr-perf-tools)
 - bug 1583841: Smart profiler
 - bug 1583884: Show the number of tiles in the profiler HUD.
 - bug 1594492: Show color passes instead of targets.
 - bug 1605283: Improve invalid region debugging/testing.

## TODO (untriaged)
 - bug 1543478
 - bug 1557733
 - bug 1582896: use angle extension to avoid blits in some cases.
 - bug 1581571: rendering caused by background setTimeout?
 - BUG 1525420: css fps demo. preserve-3d planes not cached, blending.
 - bug 1600971 - WebGL + WebRender = slow
 - bug 1562370 - vector image and preserve-3d
 - bug 1603637 - glyphs re-reasterized every frame during pinch-zoom


