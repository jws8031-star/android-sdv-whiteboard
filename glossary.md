# Android SDV glossary

The vocabulary of AAOS SDV, in the order you meet it. Definitions are short on purpose: each one is the sentence you need in a design review, not a specification. Statements traceable to public AOSP documentation are marked `[AOSP]`; the rest is practitioner interpretation (`[Field Note]`).

Also see the free sample PDFs in [`sample/`](sample/) and the book this accompanies: [Google SDV on a Whiteboard](https://leanpub.com/google-sdv-on-a-whiteboard).

---

## Platform and structure

**SDV — software-defined vehicle**
A vehicle whose functions are defined in software that can be updated independently of the hardware it runs on. The point is not "more software"; it is that hardware and software lifecycles are separated, so a feature can reach a car long after it was built.

**AAOS — Android Automotive OS**
Android as the vehicle's operating system, not as a phone projected onto a screen. The infotainment stack, the vehicle properties interface (VHAL), and the car APIs are part of the platform, not an app. `[AOSP]`

**Android SDV / AAOS SDV**
The AOSP work that turns AAOS into a general vehicle service platform: several execution profiles rather than one head unit, a service model with its own interface language, and lifecycle and update machinery at the platform level. `[AOSP]`

**AOSP — Android Open Source Project**
The public source tree everything here is written against. When a statement in this glossary has no `[AOSP]` marker, treat it as field interpretation rather than project documentation.

**Execution profile**
One of the shapes the platform runs in on a given vehicle — `SDV Core`, `SDV Media`, `SDV IVI`. The profile decides which subsystems are present and, more importantly, what the boot budget is allowed to assume.

**SDV Core**
The minimal profile: headless, services and vehicle I/O, a feature set kept as small as the platform allows. No full JVM-centric application stack. `[Field Note]`

**SDV Media**
A "fast boot" profile that deliberately avoids the full HAL set so it can put pixels on a screen earlier. What you pay for that boot time is functionality that only exists later in the boot. `[Field Note]`

**SDV IVI**
The infotainment and cluster profile where apps live. An IVI app reaches services that run elsewhere through the SDV Gateway. `[AOSP]`

**VHAL — Vehicle HAL**
The platform interface that exposes vehicle properties (speed, gear, doors, HVAC, and so on) to Android. It is a properties interface, not a service bus: subscribers read state, they do not call functions. `[AOSP]`

**CarService / Car API**
The privileged system service that owns the vehicle properties plumbing, and the app-facing API that sits above it (`CarPropertyManager` and friends). `[AOSP]`

**HAL — hardware abstraction layer**
The vendor-provided layer between the framework and the hardware. "Minimal HAL set" is the recurring design constraint behind the fast-boot profile: every HAL you add is something that must initialize before the first frame.

**Hypervisor / multi-VM**
Running more than one Android (or Android plus a smaller OS) on one SoC under a hypervisor. The reason is isolation and boot-time segmentation — the cluster can be alive while infotainment is still starting. `[AOSP]`

**Bare-metal vs virtualized placement**
The same profile can run directly on the SoC or inside a VM. Bare-metal gives the shortest path to hardware; virtualized gives you a second OS on the same SoC and a hard boundary between them. `[Field Note]`

---

## Services and communication

**VSIDL**
The interface definition language for vehicle services: what a service offers, what a client subscribes to, and what version it is. One definition, compiled — not documentation that drifts.

**vsidlc**
The VSIDL compiler. It turns a `.vsidl` definition into generated code and package artifacts. `[AOSP]`

**Service bundle**
The unit of deployment for SDV services — shipped and signed as an `.apex`, with its own version and lifetime. `[AOSP]`

**`.apex` — Android Pony Express package**
A signed package format that carries a service bundle and its manifest. The signature is the boundary: what is inside was produced by whoever holds that key. `[AOSP]`

**Bundle · instance · package · unit**
The hierarchy in practice. A **bundle** is the deployable artifact; an **instance** is a running copy; a **package** is what gets installed and verified; a **unit** is the smallest thing the lifecycle machinery starts and stops. `[Field Note]`

**SDV Comms**
The communication layer services use to talk to each other across processes, VMs, and profiles. It has two shapes, below.

**Topic (pub/sub)**
Many publishers, many subscribers, no answer. Right choice when the latest value is the truth — vehicle speed, gear, ambient light.

**Channel (RPC)**
One caller, one answer, or an error. Right choice when a specific reply is required — acquire this resource, run this diagnosis, return this result.

**SdvGateway (`ISdvGateway`)**
The bridge between an IVI application and an SDV service that lives in another profile or VM. It is a client library and a service on the other side, not a shared header. `[AOSP]`

**SOME/IP**
A vehicle-network RPC protocol used across the boundary where the vehicle's Ethernet network is involved. In an SDV design, it is an edge protocol: useful for crossing into the vehicle network, unnecessary inside a single VM. `[Field Note]`

---

## Lifecycle, power, updates

**Lifecycle Manager (LCM)**
Starts, stops, and restarts service bundle instances according to what the system state allows. `[AOSP]`

**Orchestrator**
Decides what to raise and when — including on the way into suspend, where a naive shutdown order breaks the thing that is still reading a sensor. `[Field Note]`

**VPM — vehicle power management**
Maps power states and vehicle modes onto what is allowed to run (the reference design in the book carries nine power states and six vehicle modes). The count that matters in a design review is not the enum's size but which states have a defined behaviour for each bundle.

**Update Manager**
Walks a package update through its phases and states: download, verify, install to the inactive slot, switch, verify after the switch. `[AOSP]`

**A/B slots and rollback**
Two boot slots; an update writes the inactive one. If post-switch verification fails, the vehicle returns to the slot that worked. A rollback path that was never tested is not a rollback path. `[Field Note]`

**Zero-downtime update**
An update where the service keeps answering while its replacement is prepared, so a driver never sees the restart. Only achievable for services with an explicit hand-over rule between the two instances.

**Health Monitor**
Watches a running service and reports whether it is still doing its job — not merely whether the process exists. `[AOSP]`

---

## Rendering and safety

**Display Safety**
The subsystem that owns the screen before Android can. Its job is the interval between the first electrical frame and the first Android frame.

**HAR — hardware abstraction renderer**
The second renderer that produces the early frames, written in Rust over a platform abstraction layer, using Impeller for rendering. `[Field Note]`

**PAL — platform abstraction layer**
The thin layer HAR uses instead of a full graphics stack, so it can draw without waiting for the platform to finish booting.

**Impeller**
The rendering backend used for those early frames.

**Heartbeat compositing**
Both renderers are alive for a moment; the handover is managed by a heartbeat rather than a guessed delay, and the number of black frames in that window is a measurable design parameter, not a hope. `[Field Note]`

**Safety Monitor**
Compares what should be on the screen with what is — a loop over expectation against observation, so a dead renderer is detected rather than displayed.

**DriverUI**
The driver-facing layer that carries the safety-critical parts of the display — warnings, telltales, and the elements a regulation or a safety goal names.

---

## Verification and production

**Cuttlefish**
The AOSP virtual device target. In an SDV setup it acts as a cloud digital twin: a multi-VM environment can be brought up in about half an hour and service bundles can be iterated without an image build. `[AOSP]`

**QPR — quarterly platform release**
The Android release cadence the baseline moves with. It is the reason a book like this names a date (for example Android 17 / 17 QPR2, 26Q4) and flags what may differ by version. `[AOSP]`

**Boot budget**
The number of milliseconds a profile is allowed before the first frame, the first service, or the first response. A budget without an owner and a measuring point is a wish.

**Production gates (G1–G4)**
The staged checkpoints in the book's final chapter: each gate asks for evidence of a different kind — design, integration, vehicle, and release. Passing a gate is a documented answer, not a meeting.

---

*Corrections and additions: [open an issue](../../issues). This glossary follows the book's markers — `[AOSP]` for public documentation, `[Field Note]` for practitioner interpretation — and contains no employer, OEM, Tier-1, SoC or hypervisor vendor names.*
