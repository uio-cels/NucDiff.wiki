## Collapsed tandem repeats (case 2)

**Collapsed tandem repeat** - a deletion of one or more tandem repeat units from the reference sequence in a query sequence.

<br><br>
![](https://github.com/uio-cels/NucDiff/blob/master/Figures_README/Collapsed_tandem_repeat_case2.png)


**Figure 1:** Collapsed tandem repeat example (case 2). a) corresponds to a case where a query sequence has the same direction as a reference sequence. b) corresponds to a case with a reverse complemented query sequence. Collapsed_tandem_repeat, Repeat_q and Repeat_r are similar or near-similar repeat units.


<br><br>
A collapsed tandem repeat difference is output in the **query_struct.gff** and **ref_struct.gff** files. Information about the locations of the repeated regions involved in a difference is contained in the **query_additional.gff** and **ref_additional.gff** files.
<br><br>

An example with the collapsed tandem repeat entries in **query_struct.gff** : 

```
##gff-version 3
##sequence-region	query_1	1	75565
query_1	NucDiff_v2.0	SO:0000159	2645	2645	.	.	.	ID=SV_1;Name=collapsed_tandem_repeat;del_len=85;query_dir=1;ref_sequence=ref_1;ref_coord=2691-2775;query_repeated_region_1=2556-2645;query_repeated_region_2=2641-2645;color=#0000EE
query_1	NucDiff_v2.0	SO:0000159	3805	3805	.	.	.	ID=SV_2;Name=collapsed_tandem_repeat;del_len=155;query_dir=1;ref_sequence=ref_1;ref_coord=3936-4090;query_repeated_region_1=3646-3805;query_repeated_region_2=3801-3805;color=#0000EE
query_1	NucDiff_v2.0	SO:0000159	5065	5065	.	.	.	ID=SV_3;Name=collapsed_tandem_repeat;del_len=255;query_dir=1;ref_sequence=ref_1;ref_coord=5351-5605;query_repeated_region_1=4806-5065;query_repeated_region_2=5061-5065;color=#0000EE
```

<br><br>
The **query_struct.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                 | Content               |Notes    |
| ----------------------------|-----------------------|----------------------------------------------------|
| col 1                       | Query_seq             ||
| col 2                       | NucDiff_v2.0          | name and current version of the tool               |
| col 3                       | SO:0000159            | Sequence Ontology accession number corresponding to the "deletion" SO term|
| col 4                       | Q_pos                 ||
| col 5                       | Q_pos                 ||
| col 6/col 7/col8            | .                     | score/strand/phase fields are not used             |
| col 9, ID                   | "SV_1"                | ID in query_struct.gff is equal to ID in ref_struct.gff|
| col 9, Name                 | "collapsed_tandem_repeat"         ||
| col 9, del_len              | Length(Collapsed_tandem_repeat)   ||
| col 9, query_dir            | "1" or "-1"           |-1 if the duplicated reference tandem unit should be reverse complemented before its insertion to a Query_seq|
| col 9, ref_sequence         | Ref_seq               ||
| col 9, ref_coord            | Del_st - Del_end      ||
| col 9, query_repeated_region_1| St_q_1 - Q_pos||
| col 9, query_repeated_region_2| St_q_2 - Q_pos||


<br><br>
An example with the collapsed tandem repeat entries in **ref_struct.gff** : 

```
##gff-version 3
##sequence-region	ref_1	1	93275
ref_1	NucDiff_v2.0	SO:0000159	2691	2775	.	.	.	ID=SV_1;Name=collapsed_tandem_repeat;del_len=85;query_dir=1;query_sequence=query_1;query_coord=2645;ref_repeated_region_1=2601-2690;ref_repeated_region_2=2686-2690;color=#0000EE
ref_1	NucDiff_v2.0	SO:0000159	3936	4090	.	.	.	ID=SV_2;Name=collapsed_tandem_repeat;del_len=155;query_dir=1;query_sequence=query_1;query_coord=3805;ref_repeated_region_1=3776-3935;ref_repeated_region_2=3931-3935;color=#0000EE
ref_1	NucDiff_v2.0	SO:0000159	5351	5605	.	.	.	ID=SV_3;Name=collapsed_tandem_repeat;del_len=255;query_dir=1;query_sequence=query_1;query_coord=5065;ref_repeated_region_1=5091-5350;ref_repeated_region_2=5346-5350;color=#0000EE
```

