# BLL60 initial analysis

> [!WARNING]  
> Analysis is based on a copy of BLL60 dating to March 2023, so may be out of date

## Invalid records

There are 2 records where there are errors in the Leader meaning that the record cannot be parsed correctly.

013565242 contains non-ASCII codes in the Leader. Characters lÌŒ have been used in place of nu in positions 05 and 06. Each character in the Leader is supposed to take up one Hexadecimal (Hex) code. l takes one Hex code, but Ì and Œ each take up _two_ Hex codes, meaning that a computer trying to parse the record will see that the Leader is three characters longer than normal.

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