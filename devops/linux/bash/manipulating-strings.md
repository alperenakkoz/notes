# Manipulating Strings

```bash
s="abcdefc"
# Length
echo ${#s} # 7

# variable : index : length
echo ${s:1:2} # bc

# delete pattern from front
echo ${s#a*c} # defc
echo ${s##a*c} # delete longest. empty string

# delete pattern from back
echo ${s%a*c} # defc
echo ${s%%a*c} # delete longest. empty string

# replace. /pattern/replacement. if replacement ommitted then it will be deleted.
echo ${s/c/z} # replace first. abzdefc
echo ${s//c//z} # replace all. abzdefz
echo ${s//c} #deletes all c
# you can also use # and % from previous examples in here

# ,, for lower. ^^ for upper. if you use it like , or ^ only the first letter.
echo ${s^^} # ABCDEFC
echo ${s^} # Abcdefc
echo ${s,,} # abcdefc

# concat
echo $s$s
```
