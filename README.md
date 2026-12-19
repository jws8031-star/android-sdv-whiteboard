# Android SDV (AAOS SDV) — Architecture Notes, Glossary & Beginner Guide

**A documentation repository, not a software project.** Nothing here builds, installs, or runs. It holds a free sample of the book *Google SDV on a Whiteboard: A Beginner's Guide*, a working glossary of the AAOS SDV vocabulary, and the mental model that makes the rest of the documentation readable.

Android SDV is Google's answer to the software-defined vehicle: instead of one Android head unit talking to a few ECUs, Android becomes the vehicle's service platform — several execution profiles, services published over VSIDL, `.apex` service bundles with a real lifecycle, safety rendering that starts before Android boots, and updates that do not take the car off the road.

This repository is written from **public AOSP documentation and generic field experience only**. See [How this repository stays NDA-safe](#how-this-repository-stays-nda-safe).

---

## Start here

| | |
|---|---|
| **Free sample PDF** (cover, contents, Chapter 1) | [`sample-google-sdv-on-a-whiteboard.pdf`](sample/sample-google-sdv-on-a-whiteboard.pdf) — English, 193-page book, JWScribe, 2026 |
| **Free sample PDF (Korean)** — 화이트보드로 끝내는 Google SDV 입문 | [`sample-android-sdv-korean.pdf`](sample/sample-android-sdv-korean.pdf) |
| **Glossary** — the words that decide whether a document makes sense | [`glossary.md`](glossary.md) |
| **Full book (English, $19)** | [leanpub.com/google-sdv-on-a-whiteboard](https://leanpub.com/google-sdv-on-a-whiteboard) · [Gumroad](https://jwscribe1.gumroad.com/l/google-sdv-on-a-whiteboard) |
| **Architecture toolkit** — 153-page field guide, 12 templates, ADR set (Lite $29 / Full $49) | [jwscribe1.gumroad.com/l/sdv-ivi-architecture-toolkit](https://jwscribe1.gumroad.com/l/sdv-ivi-architecture-toolkit) |
| **Free 10-question cockpit review checklist** | [jwscribe1.gumroad.com/l/sdv-cockpit-review-checklist-free](https://jwscribe1.gumroad.com/l/sdv-cockpit-review-checklist-free) |
| **Author** | [dev.to/woo_sukjin_5140870bcf8ec](https://dev.to/woo_sukjin_5140870bcf8ec) · pen name **JWScribe** |

The book is a beginner's guide written for the first two weeks on an SDV project: what changed, how to get a virtual vehicle up in about thirty minutes, how to publish a service, and what a production gate actually asks. It is not the AOSP specification.

---

## The one-paragraph version

Roughly a hundred small computers sit in a modern car, each wired and replaced on its own. AAOS SDV consolidates them: hardware and software are separated, functions become **services** that are discovered and versioned rather than compiled into an image, and the vehicle keeps receiving features after it leaves the factory. That shift moves the hard problems from "which ECU owns this signal" to "which partition owns this requirement, what is the evidence, and who is on the hook when it is wrong."

## The three execution profiles

AAOS SDV runs the same platform in three shapes. The names are the useful part; the placement decisions follow from them.

| Profile | What it is | Typical placement |
|---|---|---|
| **SDV Core** | Minimal, headless, no JVM — services and vehicle I/O with the smallest feature set that still satisfies the platform | On the vehicle SoC, alongside or under a hypervisor |
| **SDV Media** | A "fast boot" VM that avoids the full HAL set to reach first frames sooner | Where a screen must show something before the rest of the system is ready |
| **SDV IVI** | Android Automotive infotainment and cluster UI, where apps meet remote SDV services through the SDV Gateway | The user-facing VM |

## How services are published and reached

- **VSIDL** describes vehicle service interfaces. The pipeline that matters in practice is `.proto` → `.vsidl` → `vsidlc` → `.apex`: the interface definition is compiled into a package, and the package signature is the trust boundary.
- **SDV Comms** carries two models: topic (pub/sub, many readers, latest value matters) and channel (RPC, one answer matters). Choosing between them is a design decision, not a transport detail.
- **SdvGateway** (`ISdvGateway`) is the bridge between an IVI app and a service that lives in another VM or another profile.

## Lifecycle, power, updates

- **Service bundle = `.apex`.** Install, verify, activate, roll back — all keyed to the package, not to the disk image.
- **Lifecycle Manager** starts, stops, and restarts bundle instances; the **Orchestrator** decides what is raised when, including on the way into suspend.
- **VPM** maps the vehicle's power states and vehicle modes onto what may run — in the reference design, nine power states and six vehicle modes.
- **Update Manager** walks four phases and sixteen states through A/B slots, with verification after the switch.

## Safety rendering before Android is up

The interval between key-on and the first Android frame is where a cluster is judged. **Display Safety**, the **HAR** (High Availability Renderer, Rust with PAL and Impeller), and the **Safety Monitor** answer it: a second renderer that owns the screen before Android does, heartbeat compositing while both are alive, and a monitor that compares what should be on the screen with what is.

## Verification that a beginner can actually run

A **Cuttlefish** cloud instance is a digital twin of the vehicle target: a dual-VM setup can be brought up in about half an hour, service bundles can be iterated without rebuilding an image, and the boot budget becomes a number rather than an opinion. What remains — timing on real silicon, display compositing, thermal behaviour — is the list of things the cloud cannot tell you.

---

## Who this is for

- New hires on an SDV or AAOS program who have four weeks to stop asking "what is a service bundle?" in meetings.
- E/E and platform developers moving from an ECU or an IVI codebase into a multi-VM Android platform.
- Architects who need the vocabulary before the design review, and PMs who need to know which question is expensive.

Not for: readers looking for the AOSP specification (read the source), or for a vendor-specific integration guide (those are under NDA and not here).

## How this repository stays NDA-safe

- **Public sources only.** AOSP source tree and source.android.com; regulation text from its official source (eCFR for FMVSS references). Chapter references are listed in the book's appendices.
- **Two markers.** In the book, `[AOSP]` means the statement is traceable to public documentation; `[Field Note]` means it is a practitioner's interpretation. This repository follows the same split.
- **Synthetic numbers.** Every latency, memory, and cost figure here and in the book is an illustrative example, marked `[SYN]` where it appears as a number. None of them is a measurement from a customer program.
- **No names.** No employer, OEM, Tier-1, SoC vendor, hypervisor vendor, product name, or customer data appears in the book or in this repository. Vendor-neutral wording is used throughout.
- **No confidential material.** If a detail is not in public documentation or general engineering practice, it is not in the book.

If you spot something that reads like a specific company's internal design, [open an issue](../../issues) and it will be removed.

## Errata and questions

Corrections are welcome through [issues](../../issues). Say which chapter and which statement; a page number from the PDF helps. Questions about a chapter are fine too — the answer usually ends up in the next release's errata.

## Korean readers — 한국어 안내

한국어판 **『화이트보드로 끝내는 Google SDV 입문』**(B5 165쪽)도 같은 내용을 한국어로 다룹니다. 표지·목차·제1장 샘플은 [`sample-android-sdv-korean.pdf`](sample/sample-android-sdv-korean.pdf)에서 바로 보실 수 있고, 정식판은 [유페이퍼에서 29,000원에 판매 중](https://jws8031.upaper.kr/content/1236185)입니다. 크몽은 심사 중입니다(2026년 12월 기준).

- 용어는 `[AOSP]`(공개 문서 근거)와 `[해설]`(실무 해석)로 구분해 표기합니다. 스펙 문서로 오해하지 않도록 하기 위한 장치입니다.
- 영문판은 Leanpub·Gumroad에서 $19에 판매 중입니다.

## License and trademarks

Repository text: [CC BY 4.0](LICENSE). The sample PDFs are free excerpts of a paid book, © JWScribe — read and share the file, do not resell it or strip the notice.

Android, Google, AOSP, and Android Automotive are trademarks of their respective owners. This is an independent guide and is not an official Google publication.
