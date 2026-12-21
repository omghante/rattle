# Why Rattle Was Built (In Simple Words)

Rattle is a Rust-like programming language built to solve a big problem: **how do we write super-fast, low-level software that we can mathematically prove has no bugs or memory corruption?**

Below are the major reasons Rattle (along with **AnTT** and **x86-model**) was created, with references to the repository docs and concrete examples.

---

## 1. AI-Written Code Needs Mathematical Guarantees

- **Why**: As AI models (LLMs) write more software, human code review alone is not enough to catch subtle bugs or security vulnerabilities. Rattle lets an author (human or AI) write code **and** a mathematical proof that it works.
- **How it helps**: Reviewers only need to read the short contracts (`requires` / `ensures`) and specifications (`specs/`), because the proof checker (**AnTT**) automatically verifies that the implementation obeys them.
- **Doc references**:
  - [README.md](../README.md) (Overview)
  - [rattle/docs/THREAT_MODEL.md](../rattle/docs/THREAT_MODEL.md)
  - [antt/README.md](../antt/README.md)

### Example: A Contract You Can Read at a Glance
From [rattle/docs/GUIDE.md](../rattle/docs/GUIDE.md):

```rattle
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```
- `#[total]` means this function **never panics** and **always finishes** (no infinite loops).
- `ensures { result ≡ specs.larger x y }` is a mathematical promise written in AnTT: the return value equals `specs.larger x y`.

---

## 2. Proving `unsafe` Low-Level Code Is Actually Safe

- **Why**: Fast systems software (OS kernels, memory allocators, compression libraries, SIMD/AVX-512) often needs `unsafe` code (like raw pointers or skipping bounds checks). In normal Rust, `unsafe` means *"trust the programmer."*
- **How it helps**: In Rattle, `unsafe` blocks are **verified just like safe code**. You can skip runtime checks when the caller proves mathematically that the operation is valid.
- **Doc references**:
  - [rattle/README.md](../rattle/README.md) (How it works)
  - [rattle/docs/GUIDE.md](../rattle/docs/GUIDE.md)

### Example: Skipping Bounds Checks Safely
From [README.md](../README.md) (citing [rattle/tests/programs/vec/vec/src/lib.rt](../rattle/tests/programs/vec/vec/src/lib.rt)):

```rattle
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```
- There is **no runtime bounds check** inside `at`.
- Instead, `requires { index < length self.now }` forces every caller to **prove at compile time** that `index` is within bounds. If a caller cannot prove it, the program will not compile.

---

## 3. End-to-End Proofs Down to Real CPU Bytes

- **Why**: Most verified languages only prove properties about high-level source code, and then trust a huge, unverified compiler (like LLVM) to produce machine code. A compiler bug can break everything you proved.
- **How it helps**: Rattle proves correctness all the way down to the executable bytes running on an x86-64 Linux processor:
  1. **Source & Contracts** -> lowered to **MIR** (Middle Intermediate Representation).
  2. **Verified Backend** -> proves optimizations and code generation preserve MIR's behavior.
  3. **x86-model** -> a formal model of x86-64 CPUs and Linux syscalls (in Lean and AnTT) used to state what the final binary does when executed.
- **Doc references**:
  - [README.md](../README.md) (Overview & Demos)
  - [rattle/compiler/backend/refinement/README.md](../rattle/compiler/backend/refinement/README.md)
  - [x86-model/README.md](../x86-model/README.md)
  - [x86-model/x86/docs/CLAIM.md](../x86-model/x86/docs/CLAIM.md)
  - [x86-model/x86-user/docs/CLAIM.md](../x86-model/x86-user/docs/CLAIM.md)

### Example: Verified Expression Compiler (`exprc`)
From [rattle/examples/exprc/README.md](../rattle/examples/exprc/README.md) (and its Lean counterpart [x86-model/x86-demo/README.md](../x86-model/x86-demo/README.md)):
- `exprc` compiles a tiny expression language into an x86 Linux executable.
- Its theorem is one line: **when Linux loads and runs the emitted executable bytes, it prints the exact value that a simple reference interpreter returns.**

