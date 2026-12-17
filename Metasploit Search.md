## Bash Script to Search Metasploit Modules
Use this script to search through the Rapid7 vulnerability database to find modules for common bugs and CVEs for CTF boxes.

### Script
```bash
#!/bin/bash

if [ -z "$1" ]; then
  echo "Usage: $0 <search_term>"
  exit 1
fi

QUERY="$1"
BASE="https://www.rapid7.com"

echo "[*] Searching Rapid7 DB for: $QUERY"

# Step 1: Search and extract exploit module href paths
PATHS=$(curl -s "${BASE}/db/modules/?q=${QUERY}" \
  | grep -oi 'href="/db/modules/exploit[^"]*"' \
  | sed 's/^href="//; s/"$//' \
  | sort -u)

if [ -z "$PATHS" ]; then
  echo "[-] No exploit modules found."
  exit 1
fi

COUNT=$(echo "$PATHS" | wc -l)
echo "[+] Found $COUNT module(s). Fetching msf paths..."
echo "---------------------------------------------------"

# Step 2: Hit each module page and extract the 'msf > use ...' path
while IFS= read -r path; do
  MSF_USE=$(curl -s "${BASE}${path}" \
    | grep -o 'msf &gt; use [^<]*' \
    | sed 's/msf &gt; use //')

  if [ -n "$MSF_USE" ]; then
    echo "$MSF_USE"
  fi
done <<< "$PATHS"
```
### Usage
Make it executable and pass the search query directly in the call.

```bash
chmod +x search.sh

./search.sh #query_here
```
