# AWK

_**Awk**_ breaks each line of input passed to it into fields. By default, a **field** is a string of consecutive characters delimited by whitespace (can be changed via –_F_ ).

```bash
awk '
     BEGIN { action }
       expression or /pattern/  { action }
     END   { action }
' input-file
```

Awk’s built-in variables include the field variables — **$1**, **$2**, **$3**, and so on (**$0** is the entire line) — that break a line of text into fields.

* **NR:** NR command keeps a **current count** of the number of input **records**.
* **NF:** NF command keeps a count of the **number of fields** within the current input record.
* **FS:** FS command contains the **field separator character** which is used to divide fields on the input line. The default is “white space”, meaning space and tab characters. FS can be reassigned to another character (typically in BEGIN) to change the field separator.
* **RS:** RS command stores the current **record separator character**. The default record separator character is a newline.
* **OFS:** OFS command stores the **output field separator**, which separates the fields when Awk prints them. The default is a blank space.
* **ORS:** ORS command stores the **output record separator**, which separates the output lines when Awk prints them. The default is a newline character.

```bash
awk '{print}' poem.txt #print all
awk '/month/ {print}' poem.txt #print lines containing month
awk '{print $1,$4}' poem.txt # print first and fourth fields.
awk '{print NR,$0}' # print number of line and line.
awk '{print $NF}' #print last field
```

[AWK command in Unix/Linux with examples — GeeksforGeeks](https://www.geeksforgeeks.org/awk-command-unixlinux-examples/)

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*OMWnCCHWi95gWdPMEul4vA.png" alt="" height="459" width="700"><figcaption><p><a href="https://wizardzines.com/comics/awk/">awk</a></p></figcaption></figure>

<br>
