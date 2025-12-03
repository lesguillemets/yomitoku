# Network Requests and Privacy

This document describes all network/internet requests that YomiToku can make, and addresses privacy concerns regarding document processing.

## Summary

**YomiToku does NOT send any information about your usage or the documents you process to external servers.** All document processing (OCR, layout analysis, table recognition) happens entirely locally on your machine.

## Network Requests Made by YomiToku

### 1. Model Downloads from Hugging Face Hub

YomiToku connects to Hugging Face Hub **only once** during the first execution to download AI model weight files. This is the only network activity performed by the tool.

**When it happens:** First time you run YomiToku or any of its modules.

**What is downloaded:**

| Model | Hugging Face Repository |
|-------|------------------------|
| Text Detector | `KotaroKinoshita/yomitoku-text-detector-dbnet-v2` |
| Text Recognizer | `KotaroKinoshita/yomitoku-text-recognizer-parseq-middle-v2` |
| Layout Parser | `KotaroKinoshita/yomitoku-layout-parser-rtdtrv2-v2` |
| Table Structure Recognizer | `KotaroKinoshita/yomitoku-table-structure-recognizer-rtdtrv2` |

For lite/efficient mode, additional lightweight models may be downloaded:

| Model | Hugging Face Repository |
|-------|------------------------|
| Text Recognizer (Tiny) | `KotaroKinoshita/yomitoku-text-recognizer-parseq-tiny` |

**What is NOT sent:**

- No usage statistics or telemetry
- No document content or metadata
- No user information or identifiers
- No error reports or crash logs

### 2. No Other Network Activity

YomiToku performs **no other network requests** during normal operation:

- ❌ No telemetry or analytics collection
- ❌ No document content transmission
- ❌ No usage tracking
- ❌ No phone-home functionality
- ❌ No automatic update checks

## Offline Usage

YomiToku can operate completely offline after the initial model download. You can also pre-download models to enable offline usage from the start:

```bash
download_model
```

This downloads all required model files to a local directory (`KotaroKinoshita/`). Place this folder in your working directory, and YomiToku will use these local models without any internet connection.

See [Installation - Using YomiToku in Offline Environments](installation.en.md#using-yomitoku-in-offline-environments) for more details.

## Data Privacy Guarantee

- **All OCR processing is local:** Your documents never leave your machine
- **No cloud processing:** Unlike some OCR services, YomiToku processes everything locally
- **No data collection:** We do not collect, store, or transmit any information about your documents or usage
- **Open source:** You can verify these claims by reviewing the source code

## Third-Party Library Considerations

YomiToku depends on several third-party libraries. While YomiToku itself does not make network requests beyond model downloads, some dependencies may have their own behaviors:

- **Hugging Face Hub (`huggingface_hub`):** Used for model downloads. May send anonymous usage statistics to Hugging Face unless disabled via environment variables.
- **PyTorch (`torch`):** Does not make network requests during inference.
- **ONNX Runtime (`onnxruntime`):** Does not make network requests during inference.

To disable Hugging Face Hub telemetry, you can set:

```bash
export HF_HUB_DISABLE_TELEMETRY=1
```

## Source Code Verification

The network-related code in YomiToku can be found in:

- `src/yomitoku/cli/download_model.py` - Manual model download utility
- `src/yomitoku/base.py` - Model loading via `from_pretrained()`
- Model files: `src/yomitoku/models/*.py` - Use `PyTorchModelHubMixin` for Hugging Face integration

All processing code in `src/yomitoku/` operates entirely locally without any network communication.
