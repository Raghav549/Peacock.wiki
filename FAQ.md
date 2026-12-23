# Frequently asked questions

## Do I need Python?

The full reference CLI needs Python 3.11 or later. Extracted native executables use a smaller language profile. The [standalone Linux compiler](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/sankalak.md) can rebuild from a native seed without Python or a C compiler.

## Why are there two versions?

The 0.15.0 toolchain accepts language 0.4. Run `python -m peacock version` to inspect both.

## Can I run untrusted binaries?

Native programs inherit operating system permissions. See [security](https://github.com/Raghav549/Peacock/wiki/security) and isolate unfamiliar code.
