```bash
#!/bin/bash

# Set location of GOPATH with $DIR
export DIR=/usr/local
# Determines the ARCH distribution of your current machine using switch cases
ARCH=$(uname -m)
case "$ARCH" in
    i*)
        ARCH=386
        ;;
    x*)
        ARCH=amd64
        ;;
    aarch64)
        ARCH=arm64
        ;;
    armv7l)
        echo 'armv7l is not supported, using armv6l'
        ARCH=armv6l
        ;;
esac
# Performs a quick query for golang releases, excluding beta distributions
queryReleaseList() {
    local fetch="$*"
    if hash "jq" 2>/dev/null; then
        local rl='https://golang.org/dl/?mode=json'
        $fetch "$rl" | jq -r '.[].files[].version' | sort | uniq | grep -v -E 'go[0-9\.]+(beta|rc)'| sed -e 's/go//' | sort -V
    else
        $fetch 'https://golang.org/dl/' | grep -v -E 'go[0-9\.]+(beta|rc)' | grep -E -o 'go[0-9\.]+' | grep -E -o '[0-9]\.[0-9]+(\.[0-9]+)?' | sort -V | uniq
    fi
}
# From the query to fetch all golang releases, we pull the latest stable release
fetchUpdate() {
    local last=
    local fetch=
    if hash "wget" 2>/dev/null; then
        fetch="wget -qO-"
    elif hash "curl" 2>/dev/null; then
        fetch="curl --silent"
    else
        echo "Error: local wget and/or curl is not functional..."
        exit 3
    fi
    last=$(queryReleaseList "$fetch" | tail -1)
    if echo "$last" | grep -q -E '[0-9]\.[0-9]+(\.[0-9]+)?'; then
        release=$last
    fi
}
# Performs the function call to pull the latest stable release
fetchUpdate
# Set our variables
FILENAME=go${release}.$(uname -s | tr "[:upper:]" "[:lower:]")-$ARCH.tar.gz
echo "$FILENAME"
URL=https://storage.googleapis.com/golang/${FILENAME}
# Download and decompress golang stable release
echo "
wget $URL"
wget "$URL"
echo "
tar xf $FILENAME -C $DIR && rm $FILENAME"
tar xf "$FILENAME" -C $DIR && rm "$FILENAME"
```