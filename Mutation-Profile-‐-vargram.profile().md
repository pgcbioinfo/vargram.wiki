⚠️ NOTE: This wiki is no longer maintained. Go to [the VARGRAM documentation website](https://pgcbioinfo.github.io/vargram/) for installation instructions and tutorials.


A mutation profile, consisting of rows of bar plots where the x-axis corresponds to mutations and the y-axis corresponds to (normalized) counts, can be generated using the plot method `vargram.profile()`.

***
⚠️ NOTE: Unless otherwise specified (e.g. `fname` in [`vargram.key()](#vargram.key())), all arguments to these methods are **keyword** arguments, rather than positional arguments.
***


## 〽️ Class vargram()
The data for the mutation profile is specified upon the creation of a `vargram` instance. When providing sequence files, three arguments are necessary: `seq` (`str`), `ref` (`str`), and `gene` (`str`), which has the following expected values:
1. The path of the single FASTA (extensions may be `.fa` or `.fasta`) file of sequences is provided through `seq`. Alternatively, a directory of FASTA files may be provided. In which case, each separate FASTA file is treated as its own batch or stack. VARGRAM will sort the filenames and plot them accordingly.
2. The path of the reference sequence is provided through `ref`. Alternatively, the name or shortcut of a [Nextclade dataset](https://docs.nextstrain.org/projects/nextclade/en/stable/user/datasets.html) may be provided instead. When this is provided instead, the `gene` argument won't be necessary. To get a list of available datasets, run `nextclade dataset list`. Note that the official name is on the first column, not on the attribute column.
3. The path of the genome annotation file is provided through `gene`. The file must follow [GFF3 format](https://docs.nextstrain.org/projects/nextclade/en/stable/user/input-files/03-genome-annotation.html).

As an example, the shortcut for the Nextclade SARS-CoV-2 reference dataset is 'sars-cov-2'. A `vargram` instance may be created by running:
```
vg = vargram(seq='path/to/my_covid_sequences.fa', ref='sars-cov-2')
```

Alternatively, a CSV file path or pandas.DataFrame may be provided instead through the argument `data` (`str` or `pandas.DataFrame`):
```
vg = vargram(data='path/to/mydata.csv')
```
When this is the case, you must provide what the `x` and `group` columns are (see [`vargram.profile()`](#vargram.profile())). If, however, the provided file path is already a [Nextclade analysis output](https://docs.nextstrain.org/projects/nextclade/en/stable/user/output-files/04-results-tsv.html), simply set `nextclade` (`bool`) to `True` and VARGRAM will know which columns to consider:
```
vg = vargram(data='path/to/my_nextclade_output.csv', nextclade=True)
```

## 📊 Plot method - vargram.profile()

`vargram.profile()` has several keyword arguments with default values:
1. `threshold` (`int`, default `50`) sets the minimum number of raw counts for a mutation (or `x` value) to be included. This threshold is applied per batch (or `stack` value).
2. `x` (`str`, default `'mutation'`) specifies the column from which to take the x-axis values for the bar plots.
3. `y` (`str` default empty string) specifies the column for the y-axis values (i.e. the counts).
4. `ytype` (`str`) determines whether to normalize the counts (`ytype=weights`) or not (`ytype=counts`). The normalization is done per batch (or `stack`). When multiple batches or stacks are detected, the default value is `'weights'`. Otherwise, `'counts'`.
3. `group` (`str`, default `'gene'`) specifies the column whose unique values will determine the bar plots (with their corresponding `x` values) to be created.
4. `stack` (`str`, default `'batch'`) specifies the column for the batches or the sets of (`x` value, `y` value) pairs.

✍️ **Example**

Suppose we have a custom file `my_metadata.csv` where rows correspond to samples and some of the columns are 'lineage', 'region', and 'month'. To produce a profile where each bar plot corresponds to a region and the x values are lineages with batches or stacks taken from the 'month' values, run: 
```
vg.profile(x='lineage', group='region', stack='month')
```

## 🌸 Aesthetic methods

Aesthetic methods customize the mutation profile by changing aesthetic attributes (e.g. color), modifying given data (using e.g. `vargram.struct()), or providing additional data (e.g. `vargram.key()`). These methods must be sandwiched between the plot and terminal methods.

### vargram.aes()

There are several ways to customize the mutation profile. 
1. Change the batch or stack names with `stack_label` (`str` or `list`).
2. Change their corresponding colors with `stack_color` (`str` or `list`).
3. Change the legend title for the batches or stacks with `stack_title` (`str`).
4. Change the legend title for the genes or groups with `group_title` (`str`). When gene or group names exceed their bar plot widths, VARGRAM automatically creates a legend for those genes or groups.
4. Change the y-axis label with `ylabel` (`str`).

✍️ **Example**

Say we have three batches and we want to change their labels based on location and colors using hex values. 
```
vg.aes(stack_label=['Philippines', 'Asia', 'World'], 
       stack_color=['#657C93', '#009193', '#E33E84'], 
       stack_title='Region')
```

### vargram.key()

A heatmap highlighting certain key mutations or `x` values may be created using this method. This is useful when you want to compare your samples to a reference lineage. `vargram.key()` has one required positional argument `fname` which takes in a Pandas DataFrame or CSV file. This pandas.DataFrame or CSV file may contain gene and mutation columns, which are unique to that, e.g., reference lineage such as BA.1. Custom `x` and `group` columns can be provided. Otherwise, they take the same default values as in `vargram.profile()`.

Such a "key" pandas.DataFrame or CSV file for later use may also be created with VARGRAM(see [`vargram.save()`](#vargram.save())).

The heatmap may be customized with additional keywords `label` for the key name and `color` for its color.

✍️ **Example**

Suppose we want to compare our samples and their mutations with the Omicron BA.2 and Delta B.1.617.2 lineages, with respective key files `omicron.csv` and `delta.csv` that have columns which match default values 'gene' and 'mutation'. (See [`vargram.stat()`](#vargram.stat()) for how to make your own key files.) To add the keys plus some aesthetic specifications, we can simply write:
```
vg.key('omicron.csv', label='BA.2')
vg.key('delta.csv', label='B.1.617.2')
```
The first key added will constitute the first row of the heatmap, the second key added will form the second row, and so on.

### vargram.struct()

VARGRAM automatically determines which gene or group bar plot goes to which row and in what order in an attempt to create a compact figure. However, you may want to rearrange the rows and/or show only certain genes or groups. This can be done with `vargram.struct()`, which takes one required positional argument: a formatted string where gene or group names are separated by a comma and rows are separated by a forward slash.

✍️ **Example**

We have the following genes: 'ORF1a', 'ORF1b', 'M', 'S', and 'N'. Say we only want to keep 'ORF1a', 'ORF1b' and 'M' such that on the first row 'M' is followed by 'ORF1a' and on the second row is 'ORF1b' alone. This new structure can be specified as follows:
```
vg.struct('M,ORF1a/ORF1b')
```

## 🖼️ Terminal methods

The terminal methods are independent of each other and will each run even in the absence of the other and in whatever order. At least one terminal method must be called per figure script. 

### vargram.show()

`vargram.show()` displays the figure and takes no argument. 

✍️ **Example**

Simply write:
```
vg.show()
``` 

### vargram.stat()

`vargram.stat()` returns the plot data as a pandas.DataFrame. The columns of this DataFrame include the specified `group` (default 'gene'), `x` (default 'mutation'), the batches (with their own individual columns), 'sum' (i.e. the sums the counts of the previous batch columns), and if provided, the keys. For the key columns, a `1` indicates that the mutation or `x` value of that row is include in that key. A `0` indicates otherwise.

✍️ **Example**

We can explore the plot data as any other pandas.DataFrame:
```
data = vg.stat()
data.head(5) # Look at the first 5 rows
```

### vargram.save()

`vargram.save()` can be used to save figures and the accompanying plot data. It has one required positional argument: the path to save the image or data. To save the figures, VARGRAM calls `matplotlib.pyplot.savefig()` and to save the data, VARGRAM calls `pandas.DataFrame.to_save()`. In addition to the required file path argument, you may add the additional keyword arguments of these respective Matplotlib and Pandas methods.

✍️ **Example**

Suppose we want to save a figure as a PDF file with a dpi of 300. Say we also want to save the accompanying plot data as a CSV, keeping only the counts for 'batch_1'. 
```
vg.save('my_mutation_profile.pdf', dpi=300)
vg.save('my_mutation_data.csv', columns=['gene','mutation','batch_1'])
```
We can also use `vargram.save()` to create key files. Say we want to generate a key file for Omicron BA.1. We have loads of BA.1 sequences and we want to keep only mutations that occur at least 100 times. A key file can be created as follows:
```
vg = vargram(seq='my_omicron_sequences.fa', ref='sars-cov-2') # Provide the data as usual
vg.profile(threshold=100) # Keep mutations that occur at least 100 times
vg.save('my_omicron.csv') # Save the data
my_omicron = vg.stat() # Or get the data
```