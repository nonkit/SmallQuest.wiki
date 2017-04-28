# File Format
for Small Quest
Version 1

## Language Files
**File name**<br>
en-US.dat<br>
pt-BR.dat<br>
ja-JP.dat<br>
<br>
**Encode**<br>
  UTF-8<br>
<br>
**File Format**
Line break (CR+LF) separated Array Literal.<br>
index=data;<br>

## Scenario Files
**File name**<br>
N and M are numbers to represent a scene.<br>
sN-M_en-US.dat<br>
sN-M_pt-BR.dat<br>
sN-M_ja-JP.dat<br>
<br>
**Encode**<br>
  UTF-8<br>

**File Format**
Line break (CR+LF) separated Array Literal.<br>
index=data;<br>
Now there are 8 commands.<br>
* comment - remainder (index is "comment")
* caption - to show caption (index is line number, data is "caption:<text>")
* Diggory - to show Diggory's talk  (index is line number, data is "Diggory:<text>")
* Johnny - to show Johhny's talk  (index is line number, data is "Johnny:<text>")
* Lya - to show Lya's talk  (index is line number, data is "Lya:<text>")
* Hana - to show Hana's talk  (index is line number, data is "Hana:<text>")
* next - to load next scenario file  (index is line number, data is "next:<scene number>")
* end - to show ending and go back to Game Menu  (index is line number, data is "end")

## Progress File
**File name**<br>
progress.dat<br>

**Encode**<br>
  ASCII<br>

**File Format**<br>
  This file is a text file which contains following two lines.<br>
  s1-1 (scene number)<br>
  1 (line number)<br>

----
## See Also
* [Small Basic: Literal](http://social.technet.microsoft.com/wiki/contents/articles/31285.small-basic-literal.aspx)

----
