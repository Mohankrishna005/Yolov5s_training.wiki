##  1-command to move images without labels

```
mkdir -p no_labels && find images -type f \( -iname "*.png" -o -iname "*.jpg" -o -iname "*.jpeg" \) -exec bash -c 'if [[ ! -f "labels/$(basename "${1%.*}.txt")" ]]; then mv "$1" no_labels/; fi' _ {} \;
```