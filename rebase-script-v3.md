# Rebase

## Prepare environment

```

TARGET=v3.0.0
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

gcp `get-message-hash BUILD_SCRIPT`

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
