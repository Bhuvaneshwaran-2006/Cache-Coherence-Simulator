
# Cache Coherence Simulator

A python simulator for cache coherence protocols (MESI, MOESI, Dragon) using PARSEC benchmark traces.  
It helps evaluate how different protocols perform in multicore systems by analyzing cache statistics and bus traffic.

## Features
- Supports invalidation-based (MESI, MOESI) and update-based (Dragon) protocols
- Trace-driven simulation using PARSEC benchmarks (blackscholes, bodytrack, fluidanimate)
- Reports per-processor cache statistics and bus activity

## Build
```bash
make
```

## Usage
```bash
./coherence <protocol> <trace> <cache-size> <associativity> <block-size>
```

Example:
```bash
./coherence MESI bodytrack 1024 2 16
```

## Output
The simulator prints statistics such as:
- Total cycles, compute cycles, idle cycles
- Load/store instructions
- Cache miss rate
- Bus traffic and invalidations/updates

## License
This project was originally developed as part of CS4223 coursework.
```

---

This version is short, professional, and GitHub‑friendly. Do you want me to also make a **one‑line project description** (for the GitHub repo tagline) that will appear right under the repo name?
