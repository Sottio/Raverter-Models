# Raverter model downloads

Public, versioned model assets for Raverter. This repository does not contain
Raverter's application source, developer-only Flux models, credentials, or user media.

## Depth engine: Depth Anything V2 Small INT8

[Release and assets](https://github.com/Sottio/Raverter-Models/releases/tag/depth-v1.0.0)

[Download the ONNX model](https://github.com/Sottio/Raverter-Models/releases/download/depth-v1.0.0/depth-anything-v2-small-int8.onnx)

- File: `depth-anything-v2-small-int8.onnx`
- Size: **27,258,801 bytes** (about 26 MiB)
- SHA-256: `fcf51f1b230362b28690bb9d1809bf0431f29cad20534e3f589bd7285547f20d`
- Packaging: individual files; **no ZIP or extraction step**
- License: Apache-2.0, with upstream attribution in `NOTICE.txt`

The release also contains `depth-manifest.json`, `SHA256SUMS.txt`,
`LICENSE-APACHE-2.0.txt`, and `NOTICE.txt`.

Raverter's current downloader consumes a single ONNX file. Download the model
from the versioned URL, verify its byte count and SHA-256 before installing it,
and keep the license and attribution available to recipients. The manifest records
518-pixel model input sizing, a multiple-of-14 constraint, and RGB normalization.
Image preparation and output interpretation belong to the application runtime;
the release does not make a new device-performance or inference-quality claim.

## Provenance

- Original: [Depth Anything V2 Small](https://huggingface.co/depth-anything/Depth-Anything-V2-Small)
- Export: [ONNX Community](https://huggingface.co/onnx-community/depth-anything-v2-small)
- Weights are mirrored without modification; only the filename is changed.
- Exact upstream revisions and complete attribution are recorded in `NOTICE.txt`.
- No upstream endorsement is implied.

Use pinned release URLs in the app. Do not replace assets under an existing
version tag with different weights; publish a new version and corresponding hash.
