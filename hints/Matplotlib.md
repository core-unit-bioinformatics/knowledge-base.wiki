
# Matplotlib

## Prepare plots for Illustrator

Problem: PDF files generated with `matplotlib` (observed in v3.5) contain text that is read
as object/shape per letter by Adobe Illustrator. May also be a problem for other third-party
tools.

Solution: set the following font type after importing `matplotlib`

```python
import matplotlib
matplotlib.rcParams['pdf.fonttype'] = 42
matplotlib.rcParams['ps.fonttype'] = 42
```

Source: [online 2022-09-22](https://jonathansoma.com/lede/data-studio/matplotlib/exporting-from-matplotlib-to-open-in-adobe-illustrator/)

Further explanation on font type 42: [Wikipedia](https://en.wikipedia.org/wiki/PostScript_fonts#Type_42)

## Avoid transparent background (PDF or PNG output)

Problem: PDF or PNG plots have transparent background despite you setting `transparent=False` when calling `savefig()`.

Solution: this weird problem can be solved by setting the following options

```python
.savefig(... , transparent=None, facecolor="w")
```

Source: [github issue 14339](https://github.com/matplotlib/matplotlib/issues/14339)