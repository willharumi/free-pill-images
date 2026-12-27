# Free pill images

5,710 pictures of US prescription and over the counter pills, free to use with credit. Each one is drawn from FDA label data to the same standard: same light, same angle, same background.

<table>
<tr><td align="center" width="25%"><img src="https://pill.gallery/img/lisinopril-20.jpg" width="180" alt="Pink Lisinopril 20 mg, imprint LUPIN 20"><br>Lisinopril 20 mg<br><code>LUPIN 20</code></td><td align="center" width="25%"><img src="https://pill.gallery/img/amoxicillin-500.jpg" width="180" alt="Blue & Pink Amoxicillin 500 mg, imprint A 45"><br>Amoxicillin 500 mg<br><code>A 45</code></td><td align="center" width="25%"><img src="https://pill.gallery/img/nitroglycerin-9-tcl1223.jpg" width="180" alt="Green and clear yellow Nitroglycerin ER 9 mg, imprint TCL 1223"><br>Nitroglycerin ER 9 mg<br><code>TCL 1223</code></td><td align="center" width="25%"><img src="https://pill.gallery/img/dexamethasone-6-par129.jpg" width="180" alt="Green Dexamethasone 6 mg, imprint par 129"><br>Dexamethasone 6 mg<br><code>par 129</code></td></tr>
<tr><td align="center" width="25%"><img src="https://pill.gallery/img/benzonatate-200-a2.jpg" width="180" alt="Clear yellow Benzonatate 200 mg, imprint A2"><br>Benzonatate 200 mg<br><code>A2</code></td><td align="center" width="25%"><img src="https://pill.gallery/img/celecoxib-100-teva7165.jpg" width="180" alt="Blue and white Celecoxib 100 mg, imprint TEVA 7165"><br>Celecoxib 100 mg<br><code>TEVA 7165</code></td><td align="center" width="25%"><img src="https://pill.gallery/img/methocarbamol-750.jpg" width="180" alt="Orange Methocarbamol 750 mg, imprint G 750"><br>Methocarbamol 750 mg<br><code>G 750</code></td><td align="center" width="25%"><img src="https://pill.gallery/img/buspirone-5-ze36.jpg" width="180" alt="White Buspirone 5 mg, imprint ZE 36"><br>Buspirone 5 mg<br><code>ZE 36</code></td></tr>
</table>

- **License:** [CC BY 4.0](LICENSE). Free for personal and commercial work, with a credit to pill.gallery
- **Search them by drug, imprint, color or shape:** [pill.gallery API](https://pill.gallery/api/), no key and no account
- **In 3D:** every pill is also a [free GLB model](https://github.com/willharumi/free-3d-pill-models)

## What is here

| Path | What it holds |
|---|---|
| `images/` | One JPG per pill on white, 760 by 760 |
| `transparent/` | The same pills with no background, WebP, 1200 by 1200 |
| `pills.csv`, `pills.json` | The list: name, ingredient, strength, imprint, color, shape, size, maker, NDC product code and image address |

A picture's file name is the pill's `id` in the list. `lisinopril-20` is `images/lisinopril-20.jpg` and `transparent/lisinopril-20.webp`.

## Find a pill

```
https://pill.gallery/api/v1/pills?imprint=LUPIN+20
https://pill.gallery/api/v1/pills?drug=lisinopril&color=pink
```

```python
import pandas as pd
pills = pd.read_csv('pills.csv')
blue_capsules = pills[(pills['shape'] == 'capsule') & pills['color_groups'].fillna('').str.contains('blue')]
```

The National Library of Medicine closed Pillbox, its pill picture service, in January 2021. This set is not a copy of it. All pictures here are our own drawings.

## Good to know

- **These are illustrations, not photographs.** Never use them alone to identify a pill. Ask a pharmacist.
- Shade and thickness are estimates. `matched_to_photo` is `false` in the list when a pill was drawn from the words of its label alone.
- The set does not hold every US pill yet. It grows as new ones are drawn. Some pills in it are no longer sold.
- If you train a model on these, remember that they are clean renders. Real photos of pills look different.

## License and credit

The images are licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Credit them like this:

> Pill image by [pill.gallery](https://pill.gallery), CC BY 4.0

The license covers the images. Drug names, logos and imprints belong to the companies that own them, and the license does not give you rights to those.

Found a mistake in a picture? [Open an issue](https://github.com/willharumi/free-pill-images/issues) with the pill's `id`.
