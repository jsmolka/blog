---
title: "Tiling Trauma"
tags: ["poi", "cycling", "programming"]
date: 2026-11-28T20:06:12+01:00
type: post
---
Welcome to the third installment of this unexpected [mini series](/tags/poi) about mapping. In the [previous post](/posts/coordinate-compression), we created a codec to store a large number of polylines in size-optimized binary files. Now we will put them on the map. It took me three attempts to come up with something efficient enough to run on mobile devices.

## GeoJSON
The [initial version](https://github.com/jsmolka/poi/releases/tag/1.3.0) used the [GeoJSON data source and renderer](https://docs.mapbox.com/style-spec/reference/sources/#geojson) provided by [Mapbox GL JS](https://github.com/mapbox/mapbox-gl-js). It was a breeze to get up and running: decode the binary data and convert it with [Turf.js](https://turfjs.org/). _That was easy_, I thought and enabled all countries one by one until Chromed looked at me with a frowny face!

![](img/snap.png "Aw, snap! Out of memory! :(")

It seems like the barely used DRAM sitting in my own computer wasn't enough.

> But from a global allocation perspective, actually, it’s quite terrible to have everybody have a bunch of the world’s limited supply of DRAM sitting in their own computer. And, being used 5% of the time. You want maximum utilization in the cloud if you’re trying to deal with this very supply constrained environment.
>
> <cite>Sam Altman</cite>

I wanted to report some accurate numbers here, but the heap size reported by Chrome and its usage displayed in the task manager don't match up at all. So I am skipping this part. Suffice to say, this isn't the solution we are looking for.

## deck.gl
The [next version](https://github.com/jsmolka/poi/releases/tag/1.4.0) used [deck.gl](https://deck.gl/), a GPU-powered data visualization framework. Its [path layer](https://deck.gl/docs/api-reference/layers/path-layer) can render polylines, but showing all of them at full detail simultaneously leads to performance problems on lower end hardware. So we move over to the [tile layer](https://deck.gl/docs/api-reference/geo-layers/tile-layer) [^title] and dynamically create tiles optimized for the current zoom.

[^title]: I came up with the title of this post while writing the deck.gl implementation. It sounded nice and kept the alliteration theme of the series going. The final implementation doesn't even use tiles, so there's that.

The workflow looks something like this:

1. Decode the binary data and transfer it to a web worker
2. Build a [spatial index](https://github.com/mourner/flatbush) and calculate [Douglas--Peucker](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm) weights
3. Build zoom-optimized 512x512 pixel tiles on demand
4. Render the tiles as individual path layers

Here is what it looks like at low zoom:

![](img/tiles-eu.png "Tiles at low zoom")

The time it takes to generate tiles is heavily dependent on the zoom, because tiles always have the same pixel dimensions. Therefore, tiles at a low zoom contain more data. A tile covering the whole of Germany takes around 100 ms to build, while a tile at a high zoom takes less than a millisecond.

![](img/tiles-de.png "Tiles at medium zoom")

I thought this was the final version, but then I tested it on my smartphone and the performance was horrible. I guess my computer [^specs] is a bad benchmark for performance. So we have to go even deeper down the rabbit hole.

[^specs]: AMD Ryzen 9 5900X, RTX 2080, 32 GB DDR4

## custom.gl
As always with code: less is more. Nothing beats the performance of elegant and well thought out code or even code that didn't run in the first place. Libraries are fine for abstraction and time efficiency of the scaffolding, but sometimes hand writing the hot path makes sense when performance matters.

Here is the new workflow:

1. Decode the binary data
2. Create three LODs for low, medium and high zoom
3. Each layer is optimized for a certain zoom level with [simplify.js](https://github.com/mourner/simplify-js)
4. Each layer is recursively chunked into quadrants until it contains less than 250,000 segments
5. Render chunks within the current map viewport

Here is what is looks like for Germany:

![](img/chunks-de.png "Chunks of Germany")

The chunks are recursively divided into quadrants until each one contains less than 250,000 segments. This prevents lag at high zoom on lower end hardware. During rendering, the bounds of each chunk are compared to the map's current viewport.

```js
for (const chunk of this.lod.chunks) {
  if (intersects(this.map.getBounds(), chunk.bounds)) {
    gl.bindBuffer(gl.ARRAY_BUFFER, chunk.segmentBuffer);
    // Rendering in progress...
    gl.bindBuffer(gl.ARRAY_BUFFER, null);
  }
}
```

Chunking looks nice and uniform for rectangular countries, but can become interesting for elongated or island-containing ones. Spain has the Canary Islands in the Atlantic, which extends the bounding box far into the South:

![](img/chunks-es.png "Chunks of Spain")

But nothing beats France with its overseas [territories](https://en.wikipedia.org/wiki/Overseas_territory_(France)) and [departments](https://en.wikipedia.org/wiki/Overseas_departments_and_regions_of_France):

- [Saint Pierre and Miquelon](https://en.wikipedia.org/wiki/Saint_Pierre_and_Miquelon) in the North Atlantic Ocean
- [French West Indies](https://en.wikipedia.org/wiki/French_West_Indies) in the Caribbean
- [French Guiana](https://en.wikipedia.org/wiki/French_Guiana) in South America
- [French Polynesia](https://en.wikipedia.org/wiki/French_Polynesia), [Wallis and Futuna](https://en.wikipedia.org/wiki/Wallis_and_Futuna), and [New Caledonia](https://en.wikipedia.org/wiki/New_Caledonia) in the South Pacific Ocean
- [French Southern and Antarctic Lands](https://en.wikipedia.org/wiki/French_Southern_and_Antarctic_Lands), [Réunion](https://en.wikipedia.org/wiki/R%C3%A9union), and [Mayotte](https://en.wikipedia.org/wiki/Mayotte) in the Indian Ocean

Here it is in all its chunked glory:

![](img/chunks-fr.png "Chunks of France")

## Conclusion
That's where I draw the line. The data is [heavily compressed](/posts/coordinate-compression) and the performance is good on lower end hardware and smartphones. An ideal version of poi would make use of [custom vector tiles](https://docs.mapbox.com/mapbox-tiling-service/guides/), but that would be taking it a step too far. It also doesn't work with the two hard project restrictions:

1. [100 MB](https://vercel.com/docs/limits#general-limits) static file limit on Vercel
2. Data updates using GitHub actions

Endings are hard. This is one of the worst. Bye.
