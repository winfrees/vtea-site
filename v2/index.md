---
title: VTEA 2.0 (napari)
nav_order: 2
permalink: /v2/
---

# VTEA 2.0

VTEA 2.0 is in development and has not been released. It is a new application in Python, built on the [napari](https://napari.org) image viewer.

It grows out of IBIF napari, which already includes VTEA's analysis methods. You can use [IBIF napari](https://github.com/CU-IBIF/Napari_Cellpose) today, and its [user guide](https://github.com/CU-IBIF/Napari_Cellpose/blob/main/src/ibif_napari/manual/README.md) describes every section below.

## What it does

| Step | What you can do |
|:--|:--|
| Open | Nikon ND2, Zeiss CZI, Leica LIF and TIFF files, with channels and voxel sizes read from the file |
| Process | Register stacks and deconvolve before segmenting |
| Segment | Find cells or nuclei in 2D or 3D with Cellpose, StarDist, or threshold and watershed |
| Measure | Volume, position and intensity in every channel, for cells, nuclei, cytoplasm and structures inside them |
| Classify | Gate on plots or on the image, cluster, build a tree of phenotypes, or train a classifier |
| Explore space | Neighbourhoods, distances between cell types, and trajectories |
| Repeat | Save the analysis as a protocol and run it on many datasets, on a GPU server or a cluster |

It also traces filaments such as neurons and microtubules.

## When it is released

Install instructions, tutorials and the full user guide will be on this page. Until then, [VTEA 1.x for Fiji]({{ '/v1/' | relative_url }}) is the released version.
