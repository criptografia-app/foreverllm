---
name: math-data
description: Exact math and text/data processing with bc, awk, sort and friends in the in-browser Linux. Load for calculations, statistics, counting, sorting, hashing or encoding.
---
# Math and data

ALWAYS run a command for any number, even simple ones; never compute in your head.
Use `bc` by default: shell `$(( ))` is 64-bit and silently overflows (`$((2**64))` prints 0).

Recipes:
- any math, big numbers: `echo "2^64" | bc` · decimals: `echo "scale=4; 157/3" | bc -l`
- small integers only: `echo $(( 6*7 ))` · pi: `echo "scale=20; 4*a(1)" | bc -l`
- factorize: `factor 360` · sequence: `seq 1 10`
- sum a column: `seq 1 100 | awk '{s+=$1} END {print s}'`
- average: `echo "scale=4; (12+47+98)/3" | bc -l` · of a list: `printf '3\n5\n10\n' | awk '{s+=$1} END {print s/NR}'`
- sort / unique / count: `sort FILE | uniq -c | sort -rn | head`
- hashes: `echo -n "text" | sha256sum` · `md5sum FILE`
- base64: `echo -n "hi" | base64` · decode: `echo aGk= | base64 -d`
- dates: `date` · `date -d @1700000000` · calendar: `cal 12 2026`
