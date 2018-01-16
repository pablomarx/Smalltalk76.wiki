Notes on the OOZE format for [xmsmall.boot](http://www.bitsavers.org/bits/Xerox/Alto/disk_images/chm/xmsmall.zip)

`Vmem specialLocs`

![Vmem specialLocs](https://i.imgur.com/Vc6J5Xs.png)

| Address | Name     | Description |
| ------- | -------- | ----------- |
| 12144   | ROTBASE  | the Resident Object Table |
| 5730    | PMBASE   | the Pclass Map |
| 11123   | ZIP      | the Zone Index of Pages |
| 8217    | LOX      | the table of LOcked objeX |
| 5329    | FULL     | loc of lowest addr used for resident data |
| 10141   | ULIM     | loc of highest addr used for resident data |
| 10620   | ZFPT     | the zone file Page Table |
| 10377   | OVTAB    | the Table of OVerflow ref counts |
| 9921    | PURGE    | a code label |
| 22713   | DISPGLBS | Table of Display Globals |
| 9861    | BACPUR   | a code label |
| 10887   | ZADD     | .-2 has #pages req'd, .-1 has #pages in boot file; add 264 for real file length |
| 8726    | SAFID    | loc of file id (5-word block) for the .boot file |

Vmem's instance variables

![Vmem's instance variables](https://i.imgur.com/Z75eWOn.png)

| Name   | Desc                | CoreLoc base | CoreLoc length |
| ------ | ------------------- | ------------ | -------------- |
| map    | Pclass map          | 5729         | 1025           |
| premap | block before map    | 5725         | 5              |
| zip    | Zone Index of Pages | 11122        | 677            |
| prezip | block before zip    | 11119        | 4              |
| add    | file info           | 10884        | 3              |

All locations are word based.  The first 512 bytes of the file (xmsmall.boot) are ignored. e.g. the file offset for the Pseudoclass Map is `(5730 * 2) - 512 = 10948`

Reading the first 8 words from `Vmem map` => `105 2 105 258 0 0 245 3`.  

![Vmem map asVector](https://i.imgur.com/kJgYRoc.png)

Searching for this sequence in xmsmall.boot results in one match, located at offset 10948.

![Hexdump](https://i.imgur.com/7b2cSo8.png)

This ends up agreeing with Hobbes' OOZESnapshot:

![Hobbes Transcript](https://i.imgur.com/D2PsWJD.png)

`Looking for the Resident Object Table (ROT)...`

`ROT= 23776, size = 8192`

`ROTend= 40170`

`Looking for the Pclass Map (PM)...`

`PM= 10948`

`PM= 105712`

`Looking for the Zone Index of Pages (ZIP)...`

`ZIP= 21734, size= 676`