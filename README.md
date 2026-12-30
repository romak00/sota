# Sota

Sota is a modular C++23 memory management library designed for applications
that need explicit control over allocation and object lifetimes.

**Status** — The library is in the design stage. This repository contains
the [architecture specification](docs/architecture.md). There are no
buildable targets or released headers yet.

## Planned capabilities

- Allocate aligned blocks from a caller-provided buffer.
- Reclaim temporary storage in bulk or roll back to a checkpoint.
- Manage object lifetimes individually or destroy groups of objects in
  reverse construction order.
- Use the same allocator through a direct API and a
  `std::pmr::memory_resource` adapter for standard containers.

The first target is a header-only fixed arena for Linux on x86-64.
The portable core will depend only on the C++ standard library. Optional
platform backends will be compiled separately.

## License

[MIT](LICENSE)
