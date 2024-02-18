# WTH Release Process

## Overview

The WTH is managed in GitHub as a working area upstream of the WMO publication process.

## Release version convention

The convention used is `LETTER`, where `LETTER` is the alphabetical version of WTH (e.g. `a`, `b`, etc.).

## Steps

The following steps are taken when creating a WTH release:

1. Update release version in `main` branch
- Edit `standard/index.adoc`
  - update the `:version:` tag/marker
- Commit to `main` branch
  - `git commit -m 'update release version LETTER' standard/index.adoc`
2. Create release tag
  ```bash
  git tag -a LETTER -m 'tagging release LETTER'
  git push --tags
  ```
3. Create release zip
```bash
# build specification document
cd standard
make pdf
cd ..
# build bundle
python3 scripts/generate-bundle.py
zip -j /tmp/wth-LETTER-bundle.zip topic-hierarchy/*.csv
# setup release
mkdir -p release/n
cd release/n
mkdir standard bundle
cd ../..
cp /tmp/wth-LETTER-bundle.zip release/n/bundle/wth-LETTER.zip
cp standard/wis2-topic-hierarchy.pdf release/n/standard/wth-LETTER.pdf
cd release
zip -r wis2-topic-hierarchy-n.zip LETTER
```
4. Create a release on GitHub.

- Go to https://github.com/wmo-im/wis2-topic-hierarchy/releases
- Click 'Draft a new release'
- Under 'Tag Version' add the relevant release tag (LETTER)
- Release title should be `n`
- TODO: add release description
- Click 'Publish release'
- Send WMO Secretariat a link to the release
- deploy release on schemas.wmo.int server
  - copy zipfile to server
  - cd to directory corresponding to https://schemas.wmo.int/wth
  - run `unzip wth-LETTER.zip`