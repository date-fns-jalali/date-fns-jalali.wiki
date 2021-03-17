# Rebase

## Prepare environment

```

TARGET=v2.14.0
NEXT=$TARGET-0

git-get-hash () {
    git rev-parse --short $1
}

get-message-hash () {
    git log --oneline base/jalali-history..jalali-history|grep " $1:"|cut -d' ' -f1
}


gb jalali-next -f $TARGET
gb base/jalali-next -f $TARGET
gco jalali-next
```

## rebuild

```
# run build before start
./scripts/build/fp.js
./scripts/build/typings.js
./scripts/build/indices.js

g commit -am 'REBUILD: build auto generated files'
```

## Apply changes

```
gcp `get-message-hash CORE`
gcp `get-message-hash CORE_UTC`
gcp `get-message-hash JALALI`
gcp `get-message-hash JALALI_CORE`
gcp `get-message-hash ADD_LOCALE`
gcp `get-message-hash CHANGE_LOCALE`
gcp `get-message-hash TRANSFORM`
```

## Apply core transformation

```
# ------ use core ------
# new use core ---------
jscodeshift --extensions=ts,js --parser=ts -t scripts/transform/core.js src

gaa
g commit -am 'USE_CORE: use core functions'

# or existing use core
gcp `get-message-hash USE_CORE`
# ----------------------
```

## Change package name and build

```
gcp `get-message-hash PACKAGE`

#---
./scripts/build/build.sh
gaa
g commit -am 'TYPES: update types'
# or existing types
gcp `get-message-hash TYPES`
#---
```

## Fix tests

```
gcp `get-message-hash TEST_COMMAND`

# ----------------------
jscodeshift --extensions=ts,js --parser=ts -t scripts/transform/add-test-comments.js src
g commit -am 'TEST_COMMENTS: add comments to tests'
# or existing comments -
gcp `get-message-hash TEST_COMMENTS`
# ----------------------

gcp `get-message-hash TEST`
# run tests
yarn jest
```

## update snapshots and readme

```
# ---
y locale-snapshots
gaa
g commit -am 'SNAPSHOT: fix locale snapshots'
# or
gcp `get-message-hash SNAPSHOT`
# ---

gcp `get-message-hash README`
```

## Release

```
y jest
y lint
y lint-types

# release

g tag history-$NEXT

gcm
g reset --hard jalali-next

g reset --soft base/jalali-next
g commit -am 'support jalali'

npm version $NEXT

rm -rf /tmp/date-fns-jalali
PACKAGE_OUTPUT_PATH=/tmp/date-fns-jalali ./scripts/build/package.sh
(cd /tmp/date-fns-jalali && npm publish)

echo jalali-history: `git-get-hash jalali-history`
echo base/jalali-history: `git-get-hash base/jalali-history`

git branch base/jalali-history -f base/jalali-next
git branch jalali-history -f jalali-next

git push origin -f master $NEXT history-$NEXT base/jalali-next jalali-next base/jalali-history jalali-history

```
