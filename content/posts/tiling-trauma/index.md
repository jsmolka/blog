---
title: "Tiling Trauma"
tags: ["poi", "cycling", "programming"]
date: 2026-11-28T20:06:12+01:00
type: post
---

Welcome the third installment of this unexpected [mini series](/tags/poi) about mapping. In the [last episode](/posts/coordinate-compression), we created a codec to store a large number of polylines in size-optimized files. In todays episode, we will put them on the map. I took me three attempts to come up with something efficient enough to run on mobile devices, so I will discuss each one of them and its pros/cons.

## GeoJSON
The [first version](https://github.com/jsmolka/poi/releases/tag/1.3.0) used Mapbox's own [data source and renderer](https://docs.mapbox.com/style-spec/reference/sources/#geojson). It was easy to implement: decode the binary data and convert it to GeoJSON with [Turf.js](https://turfjs.org/). _That was easy_, I thought and enabled countries one by one until Chromed looked at me with a frowny face!

![](img/snap.png "Aw, snap! Out of memory!")

It seems like the barely used DRAM sitting in my own computer wasn't enough.

> But from a global allocation perspective, actually, it’s quite terrible to have everybody have a bunch of the world’s limited supply of DRAM sitting in their own computer. And, being used 5% of the time. You want maximum utilization in the cloud if you’re trying to deal with this very supply constrained environment.
>
> <cite>Sam Altman</cite>

I wanted to report some precise numbers here, but the heap size of Chrome and its usage displayed in the task manager don't match up at all. So I am skipping this part. Suffice to say, this isn't the solution we are looking for.

## deck.gl
The [next version](https://github.com/jsmolka/poi/releases/tag/1.4.0) used [deck.gl](https://deck.gl/), a GPU-powered data visualization framework. Its [path layer](https://deck.gl/docs/api-reference/layers/path-layer) can render polylines, but showing all of them at full detail simultaneously leads to performance problems on lower end hardware. So we move over to the [tile layer](https://deck.gl/docs/api-reference/geo-layers/tile-layer) [^title] and dynamically create tiles for the map's current viewport.

[^title]: I came up with the title of this post while writing the deck.gl implementation. It sounded nice and kept the alliteration theme of the series going. The final implementation doesn't even use tiles, so there's that.

The workflow looks something like this:

1. Decode the binary data and transfer it to a web worker
2. Build a [spatial index](https://github.com/mourner/flatbush) and calculate [Douglas--Peucker](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm) weights
3. Build zoom-optimized 512x512 pixel tiles on demand
4. Render the tiles as individual path layers

Here is what it looks like at low zoom:

![](img/tiles-eu.png "Tiles at low zoom")

The time it takes to generate tiles is heavily dependent on the current zoom level, because they stay the same size. Therefore, tiles at a low zoom contain more data. A tile covering the whole of Germany takes around 100 ms to create and a tile at high zoom levels takes between one and ten milliseconds.

![](img/tiles-de.png "Tiles at medium zoom")

<!--
## custom.gl
- As per usual with code. Less is more and less is faster (when moving from tiles to GL)
- More control about what is being done

## Vector Tiles
The next step here would be creating proper vector tiles.
https://docs.mapbox.com/mapbox-tiling-service/guides/
But this doesn't fit into the workflow (GitHub action to update -> deployment on Vercel)
-->

