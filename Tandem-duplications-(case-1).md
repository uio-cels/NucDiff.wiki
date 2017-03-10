## Tandem duplications (case 1)

**Tandem duplication** -  an insertion of an extra copy of some reference sequence region adjacent to this region in the query sequence.

<br><br>
![](https://github.com/uio-cels/NucDiff/blob/master/Figures_README/Tandem_duplication_case1.png)

**Figure 1:** Tandem duplication example (case 1). a) corresponds to a case where a query sequence has the same direction as a reference sequence. b) corresponds to a case with a reverse complemented query sequence. Tandem_duplication, Repeat_q and Repeat_r are similar or near-similar repeat units.


<br><br>
A tandem duplication difference is output in the **query_struct.gff** and **ref_struct.gff** files . Information about the locations of the repeated regions involved in a difference is contained in the **query_additional.gff** and **ref_additional.gff** files.
<br><br>

An example with the tandem duplication entries in **query_struct.gff** : 

```
##gff-version 3
##sequence-region	query_1	1	18196
query_1	NucDiff_v2.0	SO:1000173	3671	3720	.	.	.	ID=SV_1;Name=tandem_duplication;ins_len=50;query_dir=1;ref_sequence=ref_1;ref_coord=3610;query_repeated_region=3621-3670;color=#EE0000
query_1	NucDiff_v2.0	SO:1000173	4786	4850	.	.	.	ID=SV_2;Name=tandem_duplication;ins_len=65;query_dir=1;ref_sequence=ref_1;ref_coord=4675;query_repeated_region=4721-4785;color=#EE0000
```

<br><br>
The **query_struct.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                 | Content               |Notes    |
| ----------------------------|-----------------------|----------------------------------------------------|
| col 1                       | Query_seq             ||
| col 2                       | NucDiff_v2.0          | name and current version of the tool               |
| col 3                       | SO:1000173            | Sequence Ontology accession number corresponding to the "tandem_duplication" SO term| 
| col 4                       | Ins_st                ||
| col 5                       | Ins_end               ||
| col 6/col 7/col8            | .                     | score/strand/phase fields are not used             |
| col 9, ID                   | "SV_1"                | ID in query_struct.gff is equal to ID in ref_struct.gff|
| col 9, Name                 | "tandem_duplication"  ||
| col 9, ins_len              | Length(Tandem_duplication)   ||
| col 9, query_dir            | "1" or "-1"           |-1 if the duplicated tandem unit should be reverse complemented before its insertion to a Ref_seq|
| col 9, ref_sequence         | Ref_seq               ||
| col 9, ref_coord            | Ref_pos               ||
| col 9, query_repeated_region| St_q - End_q          ||


<br><br>
An example with the tandem duplication entries in **ref_struct.gff** : 

```
##gff-version 3
##sequence-region	ref_1	1	16098
ref_1	NucDiff_v2.0	SO:1000173	3610	3610	.	.	.	ID=SV_1;Name=tandem_duplication;ins_len=50;query_dir=1;query_sequence=query_1;query_coord=3671-3720;ref_repeated_region=3561-3610;color=#EE0000
ref_1	NucDiff_v2.0	SO:1000173	4675	4675	.	.	.	ID=SV_2;Name=tandem_duplication;ins_len=65;query_dir=1;query_sequence=query_1;query_coord=4786-4850;ref_repeated_region=4611-4675;color=#EE0000
```

<br><br>
The **ref_struct.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields               | Content            |Notes                                               |
| --------------------------|--------------------|----------------------------------------------------|
| col 1                     | Ref_seq            ||
| col 2                     | NucDiff_v2.0       | name and current version of the tool               |
| col 3                     | SO:1000173         | Sequence Ontology accession number corresponding to the "tandem_duplication" SO term| 
| col 4                     | Ref_pos            ||
| col 5                     | Ref_pos            ||
| col 6/col 7/col8          | .                  | score/strand/phase fields are not used             |
| col 9, ID                 | "SV_1"             | ID in ref_struct.gff is equal to ID in query_struct.gff|
| col 9, Name               | "tandem_duplication"        ||
| col 9, ins_len            | Length(Tandem_duplication)  ||
| col 9, query_dir          | "1" or "-1"        |-1 if the duplicated tandem unit should be reverse complemented before its insertion to a Ref_seq|
| col 9, query_sequence     | Query_seq          ||
| col 9, query_coord        | Ins_st - Ins_end   ||
| col 9, ref_repeated_region| St_r - Ref_pos     ||

<br><br>
An example with the additional information in **query_additional.gff** : 

```
##gff-version 3
##sequence-region	query_1	1	18196
query_1	NucDiff_v2.0	SO:0000657	3621	3670	.	.	.	ID=Region_1;Name=Repeated_region;query_repeat_len=50;difference_type=tandem_duplication;difference_coord_query=3671-3720;difference_len=50
query_1	NucDiff_v2.0	SO:0000657	4721	4785	.	.	.	ID=Region_2;Name=Repeated_region;query_repeat_len=65;difference_type=tandem_duplication;difference_coord_query=4786-4850;difference_len=65
```

<br><br>
The **query_additional.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                   | Content            |Notes    |
| ------------------------------|--------------------|----------------------------------------------------|
| col 1                         | Query_seq          ||
| col 2                         | NucDiff_v2.0       | name and current version of the tool               |
| col 3                         | SO:0000657         | Sequence Ontology accession number corresponding to the "repeat_region" SO term| 
| col 4                         | St_q               ||
| col 5                         | End_q              ||
| col 6/col 7/col8              | .                  | score/strand/phase fields are not used             |
| col 9, ID                     | "Region_1"         | IDs in query_additional.gff and ref_additional.gff are independent|
| col 9, Name                   | "Repeated_region"  ||
| col 9, query_repeat_len       | Length(Repeat_q)   ||
| col 9, difference_type        | "tandem_duplication"||
| col 9, difference_coord_query | Ins_st - Ins_end   ||
| col 9, difference_len         | Length(Tandem_duplication)||


<br><br>
An example with the additional information in **ref_additional.gff** : 

```
##gff-version 3
##sequence-region	ref_1	1	16098
ref_1	NucDiff_v2.0	SO:0000657	3561	3610	.	.	.	ID=Region_1;Name=Repeated_region;ref_repeat_len=50;difference_type=tandem_duplication;difference_coord_ref=3610-3610;difference_len=50;color=#DB0101
ref_1	NucDiff_v2.0	SO:0000657	4611	4675	.	.	.	ID=Region_2;Name=Repeated_region;ref_repeat_len=65;difference_type=tandem_duplication;difference_coord_ref=4675-4675;difference_len=65;color=#DB0101
```

<br><br>
The **ref_additional.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                   | Content            |Notes    |
| ------------------------------|--------------------|----------------------------------------------------|
| col 1                         | Ref_seq            ||
| col 2                         | NucDiff_v2.0       | name and current version of the tool               |
| col 3                         | SO:0000657         | Sequence Ontology accession number corresponding to the "repeat_region" SO term| 
| col 4                         | St_r               ||
| col 5                         | Ref_pos            ||
| col 6/col 7/col8              | .                  | score/strand/phase fields are not used             |
| col 9, ID                     | "Region_1"         | IDs in query_additional.gff and ref_additional.gff are independent|
| col 9, Name                   | "Repeated_region"  ||
| col 9, ref_repeat_len         | Length(Repeat_r)   ||
| col 9, difference_type        | "tandem_duplication"||
| col 9, difference_coord_ref   | Ref_pos - Ref_pos   ||
| col 9, difference_len         | Length(Tandem_duplication)||



