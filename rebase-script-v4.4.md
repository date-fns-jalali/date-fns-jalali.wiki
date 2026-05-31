# Rebase

## Prepare environment

```

TARGET=v4.4.0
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

echo "BASE:    `git-get-hash $TARGET` ($TARGET)"
echo "HISTORY: `git-get-hash jalali-history` (jalali-history)"

```

## rebuild

```
npx prettier --write .
gaa
g commit -am 'FORMAT: format files'
gb jalali-next-format -f

gcp `get-message-hash BUILD_SCRIPT`
gcp `get-message-hash PACKAGE`

# v4.4.0 note:
# PACKAGE now also needs to cover the split CDN build/release flow.
# Port the rename through pkgs/core, pkgs/tz, pkgs/utc, example/docs references,
# and the new package build outputs in scripts/build/package.sh and scripts/build/cdn.ts.

pnpm exec tsgo -b pkgs/utc pkgs/tz pkgs/docs

cd pkgs/core

# Stay in pkgs/core for the remaining steps.

./scripts/build/build.sh
g commit -am 'REBUILD: build auto generated files'

```

## new date and core

```
gcp `get-message-hash NEW_DATE`
./scripts/build/build.sh
gaa
g commit -am 'NEW_TYPE_BUILD: build auto generated files for new date'

gcp `get-message-hash CORE`
gcp `get-message-hash JALALI`
gcp `get-message-hash JALALI_CORE`

```

## update locale

```
gcp `get-message-hash DEFAULT_LOCALE`

# check for new usages
grep -nr 'locale/en-US' src

(cd src/locale && ls | grep -v 'index.js.flow\|index.js\|types.ts\|_lib\|_default\|en-US' | xargs rm -r && cp -r en-US fa-IR)
sed -i 's/enUS/faIR/g' src/locale/fa-IR/index.ts
./scripts/build/build.sh

npm run locale-snapshots
g commit -am 'REMOVE_LOCALES: remove other locales'
gcp `get-message-hash CHANGE_LOCALE`

```

## transform

```
gcp `get-message-hash TRANSFORM`

./scripts/transform/core.sh

gaa
g commit -am 'USE_CORE: use core functions'

# or existing use core
# gcp `get-message-hash USE_CORE`
# ----------------------
```

## Fix tests

```
./scripts/transform/add-test-comments.sh

g commit -am 'TEST_COMMENTS: add comments to tests'

# ./scripts/transform/apply-test-comments.sh should have no changes at this moment

# or existing comments -
# gcp `get-message-hash TEST_COMMENTS`
# ----------------------

gcp `get-message-hash TEST`
npm run test

# list errors
# npm run test 2>&1 | grep FAIL

gcp `get-message-hash ITEST`


```

## update snapshots and readme

```
gcp `get-message-hash SNAPSHOT`
npm run locale-snapshots
# check changes

gaa
g commit -a --fixup HEAD

gcp `get-message-hash README`

```

# Release

```
npm run test
npm run lint
npm run types

g tag history-$NEXT
gco main
g reset --hard jalali-next

g reset --soft jalali-next-format
g commit -am 'support jalali' -m 'Co-authored-by: Shahab <shahab.saeeda@gmail.com>'

pnpm version $NEXT

rm -rf /tmp/date-fns-jalali
./scripts/build/package.sh \
    --dist /tmp/date-fns-jalali \
    --cdn-dist /tmp/date-fns-jalali/@date-fns-jalali/cdn

# v4.4.0 builds into nested package directories under --dist.
# After replaying PACKAGE, the main package should be the renamed jalali package.
(cd /tmp/date-fns-jalali/date-fns-jalali && npm publish --tag latest)

# First public publish of the scoped CDN package needs --access public.
(cd /tmp/date-fns-jalali/@date-fns-jalali/cdn && npm publish --access public --tag latest)

echo jalali-history: `git-get-hash jalali-history`
echo base/jalali-history: `git-get-hash base/jalali-history`
echo jalali-next: `git-get-hash jalali-next`
echo base/jalali-next: `git-get-hash base/jalali-next`

git branch base/jalali-history -f base/jalali-next
git branch jalali-history -f jalali-next

git push origin -f main $NEXT history-$NEXT base/jalali-next jalali-next base/jalali-history jalali-history

```

squash fixup history

```
gco jalali-history
grb --interactive --autosquash base/jalali-history
git push origin -f jalali-history
g checkout main

```
