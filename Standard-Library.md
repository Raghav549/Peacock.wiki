# Standard library and command reference

The Python reference compiler registers 1,327 keys. These include 174 original entries, some with aliases, and 1,153 mathematical and logical commands. The bootstrap VM and standalone Linux compiler do not implement the complete expanded registry.

- [Command families and examples](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/research/commands.md)
- [Signatures and capabilities](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/peacock/compiler/builtins.py)
- [Imports and module resolution](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/language/modules.md)
- [Reference API](https://github.com/Raghav549/Peacock/wiki/API-Reference)

Run `python tools/verify_command_catalog.py` to compile the generated examples and check the truth tables.
