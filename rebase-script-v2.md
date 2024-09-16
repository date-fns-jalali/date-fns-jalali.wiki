# Rebase

## Prepare environment

```

TARGET=v2.20.0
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
gcp `get-message-hash FIX_BUILD`

y prettier --write 'src/**/*.{ts,js}'
gaa
g commit -am 'FORMAT: format files'

gcp `get-message-hash FIX_GLOBAL_TYPES`

# run build before start
./scripts/build/build.sh

g commit -am 'REBUILD: build auto generated files'

```

## Add core

```
gcp `get-message-hash NEW_DATE`
./scripts/build/build.sh
gaa
g commit -am 'NEW_DATE_TYPE: build auto generated files'

gcp `get-message-hash CORE`
gcp `get-message-hash CORE_UTC`
gcp `get-message-hash JALALI`
gcp `get-message-hash JALALI_CORE`

```

## update locale

```
# check for new usages
grep -nr 'locale/en-US' src

(cd src/locale && ls | grep -v 'index.js.flow\|index.js\|types.ts\|_lib\|_default\|en-US' | xargs rm -r && cp -r en-US fa-IR)
./scripts/build/build.sh
y locale-snapshots

g commit -am 'REMOVE_LOCALES: remove other locales'
gcp `get-message-hash CHANGE_LOCALE`
rm src/locale/fa-jalali-IR -rf
cp src/locale/fa-IR src/locale/fa-jalali-IR -r
./scripts/build/build.sh
gaa
gcam 'JALALI_IR_LOCALE: add fa-jalali-IR locale'

```

## Apply core transformation

```
gcp `get-message-hash TRANSFORM`

# update dependencies
# yad jscodeshift jscodeshift-add-imports

# ------ use core ------
# new use core ---------
jscodeshift --extensions=ts,js --parser=ts -t scripts/transform/core.js src

gaa
g commit -am 'USE_CORE: use core functions'

# or existing use core
# gcp `get-message-hash USE_CORE`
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
# gcp `get-message-hash TYPES`
#---

```

## Fix tests

```
gcp `get-message-hash TEST_COMMAND`

# ----------------------
jscodeshift --extensions=ts,js --parser=ts -t scripts/transform/add-test-comments.js src
g commit -am 'TEST_COMMENTS: add comments to tests'
# or existing comments -
# gcp `get-message-hash TEST_COMMENTS`
# ----------------------

gcp `get-message-hash TEST`
# run tests
yarn jest

```

## update snapshots and readme

```
# ---
gcp `get-message-hash SNAPSHOT`
y locale-snapshots
# check changes
gaa
g commit -a --fixup HEAD
# or just
# gcp `get-message-hash SNAPSHOT`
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
g commit -am 'support jalali' -m 'Co-authored-by: Shahab <shahab.saeeda@gmail.com>'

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

squash fix up history

```
gco jalali-history
grb --interactive --autosquash base/jalali-history
git push origin -f jalali-history
gcm

```
