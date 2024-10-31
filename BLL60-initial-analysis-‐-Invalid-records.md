# BLL60 initial analysis

> [!WARNING]  
> Analysis is based on a copy of BLL60 dating to March 2023, so may be out of date

## Invalid records

A list of record IDs can be downloaded from [Reports/BLL60_Invalid-records.txt](https://github.com/britishlibrary/BLL60/blob/32fabd3797951b63ef75930081c8c7c981d1927d/Reports/BLL60_Invalid-records.txt).

### Errors in the Leader

There are 2 records where there are errors in the Leader meaning that the record cannot be parsed correctly. These records may need to be editing from within an LMS, or may need to be deleted and replaced.

**013565242** contains non-ASCII codes in the Leader. Characters lÌŒ have been used in place of nu in positions 05 and 06. Each character in the Leader is supposed to take up one Hexadecimal (Hex) code. l takes one Hex code, but Ì and Œ each take up _two_ Hex codes, meaning that a computer trying to parse the record will see that the Leader is three characters longer than normal.

The Leader should probably be
```=LDR  00513nu  a2200169un 4500```

<details>

<summary><i>013565242 (click to expand)</i></summary>

```
=LDR  00513lÌŒ aa200169nun4550
=001  013565242
=004  013658906
=005  20070709201513.0
=008  0702032p\\\\8|||||||a|\\\|000000\\\\\\\\
=FMT  \\HO
=LKR  \\$aHOL$lBLL01$b013658906
=852  41$aBritish Library$bHMNTS$jYF.2007.a.17948
=CAT  \\$a10506$b40$c20070203$lBLL60$h1343
=CAT  \\$aBATCH$b00$c20070709$lBLL60$h1003
=CAT  \\$aBATCH-PAL$b40$c20070709$lBLL60$h2015
=CAT  \\$aWR11_172$b$c20130131$lBLL60$h1836
=CAT  \\$aBATCH$b00$c20130131$lBLL60$h2116
```

</details>

Similarly, **018372263** contains character ع (Unicode character \u0639) in position 17. Not only does this take up two Hex codes, it is also normally included as part of script read from right to left!

The Leader should probably be
```=LDR  00507nu  a2200157un 4500```

<details>

<summary><i>018372263 (click to expand)</i></summary>

```
=LDR  005072u  a2200157عn4550
=001  018372263
=004  018610699
=005  20181101144444.0
=008  1711152g\\\\8|||||||||\\\|000000\\\\\\\\
=FMT  \\HO
=LKR  \\$aHOL$lBLL01$b018610699
=561  1\$aCopy at YP.2018.b.594. Donated by the Bahrain Institute for Rights and Democracy.$5Uk
=852  41$aBritish Library$bOC$jYP.2018.b.594
=CAT  \\$a13943$b40$c20171115$lBLL60$h1620
=CAT  \\$a13943$b40$c20171115$lBLL60$h1621
=CAT  \\$a11948$b40$c20181101$lBLL60$h1444
```

</details>

### Errors in subfield coding

There are 2 records where there are errors in the subfield coding which cause problems when trying to parse the records. These records may need to be editing from within an LMS, or may need to be deleted and replaced.

**005032592** is missing indicators from field 562, which means that the first subfield delimiter and subfield code are interpreted as indicators, and lost from the field.

<details>

<summary><i>005032592 (click to expand)</i></summary>

```
=LDR  00974nu  a2200217un 4500
=001  005032592
=004  004800608
=005  20170313112433.0
=008  0405012g\\\\8|||||||||\\\|040501\\\\\\\\
=FMT  \\HO
=LKR  \\$aHOL$lBLL01$b004800608
=561  1\$aCopy at Maps K.Top.96.40. Part of King George III's Topographical Collection. Donated to the nation by George IV.$5Uk
=562  \\This sheet is uncoloured, but four cities have been circled and/or underlined in red crayon: Donauwörth, Ingolstadt, Regensburg and Landshut. Oval British Museum stamp in the bottom left corner, above Hondius' imprint.
=852  41$aBritish Library$bMAPS$jMaps K.Top.96.40.
=CAT  \\$aCONV$b00$c20040502$lBLL60$h0438
=CAT  \\$aMAPS-BATCH$b$c20090420$lBLL60$h1433
=CAT  \\$aBATCH$b00$c20100405$lBLL60$h0455
=CAT  \\$aWR13_188$b$c20140208$lBLL60$h1213
=CAT  \\$a14511$b40$c20170313$lBLL60$h1120
=CAT  \\$a14511$b40$c20170313$lBLL60$h1124
=958  \\$aK.96.40.$cMaps K.Top.96.40.
```

</details>

A similar problem occurs in field 866 of record **008894371**.

<details>

<summary><i>008894371 (click to expand)</i></summary>

```
=LDR  00722nu  a2200205un 4500
=001  008894371
=004  009224767
=005  20100201142136.0
=008  0405015p\\\\8|||0|||ua||||040501\\\\\\\\
=FMT  \\HO
=CTR  \\$a019$bFRANCE$tDSS02$u001
=LKR  \\$aHOL$lBLL01$b009224767
=852  41$aBritish Library$bHMNTS$jP.P.8003.vz
=866  \0année 48. no. 164-167 (jan./mars-oct./déc. 1960); année 51. no. 176 (jan./mars 1963)-no. 312, 1996$z1997- held only by DSC$x.
=AQN  \\$aSH$tDSS02$u001
=CAT  \\$aCONV$b00$c20040502$lBLL60$h0549
=CAT  \\$a8456$b40$c20100201$lBLL60$h1417
=CAT  \\$a8456$b40$c20100201$lBLL60$h1421
=CAT  \\$aBATCH$b00$c20100403$lBLL60$h1742
=CNC  \\$aClosed, supply cancelled$tDSS02$u001
```

</details>