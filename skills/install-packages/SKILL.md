---
name: install-packages
description: Install software in the in-browser Alpine Linux with apk, from foreverLLM's own package mirror. Load when the user asks to install a tool, or when a command is "not found".
---
# Install packages (apk)

The terminal runs Alpine Linux 3.24 (aarch64) as root. Its only network is foreverLLM's package
mirror, served by the website itself. There is no other internet: no pip, npm install or git clone
from the web.

Install (run `apk update` once per session first):

```sh
apk update && apk add python3
```

Available on the mirror (with their dependencies):
python3, nodejs, git, jq, curl, sqlite, lua5.4, bash, vim, nano, htop, tree, file, figlet,
bc, make, ncdu, fastfetch, tcc (tiny C compiler, with musl-dev).

Recipes:
- is it installed? `apk info -e python3` · list installed: `apk info`
- search the index: `apk search -e NAME`
- run Python: `python3 -c 'print(2**100)'` · a script: write it with `cat > /root/x.py <<'EOF'` then `python3 /root/x.py`
- run JavaScript: `node -e 'console.log([1,2,3].map(x=>x*2))'`
- compile C:
```sh
apk add tcc tcc-libs-static musl-dev
cat > /root/hi.c <<'EOF'
#include <stdio.h>
int main(){ puts("hello from C in a browser tab"); return 0; }
EOF
tcc -o /root/hi /root/hi.c && /root/hi
```
- JSON: `apk add jq && echo '{"a":[1,2,3]}' | jq '.a | add'`
- SQL: `apk add sqlite && sqlite3 /root/db.sqlite 'create table t(x); insert into t values(1),(2); select sum(x) from t;'`

If `apk add` says "no such package" or "HTTP 404", the package is not on the mirror: tell the user
and offer an alternative from the list. Installed packages are lost when the tab closes.
