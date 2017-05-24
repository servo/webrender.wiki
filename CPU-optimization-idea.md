Optimization plan
-----------------

Background
----------

I've been doing some profiling of WR CPU/GPU performance on a number of real world sites. I have written up a plan for CPU optimization below, so that (a) I can get some feedback and see if it makes sense (b) So that there is a larger context to the incremental PRs I'll start landing towards this.

Broadly speaking, GPU performance is fine - it's typically 2-4 ms/frame on my machine and we know how to improve that (basically: move more pixels into the opaque pass).

The main optimization I want to address is CPU time per frame for large (long) pages. The work that WR does per display item is cheap, but we end up doing this work on *a lot* of items up front, which adds up. What I'm planning to do is defer a lot of the work that WR does on the CPU for each display list, until the items become visible on screen by scrolling.

Current implementation
----------------------

Right now, a CPU frame looks roughly like:

When a new DL is received:

1) Deserialize the DL via bincode / iterator.
2) Add all the DL items to FrameBuilder.
3) FrameBuilder allocates a spot in the gpu store, and generates the CPU/GPU structs for each item.

Per frame:

1) Calculate visibility.
2) Prepare visible prims for render (e.g. texture cache requests, clip mask updates).
3) Generate render task tree.
4) Build batches.
5) Upload gpu stores to GPU - complete GPU store is copied to compositor thread and re-uploaded per frame.

How can we improve this?
------------------------

* The only work we do up front is building the clip-scroll tree, and getting the local rects for each primitive, so that we can do the initial visibility pass.
* Make the GPU stores act as an LRU cache - they only hold the last few frames worth of visible primitive data.
* We update the GPU stores incrementally (via unsynchronized / fenced map buffer perhaps) - save copy time, upload time.
* We defer all the work of creating the GPU structs for each item up front. Instead, they are built on demand as items become (a) visible and (b) are not in the GPU caches.
* In the loooong term, we would plan to remove adding DL items to the FrameBuilder at all. Instead, we'd just build the clip-scroll tree with an index buffer and primitive rects, and then generate the GPU items from the deserialized DL, on demand, as items become visible and are not already in the cache.

Conclusion
----------

* I expect some dramatic performance improvements to CPU time with these changes - we should be dealing with much, much less memory on the CPU, and uploading less GPU data per frame.
* There shouldn't be any external, user visible changes - this should change internals only.
* The changes can be done incrementally, I'd aim to land this work over a month or so as a series of independent patches.
* A benefit of this change is that we don't have to work out up front exactly how much GPU space is needed per primitive, which might simplify some future improvements / features.