---

## 4. Fast Builds and Fast Binaries (Without Giving Up Proofs)

- **Why**: Formal verification tools are often slow to build or produce slow code. Rattle is designed to be practical for real systems work.
- **How it helps**:
  - **Fast compilation**: Targets ~10x faster debug builds than Rust and `<100ms` incremental edits, plus `--unproved` mode for rapid iteration while prototyping.
  - **Fast binaries**: Includes a verified, self-hosted `O3` optimizing backend competitive with LLVM `O3`.
- **Doc references**:
  - [README.md](../README.md)
  - [rattle/README.md](../rattle/README.md) (Building without proofs)
  - [rattle/docs/GUIDE.md](../rattle/docs/GUIDE.md) (Setting up a crate)

### Real-World Performance Examples
- **Verified `zlib`** ([rattle/examples/zlib/README.md](../rattle/examples/zlib/README.md)): Decompresses files ~1.5x faster than `libdeflate` in preliminary benchmarks, with even inline AVX-512 assembly verified against a 500-line spec.
- **Verified Ray Tracer** ([rattle/examples/ray_tracer/README.md](../rattle/examples/ray_tracer/README.md)): Proven from real-number physics down to floating point, SIMD, and threads.

---

## 5. A Small Trusted Base (Don't Trust the Whole Compiler)

- **Why**: Compilers and proof generators are complex and can have bugs.
- **How it helps**: You do **not** have to trust Rattle's borrow checker or proof generator—AnTT's small kernel checks every proof they produce. Rattle also bootstraps its own compiler from AnTT and rechecks backend proofs with AnTT alone.
- **Doc references**:
  - [rattle/docs/THREAT_MODEL.md](../rattle/docs/THREAT_MODEL.md)
  - [rattle/bootstrap/README.md](../rattle/bootstrap/README.md)
  - [rattle/bootstrap/recheck/README.md](../rattle/bootstrap/recheck/README.md)
  - [antt/docs/overview.md](../antt/docs/overview.md)

---

## 6. Gradual Adoption via the Rust Dialect

- **Why**: Requiring full mathematical proofs for every single function from day one is too hard for large projects.
- **How it helps**: Rattle lets you start with ordinary Rust (`#![dialect(Rust)]` or `.rs` files) to get **automatic memory-safety proofs** with no contracts, and then add `requires` / `ensures` contracts only where you want deeper functional correctness.
- **Doc references**:
  - [rattle/docs/GUIDE.md](../rattle/docs/GUIDE.md) (Starting without proofs)
  - [rattle/tests/dialect/README.md](../rattle/tests/dialect/README.md)

### Example: Plain Rust Function Verified Safe Automatically
From [rattle/docs/GUIDE.md](../rattle/docs/GUIDE.md):

```rattle
fn normalize(word: &str) -> String {
    word.chars()
        .filter(|c| c.is_alphabetic())
        .collect::<String>()
        .to_lowercase()
}
```
- No contracts or handwritten proofs needed—Rattle proves it is memory-safe automatically (though it may still panic or return a wrong answer until you add contracts).

---

## 7. Built for Large-Scale Proofs (`AnTT`)

- **Why**: Traditional proof assistants can become slow or unpredictable when scaling to huge codebases or AI-generated proofs.
- **How it helps**: **AnTT** (Rattle's proof assistant) uses **controlled unfolding** (definitions are opaque by default so caching works cleanly), parallel per-declaration checking, and a small kernel.
- **Doc references**:
  - [antt/README.md](../antt/README.md)
  - [antt/docs/primer.md](../antt/docs/primer.md)
  - [antt/docs/overview.md](../antt/docs/overview.md)
  - [antt/mathlib/README.md](../antt/mathlib/README.md)

### Example: Scaling Beyond Programs to Mathematics
- AnTT checks **nearly all of Lean's Mathlib** (>230,000 theorems) in ~6 minutes on 16 cores (cold run, preliminary).
- It also checked a **1.4 GB** AnTT translation of a Lean proof of the Generalized Riemann Hypothesis ([antt/mathlib/README.md](../antt/mathlib/README.md)).

