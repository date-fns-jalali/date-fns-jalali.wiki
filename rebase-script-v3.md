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
```

## rebuild

```
npx prettier --write 'src/**/*.{ts,js}'
gaa
g commit -am 'FORMAT: format files'

./scripts/build/build.sh
g commit -am 'REBUILD: build auto generated files'

```