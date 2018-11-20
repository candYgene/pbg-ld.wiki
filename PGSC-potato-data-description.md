TODO

`ftp://ftp.solgenomics.net/genomes/Solanum_tuberosum/annotation/PGSC_4.03/`

```
PGSC_DM_V403_genes.gff.zip
PGSC_DM_V403_DArT.gff.zip
potato_69011SNPs_potato_dm_v4.03.gff3.zip
```
Note: There are many non-unique CDS IDs in the GFF file!

```
grep PGSC0003DMC400026562  PGSC_DM_V403_genes.gff
ST4.03ch01	BestORF	CDS	161722	161785	.	-	0	ID=PGSC0003DMC400026562;Parent=PGSC0003DMT400039134;name="Defensin J1-2"
ST4.03ch01	BestORF	CDS	160499	160659	.	-	2	ID=PGSC0003DMC400026562;Parent=PGSC0003DMT400039134;name="Defensin J1-2"
```
```
python SIGA.py db -uV PGSC_DM_V403_genes.gff
2018-11-06 20:17:15,113 - INFO - Populating features
Traceback (most recent call last):t-order relations: 286000 features
  File "/home/arnikz/Downloads/gitrepos/candYgene/siga/.venv3/lib/python3.6/site-packages/gffutils/parser.py", line 164, in _split_keyvals
    assert len(item) == 1, item
AssertionError: ['name', '"LEAUX', 'ARABIDOPSIS auxin-regulated protein homolog"']
```
`sed 's/LEAUX=ARABIDOPSIS //' PGSC_DM_V403_genes.gff`

## Update `seqid` (chromosome names)
```
cp PGSC_DM_V403_genes.db{,.org}
cp PGSC_DM_V403_DArT.db{,.org}
cp potato_69011SNPs_potato_dm_v4.03.db{,.org}

sqlite3 PGSC_DM_V403_genes.db "update features set seqid=cast(replace(seqid, 'ST4.03ch', '') as number)"
sqlite3 PGSC_DM_V403_DArT.db "update features set seqid=cast(replace(seqid, 'ST4.03ch', '') as number)"
sqlite3 potato_69011SNPs_potato_dm_v4.03.db "update features set seqid=cast(replace(seqid, 'chr', '') as number)"

```