---
name: files
description: Create, read, edit, search and list files in the in-browser Linux. Load when the user asks to write a file, a script, a note, or to look inside files.
---
# Files

Work in `/root` (or `/tmp`). Files live only while the tab is open.

Write a file with exact content (the closing EOF must be alone at the start of its line):

```sh
cat > /root/notes.txt <<'EOF'
line one
line two
EOF
cat /root/notes.txt
```

Make and run a shell script:

```sh
cat > /root/hello.sh <<'EOF'
#!/bin/sh
echo "hello from $(uname -n)"
EOF
chmod +x /root/hello.sh && /root/hello.sh
```

Recipes:
- append: `echo "more" >> /root/notes.txt`
- read: `cat FILE` · first lines: `head -20 FILE` · count lines: `wc -l FILE`
- list: `ls -la /root` · find by name: `find / -name '*.conf' 2>/dev/null | head`
- search text: `grep -rn 'word' /root`
- replace text in place: `sed -i 's/old/new/g' FILE`

After writing, show the file with `cat` so the user sees the result.
