Each data file should include the following metadata.

## In the `FILE_NOTES` column. 

Not repeated across lines. Entered only once in the column. The @ tag is added to the entries.

* @filename - included because the individuals files will be later assembled together and we need to know the original individual filename.
* @compiler - name of the person responsible for compiling this data file
* @details - Any relevant details regarding the file or data in this file. Each `@details` entry will appear as a paragraph when the data file meta data are reported.
* @references - Any citations for the `CITATION` column. One per citation. So if there are 2 different entries in the `CITATION` column, then you would have 2 `@references` entries in the `FILE_NOTES` column. Make sure to add the citation code from the `CITATION` column so we know what citation code goes with the full citation.

For example, the following might appear in the first 3 rows of the `FILE_NOTES` column.

```
@filename LCchinook2020
@compiler Mari Williams
@details Data were downloaded from CAX July 10, 2021 and later some individual years were corrected. See line notes.
@details The data corrections occurred in April 2022 and involved errors in the fraction wild for Carbon River in 2018 and 2019.
@references CAX07102021 Coordinated Assessments Downloaded July 10, 2021.
```

## `CITATION` column

A citation code for the data. A longer citation can be added to either the `LINE_NOTES` or `FILE_NOTES` with tag `@references` (see above).

Examples of citation codes for the 2020 VR: CAX07102021, pers. comm. from XYZ, A&P file name, Haggerty, M.J. 2005.

## `CONTRIBUTOR` column 

The original data source. If additional comments are needed specific to a population or year add those to the `LINE_NOTES` column. If additional comments are needed that apply to the whole data file, add those to the `FILE_NOTES` column in `@details`.

Example of contributors from the 2020 VR: Washington Department of Fish and Wildlife, Yakama Nation Fisheries, Oregon Department of Fish and Wildlife.

## `LINE_NOTES` column

If you need to add line (aka, year) specific notes for a data entry, add those to the `LINE_NOTES` column.



