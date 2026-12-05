---
title: "Tiling Trauma"
tags: ["poi", "cycling", "programming"]
date: 2026-12-05T13:00:00+01:00
type: post
---
Welcome to the third installment of this unexpected [mini-series](/tags/poi) about mapping. In the [previous post](/posts/coordinate-compression), we created a custom codec to store a large number of polylines in size-optimized binary files. Now we will put them on the map. It took me three attempts to come up with something efficient enough to run on mobile devices.

## GeoJSON
The [initial version](https://github.com/jsmolka/poi/releases/tag/1.3.0) used the [GeoJSON data source and renderer](https://docs.mapbox.com/style-spec/reference/sources/#geojson) provided by [Mapbox GL JS](https://github.com/mapbox/mapbox-gl-js). It was a breeze to get up and running: decode the binary data and convert it with [Turf.js](https://turfjs.org/). _That was easy_, I thought, and enabled all countries one by one until Chrome looked at me with a frowny face!

![](img/snap.png "Aw, snap! Out of memory! :(")

It seems like the barely used DRAM sitting in my own computer wasn't enough.

> But from a global allocation perspective, actually, it’s quite terrible to have everybody have a bunch of the world’s limited supply of DRAM sitting in their own computer. And, being used 5% of the time. You want maximum utilization in the cloud if you’re trying to deal with this very supply constrained environment.
>
> <cite>Sam Altman</cite>

I wanted to present some accurate numbers here, but the heap size reported by Chrome and its RAM usage in the task manager don't match up at all. So I am skipping this part. Suffice to say, this isn't the solution we are looking for.

## deck.gl
The [next version](https://github.com/jsmolka/poi/releases/tag/1.4.0) used [deck.gl](https://deck.gl/), a GPU-powered data visualization framework. Its [path layer](https://deck.gl/docs/api-reference/layers/path-layer) can render polylines, but showing all of them at full detail simultaneously leads to performance problems on lower-end hardware. So we move over to the [tile layer](https://deck.gl/docs/api-reference/geo-layers/tile-layer) [^title] and dynamically create tiles optimized for the current zoom.

[^title]: I came up with the title of this post while writing the deck.gl implementation. It sounded nice and kept the alliteration theme of the series going. The final implementation doesn't even use tiles.

The workflow looks something like this:

1. Decode the binary data and transfer it to a web worker
2. Build a [spatial index](https://github.com/mourner/flatbush) and calculate [Douglas--Peucker](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm) weights
3. Build zoom-optimized 512x512 pixel tiles on demand
4. Render the tiles as individual path layers

Here is what it looks like at low zoom:

![](img/tiles-eu.png "Tiles at low zoom")

The time it takes to generate tiles is heavily dependent on the zoom, because they always have the same pixel dimensions. Therefore, tiles at a low zoom contain more data. A tile covering the whole of Germany is built in around 100 ms, while one at high zoom needs less than a millisecond.

![](img/tiles-de.png "Tiles at medium zoom")

I thought this was the final version until I tested it on my smartphone. The performance was horrible. I guess my old gaming PC [^specs] is a bad benchmark. So we have to go even deeper down the performance rabbit hole.

[^specs]: AMD Ryzen 9 5900X, RTX 2080, 32 GB DDR4

## custom.gl
As always with code: less is more. External libraries are great for increased development speed and reduced mental load, but sometimes handwriting a custom solution for the hot path is worth it when performance really matters. By nature, it will skip unnecessary abstractions and focus on the main task at hand. In our case, rendering hundreds of thousands of polylines on a map.

Here is the new workflow:

1. Decode the binary data
2. Create levels of detail for low, medium and high zoom
3. Optimize the polylines for the zoom using [simplify.js](https://github.com/mourner/simplify-js)
4. Recursively chunk the polylines into quadrants
5. Render chunks within the map viewport

This is what it looks like for Germany:

![](img/chunks-de.png "Chunks of Germany")

Chunks are recursively divided into quadrants until each one contains less than 250,000 line segments. This prevents lag at high zoom on lower-end hardware. During rendering, the bounds of each chunk are compared to the current viewport, and the ones outside of it are skipped.

```js
for (const chunk of this.lod.chunks) {
  if (intersects(this.map.getBounds(), chunk.bounds)) {
    gl.bindBuffer(gl.ARRAY_BUFFER, chunk.segmentBuffer);
    // Rendering in progress...
    gl.bindBuffer(gl.ARRAY_BUFFER, null);
  }
}
```

Chunks look nice and uniform for rectangular countries but can become pretty interesting for elongated or island-containing ones. Spain has the Canary Islands in the Atlantic, which extends the bounding box far into the South:

![](img/chunks-es.png "Chunks of Spain")

But nothing beats France with its overseas [territories](https://en.wikipedia.org/wiki/Overseas_territory_(France)) and [departments](https://en.wikipedia.org/wiki/Overseas_departments_and_regions_of_France):

- [Saint Pierre and Miquelon](https://en.wikipedia.org/wiki/Saint_Pierre_and_Miquelon) in the North Atlantic Ocean
- [French West Indies](https://en.wikipedia.org/wiki/French_West_Indies) in the Caribbean
- [French Guiana](https://en.wikipedia.org/wiki/French_Guiana) in South America
- [French Polynesia](https://en.wikipedia.org/wiki/French_Polynesia), [Wallis and Futuna](https://en.wikipedia.org/wiki/Wallis_and_Futuna), and [New Caledonia](https://en.wikipedia.org/wiki/New_Caledonia) in the South Pacific Ocean
- [French Southern and Antarctic Lands](https://en.wikipedia.org/wiki/French_Southern_and_Antarctic_Lands), [Réunion](https://en.wikipedia.org/wiki/R%C3%A9union), and [Mayotte](https://en.wikipedia.org/wiki/Mayotte) in the Indian Ocean

Here it is in all its chunky glory:

![](img/chunks-fr.png "Chunks of France")

## Conclusion
And that's about it. The data is compressed with a [custom codec](/posts/coordinate-compression), and the performance is acceptable on lower-end hardware. An ideal version of poi would use [custom vector tiles](https://docs.mapbox.com/mapbox-tiling-service/guides/), but those would take it a step too far and don't work well with the restrictions imposed on the project:

- [100 MB](https://vercel.com/docs/limits#general-limits) static file limit on Vercel
- Automatic updates with GitHub actions

Endings are hard. Bye.
