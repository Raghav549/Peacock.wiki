# Tutorials

Try `python -m peacock run examples/historical_math.सूत्र` to reproduce the [historical algorithm examples](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/mathematics.md).

After the tour, build the [direct module example](https://github.com/Raghav549/Peacock/blob/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/language/modules.md) and compare its squares, cubes and record fields with the [native transcript](https://github.com/Raghav549/Peacock/raw/e769e424a1174fab6b5d8208b21c30563abfd5cd/docs/assets/screenshots/native.png).

[Home](https://github.com/Raghav549/Peacock/wiki/Home) · [Getting Started](https://github.com/Raghav549/Peacock/wiki/Getting-Started) · [Language Syntax](https://github.com/Raghav549/Peacock/wiki/Language%E2%80%90Syntax)

Work through these in order; every command is copy-pasteable from the repo root.

## 1. Hello & the tour (10 min)

```bash
./bin/peacock run examples/hello.सूत्र
./bin/peacock run examples/tour.सूत्र
```

`tour` covers structs, lists, loops, ranges, try/catch, assertions and string
methods — map each construct back to [Language Syntax](https://github.com/Raghav549/Peacock/wiki/Language%E2%80%90Syntax).

## 2. Train a neural net (15 min)

```bash
./bin/peacock run examples/xor.सूत्र --grant गणना
```

Expected output:

```
epochs: 400
final loss: 0.0013468142908857894
accuracy: 1.0
```

Read the source: model block `प्रतिमान`, training block `अभ्यास`. Then try
changing `आवृत्ति` (epochs) or `अधिगमदर` (learning rate) and re-run.

## 3. Tensors & autodiff (15 min)

```bash
./bin/peacock run examples/tensors.सूत्र --grant गणना
```

Shows matmul `[[3.5],[7.5]]` and **autodiff vs closed-form max abs difference 0.0**.

## 4. Transformers (20 min)

```bash
./bin/peacock run examples/transformer_demo.सूत्र --grant गणना
```

A 2-layer encoder trained on a synthetic sequence task. Compare with
[Transformers](https://github.com/Raghav549/Peacock/wiki/Transformers-%26-Attentions).

## 5. Render an image (10 min)

```bash
./bin/peacock run examples/aurora.सूत्र --grant सञ्चय
# → examples/out/aurora.png (960×540)
```

Then explore colour: `./bin/peacock run examples/colour_lab.सूत्र`
(oklab `rgb(81 71 210)`, gamut-mapped `rgb(255 101 81)`).

## 6. 3D & presentation (15 min)

```bash
./bin/peacock run examples/scene3d.सूत्र --grant सञ्चय --root .
# → 588 triangles rendered
./bin/peacock run examples/present.सूत्र --grant दृश्य --present out/preview
# → out/preview/frame_*.png + index.html
```

## 7. UI export (10 min)

```bash
./bin/peacock run examples/ui_builder.सूत्र --grant सञ्चय --root .
# → examples/out/ui.html (retained UI tree, 4 nodes)
```

## 8. Sanskrit grammar (10 min)

```bash
./bin/peacock check examples/vyakarana.सूत्र
./bin/peacock व्याकरण संधि राम इन्द्रः        # रामेन्द्रः
```

3,983-sūtra corpus, 20 executable sandhi rules — see [Sanskrit Grammar](https://github.com/Raghav549/Peacock/wiki/Sanskrit%E2%80%90Grammer).

## 9. Ship bytecode (5 min)

```bash
./bin/peacock build examples/hello.सूत्र -o hello.बीज
./bin/peacock disasm hello.बीज
./bin/peacock run hello.बीज
```

## 10. Prove it (10 min)

```bash
./bin/peacock test      # full regression suite
./bin/peacock bench
./bin/peacock fuzz --iterations 200 --seed 1
```

**Next:** [Troubleshooting](https://github.com/Raghav549/Peacock/wiki/Troubleshooting) · [Contributing](https://github.com/Raghav549/Peacock/wiki/Contributing)
