substring search

```
if [[ $test == *"searchtxt"* ]] ; then
    echo "found"
fi
```
get first last line of file to a variable
```
line1=$(head -n 1 "test.txt")
line2=$(tail -n 1 "test.txt")
```
set default value, set BASE to pwd if BASE is not set
```
: ${BASE:=${PWD}}
```