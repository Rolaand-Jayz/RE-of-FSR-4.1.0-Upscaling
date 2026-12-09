# FSR 4.1.0 — Static Reverse-Engineering Notes

> **Evidence-driven research record. Runtime claims are intentionally bounded.**

This repository documents a static structural analysis of the ML-based FSR 4.1.0 temporal upscaler: extracted weight blobs, shader and pass catalogs, data-layout reconstruction, and provider-DLL dispatch analysis from Ghidra, DXIL and raw x86-64 disassembly, plus the tooling to re-check the results.

> **RESEARCH ONLY. NOT A DROP-IN REPLACEMENT.** Nothing here is validated for game runtime use, is a supported replacement DLL, or is shown to be functionally equivalent to AMD's binary. Do not deploy it outside research environments.

The work is AI-assisted: the project owner (GitHub alias `Rolaand-Jayz`) directed the analysis and AI tooling produced the scripts and documents. Treat every claim as something to verify with the commands below, not as an authority.

## Claim ceiling

This repository supports **static extraction and static structural analysis only.** It does **not** establish:

- runtime pass order
- runtime descriptor bindings
- runtime CBV values
- runtime tensor-offset use
- functional equivalence to AMD's DLL
- deployability as a replacement implementation

Every finding carries one of these tags (defined in [VALIDATION_STATUS.md](VALIDATION_STATUS.md)):

| Tag | Meaning |
|:---|:---|
| `STATIC-REPRODUCIBLE` | Reproducible from committed static artifacts (hash match, binary parse, automated check). Not runtime-observed. |
| `STATIC-INFERRED` | Derived from disassembly or decompilation; not confirmed by runtime instrumentation. |
| `PLAUSIBILITY-CHECK` | A parse or structural check of internal consistency, not of runtime behavior. |
| `BOUNDED-REBUILD` | Partial reconstruction with explicit scope limits. |
| `RUNTIME-NOT-OBSERVED` | No runtime evidence exists; a native D3D12 capture is required. |

[VALIDATION_STATUS.md](VALIDATION_STATUS.md) is the canonical source for claim status. If a document conflicts with it, the more conservative assessment wins.

## Scope

