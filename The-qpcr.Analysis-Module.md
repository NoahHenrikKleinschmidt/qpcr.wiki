### Predefined Analyses using `qpcr.Analysis`

The submodule `qpcr.Analysis` (or `qA` for short) contains a number of workflows that allow quick and simple analysis of single datasets or a vast number of datasets alike. 

##### single Delta CT analysis: `qpcr.Analysis.single_deltaCt`
`qpcr.Analysis.single_deltaCt` is designed to work with one single input data file where the first group of replicates represents the normaliser. 
`qpcr.Analysis.single_deltaCt` expects the following parameters to work with: 


| Parameter        | Explanation                                                  | Example                                                      |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| data_file        | the source file                                              | "mydata.csv"                                                 |
| replicates       | the number of replicates in each group of replicates. Either n (int) or tuple | 3 (each group has 3 replicates) or (3, 3, 2) (two groups each with three replicates, and one with only 2) |
| mode             | either "replicate" (default) or "stats". determines if results shall be maintained with all replicate values or if Avg+StDev shall be directly computed | replicate" (default) or "stats"                              |
| group_names      | List of strings (default None) to provide a name to each group of replicates. If None are provided Group1, Group2,… will automatically be assigned | ["GeneX", "GeneY"]                                           |
| anchor           | "first", "grouped" (default), or float. determines if the first Delta CT shall be taken against either: ("first") the very first entry of the input data file, ("grouped", default) the first entry in each group of replicates respectively, or (any float) any specific given value | "first" or "grouped" (default) or any float (e.g. 5.56)      |
| dCt_exp          | True (default) / False allows to choose wether to compute $$Ct_1-Ct_0$$ (False) instead of $$2^{(Ct_1-Ct_0)}$$ (True, default) | True (default) / False                                       |
| export           | True (default) or False. determines wether or not a csv file shall directly be written from the results | True/False                                                   |
| transpose        | transpose columns and rows during export, True (default) or False | True/False                                                   |
| exportname_addon | Any string (optional) to add to the name of the exported csv file (if export=True is set) | "My_analysis"                                                |


##### Delta-Delta CT analysis: `qpcr.Analysis.delta_deltaCt`
`qpcr.Analysis.delta_deltaCt` is designed to work with one input file for the data from the normaliser and a list of input files for each of the target genes to be analysed. 
`qpcr.Analysis.delta_deltaCt` shares many parameters with `qpcr.Analysis.single_deltaCt` but requires a few additional ones. All parameters of `qpcr.Analysis.delta_deltaCt` are:


| Parameter        | Explanation                                                  | Example                                                      |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| data_files       | the source files                                             | ["geneX.csv", "geneY.csv"]                                   |
| replicates       | the number of replicates in each group of replicates. Either n (int) or tuple | 3 (each group has 3 replicates) or (3, 3, 2) (two groups each with three replicates, and one with only 2) |
| mode             | either "replicate" (default) or "stats". determines if results shall be maintained with all replicate values or if Avg+StDev shall be directly computed | replicate" (default) or "stats"                              |
| normaliser       | a source file for the normaliser                             | "Norm.csv"                                                   |
| run_names        | List of strings (default "auto"). A name for each of the files within data_files. By default it will pick the filename | ["geneX", "geneY"] or "auto" (default)                       |
| group_names      | List of strings (default None) to provide a name to each group of replicates. If None are provided Group1, Group2,… will automatically be assigned | ["wildtype", "geneZ_knockout"]                               |
| anchor           | "first", "grouped" (default), or float. determines if the first Delta CT shall be taken against either: ("first") the very first entry of the input data file, ("grouped", default) the first entry in each group of replicates respectively, or (any float) any specific given value | "first" or "grouped" (default) or any float (e.g. 5.56)      |
| dCt_exp          | True (default) / False allows to choose wether to compute $$Ct_1-Ct_0$$ (False) instead of $$2^{(Ct_1-Ct_0)}$$ (True, default) | True (default) / False                                       |
| export           | True (default) or False. determines wether or not a csv file shall directly be written from the results | True/False                                                   |
| transpose        | transpose columns and rows during export, True (default) or False | True/False                                                   |
| exportname_addon | Any string (optional) to add to the name of the exported csv file (if export=True is set) | "My_analysis"                                                |


