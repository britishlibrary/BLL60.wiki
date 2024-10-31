# BLL60 initial analysis

> [!WARNING]  
> Analysis is based on a copy of BLL60 dating to March 2023, so may be out of date

## Linkage

This page lists records where there are problems with the linkage between holdings and bibliographic records.

A valid link should consist of 3 fields:
- [001](https://www.loc.gov/marc/holdings/hd001.html): the identifier for the holdings record
- [004](https://www.loc.gov/marc/holdings/hd004.html): the identifier for the bibligraphic record
- LKR: a proprietary Aleph field, also containing the identifier for the bibligraphic record

Example:

```
=LDR  00722nu  a2200205un 4500
=001  008894371
=004  009224767
=LKR  \\$aHOL$lBLL01$b009224767
```

The table below lists the records with errors

| Holdings record ID | 004 | LKR | Shelfmark(s) | Issue |
| ------------------ | --- | --- | ------------ | ----- |
| 015930169 | Not present | 014621610 | YC.2012.a.20257 | 004 not present<br/>Record also contains a corrupt field ```=HMN  TS$a015930169``` |
| 016424949 | Not present | 015968750 | YK.2019.a.3676 | 004 not present |
| 016504364 | Not present | 015291255 | YC.2013.a.8616 | 004 not present<br/>Record also contains a corrupt field ```=HMN  TS$a016504364``` |
| 016506125 | Not present | 015643602 | YC.2013.a.9920 | 004 not present |
| 016902474 | Not present | 016074524 | ELD Digital store | 004 not present |
| 017082214 | Not present | 016783223 | YF.2014.a.18225 | 004 not present |
| 018842676 | Not present | 019213677 | YF.2021.a.17431 | 004 not present |
| 018994631 | Not present | 019401102 | ZF.9.a.12283 | 004 not present<br/>Record also contains a corrupt field ```=HMN  TS$a018994631``` |
| 019409796 | Not present | 020037865 | YF.2022.b.681 | 004 not present |
| 019601611 | Not present | 020406260 | C.194.a.1469.(1). | 004 not present |
| 019623511 | Not present | 019408655 | YD.2022.a.23 | 004 not present |
| 019637762 | Not present | 020470059 | YF.2023.a.6740 | 004 not present |
| 019673553 | Not present | 019928319 | YKL.2022.a.8799 | 004 not present |
| 019728863 | Not present | 020638831 | YD.2022.a.2819 | 004 not present |




