# SED

Used to perform basic transformations on text read from a file or a pipe.\
**SED Addresses:** Addresses determine on which line(s) the sed command will be executed.

```bash
# only replaces on line 5 to 10
sed '5,10s/hello/world/' input.txt > output.txt 

# only replaces on lines with sea
sed '/sea/s/hello/world/' input.txt > output.txt 

# only replaces on lines with not contain sea
sed '/sea/!s/hello/world/' input.txt > output.txt 

# you can use special chars instead of /
sed -i '/^username:/ s#/usr/sbin/nologin#/bin/bash#' "$o_file" 
# -i Edit the file in place without printing to the console (overwrite the file).

# s/regexp/replacement/flags . s for replace
```

`a text`Append text below current line.\
`c text`Change text in the current line with new text.\
`d`Delete text.\
`i text`Insert text above current line.\
`p`Print text.\
`r filename`Read a file.\
`s/regexp/replacement/flags`Search and replace text.\
`w filename`Write to a file.\
`y/source-chars/dest-chars/`Transliterate any characters in the pattern space which match any of the source-chars with the corresponding character in dest-chars.



<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*shvRKdUdTF2qdoHyM6qNZQ.png" alt="" height="459" width="700"><figcaption><p><a href="https://wizardzines.com/comics/sed/">sed</a></p></figcaption></figure>

[Sed Command in Linux/Unix with examples — GeeksforGeeks](https://www.geeksforgeeks.org/sed-command-in-linux-unix-with-examples/)

<br>
