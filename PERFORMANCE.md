# PERFORMANCE.md

## Benchmarks
- Target: 60fps at 10k+ points achieved on desktop in dev. Use prod build for best results.
- Memory stable: sliding window constrains growth.

## Techniques
- Canvas-only rendering for heavy visuals
- requestAnimationFrame loop per canvas with lightweight draw calls
- Memoized viewport & data slices
- Virtualized table
- Sliding data window
- Minimal React state surface (Context + memo)

## Next.js
- Server Component for initial dataset generation
- Route handler for sample API
- Client Components for charts
