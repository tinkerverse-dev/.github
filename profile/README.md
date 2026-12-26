# TinkerVerse (`tinkerverse-dev`)

A polyglot collection of **40** from-scratch systems, networking, storage, compiler, graphics, AI, and hardware repositories built across **9 languages**. Each repository is standalone, avoids unvetted third-party dependencies, and ships with automated tests and GitHub Actions CI.

[Interactive Catalog](https://tinkerverse-dev.github.io) | [Discussions](https://github.com/tinkerverse-dev/.github/discussions) | [Contributing](https://github.com/tinkerverse-dev/.github/blob/main/CONTRIBUTING.md) | [Security](https://github.com/tinkerverse-dev/.github/blob/main/SECURITY.md)

## Language Breakdown

| Language / Stack | Count | Focus Areas |
| --- | :---: | --- |
| Python 3.11+ | 9 | Git internals, search, templates, autograd, Transformer LLM, CV/AR/VR, logic CPU |
| Go 1.24 | 6 | Containers, Redis, B+Tree DB, Raft consensus, BitTorrent, blockchain |
| Rust | 6 | CLI search, HTTP/1.1 server, browser engine, regex NFA/DFA, Lisp, tiny compiler |
| C++20 | 6 | Path tracer, voxel engine, 2D rigid-body physics, CHIP-8 VM, raycaster, roguelike |
| JavaScript ESM (Node.js) | 5 | Fiber UI, Redux state container, Promises/A+, module bundler, webhook bot framework |
| C11 POSIX | 4 | `mmap` allocator, POSIX shell, terminal editor, L2-L4 TCP/IP stack |
| Assembly + Freestanding C11 | 2 | 32-bit x86 protected-mode kernel, ARMv7 bare-metal cooperative OS |
| Verilog HDL (Verilog-2001) | 1 | Synthesizable single-cycle RISC-V `RV32I` processor core |
| Java 21 LTS | 1 | Durable Kafka-style segmented commit log and NIO TCP broker |
| **Total** | **40** | |

---

## Repository Index by Domain

### 1. Operating Systems, Hardware & Emulation (6)

| Repository | Language | CI | Summary |
| --- | --- | :---: | --- |
| [x86-os-kernel](https://github.com/tinkerverse-dev/x86-os-kernel) | x86 NASM + C11 | [![CI](https://github.com/tinkerverse-dev/x86-os-kernel/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/x86-os-kernel/actions/workflows/ci.yml) | 512-byte MBR, BIOS E820 memory map, 32-bit protected mode, IDT exceptions, 8259 PIC, 100 Hz PIT, PS/2 IRQ1 keyboard, VGA, COM1 serial |
| [arm-baremetal-os](https://github.com/tinkerverse-dev/arm-baremetal-os) | ARMv7 ASM + C11 | [![CI](https://github.com/tinkerverse-dev/arm-baremetal-os/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/arm-baremetal-os/actions/workflows/ci.yml) | Native `versatilepb` kernel with cooperative multitasking context switching, PL190 VIC, SP804 timer IRQ, and PL011 UART diagnostic shell |
| [verilog-riscv-cpu](https://github.com/tinkerverse-dev/verilog-riscv-cpu) | Verilog-2001 | [![CI](https://github.com/tinkerverse-dev/verilog-riscv-cpu/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/verilog-riscv-cpu/actions/workflows/ci.yml) | Single-cycle `RV32I` core with `LB`/`LBU`/`LH`/`LHU`/`SB`/`SH` byte-enabled DMEM, zero Verilator warnings, and 4 Icarus testbenches |
| [py-nand-cpu](https://github.com/tinkerverse-dev/py-nand-cpu) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-nand-cpu/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-nand-cpu/actions/workflows/ci.yml) | From primitive NAND gates to an 8-bit microcoded CPU, EEPROM control ROM, and assembler |
| [cpp-chip8](https://github.com/tinkerverse-dev/cpp-chip8) | C++20 | [![CI](https://github.com/tinkerverse-dev/cpp-chip8/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/cpp-chip8/actions/workflows/ci.yml) | 35-opcode CHIP-8 virtual machine with VIP/SCHIP quirks, disassembler, and binary state snapshots |
| [c-memory-allocator](https://github.com/tinkerverse-dev/c-memory-allocator) | C11 | [![CI](https://github.com/tinkerverse-dev/c-memory-allocator/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/c-memory-allocator/actions/workflows/ci.yml) | `mmap()`-backed heap allocator with splitting, coalescing, canary guards, and ASan/UBSan verification |

### 2. Distributed Systems, Storage & Databases (7)

| Repository | Language | CI | Summary |
| --- | --- | :---: | --- |
| [java-kafka-broker](https://github.com/tinkerverse-dev/java-kafka-broker) | Java 21 LTS | [![CI](https://github.com/tinkerverse-dev/java-kafka-broker/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/java-kafka-broker/actions/workflows/ci.yml) | CRC32 segmented `.log`/`.index` storage, consumer-group rebalancing and lag tracking, and non-blocking `Selector` TCP broker |
| [go-raft](https://github.com/tinkerverse-dev/go-raft) | Go 1.24 | [![CI](https://github.com/tinkerverse-dev/go-raft/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/go-raft/actions/workflows/ci.yml) | Raft consensus state machine with leader election, fast conflict backtracking, log compaction, and snapshotting |
| [go-btree-db](https://github.com/tinkerverse-dev/go-btree-db) | Go 1.24 | [![CI](https://github.com/tinkerverse-dev/go-btree-db/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/go-btree-db/actions/workflows/ci.yml) | 4 KiB paged B+Tree storage engine with CRC32 write-ahead log crash recovery |
| [go-redis](https://github.com/tinkerverse-dev/go-redis) | Go 1.24 | [![CI](https://github.com/tinkerverse-dev/go-redis/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/go-redis/actions/workflows/ci.yml) | Concurrent RESP v2 key-value server with AOF persistence, TTL expiry, and `MULTI`/`EXEC` transactions |
| [go-blockchain](https://github.com/tinkerverse-dev/go-blockchain) | Go 1.24 | [![CI](https://github.com/tinkerverse-dev/go-blockchain/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/go-blockchain/actions/workflows/ci.yml) | Proof-of-work blockchain with ECDSA P-256 transaction signing, Merkle proofs, and difficulty retargeting |
| [py-git](https://github.com/tinkerverse-dev/py-git) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-git/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-git/actions/workflows/ci.yml) | Content-addressable Git object store, index, commits, tree traversal, and pack/protocol utilities |
| [py-search-engine](https://github.com/tinkerverse-dev/py-search-engine) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-search-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-search-engine/actions/workflows/ci.yml) | Positional inverted index with BM25 ranking, boolean queries, phrase search, and fuzzy matching |

### 3. Systems Tools, Containers & Networking (7)

| Repository | Language | CI | Summary |
| --- | --- | :---: | --- |
| [go-docker](https://github.com/tinkerverse-dev/go-docker) | Go 1.24 | [![CI](https://github.com/tinkerverse-dev/go-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/go-docker/actions/workflows/ci.yml) | Linux container isolation runtime using namespaces, cgroups v2 limits, and layered rootfs |
| [c-tcp-ip-stack](https://github.com/tinkerverse-dev/c-tcp-ip-stack) | C11 | [![CI](https://github.com/tinkerverse-dev/c-tcp-ip-stack/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/c-tcp-ip-stack/actions/workflows/ci.yml) | Userspace Ethernet II, ARP, IPv4, ICMP, UDP, DNS, and 11-state TCP FSM over Linux TUN/TAP |
| [rs-web-server](https://github.com/tinkerverse-dev/rs-web-server) | Rust | [![CI](https://github.com/tinkerverse-dev/rs-web-server/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/rs-web-server/actions/workflows/ci.yml) | Multi-threaded HTTP/1.1 server with `Range 206` partial content, chunked transfer encoding, and routing |
| [go-bittorrent](https://github.com/tinkerverse-dev/go-bittorrent) | Go 1.24 | [![CI](https://github.com/tinkerverse-dev/go-bittorrent/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/go-bittorrent/actions/workflows/ci.yml) | Bencode decoder, tracker client, peer wire protocol, and concurrent piece downloader |
| [c-shell](https://github.com/tinkerverse-dev/c-shell) | C11 | [![CI](https://github.com/tinkerverse-dev/c-shell/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/c-shell/actions/workflows/ci.yml) | POSIX-style interactive shell supporting pipelines, I/O redirections, conditionals, and builtins |
| [c-kilo-editor](https://github.com/tinkerverse-dev/c-kilo-editor) | C11 | [![CI](https://github.com/tinkerverse-dev/c-kilo-editor/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/c-kilo-editor/actions/workflows/ci.yml) | Raw-mode `termios` terminal text editor with incremental search, syntax highlighting, and atomic save |
| [rs-cli-search](https://github.com/tinkerverse-dev/rs-cli-search) | Rust | [![CI](https://github.com/tinkerverse-dev/rs-cli-search/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/rs-cli-search/actions/workflows/ci.yml) | Recursive file search CLI powered by a Thompson NFA regex engine with `--json` output |

### 4. Compilers, Languages & Web Internals (9)

| Repository | Language | CI | Summary |
| --- | --- | :---: | --- |
| [rs-browser-engine](https://github.com/tinkerverse-dev/rs-browser-engine) | Rust | [![CI](https://github.com/tinkerverse-dev/rs-browser-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/rs-browser-engine/actions/workflows/ci.yml) | HTML/CSS parser, style cascade, box-model layout engine, and software bitmap rasterizer |
| [rs-regex-engine](https://github.com/tinkerverse-dev/rs-regex-engine) | Rust | [![CI](https://github.com/tinkerverse-dev/rs-regex-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/rs-regex-engine/actions/workflows/ci.yml) | Thompson NFA with subset-construction DFA matching to avoid catastrophic backtracking |
| [rs-lisp](https://github.com/tinkerverse-dev/rs-lisp) | Rust | [![CI](https://github.com/tinkerverse-dev/rs-lisp/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/rs-lisp/actions/workflows/ci.yml) | Lexical-scope Lisp interpreter with closures, tail-call optimization, macros, and mutable atoms |
| [rs-tiny-compiler](https://github.com/tinkerverse-dev/rs-tiny-compiler) | Rust | [![CI](https://github.com/tinkerverse-dev/rs-tiny-compiler/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/rs-tiny-compiler/actions/workflows/ci.yml) | Four-stage Lisp-to-C compiler with tokenizer, AST transformer, code generator, and line/column diagnostics |
| [py-template-engine](https://github.com/tinkerverse-dev/py-template-engine) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-template-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-template-engine/actions/workflows/ci.yml) | AST-compiled HTML template engine with inheritance, filters, loops, and auto-escaping |
| [js-didact](https://github.com/tinkerverse-dev/js-didact) | JavaScript ESM | [![CI](https://github.com/tinkerverse-dev/js-didact/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/js-didact/actions/workflows/ci.yml) | Fiber-based UI reconciler with hooks and incremental DOM updates |
| [js-redux](https://github.com/tinkerverse-dev/js-redux) | JavaScript ESM | [![CI](https://github.com/tinkerverse-dev/js-redux/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/js-redux/actions/workflows/ci.yml) | Predictable state store with middleware chaining, `combineReducers`, and selector helpers |
| [js-promises](https://github.com/tinkerverse-dev/js-promises) | JavaScript ESM | [![CI](https://github.com/tinkerverse-dev/js-promises/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/js-promises/actions/workflows/ci.yml) | Spec-compliant Promises/A+ asynchronous state machine with recursive thenable unwrapping |
| [js-minipack](https://github.com/tinkerverse-dev/js-minipack) | JavaScript ESM | [![CI](https://github.com/tinkerverse-dev/js-minipack/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/js-minipack/actions/workflows/ci.yml) | Dependency-graph JavaScript module bundler emitting a self-contained CommonJS runtime |

### 5. Graphics, Physics, Games & Bots (6)

| Repository | Language | CI | Summary |
| --- | --- | :---: | --- |
| [cpp-ray-tracer](https://github.com/tinkerverse-dev/cpp-ray-tracer) | C++20 | [![CI](https://github.com/tinkerverse-dev/cpp-ray-tracer/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/cpp-ray-tracer/actions/workflows/ci.yml) | Multi-threaded Monte Carlo path tracer with BVH acceleration, Lambertian/metal/dielectric materials, and PPM output |
| [cpp-voxel-engine](https://github.com/tinkerverse-dev/cpp-voxel-engine) | C++20 | [![CI](https://github.com/tinkerverse-dev/cpp-voxel-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/cpp-voxel-engine/actions/workflows/ci.yml) | Chunked voxel world with greedy meshing, 4-level vertex ambient occlusion, 3D DDA raycasting, and Z-buffer rasterizer |
| [cpp-physics-2d](https://github.com/tinkerverse-dev/cpp-physics-2d) | C++20 | [![CI](https://github.com/tinkerverse-dev/cpp-physics-2d/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/cpp-physics-2d/actions/workflows/ci.yml) | 2D rigid-body physics engine with rotated OBB SAT collision detection, impulse resolution, and Coulomb friction |
| [cpp-raycaster](https://github.com/tinkerverse-dev/cpp-raycaster) | C++20 | [![CI](https://github.com/tinkerverse-dev/cpp-raycaster/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/cpp-raycaster/actions/workflows/ci.yml) | Clean-room 2D DDA raycaster with Z-buffered sprites, textured walls, sliding doors, and PPM/BMP export |
| [cpp-roguelike-game](https://github.com/tinkerverse-dev/cpp-roguelike-game) | C++20 | [![CI](https://github.com/tinkerverse-dev/cpp-roguelike-game/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/cpp-roguelike-game/actions/workflows/ci.yml) | Turn-based dungeon crawler with BSP room generation, shadowcasting FOV, A* pathfinding, and ANSI terminal UI |
| [js-bot-framework](https://github.com/tinkerverse-dev/js-bot-framework) | JavaScript ESM | [![CI](https://github.com/tinkerverse-dev/js-bot-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/js-bot-framework/actions/workflows/ci.yml) | HMAC-verified webhook router, command parser, and token-bucket rate limiter on `node:http` |

### 6. Machine Learning, Vision & Spatial Computing (5)

| Repository | Language | CI | Summary |
| --- | --- | :---: | --- |
| [py-autograd](https://github.com/tinkerverse-dev/py-autograd) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-autograd/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-autograd/actions/workflows/ci.yml) | Scalar reverse-mode automatic differentiation graph with MLP training and topological backprop |
| [py-mini-llm](https://github.com/tinkerverse-dev/py-mini-llm) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-mini-llm/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-mini-llm/actions/workflows/ci.yml) | Decoder-only Transformer language model with manual NumPy backpropagation, sampling, and checkpoints |
| [py-visual-recognition](https://github.com/tinkerverse-dev/py-visual-recognition) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-visual-recognition/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-visual-recognition/actions/workflows/ci.yml) | Histogram of Oriented Gradients (HOG) descriptor extraction with PCA and linear SVM classification |
| [py-ar-engine](https://github.com/tinkerverse-dev/py-ar-engine) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-ar-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-ar-engine/actions/workflows/ci.yml) | Planar fiducial marker detection, homography estimation, and 6-DOF 3D wireframe/mesh projection |
| [py-vr-simulator](https://github.com/tinkerverse-dev/py-vr-simulator) | Python 3.11+ | [![CI](https://github.com/tinkerverse-dev/py-vr-simulator/actions/workflows/ci.yml/badge.svg)](https://github.com/tinkerverse-dev/py-vr-simulator/actions/workflows/ci.yml) | 6-DOF IMU Madgwick orientation filter, SLERP asynchronous timewarp, and Brown-Conrady barrel distortion |

---

## Engineering Conventions

- **Zero unvetted dependencies**: Projects use language standard libraries or official toolchains (`OpenJDK 21`, `Go`, `Rust`, `Clang`/`LLD`, `NASM`, `Verilator`, `Icarus Verilog`, `QEMU`, `Node.js`, `Python`). Machine learning and computer vision modules (`py-mini-llm`, `py-visual-recognition`, `py-ar-engine`, `py-vr-simulator`) additionally use vetted scientific Python packages (`NumPy`, `scikit-learn`, `OpenCV`).
- **Automated verification**: Every repository ships with reproducible build targets, unit/integration tests, and `.github/workflows/ci.yml`.
- **Clean-room attribution**: All codebases are implemented independently with explicit `LICENSE` files and `NOTICE` attributions where reference specs or tutorials apply.
