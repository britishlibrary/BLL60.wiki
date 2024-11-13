# BLL60 initial analysis

## Indicators

The table below lists the possible values for valid indicators for fields expected to be found in BLL60.

<details>

<summary><b>Table of field indicators</b> <i>(click to expand)</i></summary>

Blank indicators are denoted #.

| Field | Indicator 1 | Indicator 2 | Notes |
| ----- | ----------- | ----------- | ----- |
| 561 | #01 | # | | 
| 562 | # | # | | 
| 563 | # | # | | 
| 583 | #01 | # | | 
| 589 | # | # | | 
| 590 | # | # | | 
| 843 | # | # | | 
| 845 | # | # | | 
| 852 | #147 | #1 | 1st indicator 4 is most common; 2nd indicator should normally be 1 | 
| 853 | #0123X | #0123 | 1st indicator X denotes an Aleph field used for configuration of the acquistions claim cycle; when used, the 2nd indicator should be blank (#) | 
| 854 | 0123 | 0123 | | 
| 855 | # | # | | 
| 856 | #012347 | #012348 | 2nd indicator values 1, 2, 3, 4 may indicate that the field should not be present | 
| 863 | #345 | #01234 | | 
| 865 | #45 | #13 | | 
| 866 | #345 | #0127 | | 
| 867 | #345 | #0127 | | 
| 868 | #345 | #0127 | | 
| 876 | # | # | | 
| 903 | # | # | | 
| 957 | # | # | | 
| 958 | # | # | | 
| 972 | # | # | | 
| 980 | # | # | | 
| 985 | # | # | | 
| AQN | # | # | | 
| CAT | # | # | | 
| CCS | # | # | | 
| CNC | # | # | | 
| CTR | # | # | | 
| DAT | # | # | | 
| LKR | # | # | | 
| SMK | 4 | 1 | | 
| STA | # | # | | 

</details>

There are 2,521 fields across 2,508 records in BLL60 where the indicators differ from those listed above. Data can be downloaded from [Reports/Records with illegal indicators](https://github.com/britishlibrary/BLL60/tree/4c88491a87da7b3b0206fc842d5c3b8e39d6151a/Reports/Records%20with%20illegal%20indicators)

| Field | Number of instances with invalid indicators |
| ----- | ------------------------------------------- |
| 562 | 7 |
| 852 | 1,258 |
| 854 | 26 |
| 855 | 5 |
| 865 | 1 |
| 957 | 2 |
| 980 | 2 |
| 985 | 2 |
| AQN | 1,210 |
| SMK | 8 |





