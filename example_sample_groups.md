# Sample Grouping File Format

This document describes the expected format for sample grouping files used in the RNA-Seq analysis.

## File Format

Sample grouping files should be in TSV (Tab-Separated Values) format with the following structure:

### Required Columns

- **ID.1**: Sample submitter ID (must match TCGA sample IDs)
- **Additional columns**: Any additional metadata columns are allowed

### Example File: `less_than_iii.tsv`

```tsv
ID.1	AJCC_Stage	Mutation_Status
TCGA-AH-6903-01A-11R-1928-07	I	MUC16_mutated
TCGA-CD-A48A-01A-12R-A36D-31	II	MUC16_mutated
TCGA-XX-XXXX-01A-11R-XXXX-07	I	MUC16_mutated
```

### Example File: `greater_than_iii.tsv`

```tsv
ID.1	AJCC_Stage	Mutation_Status
TCGA-YY-YYYY-01A-11R-YYYY-07	III	MUC16_mutated
TCGA-ZZ-ZZZZ-01A-11R-ZZZZ-07	IV	MUC16_mutated
TCGA-WW-WWWW-01A-11R-WWWW-07	III	MUC16_mutated
```

## Important Notes

1. **Column naming**: The `ID.1` column name is **required** and must match exactly
2. **Sample IDs**: Must be valid TCGA sample submitter IDs
3. **File format**: Use TSV format with tab separators
4. **No headers required**: Headers are optional but recommended for clarity
5. **Exclusive groups**: Sample IDs should not overlap between groups

## Creating Your Own Sample Files

1. **Identify your samples**: Use TCGA data portal or TCGAbiolinks to find relevant samples
2. **Group by condition**: Separate samples into your experimental groups
3. **Export to TSV**: Save as tab-separated values
4. **Verify format**: Ensure the `ID.1` column exists and contains valid sample IDs

## Troubleshooting

- **"Column names not as expected" error**: Check that your file has an `ID.1` column
- **"Group IDs were not exclusive" error**: Ensure no sample appears in both groups
- **"Something went wrong when comparing IDs" error**: Verify sample IDs exist in TCGA data
