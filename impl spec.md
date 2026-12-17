On-demand token scanning.

Recursive descent parsing with precedence handling.

Dedicated, arena-allocated syntax nodes.

Recursive, destination-driven bytecode lowering.

A register VM.

Fixed register storage with 128-bit payloads followed by one byte per type tag. A register index selects the corresponding payload and tag.

Inline storage for all six vector types. Explore SIMD for component-wise arithmetic.

For growable collections, compare an appended tag region in a single allocation with separately allocated payload and tag arrays. Evaluate Odin's `#soa` support for fixed and growable storage.

Explore scanning tags to identify heap references during garbage collection.