<br><br>
The **ref_struct.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields               | Content            |Notes                                               |
| --------------------------|--------------------|----------------------------------------------------|
| col 1                     | Ref_seq            ||
| col 2                     | NucDiff_v2.0       | name and current version of the tool               |
| col 3                     | SO:0000159         | Sequence Ontology accession number corresponding to the "deletion" SO term|
| col 4                     | Del_st             ||
| col 5                     | Del_end            ||
| col 9, ID                 | "SV_1"             | ID in ref_struct.gff is equal to ID in query_struct.gff|
| col 9, Name               | "collapsed_tandem_repeat"        ||
| col 9, del_len            | Length(Collapsed_tandem_repeat)  ||
| col 9, query_dir          | "1" or "-1"        |-1 if the duplicated reference tandem unit should be reverse complemented before its insertion to a Query_seq|
| col 9, query_sequence     | Query_seq          ||
| col 9, query_coord        | Q_pos              ||
| col 9, ref_repeated_region_1| St_r_1 - End_r||
| col 9, ref_repeated_region_2| St_r_2 - End_r||

<br><br>
An example with the additional information in **query_additional.gff** : 

```
##gff-version 3
##sequence-region	query_1	1	75565
query_1	NucDiff_v2.0	SO:0000657	2556	2645	.	.	.	ID=Region_1;Name=Repeated_region;query_repeat_len=90;difference_type=collapsed_tandem_repeat;difference_coord_query=2645-2645;difference_len=85
query_1	NucDiff_v2.0	SO:0000657	2641	2645	.	.	.	ID=Region_2;Name=Repeated_region;query_repeat_len=5;difference_type=collapsed_tandem_repeat;difference_coord_query=2645-2645;difference_len=85
query_1	NucDiff_v2.0	SO:0000657	3646	3805	.	.	.	ID=Region_3;Name=Repeated_region;query_repeat_len=160;difference_type=collapsed_tandem_repeat;difference_coord_query=3805-3805;difference_len=155
query_1	NucDiff_v2.0	SO:0000657	3801	3805	.	.	.	ID=Region_4;Name=Repeated_region;query_repeat_len=5;difference_type=collapsed_tandem_repeat;difference_coord_query=3805-3805;difference_len=155
query_1	NucDiff_v2.0	SO:0000657	4806	5065	.	.	.	ID=Region_5;Name=Repeated_region;query_repeat_len=260;difference_type=collapsed_tandem_repeat;difference_coord_query=5065-5065;difference_len=255
query_1	NucDiff_v2.0	SO:0000657	5061	5065	.	.	.	ID=Region_6;Name=Repeated_region;query_repeat_len=5;difference_type=collapsed_tandem_repeat;difference_coord_query=5065-5065;difference_len=255
```

