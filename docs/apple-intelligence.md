# Apple Intelligence and other built-in AI: technical sources

Last checked: 2026-12-20.

## The models (third generation, 2026)

- A family of five Apple Foundation Models built with Google. They range from on-device models up to server models that run on Private Cloud Compute (PCC).
- The flagship on-device model, AFM 3 Core Advanced, is a sparse 20B-parameter model. Each request uses only 1–4B parameters.
  - Its full weights live in flash storage.
  - It loads the experts a request needs into DRAM on demand.
- Apple said a full technical report with benchmarks would follow "later this summer." I couldn't confirm that it has come out.

Source: [Introducing the Third Generation of Apple's Foundation Models](https://machinelearning.apple.com/research/introducing-third-generation-of-apple-foundation-models)

## Previous generation (2024)

- A ~3B-parameter on-device model, plus a larger server model on PCC.
- The technical report goes deep on training, adapters and evaluation. It's still useful background.

Source: [Apple Intelligence Foundation Language Models](https://machinelearning.apple.com/research/apple-intelligence-foundation-language-models)

## Private Cloud Compute

- Apple says user data sent to PCC is never stored or shared with anyone, including Apple.
- Researchers can verify the server software through published images and attestation.
- In 2026 PCC expanded to Google Cloud systems with NVIDIA GPUs for the heaviest workloads.

Sources:
- [Expanding Private Cloud Compute](https://security.apple.com/blog/expanding-pcc/)
- PCC security guide: <https://security.apple.com/documentation/private-cloud-compute>

## What developers can use (Foundation Models framework, WWDC26)

| | On-device model | PCC server model |
|---|---|---|
| Context window | 4K tokens | 32K tokens |
| Reasoning levels | — | Yes |
| Cost | Free | Free for eligible developers: App Store Small Business Program, under 2M first-time downloads |

- The framework also lets apps plug in a third-party LLM provider behind the same API.

Sources:
- [What's new in the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/241/)
- [Build with the new Apple Foundation Model on Private Cloud Compute](https://developer.apple.com/videos/play/wwdc2026/319/)
- [Bring an LLM provider to the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/339/)
- [Foundation Models framework docs](https://developer.apple.com/documentation/foundationmodels)
- [Platforms State of the Union – WWDC26](https://developer.apple.com/videos/play/wwdc2026/102/)

## Other built-in AI frameworks (not branded "Apple Intelligence")

| Framework | What it does |
|---|---|
| Vision | Image analysis, text recognition (OCR), object and face detection |
| Speech | On-device speech recognition |
| Natural Language | Tokenization, language ID, sentiment, embeddings |
| Translation | On-device translation between languages |
| Core ML | Running your own models on the Neural Engine, GPU or CPU |

All of these are documented at <https://developer.apple.com/documentation>.

For a plain-English feature list, see <https://www.apple.com/apple-intelligence/>.
