<div align="center">
  <img src="./assets/cover.svg" width="100%" alt="IciiZeroBus — Zero-Trust Inter-Process Communication Bus with Hardware-Grade Isolation" />
  <img src="./assets/waveform.svg" width="100%" alt="" />
</div>

<br />

<p align="center">
  <a href="#sec-overview"><strong>01&nbsp;SPEC</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#sec-isolation"><strong>02&nbsp;ISOLATION</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#sec-stack"><strong>03&nbsp;STACK</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#sec-layout"><strong>04&nbsp;LAYOUT</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#sec-build"><strong>05&nbsp;BUILD</strong></a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="#sec-license"><strong>06&nbsp;LICENSE</strong></a>
</p>

<br />

<a id="sec-overview"></a>

## 01 / SPECIFICATION

**IciiZeroBus** (`zero_bus`) is a zero-trust inter-process communication bus engineered for hardware-grade isolation. It pairs Erlang's actor concurrency model with a custom hypervisor layer targeting **Intel VT-x / EPT** and **ARM TrustZone** to enforce physical memory separation between communicating processes.

Every message traverses a dedicated, non-shareable transport ring so a compromised node cannot read or tamper with traffic outside its assigned enclave.

<br />

<div align="center">
  <img src="./assets/matrix.svg" width="100%" alt="Hardware and Runtime Specification Matrix" />
</div>

<br />

<img src="./assets/waveform.svg" width="100%" alt="" />

<a id="sec-isolation"></a>

## 02 / ISOLATION MODEL

Conventional shared-memory IPC expands the blast radius when a single process is compromised. IciiZeroBus separates communicating peers into isolated physical enclaves mediated by the hypervisor barrier:

- **Dedicated Transport:** Frames travel strictly across non-shareable ring channels assigned per peer relationship.
- **Physical Boundary:** Extended Page Tables (x86-64 VT-x) or TrustZone partitioning (ARM) prevent direct cross-enclave memory access.
- **Actor Supervision:** Erlang/OTP 25+ isolates message routing, fault handling, and lifecycle supervision above the native NIF layer.

<br />

<div align="center">
  <img src="./assets/enclave-diagram.svg" width="100%" alt="Physical Enclave Isolation — Enclave A to Enclave B via Hypervisor Barrier" />
</div>

<br />

<img src="./assets/waveform.svg" width="100%" alt="" />

<a id="sec-stack"></a>

## 03 / VERTICAL ARCHITECTURE

<br />

<div align="center">
  <img src="./assets/layers.svg" width="100%" alt="Vertical Architecture Stack — Erlang/OTP Actor Plane down to Hardware Silicon Enforcement" />
</div>

<br />

<img src="./assets/waveform.svg" width="100%" alt="" />

<a id="sec-layout"></a>

## 04 / REPOSITORY LAYOUT

| Entry | Type | Purpose |
| :--- | :--- | :--- |
| `src/` | Directory | Erlang/OTP application source modules |
| `c_src/` | Directory | Hypervisor kernel module, assembly, and C++ / NIF native sources |
| `include/` | Directory | Shared header definitions |
| `Makefile` | File | Top-level build orchestration for kernel module, NIF, and OTP app |
| `rebar.config` | File | Erlang/OTP Rebar3 build configuration |
| `license` | File | Project license terms |
| `.gitignore` | File | Build artifact exclusion rules |

<br />

<img src="./assets/waveform.svg" width="100%" alt="" />

<a id="sec-build"></a>

## 05 / REQUIREMENTS &amp; BUILD

### System Requirements

- x86-64 processor with **VMX** and **EPT** support (or ARM processor with **TrustZone**)
- Linux kernel with matching kernel headers installed
- **Erlang/OTP 25+**
- **NASM** assembler
- **GCC** or **Clang** with **C++17** support

### Compile

```bash
git clone https://github.com/iciiwhite/zero_bus.git
cd zero_bus
make
```

Running `make` compiles three artifacts in sequence:

1. Hypervisor kernel module
2. Erlang NIF shared object
3. Erlang/OTP application

### Launch

Start the Erlang node with the privileges required to initialize the hardware isolation ring:

```bash
sudo erl -pa ebin -s zero_bus start
```

Upon startup, the bus initializes the hardware isolation ring and begins listening for IPC commands.

<br />

<img src="./assets/waveform.svg" width="100%" alt="" />

<a id="sec-license"></a>

## 06 / LICENSE

See the repository [`license`](./license) file for full licensing terms and conditions.

<br />

<div align="center">
  <img src="./assets/colophon.svg" width="100%" alt="IciiZeroBus — Physical isolation. Zero implicit trust." />
</div>

<p align="center">
  <a href="https://github.com/iciiwhite/zero_bus">SOURCE</a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/zero_bus/fork">FORK</a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/zero_bus/issues">ISSUES</a>
  &nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://github.com/iciiwhite/zero_bus/blob/main/license">LICENSE</a>
</p>