##### Preview: `qpcr.Analysis.preview_results`
`qpcr.Analysis.preview_results` takes in the results dictionary of either `qpcr.Analysis.single_deltaCt` or `qpcr.Analysis.delta_deltaCt` and generates a bar chart of the results for each analysed target gene and assembles them into a subplots figure. The figure object is returned so it can be saved. The `figsize` can be directly adjusted within `qpcr.Analysis.preview_results`. The layout may also be transposed using `transpose=True`.

```python
f = qpcr.Analysis.preview_results(result)
f
```
![f0](https://user-images.githubusercontent.com/89252165/130362851-5d2d157a-49b0-4a21-8886-df9721542da7.png)


##### Show all results in one grouped chart: `qpcr.Analysis.make_aggregate_plot`
To see all results of one DeltaDelta-Ct analysis within one grouped barchart (grouped according to the groups of replicates) the function `qpcr.Analysis.make_aggregate_plot` may be used. It takes in a results dictionary and the optional parameters `figsize`, `colormap`, and `title`. 

```python
f = qpcr.Analysis.make_aggregate_plot(result, title="ddCt rel 28S", figsize=(6, 3.8))
f
```
![f2](https://user-images.githubusercontent.com/89252165/130361975-9ac6d737-4124-47d0-9498-798348116b0a.png)

##### Make grouped barplots for related samples: `qpcr.Analysis.make_grouped_plots`
When you have measured different isoforms of the same gene or have the same gene under different experimental conditions, you most likely want to display the results side-by-side in a grouped barchart. The `qpcr.Analysis.preview_results` only generates single-dataset barcharts. However, using`qpcr.Analysis.make_grouped_plots` you can easily generate the desired grouped barcharts. The function makes use of an auxiliary function that tries to find related samples by comparing their names (run_names). It will group similarly named samples together and generate a grouped barplot for each group of samples. 

Note that this method is not 100% reliable and sample nomenclature can greatly aid or impair this process! The function takes in a results dictionary as well as the optional parameters `figsize` and `colormap`. Using the argument `subplots` (default `subplots=True`) you may either generate one figure with subplots for each barplot (similar to preview_results) or using `subplots=False` you may create an individual figure for each plot. If you choose to have individual figures the function will return a list of all figures it created, otherwise it will return only one figure with all the subplots in it. Using `transpose=True` you may change the layout when using `subplots=True`. Notice that the function will create normal barplots for these samples that did not find any related ones. If you only want to plot samples that have found related ones you can use `no_loners=True` to only plot grouped charts and ignore the rest.

Normally, the function will use the entire run_names to find matching samples. If you only wish to use part of the names you may use the optional parameter `match_first=True` together with  `delimiter="_"` which tell the function to split the run_names at the delimiter and only use the first word as search-key (this was primarily developed for operability within the [qpcr-Analyser web-app](https://github.com/NoahHenrikKleinschmidt/qpcr-Analyser.git) and is usually not relevant for the coding-user). 

If no appropriate groupings were found it could be due to the similarity _cutoff_. By default `cutoff=0.63` but this may be adjusted to any value 0-1 to assist finding the desired sample groups.  

```python
f = qA.make_grouped_plots(result, subplots=True)
f
```
![f3](https://user-images.githubusercontent.com/89252165/130362344-c88611f9-4388-463e-a437-b233b04ef0a1.png)


##### Normalise two conditions: `qpcr.Analysis.normalise_pairs`
`qpcr.Analysis.normalise_pairs` allows to normalise entire sets of sample dictionaries against a corresponding set of normalisers. This is especially useful when for instance separate RNA isoforms were analysed separately with different primer pairs and are now supposed to be normalised against each other. `qpcr.Analysis.normalise_pairs` takes in a _dictionary of targets_ and a _dictionary of normalisers_ (!). It will then iteratively normalise each target with its corresponding normaliser (hence, both dictionaries must contain the right order of targets and normalisers). Optionally, it is possible to assign `pair_names` to give specific titles to each normalisation. It also takes in arguments `export`(True/False) to save the result directly to a csv file (True is default), if export=True is set, an `export_location` must be given to save the file. It is also possible to transpose the results data using `transpose=True`. 