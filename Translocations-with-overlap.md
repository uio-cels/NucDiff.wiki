## Translocations with overlap

**Translocation** - a group of different types of inter-chromosomal structural rearrangements which occur when two regions located on different reference sequences are placed nearby in the same query sequence. 

**Translocation with overlap** - a translocation with a partial overlap between the two query fragments.


<br><br>
![](https://github.com/uio-cels/NucDiff/blob/master/Figures_README/Translocation_overlap.png)
**Figure 1:** Translocation with overlap example. The reference coordinates End_r_1 and St_r_2, corresponding to the breakpoint ends End_q_1 and St_q_2, respectively, coincide with the reference translocated block ends Trl_end_r_1 and Trl_st_r_2. 

<br><br>
![](https://github.com/uio-cels/NucDiff/blob/master/Figures_README/Translocation_overlap_2.png)
**Figure 2:** Translocation with overlap example. The reference coordinates End_r_1 and St_r_2, corresponding to the breakpoint ends End_q_1 and St_q_2, respectively, do not coincide with the reference translocated block ends Trl_end_r_1 and Trl_st_r_2. A', B' and R' are reverse complements of A, B and R, respectively.

<br><br>

A translocation with overlap difference is output in the **query_struct.gff** and **ref_struct.gff** files. Information about the reference repeated regions corresponding to the query overlapped region is output in **ref_additional.gff**. Information about the translocated blocks is also output in the **ref_blocks.gff** and **query_blocks.gff** files. The descriptions and examples of the last two files can be found at their wiki pages.

<br><br>
An example with the translocation with overlap entries in **query_struct.gff** : 
```
##gff-version 3
##sequence-region	query_1	1	1005
query_1	NucDiff_v2.0	SO:0001873	501	506	.	.	.	ID=SV_1;Name=translocation-overlap;overlap_len=6;ref_sequence_1=ref_1;blk_1_query=1-506;blk_1_ref=501-1006;blk_1_query_len=506;blk_1_ref_len=506;blk_1_st_query=1;blk_1_st_ref=501;blk_1_end_query=506;blk_1_end_ref=1006;ref_sequence_2=ref_2;blk_2_query=501-1005;blk_2_ref=501-1005;blk_2_query_len=505;blk_2_ref_len=505;blk_2_st_query=501;blk_2_st_ref=501;blk_2_end_query=1005;blk_2_end_ref=1005;color=#A0A0A0
##sequence-region	query_2	1	1020
query_2	NucDiff_v2.0	SO:0001873	500	521	.	.	.	ID=SV_2;Name=translocation-overlap;overlap_len=22;ref_sequence_1=ref_1;blk_1_query=1-521;blk_1_ref=2006-2526;blk_1_query_len=521;blk_1_ref_len=521;blk_1_st_query=1;blk_1_st_ref=2006;blk_1_end_query=521;blk_1_end_ref=2526;ref_sequence_2=ref_2;blk_2_query=500-1020;blk_2_ref=2005-2525;blk_2_query_len=521;blk_2_ref_len=521;blk_2_st_query=500;blk_2_st_ref=2005;blk_2_end_query=1020;blk_2_end_ref=2525;color=#A0A0A0
```

<br><br>
The **query_struct.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                 | Content               |Notes                                               |
| ----------------------------|-----------------------|----------------------------------------------------|
| col 1                       | Query_seq             ||
| col 2                       | NucDiff_v2.0          | name and current version of the tool 
| col 3                       | SO:0001873            | Sequence Ontology accession number corresponding to the "interchromosomal_breakpoint" SO term 
| col 4                       | End_q_1               ||
| col 5                       | St_q_2                ||
| col 6/col 7/col8            | .                     | score/strand/phase fields are not used   
| col 9, ID                   | "SV_1"                |  ID in query_struct.gff is related to ID in ref_struct.gff|
| col 9, Name                 | "translocation-overlap" ||
| col 9, overlap_len          | Length(R)             ||
| col 9, ref_sequence_1       | Ref_seq_1              ||
| col 9, blk_1_query          | St_q_1 - End_q_1      ||
| col 9, blk_1_ref            | Trl_st_r_1 - Trl_end_r_1 ||
| col 9, blk_1_query_len      | Length(A)             ||
| col 9, blk_1_ref_len        | Length(A*)            ||
| col 9, blk_1_st_query       | St_q_1                ||
| col 9, blk_1_st_ref         | St_r_1                ||
| col 9, blk_1_end_query      | End_q_1               ||
| col 9, blk_1_end_ref        | End_r_1               || 
| col 9, ref_sequence_2       | Ref_seq_2              ||
| col 9, blk_2_query          | St_q_2 - End_q_2      ||
| col 9, blk_2_ref            | Trl_st_r_2 - Trl_end_r_2 ||
| col 9, blk_2_query_len      | Length(B)             ||
| col 9, blk_2_ref_len        | Length(B*)            ||
| col 9, blk_2_st_query       | St_q_2                ||
| col 9, blk_2_st_ref         | St_r_2                ||
| col 9, blk_2_end_query      | End_q_2               ||
| col 9, blk_2_end_ref        | End_r_2               || 

<br><br>
An example with the translocation with overlap entries in **ref_struct.gff** : 

```
##gff-version 3
##sequence-region	ref_1	1	21563
ref_1	NucDiff_v2.0	SO:0001873	1006	1006	.	.	.	ID=SV_1.1;Name=translocation-overlap;overlap_len=6;query_sequence=query_1;query_coord=506;breakpoint_query=501-506;blk_query=1-506;blk_ref=501-1006;blk_query_len=506;blk_ref_len=506;color=#A0A0A0
ref_1	NucDiff_v2.0	SO:0001873	2526	2526	.	.	.	ID=SV_2.1;Name=translocation-overlap;overlap_len=22;query_sequence=query_2;query_coord=521;breakpoint_query=500-521;blk_query=1-521;blk_ref=2006-2526;blk_query_len=521;blk_ref_len=521;color=#A0A0A0
##sequence-region	ref_2	1	21563
ref_2	NucDiff_v2.0	SO:0001873	501	501	.	.	.	ID=SV_1.2;Name=translocation-overlap;overlap_len=6;query_sequence=query_1;query_coord=501;breakpoint_query=501-506;blk_query=501-1005;blk_ref=501-1005;blk_query_len=505;blk_ref_len=505;color=#A0A0A0
ref_2	NucDiff_v2.0	SO:0001873	2005	2005	.	.	.	ID=SV_2.2;Name=translocation-overlap;overlap_len=22;query_sequence=query_2;query_coord=500;breakpoint_query=500-521;blk_query=500-1020;blk_ref=2005-2525;blk_query_len=521;blk_ref_len=521;color=#A0A0A0
```

<br><br>
The **ref_struct.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields             | Content for Translocation block 1|Content for Translocation block 2|Notes                       |
| ------------------------|----------------------------------|------------------------------|----------------------------|
| col 1                   | Ref_seq_1                        |Ref_seq_2                     |
| col 2                   | NucDiff_v2.0                      |NucDiff_v2.0                   | name and current version of the tool 
| col 3                   | SO:0001873                        |SO:0001873 | Sequence Ontology accession number corresponding to the "interchromosomal_breakpoint" SO term 
| col 4                   | End_r_1                          |St_r_2                        |
| col 5                   | End_r_1                          |St_r_2                        |
| col 6/col 7/col8        | .                                 |.                              | score/strand/phase fields are not used 
| col 9, ID               | "SV_1.1"                         |"SV_1.2"                      | ID in ref_struct.gff is related to ID in query_struct.gff
| col 9, Name             | "translocation-overlap"          |"translocation-overlap"       |
| co9 9, overlap_len      | Length(R)                        |Length(R)                     | 
| col 9, query_sequence   | Query_seq                        |Query_seq                     |
| col 9, query_coord      | End_q_1                          |St_q_2                        |
| col 9, breakpoint_query | End_q_1 - St_q_2                 |End_q_1 - St_q_2              |
| col 9, blk_query        | St_q_1 - End_q_1                 |St_q_2 - End_q_2              | 
| col 9, blk_ref          | Trl_st_r_1 - Trl_end_r_1         |Trl_st_r_2 - trl_end_r_2      |        
| col 9, blk_query_len    | Length(A)                     |Length(B)                     |
| col 9, blk_ref_len      | Length(A*)                    |Length(B*)                    |


An example with the additional information in **ref_additional.gff** : 

```
##gff-version 3
##sequence-region	ref_1	1	21563
ref_1	NucDiff_v2.0	SO:0000001	1001	1006	.	.	.	ID=Region_1;Name=Translocation_overlap_region;overlap_len=6;color=#8E00A1
ref_1	NucDiff_v2.0	SO:0000001	2505	2526	.	.	.	ID=Region_2;Name=Translocation_overlap_region;overlap_len=22;color=#8E00A1
##sequence-region	ref_2	1	21563
ref_2	NucDiff_v2.0	SO:0000001	501	506	.	.	.	ID=Region_14;Name=Translocation_overlap_region;overlap_len=6;color=#8E00A1
ref_2	NucDiff_v2.0	SO:0000001	2005	2026	.	.	.	ID=Region_15;Name=Translocation_overlap_region;overlap_len=22;color=#8E00A1
```

<br><br>
The **ref_additional.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields             | Content for Translocated block 1 |Content for Translocated block 2 |Notes                       |
| ------------------------|--------------------------------|-------------------------------|----------------------------|
| col 1                   | Ref_seq_1                        |Ref_seq_2                      |
| col 2                   | NucDiff_v2.0                  |NucDiff_v2.0                  | name and current version of the tool 
| col 3                   | SO:0000001                    |SO:0000001 |Sequence Ontology accession number corresponding to the "region" SO term 
| col 4                   | Rep_st                         |St_r_2                         |
| col 5                   | End_r_1                        |Rep_end                        |
| col 6/col 7/col8            | .                     | score/strand/phase fields are not used      
| col 9, ID               | "Region_1"                     |"Region_2"                     |
| col 9, Name             | "Translocation_overlap_region" |"Translocation_overlap_region" |
| col 9, overlap_len      | Length(R)                      |Length(R)                      |

