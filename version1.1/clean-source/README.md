# VectorOPS Technical Disclosure v1.1

## Context-aware visual scoring for live video, recordings, and image collections

David Boyce and Laetitia Gerard · Adventure Ready Consulting

This supplement documents the VectorOPS workflow that combines classical candidate generation, local image-text scoring, and optional cloud review. It describes Drone / UAV and ground camera inputs, visible-light and thermal processing, source time, still-image adapters, and arbitration between live and recorded work. The GitHub release records the publication date.

## 1. Source and scan context

A live source is a network stream. A recorded source is an MP4 or a presentation-time sequence prepared from a still collection. Source configuration provides the camera viewpoint (aerial or ground), image type (Color or Thermal), and, when applicable, the thermal display palette. An investigation profile provides the object terms and scene instructions. The operator may add free-form terms. Viewpoint is a camera property. Image type and palette may be overridden for a single scan or upload independently of the camera subscription.

Recorded work uses an immutable settings snapshot taken at job creation. This allows a visible-light live feed and a thermal recording associated with the same camera to be processed with different settings. A browser playback choice does not change the camera sensor or stream address. In the disclosed implementation the operator supplies the image type. Detection does not infer a change of sensor mode from grayscale pixels.

## 2. Candidate generation and timing

Decode a sampled frame and associate the result with its source timestamp. On a live feed, the most recently available sample is eligible when the worker is ready. Work that cannot keep pace may skip frames while video transport continues. In recorded processing the time axis is the recording's presentation timeline. A fixed scan interval chooses one eligible second per interval. An adaptive interval can be selected from a discrete set using recent measured scoring time. A simple implementation measures the first completed scoring result, retains a weighted average, and chooses the smallest supported interval that meets or exceeds that average. Saved coverage can identify previously analyzed source seconds.

OpenCV proposes image regions before invoking the embedding model. Visible-light frame analysis proposes spatially localized candidates. Thermal analysis can threshold a grayscale representation, locate connected contours, group nearby components, and reject implausibly small or large regions. For ordinary White Hot input, bright components are candidates. For Black Hot, invert the grayscale discovery image before applying the same logic. Preserve the original visible frame and palette for review. Screen-space exclusions can mask persistent overlays such as timestamps and camera labels. Keep region geometry in source-pixel coordinates when a reduced-resolution discovery image is used.

## 3. Local scoring and suppression

Keep an image-text model worker loaded across frames. The implemented model family is Google SigLIP 2. For a frame, rank the proposals and carry a bounded number of crops or polygons to the worker. Construct text candidates from profile object labels, investigation phrases, background descriptors, and context variants. Preserve whole expressions such as “yellow jacket”. A context variant appends an aerial or ground viewpoint and a visible-light or thermal description. A known palette can qualify the thermal phrase. A palette-neutral phrase can be used when the polarity has not been established.

Score each eligible crop against the set of text candidates. Retain evidence such as the best label, prompt variant, score, and region geometry. The local score is a model match, with no claim that it is calibrated as an operational detection probability. One implementation can rescore smaller neighborhoods inside a promising parent region while preserving the parent-child association. The review may use the smaller region for high-detail evidence and the parent or uncropped frame to provide context.

Suppress similar proposals in the same image and, with a bounded lookback, repeated observations across images. The retained region is tied to the source timestamp and context. Different policies can favor an investigation phrase or keep a separate general finding when it is relevant to the operating profile. A repeated observation may still be useful if the system finds materially different evidence or a different target.

## 4. Optional cloud review and publication

A review policy can hold a qualified local result for cloud verification before promoting it. The Cloud request contains structured profile, investigation, viewpoint, image type, and, when known, palette context. A cropped or masked image shows the region being evaluated. A wider frame can provide nearby evidence. Keep descriptions of the region and the surroundings separate so an object outside a crop does not validate the crop itself.

For visible-light search and rescue, the request may ask for clearly visible clothing or equipment colors. For thermal scenes, ask for shape, posture, and contrast. A palette describes the display mapping and cannot establish actual clothing color. An unknown palette is sent without claiming bright or dark regions are warmer. The review response and its evidence can be preserved with the local match and the media location. A result may be shown as possible or confirmed under the applicable policy.

## 5. Shared adapter for still collections

Sort still images in the order chosen for the job. Convert mixed image formats to a compatible frame size without stretching them and prepare a seekable, one-image-per-second recording. Keep a manifest with source image identities and the offset of each still. If a decoder needs an end pad, record the authoritative image count separately and schedule only those seconds. The recorded worker can therefore run the same crop discovery, scoring, suppression, and review for each still.

The beta Orthomosaic adapter opens a GeoTIFF, divides it into configurable overlapping raster windows, and records tile order, source raster offsets, and tile extents. It sends the resulting tile sequence through the same recorded adapter. A custom tile list can restrict which offsets are scanned. Tile geometry can document the relationship to the original raster without assuming the prepared video itself holds geographic information.

## 6. Shared capacity and job continuity

Where an Engine can analyze one source at a time, a recorded upload can transfer independently of live playback. With operator consent, an Engine can yield live detection when the recording is ready, run the recorded job, and resume live detection afterward. The operator can prioritize live detection over active recorded work. Use durable job and delivery receipts so a retry can resume or preserve an input instead of reporting a scan as complete before its results and playback are retained.

For a rescan, the recorded settings and requested sampling interval are job data. An available local copy can be used after the assigned Engine verifies the source. If neither a staging copy nor a verified Engine copy is available, request the original file again.

## 7. Worked example

A five-second fixed scan of a 21-second aerial thermal MP4 targets source times 0, 5, 10, 15, and 20 seconds. The job records White Hot and Search & Rescue, independent of the camera's current live settings. At a target time, propose hot contour regions, score the crops against human and background phrases with aerial and thermal context, suppress similar regions, and optionally submit the retained crop and surrounding frame for cloud review. A resulting finding refers to the sampled source offset.

A three-image collection instead creates offsets 0, 1, and 2 seconds and uses all three offsets. The adapter retains the original filename for each source image, even if the transfer or presentation format assigns a different name. In an orthomosaic collection, tile number 2 maps to offset 1 second and retains its raster window in the tiling manifest.

## References

- [Google SigLIP 2 model card](https://huggingface.co/google/siglip2-base-patch16-224)
- [VectorOPS public application releases](https://github.com/Adventure-Ready-Consulting/vectorops-releases/releases)

Copyright © 2026 David Boyce and Laetitia Gerard. All rights reserved. This disclosure supplements the earlier VectorOPS disclosures.
