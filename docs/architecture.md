# Architecture

[Sota](../README.md) is designed to support direct allocation and standard
C++ containers over the same caller-owned storage. The diagram shows the
planned dependencies.

```text
  Standard containers      Typed owners        Raw storage clients
           |                    |                       |
     PMR adapters       Lifetime utilities               |
           |                    |                       |
           +--------------------+-----------------------+
                                |
                      Direct allocator API
                                |
                     Core memory primitives
```

An application can supply a buffer, a backing allocator or, eventually,
storage obtained through an optional operating system backend. A fixed
arena only needs the buffer. No layer assumes a particular application,
logging system, graphics API or scheduler.

## Components and build boundaries

| Planned CMake target | Responsibility |
| --- | --- |
| `Sota::Core` | Header-only alignment, checked arithmetic, byte ranges and layout calculations |
| `Sota::Allocators` | Allocation strategies and generic allocator operations built on Core |
| `Sota::PMR` | Adapters exposing allocator instances as standard memory resources |
| `Sota::Sota` | Aggregate target for enabled components |

Keep the fixed-buffer path usable through headers alone. Compile platform
backends and substantial diagnostics separately when they are introduced.
The portable core has no POSIX dependency. Linux x86-64 is the first
development target. Pointer size, page size and cache line size are
platform properties.

## Storage, lifetime and ownership

| Layer | Planned interfaces | Responsibility |
| --- | --- | --- |
| Raw storage | `allocate`, `deallocate`, optional `allocate_at_least` | Reserve and return aligned bytes |
| Typed storage | `allocate_for<T>`, `deallocate_for<T>` | Check byte counts and derive alignment |
| Object lifetime | `create<T>`, `destroy<T>` | Construct and destroy objects and handle construction failures |
| Unique ownership | `UniqueAllocation`, `UniqueObject`, `UniqueArray` | Tie cleanup to the lifetime of a move-only owner |
| Group ownership | `ObjectArena` | Own registered objects and destroy them in reverse construction order |

`MemoryBlock` is a borrowed byte range. Copying it neither copies its
contents nor transfers the right to free the allocation. A typed storage
request does not call a constructor. When construction fails, the typed
helper must clean up any constructed elements and return storage according
to the allocator's contract.

Stateful allocators have stable addresses by default. Borrowers, adapters
and owners depend on the allocator and its backing storage remaining alive.
The allocator itself may need to outlive an empty container that still
refers to it through a PMR adapter.

## Example lifetimes in a parser

Consider a parser that keeps tokens only while decoding one record.

1. The caller provides a scratch buffer and constructs an arena over it.
2. A PMR adapter borrows the arena. A temporary token vector uses the adapter.
3. The parser moves or copies the persistent result into independently
   owned storage, including any strings the result references.
4. The vector is destroyed before the adapter. The arena can now reset
   and reuse its buffer for the next record.

Clearing a vector alone can leave it holding capacity from the arena.
Resetting the arena at that point would invalidate storage still held by
the vector.

## Resource composition

A tracking resource above an arena measures client requests. A tracking
resource below a growing arena measures backing allocations. These totals
answer different questions. Benchmarks must identify where measurements
were taken.

## Allocation contracts

A direct allocation request specifies the size in bytes and a power-of-two
alignment. A successful request exposes exactly the requested number of
bytes. The optional `allocate_at_least` operation may expose extra usable
capacity. A zero-byte request or allocation failure returns an empty block
without advancing the arena cursor. Deallocation requires the original
block and the requested alignment.

A PMR adapter translates allocation failure into `std::bad_alloc` and
follows the `std::pmr::memory_resource` contract for resource equality and
deallocation.

## Arena checkpoints

A checkpoint records a position in the arena. Rolling back invalidates
allocations made after that position. Nested checkpoints close in reverse
order. Committing an inner checkpoint keeps its allocations subject to
rollback by the enclosing checkpoint.

An object arena destroys registered objects in reverse construction order
before it reclaims their storage. A reset retains acquired storage for
reuse. A release returns owned storage to the upstream source. The caller
retains ownership of any external buffer throughout.
