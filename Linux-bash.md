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
retry
```
function download_wget {
   
    retrycount=0
    local -a refstr=("0   Success" "1   Generic error code."  "2   Parse error---for instance, when parsing command-line options"  "3   File I/O error." "4   Network failure." "5   SSL verification failure." "6   Username/password authentication failure." "7   Protocol errors." "8   Server issued an error response." )
    while [ $retrycount -le 2 ]
    do
        sleep $((retrycount*120*retrycount))
        #wget here
        tret=$?
        if [ $tret -eq 0 ]; then
            break
        fi

        retrycount=$(( $retrycount + 1 ))
        echo "Download $2 failed return $tret, retry: $retrycount, ${refstr[$tret]}"
    done

    if [ $retrycount == 3 ]; then
        exit 1
    fi
}
```