- **Covered:** the FSR 4 temporal upscaler (the ML image-reconstruction pipeline) in `amd_fidelityfx_upscaler_dx12.dll` and its data container `fsr_data.dll`.
- **Not covered:** frame generation. FSR 4.1.0 as shipped includes it as a separate component; it was not analyzed.
- **Not redistributed:** the original AMD DLLs, the Ghidra project and decompilation output, and the DXIL/LLVM-IR disassembly. These are excluded by `.gitignore`; see [LEGAL.md](LEGAL.md).
- **Redistributed with a caveat:** the extracted weight blobs under `extracted/` are AMD-derived data, are not MIT-licensed, and carry legal exposure. See [Legal and licensing](#legal-and-licensing).

## Where to start

| If you want to... | Read |
|:---|:---|
| See every finding with its status and gap | [CURRENT_STATUS.md](CURRENT_STATUS.md) |
| Check a claim's tier and confidence | [VALIDATION_STATUS.md](VALIDATION_STATUS.md) and [claims.json](claims.json) |
| Challenge the repo as a skeptic | [HOSTILE_REVIEWER_START_HERE.md](HOSTILE_REVIEWER_START_HERE.md) |
| Follow the shortest validation path | [VALIDATORS_START_HERE.md](VALIDATORS_START_HERE.md) |
| Re-run the verification suite | [REPRODUCING.md](REPRODUCING.md) |
| See what this release includes and excludes | [RELEASE_NOTES.md](RELEASE_NOTES.md) |
| Understand the data-DLL rebuild and what it does not prove | [rebuild/README.md](rebuild/README.md) and [rebuild/section-comparison-explainer.md](rebuild/section-comparison-explainer.md) |
| Provide a native D3D12 capture | [runtime-validation/README.md](runtime-validation/README.md) |
| Contribute | [CONTRIBUTING.md](CONTRIBUTING.md) |
| Understand the legal posture | [LEGAL.md](LEGAL.md) and [RISK.md](RISK.md) |
| Read the motivation (kept apart from the evidence) | [ESSAY.md](ESSAY.md) |

## Verify it yourself

From a clean checkout with Python 3.10 or newer:

```bash
make verify-public
```

This runs `scripts/verify.py`, `rebuild/test_blob_lookup.py` and `scripts/validate_claims.py`, the same checks CI runs (`.github/workflows/verify.yml`). On a clean checkout without any proprietary input, `scripts/verify.py` reports 81 checks: 78 PASS, 0 FAIL, 3 SKIP (the local DLL, the DXIL disassembly directory and the optional HLSL source directory are not supplied).
The committed `verification-report.json` was produced in a reference environment that had the local DLL and DXIL disassembly: 88 checks, 87 PASS, 0 FAIL, 1 SKIP (the optional HLSL source directory).
A `PASS` means only that the scripted predicate succeeded; it is not runtime evidence. See [REPRODUCING.md](REPRODUCING.md) for inputs, expected outputs and failure modes.

## What is established

| Finding | Detail | Status | Claim ID |
|:---|:---|:---|:---|
| 602 DXBC shader blobs cataloged | Enumeration of the embedded compute shaders; 27 are FSR4 model shaders, 575 are other utility shaders and parameterized variants | `STATIC-REPRODUCIBLE` | - |
| 27 model-family DXIL entrypoints | `prepass`, `pass1`..`pass12`, `pass0_post`..`pass12_post`, `postpass`; no `pass13` | `STATIC-REPRODUCIBLE` | `dxil_entrypoints` |
| 3 optional host slots | `rcas`, `spd_autoexposure`, `debug_view` appear in the host descriptor table, not in the DXIL model-family inventory | `STATIC-REPRODUCIBLE` | - |
| 6 weight blobs of 131,072 bytes | Quality, balanced, performance, ultra-performance and native are byte-identical (MD5 `6ccdb68fc828e0bef93fa32fd144c4f6`); DRS differs (MD5 `8e5c042e0c14cca83d56ed13df5f02dd`, 96.1% of bytes differ) | `STATIC-REPRODUCIBLE` | `blob_extraction`, `weight_identity` |
| Weight container layout | 7,208 B FP16 biases, 122,880 B FP8/uint8-like weights, 888 B (222 FP32 values), 96 B padding | `STATIC-REPRODUCIBLE` | `extra_fp32_region` |
| Weight loading differs from 4.0.2 | 4.0.2 embeds weights in shaders; 4.1.0 reads an InitializerBuffer | `STATIC-REPRODUCIBLE` | - |
| Provider dispatch structure | Optional SPD AutoExposure, then a 27-iteration loop, then optional RCAS and Debug View. Control flow is static; per-frame order was never observed | `STATIC-INFERRED` | `pipeline_dispatch_order` |
| Thread groups | All 30 slots use `(32, 1, 1)` per the shader `!dx.numthreads` metadata | `STATIC-REPRODUCIBLE` | - |
| PSO creation table | `FUN_180025990` decoded from raw disassembly: jump table, flag index table, 30-entry descriptor table | `STATIC-REPRODUCIBLE` | - |
| Static resource and constant-buffer maps | Per-slot SRV/UAV/CBV layouts from LLVM IR; semantic names are proposals | `STATIC-INFERRED` | - |
| Tensor offset map | 78 tensors, taken from the 4.0.2 HLSL source and parsed against 4.1.0 blobs; checks plausibility, not runtime addressing | `PLAUSIBILITY-CHECK` | `tensor_offset_map` |
| Network topology | Bottleneck architecture with a symmetric pass layout; kernel sizes are consistent with phi-node counts, not extracted | `STATIC-INFERRED` | `architecture_topology` |
| Weight quantization mechanism | Integer-domain FP8 decode through `atomicCompareExchange`; appears to act as a table read, not confirmed | `STATIC-INFERRED` | `quantization_scheme` |
| Activation function | ReLU via `FMax(x, 0.0)` in DXIL, cross-checked in SPIR-V | `STATIC-REPRODUCIBLE` | - |
| Data-DLL rebuild | Reconstructed C source built with MinGW and compared per section; no byte equality is claimed | `BOUNDED-REBUILD` | `data_dll_reconstruction` |
| Runtime pass order | Not observed | `RUNTIME-NOT-OBSERVED` | `runtime_pass_order` |
| Runtime CBV values | Not observed | `RUNTIME-NOT-OBSERVED` | `runtime_cbv_values` |
| Runtime descriptor bindings | Not observed | `RUNTIME-NOT-OBSERVED` | - |
| Runtime tensor-offset use | Not observed | `RUNTIME-NOT-OBSERVED` | - |

Descriptor-slot labels (`pass_0`..`pass_26`) and DXIL entrypoint names are **separate namespaces**. This repository maps both but does not claim a one-to-one bridge between them. See [docs/pass-index-to-entrypoint-map.md](docs/pass-index-to-entrypoint-map.md).

## Provider DLL: static dispatch analysis

The provider DLL `amd_fidelityfx_upscaler_dx12.dll` (15,605,520 bytes) runs the network; `fsr_data.dll` (893,388 bytes) holds the weights. The dispatch function is `FUN_18000d5b0`. Ghidra's decompilation contains a fixed 27-iteration loop:

```c
// Decompiled from Ghidra
lVar24 = 0x1b;  // 27
do {
    dispatch_per_pass(context, pass_state, threadsX, threadsY);
    lVar24--;
} while (lVar24 != 0);
```

The static order in `FUN_18000d5b0` (`STATIC-INFERRED`; never observed at runtime) is:

1. SPD AutoExposure, before the loop, when auto exposure is enabled
2. 27 model-loop slots (`pass_0`..`pass_26`)
3. RCAS, after the loop, when sharpening is enabled
4. Debug View, after the loop, when the debug flag is enabled

Descriptor-table index order is a different ordering and is not the dispatch order. Conditional flags may reorder or suppress passes at runtime.

### PSO creation: `FUN_180025990`

Ghidra did not decompile this function (344 functions were decompiled; it was not among them), so it was disassembled from the raw binary:

| Structure | RVA | Details |
|:---|:---|:---|
| Jump table | `0x2acac` | 30 entries dispatching to per-pass code |
| Flag index table | `0x1bfc50` | 64 entries mapping config flags to descriptor indices (0-29) |
| Pass descriptor table | `0x115cf0` | 30 entries x 296 bytes (`imul rcx, rax, 0x128`) |

Each descriptor entry holds a shader blob size (DWORD), a DXBC shader pointer (QWORD), then 7 binding groups of 40 bytes.

### The 30 shader blobs

All 30 blobs are distinct by MD5 (30 unique, 0 duplicates). Slots 0-26 are the model loop; 27-29 are the optional host slots. SRV counts and CBV register counts come from `spec/pipeline_spec.json`; blob sizes and hashes from `reports/main_dll_analysis.md`.

| Slot | Label | Blob size (B) | MD5 (first 12) | SRVs | Extra SRV spaces | CBV regs |
|---:|---|---:|---|---:|---|---:|
| 0 | `pass_0` | 19,820 | `fa813b1501c7` | 6 | - | 5 |
| 1 | `pass_1` | 19,884 | `98e3a4b72437` | 6 | - | 6 |
| 2 | `pass_2` | 21,648 | `d99b11628f3b` | 7 | 17 | 6 |
| 3 | `pass_3` | 21,584 | `76fdac8ca3c1` | 7 | 17 | 5 |
| 4 | `pass_4` | 23,336 | `abb9cec4c47d` | 6 | - | 5 |
| 5 | `pass_5` | 26,276 | `cb3ad940c94a` | 6 | - | 6 |
| 6 | `pass_6` | 23,404 | `37998fc070d8` | 6 | - | 6 |
| 7 | `pass_7` | 26,208 | `6859bda414df` | 6 | - | 5 |
| 8 | `pass_8` | 21,740 | `a52c653d1f5c` | 8 | 6 | 6 |
| 9 | `pass_9` | 21,676 | `564efec2abd2` | 8 | 6 | 5 |
| 10 | `pass_10` | 24,856 | `4a85f5300bf4` | 5 | - | 6 |
| 11 | `pass_11` | 24,788 | `0114b73c945c` | 5 | - | 5 |
| 12 | `pass_12` | 21,984 | `33e2e5c24e0d` | 5 | - | 6 |
| 13 | `pass_13` | 21,920 | `c287b4976479` | 5 | - | 5 |
| 14 | `pass_14` | 18,500 | `8b335e65c091` | 5 | - | 6 |
| 15 | `pass_15` | 18,436 | `3829ef86bf37` | 5 | - | 5 |
| 16 | `pass_16` | 20,456 | `3fbb8b9bd3ad` | 6 | - | 6 |
| 17 | `pass_17` | 20,388 | `e144590c77dd` | 6 | - | 5 |
| 18 | `pass_18` | 20,552 | `7756f6dd0508` | 7 | 6 | 6 |
| 19 | `pass_19` | 20,480 | `aeaf1b44d0b2` | 7 | 6 | 5 |
| 20 | `pass_20` | 26,276 | `4d61c10addc6` | 6 | - | 6 |
| 21 | `pass_21` | 26,208 | `c12ca5dfa20c` | 6 | - | 5 |
| 22 | `pass_22` | 23,404 | `c6930a995aab` | 6 | - | 6 |
| 23 | `pass_23` | 19,884 | `5943b34bd00e` | 6 | - | 6 |
| 24 | `pass_24` | 19,820 | `a00a487f3be2` | 6 | - | 5 |
| 25 | `pass_25` | 23,336 | `7e95f96376a7` | 6 | - | 5 |
| 26 | `pass_26` | 21,648 | `f1079dce7c99` | 7 | 17 | 6 |
| 27 | `rcas` | 21,584 | `5c6397e93889` | 7 | 17 | 5 |
| 28 | `spd_autoexposure` | 21,740 | `1f4a33f858b4` | 8 | 6, 17 | 6 |
| 29 | `debug_view` | 21,676 | `4bf4d0a6886c` | 8 | 6, 17 | 5 |

Several slots share a blob size with another slot (for example slots 0 and 24 are both 19,820 bytes) while their contents differ. Size matches are an observation, not evidence of functional symmetry. Full analysis: [reports/main_dll_analysis.md](reports/main_dll_analysis.md). Machine-readable spec: [spec/pipeline_spec.json](spec/pipeline_spec.json).

### Resource binding map (`STATIC-INFERRED`)

Per [spec/pipeline_spec.json](spec/pipeline_spec.json) (`resource_spaces`), written as register `x`, space `y`. Semantic names are proposals; runtime bindings were never captured.

| Type | Register, space | Proposed purpose | Present in |
|:---|:---|:---|:---|
| SRV | 0, 18 | Neural network weights (from `fsr_data.dll`) | all 30 slots |
| SRV | 1, 0 | Input color | all 30 slots |
| SRV | 2, 1 | Motion vectors / reprojection | all 30 slots |
| SRV | 3, 2 | Luma / mask | all slots except 10-15 |
| SRV | 4, 3 | History / temporal | all 30 slots |
| SRV | 5, 4 | Exposure / luma mip | all 30 slots |
| SRV | 6, 6 | Extra feature map | slots 8, 9, 18, 19, 28, 29 |
| SRV | top, 17 | Intermediate | slots 2, 3, 26, 27, 28, 29 |
| UAV | 0, 11 | Scratch buffer | all 30 slots |
| UAV | 1, 0 | Output color | all 30 slots |
| UAV | 2, 3 | Temporary / recurrent output | all 30 slots |
| CBV | 0, 1 | Constant buffer, 80 or 96 bytes | all 30 slots |
| Sampler | 0, 0 | Point clamp | all 30 slots |

Register versus space notation is not consistent across the repository's documents. `docs/shader-internals.md` writes the weight SRV as "space 0, reg 18", while `spec/pipeline_spec.json` records register 0, space 18, and the raw extraction in `spec/resource-bindings.json` records different register and space numbers again for the prepass.
This inconsistency is unresolved; check the JSON artifacts before relying on either orientation.

### Constant buffer layout (`STATIC-INFERRED` for roles; register access is `STATIC-REPRODUCIBLE`)

Each slot reads 5 or 6 registers of 4 x float32 (16 bytes) from one CBV. Registers 0, 1, 2, 4 and 5 are read by every slot; register 3 is read by 15 slots (1, 2, 5, 6, 8, 10, 12, 14, 16, 18, 20, 22, 23, 26 and 28), which therefore use 96 bytes. The other 15 slots use 80 bytes. The split does not follow slot parity.
An earlier version of this README described even slots as 80-byte "pre" passes and odd slots as 96-byte "post" passes; the committed per-slot data does not support that, so the description was removed.

| Reg | Proposed role |
|:---|:---|
| 0 | dispatch dimensions / inverse resolution |
| 1 | jitter / subpixel offset |
| 2 | scaling / transform params |
| 3 | extra params (15 slots only) |
| 4, 5 | additional config |

The meaning of individual float values is only partly known, and CBV values were never captured at runtime.

## Neural network internals (`STATIC-INFERRED` unless noted)

The 27 model shaders are named `fsr4_model_v07_fp8_no_scale_*`: model version 7, FP8 weights, no separate per-tensor scale tensor in the main weight path. The 4.1.0 blob layout still contains the extra 222-value FP32 region consumed by `postpass` (see [docs/extra-params-analysis.md](docs/extra-params-analysis.md)).
All quality presets share one architecture; the five standard presets share byte-identical weights and differ only in dispatch and resolution parameters. The DRS preset is a separately trained set of weights with the same layout.

### FP8 decode via atomics

The shaders issue many `atomicCompareExchange` calls (`dx.op` 79) at constant offsets into a scratch buffer, with a 0x100 stride in one offset family. The working interpretation is that these act as side-effect-free table reads that decode FP8 weight bytes in the integer domain.
This is `STATIC-INFERRED` (confidence 0.7 in [claims.json](claims.json)): the mechanism could instead be a read, a stateful write or a compiler artifact, and it was not observed at runtime. Details and caveats: [docs/shader-internals.md](docs/shader-internals.md) and [docs/activation-lut-analysis.md](docs/activation-lut-analysis.md).

### Pass complexity tiers

Tiers come from DXIL alloca sizes and atomic counts. Kernel sizes are **consistent with** nested-loop and phi-node counts; they are not extracted dimensions.

| Tier | Entrypoints | Role | Atomic ops | Consistent with kernel |
|:---|:---|:---|---:|:---|
| Input | `prepass` | Feature extraction with bilinear sampling | 206 | n/a |
| Small | `pass1`, `pass2`, `pass12` | Convolution | 1,989 | 3x3 |
| Medium | `pass4`, `pass5`, `pass10` | Convolution | 3,296 | 4x4 |
| Large | `pass7`, `pass8` | Convolution (deepest) | 9,088 | 5x4 |
| Special | `pass3`, `pass6`, `pass9`, `pass11` | Unique roles | varies | varies |
| Output | `postpass` | ML plus conventional composite | 1,580 | mixed |
| Scatter | `pass*_post` (13) | Data rearrangement only | 0 | n/a |

The 13 `*_post` passes contain no atomics, no weight loads and no float math, and only 2-5 `rawBufferStore` operations (`STATIC-REPRODUCIBLE`).

### Open questions

- Exact per-pass multiply-accumulate arithmetic and the weight-index to input-feature mapping are not fully traced.
- Skip connections were not found in four static sources, so the network is described as a bottleneck autoencoder-style design, not a U-Net. This is not a runtime-confirmed negative.
- Attention mechanisms are not excluded: no softmax or QKV patterns were found, but integer-domain decoding would hide them ([docs/adversarial-review-2.md](docs/adversarial-review-2.md)).
- How frame N-1 state feeds frame N is inferred from static read/write paths only.

Full details: [docs/architecture.md](docs/architecture.md), [docs/shader-internals.md](docs/shader-internals.md), [docs/offset-mapping.md](docs/offset-mapping.md). Machine-readable: [spec/shader_analysis.json](spec/shader_analysis.json), [spec/tensor-map.json](spec/tensor-map.json).

## Data DLL rebuild

`rebuild/` contains reconstructed C source for `fsr_data.dll`, a MinGW build script, and `compare_sections.py`, which reports per-region hashes and byte differences between a rebuilt DLL and a locally supplied original. An earlier post-link patcher copied original bytes into the output before hashing, which made MD5 equality circular; that proof was removed and is not claimed.
See [docs/adversarial-review-resolution.md](docs/adversarial-review-resolution.md) and [rebuild/section-comparison-explainer.md](rebuild/section-comparison-explainer.md). The committed result is a bounded claim: blob identity and lookup behavior (`rebuild/test_blob_lookup.py`), not section or byte identity.

## Runtime capture attempts: no runtime data obtained

Runtime capture was the main goal for confirming the static analysis. The attempts were made on CachyOS running a game through Proton/VKD3D. None produced FSR4 model dispatch data.

| Attempt | Tool | Result |
|:---|:---|:---|
| 1. FFX API proxy | `tools/ffx_capture_proxy.c`, built with MinGW | Written and compiled; **not deployed** for a live capture. It would log API-level parameters, not GPU resource bindings. |
| 2. Vulkan `LD_PRELOAD` shim | `tools/fsr4_capture.c` (`runtime-capture/fsr4_capture.so`) | The shim loaded (the init line is in `runtime-capture/dispatch_log.txt`) but recorded no dispatches. Likely cause, not confirmed: VKD3D-Proton's dispatch path does not go through the hooked `vkCmdDispatch` symbol. |
| 3. RenderDoc full capture | RenderDoc Vulkan layer with `ENABLE_VULKAN_RENDERDOC_CAPTURE=1` | The capture grew very large, the game froze and eventually crashed at a 120-second timeout. |

Shader dumps produced via `VKD3D_SHADER_DUMP_PATH` during attempts 2 and 3 were auxiliary post-processing shaders, not the FSR4 model core. Lightweight logging is the only approach that looked viable under Proton. `scripts/capture/diagnose_capture.sh` checks the prerequisites for all three methods.
Tool usage is in [tools/README.md](tools/README.md); the capture requirements that would upgrade claims are in [runtime-validation/README.md](runtime-validation/README.md).

## What was not done

1. **No frame generation analysis.** Upscaler only.
2. **No runtime verification.** This is the largest credibility gap. Runtime validation on native Windows with D3D12 is needed.
3. **No provider-DLL rebuild.** The 15.6 MB provider DLL was analyzed structurally; it was not rebuilt.
4. **CBV field semantics are partly unknown.** Register access is known; the meaning of every float is not.
5. **Root signature binary format not fully decoded.** The binding groups in the descriptor entries are FFX-internal structures; shader-level resource bindings were decoded instead.
6. **Per-instruction arithmetic not fully decoded.** The activation function, the FP8 decode pattern, pass complexity tiers and the history-buffer read/write path were characterized, but not every multiply-accumulate was traced.

## Call for collaborators

A small number of contributors (2-3) could close the main gap. A native capture needs:

- Native Windows with D3D12 and an AMD Radeon RX 9000-series GPU or better (FSR 4 upscaling is gated to this class; see [docs/known-official-baseline.md](docs/known-official-baseline.md))
- A game or sample running FSR 4.1.0 through the standalone upscaler DLL
- Familiarity with RenderDoc (D3D12 mode) or PIX
- Willingness to share dispatch logs and constant-buffer dumps (not source code and not the DLLs)

Wanted evidence: the per-frame dispatch sequence and loop count, per-pass CBV contents, and the weight-buffer binding, in the format defined by `runtime-validation/schema.json`. Open an issue with the "Native D3D12 Capture" template. A capture that agrees with the static analysis would upgrade claims; one that disagrees is equally valuable and will be recorded as a correction.

## Repository layout

```
.
├── README.md                  This file
├── CURRENT_STATUS.md          One-glance status table
├── VALIDATION_STATUS.md       Canonical claim status and confidence
├── claims.json                Machine-readable claim registry
├── evidence-manifest.json     Hashes of the committed weight evidence
├── verification-report.json   Output of scripts/verify.py (reference environment)
├── verification-report.ci.json  Output of the CI-mode run
├── REPRODUCING.md             How to re-run the checks
├── RELEASE_NOTES.md           What the release includes and excludes
├── HOSTILE_REVIEWER_START_HERE.md, VALIDATORS_START_HERE.md
├── LEGAL.md, RISK.md          Legal posture and redistribution risk
├── CONTRIBUTING.md, CODE_OF_CONDUCT.md
├── CITATION.cff, LICENSE, ESSAY.md
├── Makefile                   `make verify-public`
├── .github/                   CI workflow, issue templates, PR template
├── docs/                      Technical documentation (architecture, offsets, shaders, dispatch, methodology, reviews)
├── spec/                      Machine-readable specifications (tensor map, blob format, pipeline, bindings, topology)
├── reports/                   Analysis reports and evidence data (the main report is 00-final-re-report.md)
├── scripts/                   Analysis and verification scripts; scripts/capture/ holds capture helpers
├── rebuild/                   Data-DLL source, build and section-comparison tooling
├── extracted/                 AMD-derived weight data: v410_initializers, v402_initializers, fp8_initializers, fp8_weights (see NOTICE.md)
├── capture-tools/             Post-capture analysis scripts and capture guide
├── tools/                     Capture tool sources and setup script
├── runtime-capture/           Artifacts from the Proton capture attempts
└── runtime-validation/        Requirements and JSON schema for a valid native capture
```

Excluded from the public repository by `.gitignore` because they derive from AMD's proprietary binaries: `build/` (DXBC blobs and LLVM IR), `ghidra-decompile/`, `ghidra-project/`, `dist/` (original DLLs) and `*.ll` files.

## Legal and licensing

This is a transparent disclosure, not legal advice. No attorney has reviewed it. The full analysis, including untested interoperability arguments and a risk matrix, is in [LEGAL.md](LEGAL.md) and [RISK.md](RISK.md).

- **FSR 4.0.2** source was used as a structural reference: the 78-tensor schema, the encoder/bottleneck/decoder architecture, the blob layout and the FP8 format. The reference copy is at [FSR-4.0.2-reference](https://github.com/Rolaand-Jayz/FSR-4.0.2-reference) and is a separate repository.
[LEGAL.md](LEGAL.md) also records that AMD briefly published FSR 4 source and then withdrew it, and that this project does not rely on that publication as a primary legal basis.
- **FSR 4.1.0** was analyzed statically (Ghidra, DXIL disassembly, PE inspection, raw x86-64 disassembly). The acquisition path is described in [docs/dll-provenance.md](docs/dll-provenance.md). Whether the analysis is permitted depends on jurisdiction and contract terms; the arguments in LEGAL.md are untested.
- **Licensing boundary.** The MIT license in [LICENSE](LICENSE) covers authored code, documentation and specifications only. The `.bin` files under `extracted/` are AMD-derived data under `LicenseRef-AMD-Derived-Research-Data` and are not MIT-licensed ([extracted/NOTICE.md](extracted/NOTICE.md)).
Compiled DLLs, such as the committed `rebuild/fsr_data_prepatch.dll`, which embeds the extracted blobs, are also outside the MIT grant ([rebuild/NOTICE.md](rebuild/NOTICE.md)). LEGAL.md and RISK.md advise against redistributing these files; they remain in the repository as research disclosure and carry legal exposure.

## Contributing and citation

Reproductions, runtime captures, counter-evidence and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the legal boundaries and claim-labeling rules; the project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). To cite this record, use [CITATION.cff](CITATION.cff).

## Lineage

This research informed the FSR-related implementation direction of [Temporal Forge Player](https://github.com/Rolaand-Jayz/Temporal-Forge-Player). It does not claim that later methodology or runtime conclusions existed during the original analysis.

---

Maintained by `Rolaand-Jayz`. Released under the MIT License (authored material only; see the licensing boundary above).
