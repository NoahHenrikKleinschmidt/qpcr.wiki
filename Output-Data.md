## Ouput Data
This package offers great versatility with regard to output formatting. Pre-taylored are two possible formats (although more can be costumised):
##### Default Format: individual replicate values for each assay
<br></br>
| GeneX | GeneY | GeneZ |
| ----- | ----- | ----- |
| 4.56  | 10.23 | 7.56  |
| 4.98  | 11.1  | 7.32  |
| ...   | ...   | ...   |

##### Statistics Format: each assay is represented by Mean and StDev


| Legend | Avg   | StDev |
| ------ | ----- | ----- |
| GeneX  | 4.78  | 0.32  |
| GeneY  | 10.65 | 0.54  |
| ...    | ...   | ...   |


##### Both of these can be transposed as well using `transpose=True` in  `qpcr.export_to_csv`