<br><br>
The **query_additional.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                   | Content for Repeat_q_1    |Content for Repeat_q_2     |Notes    |
| ------------------------------|---------------------------|--------------------------|----------------------------|
| col 1                         | Query_seq                 |Query_seq                 |
| col 2                         | NucDiff_v2.0              |NucDiff_v2.0              | name and current version of the tool               |
| col 3                         | SO:0000657                |SO:0000657                | Sequence Ontology accession number corresponding to the "repeat_region" SO term| 
| col 4                         | St_q_1                    |St_q_2                    |
| col 5                         | Q_pos                     |Q_pos                     |
| col 6/col 7/col8              | .                         | .                        |score/strand/phase fields are not used             |
| col 9, ID                     | "Region_1"                |"Region_2" | IDs in query_additional.gff and ref_additional.gff are independent
| col 9, Name                   | "Repeated_region"         | "Repeated_region"                  |
| col 9, query_repeat_len       | Length(Repeat_q_1)        |Length(Repeat_q_2)                  |
| col 9, difference_type        | "collapsed_tandem_repeat" |"collapsed_tandem_repeat"           |
| col 9, difference_coord_query | Q_pos - Q_pos             |Q_pos - Q_pos                       |
| col 9, difference_len         | Length(Collapsed_tandem_repeat)|Length(Collapsed_tandem_repeat)|


<br><br>
An example with the additional information in **ref_additional.gff** : 

```
##gff-version 3
##sequence-region	ref_1	1	93275
ref_1	NucDiff_v2.0	SO:0000657	2601	2690	.	.	.	ID=Region_1;Name=Repeated_region;repeat_len=90;difference_type=collapsed_tandem_repeat;difference_coord_ref=2691-2775;difference_len=85;color=#DB0101
ref_1	NucDiff_v2.0	SO:0000657	2686	2690	.	.	.	ID=Region_2;Name=Repeated_region;repeat_len=5;difference_type=collapsed_tandem_repeat;difference_coord_ref=2691-2775;difference_len=85;color=#DB0101
ref_1	NucDiff_v2.0	SO:0000657	3776	3935	.	.	.	ID=Region_3;Name=Repeated_region;repeat_len=160;difference_type=collapsed_tandem_repeat;difference_coord_ref=3936-4090;difference_len=155;color=#DB0101
ref_1	NucDiff_v2.0	SO:0000657	3931	3935	.	.	.	ID=Region_4;Name=Repeated_region;repeat_len=5;difference_type=collapsed_tandem_repeat;difference_coord_ref=3936-4090;difference_len=155;color=#DB0101
ref_1	NucDiff_v2.0	SO:0000657	5091	5350	.	.	.	ID=Region_5;Name=Repeated_region;repeat_len=260;difference_type=collapsed_tandem_repeat;difference_coord_ref=5351-5605;difference_len=255;color=#DB0101
ref_1	NucDiff_v2.0	SO:0000657	5346	5350	.	.	.	ID=Region_6;Name=Repeated_region;repeat_len=5;difference_type=collapsed_tandem_repeat;difference_coord_ref=5351-5605;difference_len=255;color=#DB0101
```

<br><br>
The **ref_additional.gff** file contains the following information (see Figure 1 for notations): 

| GFF3 fields                   | Content for Repeat_r_1    |Content for Repeat_r_2     |Notes    |
| ------------------------------|---------------------------|--------------------------|----------------------------|
| col 1                         | Ref_seq                   |Ref_seq                   |
| col 2                         | NucDiff_v2.0              |NucDiff_v2.0              |name and current version of the tool               |
| col 3                         | SO:0000657                |SO:0000657                |Sequence Ontology accession number corresponding to the "repeat_region" SO term| 
| col 4                         | St_r_1                    |St_r_2                    |
| col 5                         | End_r                     |End_r                     |
| col 6/col 7/col8              | .                         | .                        | score/strand/phase fields are not used             |
| col 9, ID                     | "Region_1"                |"Region_2" | IDs in query_additional.gff and ref_additional.gff are independent|
| col 9, Name                   | "Repeated_region"         | "Repeated_region"        |
| col 9, ref_repeat_len         | Length(Repeat_r_1)        |Length(Repeat_r_2)        |
| col 9, difference_type        | "collapsed_tandem_repeat" |"collapsed_tandem_repeat"      |
| col 9, difference_coord_ref   | Del_st - Del_end         |Del_st - Del_end           |
| col 9, difference_len         | Length(Collapsed_tandem_repeat)|Length(Collapsed_tandem_repeat)|



