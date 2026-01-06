# 📝 SwiftSC Specification

The formal technical specification for the SwiftSC smart contract language and its WebAssembly-based execution model.

## 📂 Contents

- **Grammar**: Formal EBNF and syntax rules.
- **Semantics**: Detailed behavior of language constructs and ARC.
- **Host Interface**: Specification of all host function calls.

## 🧠 Memory Model: ARC (Automatic Reference Counting)

SwiftSC-Lang uses an Automatic Reference Counting (ARC) model to manage heap-allocated memory, particularly for `String` and `Vec<T>`.

### Reference Counts
- Every heap allocation includes a 64-bit reference counter at offset 24.
- When a reference is assigned to a new variable, the compiler injects a `retain()` call which increments the counter.
- When a reference goes out of scope, the compiler injects a `release()` call which decrements the counter.
- When the counter reaches zero, `mem_free()` is called automatically.

### Storage Persistence
Note that ARC does not apply to storage variables, which are persisted in the blockchain state and managed by the consensus engine.

We welcome technical feedback on the spec! See [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

Apache 2.0
