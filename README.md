> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# VectorTick

[![CI](https://github.com/Aneesh495/VectorTick/actions/workflows/ci.yml/badge.svg)](https://github.com/Aneesh495/VectorTick/actions/workflows/ci.yml)
[![C++20](https://img.shields.io/badge/C%2B%2B-20-blue.svg)](https://en.wikipedia.org/wiki/C%2B%2B20)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

VectorTick is a high-performance C++20 columnar analytics engine for market data. It is built for financial tick ingestion, durable columnar storage, and low-latency SQL query execution.

It combines wire-speed PCAP ingestion, durable VTS1 columnar segments backed by hardware CRC32C, a typed SQL query compiler, a vectorized SIMD executor (NEON & AVX2), native host JIT compilation with strict $W \oplus X$ security, and deterministic replay.

---

## Key Features

- **Wire-Speed Market Ingestion**: Decodes VTP1 packets from standard PCAP files, with support for little- and big-endian capture formats, nanosecond and microsecond timestamps, and 802.1Q VLAN tagging.
- **Durable Columnar Storage (VTS1)**: Twelve canonical market columns stored in 64-byte aligned blocks, using bitpacking, dictionary encoding, run-length encoding (RLE), CRC32C integrity checksums, zone maps, and bloom filters.
- **Transactional Catalog & Durability**: An append-only WAL journal with torn-write detection, atomic two-phase commits, crash recovery, and segment compaction.
- **Typed SQL Query Engine**: A case-insensitive SQL lexer and parser that supports projections, aliases, `WHERE` expressions, `GROUP BY`, aggregate functions (`COUNT`, `SUM`, `MIN`, `MAX`, `AVG`), `ORDER BY`, and `LIMIT`.
- **Multiple Execution Backends**:
  - **Scalar Reference Interpreter**: A pure functional semantic oracle with checked arithmetic.
  - **Portable Vectorized Executor**: A cache-conscious executor that processes data in 1024-row chunks, with runtime SIMD dispatch (ARM NEON & x86 AVX2).
  - **Host JIT Compiler**: Emits native machine code for Apple Silicon AArch64 and x86-64, with a strict $W \oplus X$ policy and macOS `MAP_JIT` write protection.
- **Deterministic Market Replay**: Verifies sequence monotonicity, paces replay at microsecond granularity, and sustains line-rate replay (>220 million events/sec).
- **Verification**: Unit and integration suites, native and SQL campaigns, fuzz smoke tests, plus AddressSanitizer and UndefinedBehaviorSanitizer gates.

---

## Verified Performance

These numbers were measured on an Apple Silicon host (`Darwin arm64`, AppleClang, Release build):

| Benchmark Stage | Measured Throughput | Description |
|---|---|---|
| **CRC32C Integrity Check** | **7.56 GB/s** | Hardware-accelerated / table CRC32C checksums |
| **Scalar Interpreter Oracle** | **12.88 Mop/s** | Pure functional SSA interpreter |
| **Host JIT Execution** | **136.56 Mop/s** | Native compiled machine code (10.6x speedup) |
| **Vectorized Filter Scan** | **16.00 Mrows/s** | Columnar filter scan with selection vectors |
| **Vectorized Aggregation (NEON)** | **114.02 Mrows/s** | SIMD-accelerated sum/min/max/count reductions |
| **VTS1 Storage Write** | **20.31 Mev/s** | Full 12-column encoded disk serialization |
| **VTS1 Storage Read** | **23.65 Mev/s** | Columnar memory-mapped deserialization |
| **Deterministic Replay** | **224.68 Mev/s** | Line-rate replay with monotonicity verification |

---

## Architecture Overview

```
                      +-----------------------------+
                      |   PCAP / Network Capture    |
                      +-----------------------------+
                                     |
                                     v
                      +-----------------------------+
                      |     VTP1 Frame Decoder      |
                      +-----------------------------+
                                     |
                                     v
                      +-----------------------------+
                      |   VTS1 Columnar Writer      |
                      | (BitPack, RLE, CRC32C, WAL) |
                      +-----------------------------+
                                     |
                +--------------------+--------------------+
                |                                         |
                v                                         v
+-------------------------------+         +-------------------------------+
|       SQL Query Engine        |         |     Deterministic Replay      |
|  (Lexer -> Parser -> Typer)   |         |   (Monotonic Sequence Check)  |
+-------------------------------+         +-------------------------------+
                |
                v
+-------------------------------+
|     SSA IR Representation     |
+-------------------------------+
        |               |
        v               v
+---------------+ +---------------+
|  Vectorized   | |   Host JIT    |
|  SIMD (NEON)  | |  (A64 / X86)  |
+---------------+ +---------------+
```

---

## CLI Applications

VectorTick includes command-line applications and a benchmark:

### 1. `vectortick_demo`
Runs a complete end-to-end pipeline demonstration:
```bash
./build/bin/vectortick_demo
```

### 2. `vectortick_inspect`
Inspects segment headers, column descriptors, zone maps, bloom filters, and previews data rows:
```bash
# Print summary, descriptors, zone maps, bloom filter, and first 10 rows:
./build/bin/vectortick_inspect -s -m -d 10 market_data.vts
```

### 3. `vectortick_query`
Executes SQL queries against columnar segment files:
```bash
# Aggregation query
./build/bin/vectortick_query market_data.vts "SELECT COUNT(*), SUM(quantity), AVG(price_ticks) WHERE price_ticks > 15000"

# Projection query with limits
./build/bin/vectortick_query -l 20 market_data.vts "SELECT instrument_id, price_ticks, quantity WHERE instrument_id = 101"
```

### 4. `vectortick_replay`
Replays a segment file deterministically with rate limiting and monotonicity checks:
```bash
# Maximum line-rate replay:
./build/bin/vectortick_replay -s market_data.vts

# Replay paced at 10,000 events/sec:
./build/bin/vectortick_replay -r 10000 market_data.vts
```

### 5. `vectortick_ingest`
Ingests PCAP captures into durable VTS1 segments:
```bash
python3 tools/generate_events.py --count 1000 --output input.pcap
./build/bin/vectortick_ingest input.pcap output.vts
./build/bin/vectortick_query output.vts "SELECT COUNT(*)"
```

This synthetic capture produces a segment with 1,000 events.

### 6. `vectortick_bench`
Executes the comprehensive benchmark suite and outputs JSON performance data:
```bash
./build/bin/vectortick_bench --json bench/results.json
```

---

## Building and Testing

### Prerequisites
- C++20 compliant compiler (`AppleClang 15+`, `Clang 16+`, or `GCC 13+`)
- CMake 3.24+
- Ninja or Make
- Python 3 for the capture generator and verification tools

### Quick Start
```bash
# Configure and build Release
make build BUILD_TYPE=Release

# Run the configured CTest suites in parallel
make test

# Run end-to-end demo
make demo

# Run benchmark suite and verify results
make benchmark
make verify
```

### Sanitizer Builds (ASan + UBSan)
```bash
# Clean, build, and test with AddressSanitizer and UndefinedBehaviorSanitizer
make sanitize
```

### Full Acceptance Pipeline
To run the complete automated acceptance pipeline (Release build, test suites, sanitizers, fuzz smoke testing, demo, dataset generation, benchmarks, stress testing, and LOC audit):
```bash
make acceptance
```

---

## Documentation

- [Detailed Repair & Audit Resolution Status](docs/REPAIR_STATUS.md)
- [Architecture & Design Specifications](docs/ARCHITECTURE.md)
- [Architecture Decision Records (ADRs)](docs/adr/README.md)

---

## License

MIT. See [LICENSE](LICENSE).


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
