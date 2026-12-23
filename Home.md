# Welcome to PEACOCK 🦚

**PEACOCK** is an AI-native programming language with **Sanskrit source syntax**
(`.सूत्र`), a verified bytecode compiler (`.बीज`), a capability-sandboxed VM, its own
tensor/autodiff/transformer engine, and a CPU graphics stack. The reference CLI requires Python 3.11+ and its standard library. Native builds, editor tools and optional training have [separate dependencies](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/DEPENDENCIES.md).

> **Status:** 0.15.0 preview. The Python reference toolchain now carries a 2,185-symbol Sanskrit math registry and 1,327 native commands (174 original + 1,153 expanded). The [native subset](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/bootstrap/README.md) compiles itself and [सङ्कलक](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/sankalak.md) rebuilds standalone on Linux x86-64 with the original 174 natives; the expanded catalog and symbol registry are Python-reference only. See [Roadmap & Status](https://github.com/Raghav549/Peacock/wiki/Roadmap-%26-Status).

## Reference guides

[Mathematics](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/mathematics.md) · [Historical sources](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/research/primary-texts.md) · [Command registry](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/research/commands.md) · [Native compiler](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/sankalak.md) · [Release history](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/CHANGELOG.md)

## Quick start

```bash
git clone https://github.com/Raghav549/Peacock.git && cd Peacock
git checkout e769e424a1174fab6b5d8208b21c30563abfd5cd
./bin/peacock version
./bin/peacock run examples/hello.सूत्र        # Hello from PEACOCK
./bin/peacock run examples/xor.सूत्र --grant गणना  # trains to accuracy 1.0
./bin/peacock test                            # full regression suite
```

## 📚 Wiki navigation

### Learn
| Page | Covers |
| --- | --- |
| [Getting Started](https://github.com/Raghav549/Peacock/wiki/Getting-Started) | Installation, first program, examples, grants |
| [Language Syntax](https://github.com/Raghav549/Peacock/wiki/Language%E2%80%90Syntax) | Types, declarations, control flow, generics, errors |
| [Sanskrit Grammar](https://github.com/Raghav549/Peacock/wiki/Sanskrit%E2%80%90Grammer) | Vocabulary, Unicode rules, व्याकरण engine, boundaries |
| [Tutorials](https://github.com/Raghav549/Peacock/wiki/Tutorials) | Walkthroughs: tour, XOR net, tensors, aurora, 3D, UI |

### Build
| Page | Covers |
| --- | --- |
| [Compiler](https://github.com/Raghav549/Peacock/wiki/Compiler) | Lexer → parser → types → PIR → `.बीज`, verifier, optimiser |
| [Runtime](https://github.com/Raghav549/Peacock/wiki/Runtime) | VM frames, values, faults, budgets, determinism |
| [AI Engine](https://github.com/Raghav549/Peacock/wiki/AI-engine) | Tensors, autodiff, training, model format |
| [Transformers](https://github.com/Raghav549/Peacock/wiki/Transformers-%26-Attentions) | Attention, multi-head, blocks, causal/cross/decoder |
| [Graphics](https://github.com/Raghav549/Peacock/wiki/Graphics) | Colour science, rasteriser, UI, 3D, motion |
| [CLI Reference](https://github.com/Raghav549/Peacock/wiki/CLI-Reference) | Every command, grants, exit codes |
| [API Reference](https://github.com/Raghav549/Peacock/wiki/API-Reference) | Python embedding surface |

### Ship
| Page | Covers |
| --- | --- |
| [Security](https://github.com/Raghav549/Peacock/wiki/security) | Capability model, sandbox, threat model |
| [Contributing](https://github.com/Raghav549/Peacock/wiki/Contributing) | Evidence-first workflow, tests, design issues |
| [Troubleshooting](https://github.com/Raghav549/Peacock/wiki/Troubleshooting) | Common errors, fixes, FAQ |
| [Roadmap & Status](https://github.com/Raghav549/Peacock/wiki/Roadmap-%26-Status) | What works, what doesn't, what's next |

## 🖼️ See it running

Real captured output lives in the
[repository README](https://github.com/Raghav549/Peacock#-screenshots):
CLI session, aurora gradient rendered by `examples/aurora.सूत्र`, 3D scene
(588 triangles), and presented animation frames.

## 🔗 Elsewhere

- [Repository](https://github.com/Raghav549/Peacock) ·
  [Releases](https://github.com/Raghav549/Peacock/releases) ·
  [Issue tracker](https://github.com/Raghav549/Peacock/issues) ·
  [Documentation index](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/README.md)
