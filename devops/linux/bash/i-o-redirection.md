# I/O Redirection

STDIN (&0)\
STDOUT (&1)\
STDERR (&2)\
These, and any other open files, can be redirected. Redirecting means capture output and send it as input in another place.

```bash
# input redirection
while read p; do
  echo "$p"
done < a.txt

# output redirection
ls -a > list.txt
ls -a >> list.txt #append

# send error and output same time
&>filename
# or
>&filename
# equivalent
>filename 2>&1
```

**pipe**

```bash
cat *.txt | sort
echo ${PIPESTATUS[@]}
```
