# TinkerVerse (`tinkerverse-dev`)

A polyglot collection of **40** from-scratch systems, networking, compilers, graphics, AI, and hardware repositories written across **9 languages** (`Python`, `JavaScript ESM`, `Go`, `Rust`, `C11`, `C++20`, `x86/ARM Assembly`, `Verilog HDL`, and `Java 21 LTS`). Every project is engineered with zero unvetted third-party dependencies and verified via automated CI pipelines.

## Language & Domain Map

### Python 3.11 (9 Repositories)
- [py-git](https://github.com/tinkerverse-dev/py-git): Content-addressable object store and Git protocol implementation
- [py-search-engine](https://github.com/tinkerverse-dev/py-search-engine): Inverted index with BM25 ranking, phrase queries, and fuzzy matching
- [py-template-engine](https://github.com/tinkerverse-dev/py-template-engine): AST-compiled HTML template engine with auto-escaping
- [py-ar-engine](https://github.com/tinkerverse-dev/py-ar-engine): Planar marker detection, homography estimation, and 3D pose projection
- [py-autograd](https://github.com/tinkerverse-dev/py-autograd): Scalar reverse-mode automatic differentiation engine and MLP training
- [py-mini-llm](https://github.com/tinkerverse-dev/py-mini-llm): Decoder-only Transformer language model with NumPy backpropagation
- [py-visual-recognition](https://github.com/tinkerverse-dev/py-visual-recognition): HOG and PCA/SVM visual feature recognition pipeline
- [py-vr-simulator](https://github.com/tinkerverse-dev/py-vr-simulator): Madgwick sensor fusion, SLERP head tracking, and barrel distortion renderer
- [py-nand-cpu](https://github.com/tinkerverse-dev/py-nand-cpu): From NAND gates to an 8-bit microcoded CPU and assembler

### JavaScript ESM / Node.js (5 Repositories)
- [js-didact](https://github.com/tinkerverse-dev/js-didact): Concurrent fiber UI library with hooks and DOM reconciliation
- [js-redux](https://github.com/tinkerverse-dev/js-redux): Predictable state container with middleware and `combineReducers`
- [js-promises](https://github.com/tinkerverse-dev/js-promises): Spec-compliant Promises/A+ asynchronous state machine
- [js-minipack](https://github.com/tinkerverse-dev/js-minipack): Dependency graph module bundler with CommonJS runtime emitter
- [js-bot-framework](https://github.com/tinkerverse-dev/js-bot-framework): HMAC webhook router, command parser, and rate-limiter on `node:http`

### Go 1.24 (6 Repositories)
- [go-docker](https://github.com/tinkerverse-dev/go-docker): Linux namespace, cgroups v2, and rootfs container isolation runtime
- [go-redis](https://github.com/tinkerverse-dev/go-redis): Concurrent RESP v2 server with AOF persistence and `MULTI`/`EXEC`
- [go-btree-db](https://github.com/tinkerverse-dev/go-btree-db): 4 KiB paged B+Tree database with CRC32 WAL crash recovery
- [go-raft](https://github.com/tinkerverse-dev/go-raft): Raft consensus engine with snapshotting and fast conflict backtracking
- [go-bittorrent](https://github.com/tinkerverse-dev/go-bittorrent): Bencode parser, peer wire protocol, and concurrent downloader
- [go-blockchain](https://github.com/tinkerverse-dev/go-blockchain): PoW blockchain with ECDSA P-256 signatures and Merkle proofs

### Rust (6 Repositories)
- [rs-cli-search](https://github.com/tinkerverse-dev/rs-cli-search): Recursive text search CLI with Thompson NFA regex and `--json`
- [rs-web-server](https://github.com/tinkerverse-dev/rs-web-server): Multi-threaded HTTP/1.1 server supporting `Range 206` and chunked transfer
- [rs-browser-engine](https://github.com/tinkerverse-dev/rs-browser-engine): HTML/CSS parser, layout engine, and software rasterizer
- [rs-regex-engine](https://github.com/tinkerverse-dev/rs-regex-engine): Thompson NFA + subset-construction DFA anti-ReDoS regex engine
- [rs-lisp](https://github.com/tinkerverse-dev/rs-lisp): Lisp interpreter with lexical closures, TCO, macros, and atoms
- [rs-tiny-compiler](https://github.com/tinkerverse-dev/rs-tiny-compiler): Four-stage Lisp-to-C compiler with line/column diagnostics

### C11 POSIX Systems (4 Repositories)
- [c-memory-allocator](https://github.com/tinkerverse-dev/c-memory-allocator): `mmap()`-backed allocator with coalescing and canary checks
- [c-shell](https://github.com/tinkerverse-dev/c-shell): POSIX shell with pipelines, redirections, conditionals, and builtins
- [c-kilo-editor](https://github.com/tinkerverse-dev/c-kilo-editor): Terminal text editor with `termios`, syntax highlighting, and atomic save
- [c-tcp-ip-stack](https://github.com/tinkerverse-dev/c-tcp-ip-stack): Ethernet, ARP, IPv4, ICMP, UDP, DNS, 11-state TCP FSM, and Linux TUN/TAP

### C++20 Graphics, Emulation & Game (6 Repositories)
- [cpp-ray-tracer](https://github.com/tinkerverse-dev/cpp-ray-tracer): Multi-threaded Monte Carlo path tracer with BVH and dielectrics
- [cpp-voxel-engine](https://github.com/tinkerverse-dev/cpp-voxel-engine): Greedy meshing voxel world with vertex AO, 3D DDA, and Z-buffer rasterizer
- [cpp-physics-2d](https://github.com/tinkerverse-dev/cpp-physics-2d): Rigid-body 2D physics with rotated OBB SAT and Coulomb friction
- [cpp-chip8](https://github.com/tinkerverse-dev/cpp-chip8): 35-opcode CHIP-8 VM with quirks, disassembler, and binary snapshots
- [cpp-raycaster](https://github.com/tinkerverse-dev/cpp-raycaster): Clean-room 2D DDA raycaster with sprites, sliding doors, and PPM/BMP export
- [cpp-roguelike-game](https://github.com/tinkerverse-dev/cpp-roguelike-game): Turn-based roguelike with BSP dungeons, shadowcasting FOV, A* AI, and ANSI UI

### Assembly, Freestanding C, Verilog HDL & Java 21 (4 Repositories)
- [x86-os-kernel](https://github.com/tinkerverse-dev/x86-os-kernel): 32-bit x86 MBR bootloader and C11 kernel with IDT, PIC, PIT, and COM1 serial
- [arm-baremetal-os](https://github.com/tinkerverse-dev/arm-baremetal-os): ARMv7 bare-metal kernel with PL011 UART, PL190 VIC, SP804 timer, and shell
- [verilog-riscv-cpu](https://github.com/tinkerverse-dev/verilog-riscv-cpu): RV32I RISC-V processor core in Verilog verified via Verilator and Icarus
- [java-kafka-broker](https://github.com/tinkerverse-dev/java-kafka-broker): Segmented CRC32 commit log and non-blocking NIO TCP broker in Java 21 LTS
