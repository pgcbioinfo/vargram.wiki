⚠️ NOTE: This wiki is no longer maintained. Go to [the VARGRAM documentation website](https://pgcbioinfo.github.io/vargram/) for installation instructions and tutorials.

***

🧬 VARGRAM is a Python visualization tool for genomic surveillance. Built on [Matplotlib](https://matplotlib.org/) and [Pandas](https://pandas.pydata.org/) and additionally empowered by [Nextclade](https://clades.nextstrain.org/), VARGRAM is meant to make generating insightful figures easy. With the latest update, VARGRAM can generate publication-ready mutation profiles from raw sequence files. As VARGRAM relies on Nextclade for mutation calling, profiles can be created for any viral pathogen.

We plan on adding more plots and features in the coming months. Feel free to request a ✨feature or flag a 🐞bug by [submitting an issue](https://github.com/pgcbioinfo/vargram/issues).

### ⚙️ API

VARGRAM is designed to have a declarative syntax, wherein it is easy to declare what you want to see in the figure. Every VARGRAM script starts by importing the class `vargram`:
```
from vargram import vargram
```

Each figure generated will be an instance of this class and the figure properties (data, colors, etc.) will be class attributes. The data for the figures are specified upon creation of a `vargram` instance, e.g.:
```
vg = vargram(seq='myseq.fa', ref='myref.fa', gene='mygene.gff')
```

The `vargram` class has three types of methods that can be called: 📊"plot", 🌸"aesthetic", and 🖼️"terminal". The 📊plot methods (currently, just `vargram.profile()`) determine what type of figure is generated. It may take in certain arguments (e.g. `threshold` in `vargram.bar()`) related to the plot data. The 🌸aesthetic methods (e.g. `vargram.aes()`) adjust the design (e.g. color) of the plot, but they may also provide additional data (e.g. `vargram.key()`). Finally, the 🖼️terminal methods produce an output which could either be the figure (`vargram.show()`) or the processed data (`vargram.stat()`).

The plot method must be called first, followed by aesthetic methods, and finally, the terminal methods (hence, their name). The terminal methods are independent of each other, i.e. they can be called in any order. Thus, unlike in Matplotlib where `plt.show()` has to be called first before `plt.save()`, VARGRAM makes no preference which of `vargram.show()` and `vargram.save()` is called first. In fact, one can be called without the other.

Explore the wiki to learn more.