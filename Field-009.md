# Field 009

> [!WARNING]  
> Analysis is based on a copy of BLL60 dating to March 2023, so may be out of date

Field 009 is obsolete, and contains a Document Supply information code.

Character positions are defined as follows:

- **00** record type: 0 or 1
- **01** undefined: |
- **02** undefined: |
- **03** loan ban flag: 0, 1 or |
- **04** undefined: |
- **05** loan only title flag: 0 or 1
- **06** undefined: |

There are 406,127 instances of field 009 across 406,122 records in BLL60. Of these, NONE contain data which is valid according to the definition above, and only 56,786 i.e. **14%** contain data which could be interpreted as valid but truncated (e.g. only character positions 00-04 populated).

It may therefore make sense to delete field 009.

A list of record IDs and field 009 is available to download from [Reports/Lists of fields/009.txt](https://github.com/britishlibrary/BLL60/blob/main/Reports/Lists%20of%20fields/009.txt)

| Field value | Number of instances | Could be interpreted as valid? |
| ----------- | ------------------- | ------------------------------ |
| ```=009  \|\|\|``` | 4 | |
| ```=009  0\|\|``` | 20 | |
| ```=009  0\|\|\|-``` | 1 | |
| ```=009  0\|\|\|``` | 56721 | Y |
| ```=009  0\|\|\|\\|\|``` | 4 | |
| ```=009  0\|\|\|\|``` | 24 | Y 
| ```=009  0\|\|\|\|\|``` | 3 | |
| ```=009  0\|\|0``` | 7 | Y |
| ```=009  0\|\|1``` | 3 | Y |
| ```=009  0\|0``` | 3 | |
| ```=009  00``` | 2 | |
| ```=009  00\|\|\\|\|``` | 595 | |
| ```=009  00\|\|00``` | 4 | |
| ```=009  00\|\|X\|\|``` | 3 | |
| ```=009  000\|``` | 1 | |
| ```=009  01\|``` | 1 | |
| ```=009  01\|\|``` | 235 | |
| ```=009  01\|\|\\|\|``` | 3104 | |
| ```=009  01\|\|\|``` | 5 | |
| ```=009  01\|\|0``` | 5 | |
| ```=009  01\|\|1``` | 1 | |
| ```=009  01\|\|X\|\|``` | 32 | |
| ```=009  011\|``` | 6 | |
| ```=009  0111``` | 2 | |
| ```=009  02\|\|``` | 43 | |
| ```=009  02\|\|\\|\|``` | 249123 | |
| ```=009  02\|\|\\|\|\\|t\DSS01\|u\001``` | 1 | |
| ```=009  02\|\|\\|\|T``` | 1 | |
| ```=009  02\|\|\|``` | 2 | |
| ```=009  02\|\|0``` | 1 | |
| ```=009  02\|\|X\|\|``` | 1541 | |
| ```=009  022\|\|0``` | 1 | |
| ```=009  04p\|\|0``` | 1 | |
| ```=009  1\|\|\|``` | 31 | Y |
| ```=009  10\|\|``` | 3 | |
| ```=009  10\|\|\\|\|``` | 93875 | |
| ```=009  10\|\|X\|\|``` | 355 | |
| ```=009  11\|\|\\|\|``` | 209 | |
| ```=009  12\|\|\\|\|``` | 151 | |
| ```=009  12\|\|X\|\|``` | 1 | |
| ```=009  o\|\|\|``` | 1 | |
| ```=009  O\|\|\|``` | 1 | |
