## FCPs

Here we track all the FCPs of the team. These reflect consensus decisions and
are thus a useful starting point for figuring out what is (and is not)
guaranteed. Note however that only the official documentation (the Reference and
standard library docs) are actually normative stable guarantees.

- Stack-allocated 8-aligned objects are insufficiently aligned by MSCV on x86-32.
  [That is indeed UB when such pointers flow to Rust.](https://github.com/rust-lang/rust/issues/112480#issuecomment-1606326864)
- The validity invariant of integers, floats, bool, thin raw pointers, and char is [as documented here](https://github.com/rust-lang/unsafe-code-guidelines/issues/439).
- The validity invariant of function pointers is [as documented here](https://github.com/rust-lang/unsafe-code-guidelines/issues/440).
- Typed copies [reset all padding bytes to uninitialized memory](https://github.com/rust-lang/unsafe-code-guidelines/issues/301#issuecomment-1661617803).
- Layout [cannot change at runtime](https://github.com/rust-lang/unsafe-code-guidelines/issues/97).
- Unsafe code gets to [assume that `size == stride` in arrays](https://github.com/rust-lang/unsafe-code-guidelines/issues/176).
- The `*` projection (value-to-place conversion) itself is never UB;
  instead, inbounds/alignment checks get [deferred to later during place evaluation](https://github.com/rust-lang/reference/pull/1387).
- `_` patterns in `match` [do not read from the place, they only require place construction itself to succeed without UB](https://github.com/rust-lang/rust/pull/103208#issuecomment-1735947916).
- Atomic loads [can work on read-only memory, but only under some conditions](https://github.com/rust-lang/rust/pull/115577#issuecomment-1731284113).
- Zero-sized memory accesses and offsets [are NOPs](https://github.com/rust-lang/unsafe-code-guidelines/issues/472)
- The validity invariant of [slice wide pointer metadata are defined here](https://github.com/rust-lang/unsafe-code-guidelines/issues/510).
- [Int-to-pointer transmutation is questionable.](https://github.com/rust-lang/rust/pull/122379#issuecomment-1994699439)
- [Redundant StorageDead/StorageLive are legal.](https://github.com/rust-lang/rust/issues/99160#issuecomment-2155924538)
- [`size_of_val` is safe to call on slice-tailed unsized types with a dynamic slice length of 0.](https://github.com/rust-lang/rust/pull/126152#issuecomment-2220159220)
- [`&UnsafeCell<T>` can just be cast to `*mut T`, no need to go through `get`](https://github.com/rust-lang/unsafe-code-guidelines/issues/281#issuecomment-3868179193)
- [Validity of references does not depend on the contents of memory](https://github.com/rust-lang/unsafe-code-guidelines/issues/414#issuecomment-4370876572)
- [Unions are always valid](https://github.com/rust-lang/unsafe-code-guidelines/issues/438#issuecomment-4616572154)
- [References to uninhabited types are uninhabited](https://github.com/rust-lang/unsafe-code-guidelines/issues/413#issuecomment-4643360626)
- [Atomic volatile operations should be a thing](https://github.com/rust-lang/unsafe-code-guidelines/issues/615#issuecomment-4886738015)
- [The bytes of a pointer have to stay in the original order for provenance to remain valid](https://github.com/rust-lang/unsafe-code-guidelines/issues/558#issuecomment-5144668429)
- [Allocations are allowed to grow, but not shrink](https://github.com/rust-lang/rust/pull/159729#issuecomment-5153013962)
- [Read-only allocations are a thing](https://github.com/rust-lang/rust/pull/159503#issuecomment-5150309157)
- [Volatile accesses to non-AM memory may trap](https://github.com/rust-lang/rust/pull/160564)
- [UB does not time-travel](https://github.com/rust-lang/reference/pull/2320)
- [Closures act like `MaybeDangling`](https://github.com/rust-lang/rust/pull/160745)
- [References to enum fields can *transiently* change the discriminant](https://github.com/rust-lang/unsafe-code-guidelines/issues/621)
- [Wide pointers with vtable metadata require that vtable to be for the right trait as part of their validity invariant](https://github.com/rust-lang/unsafe-code-guidelines/issues/516#issuecomment-8098235973)

Also see [this automatically maintained list](https://github.com/search?q=org%3Arust-lang+label%3At-opsem+label%3Afinished-final-comment-period&type=pullrequests),
which however might not be fully accurate.
