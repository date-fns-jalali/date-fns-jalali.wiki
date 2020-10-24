```

TARGET=v2.14.0
NEXT=$TARGET-0

git-get-hash () {
    git rev-parse --short $1
}

get-message-hash () {
    git log --oneline base/jalali-history..jalali-history|grep " $1:"|cut -d' ' -f1
}

git-rebase-with-base () {
    # 1 branch
    # 2 base
    echo $1: `git-get-hash $1`
    echo base/$1: `git-get-hash base/$1`
    git checkout $1
    git rebase --onto $2 base/$1
    git branch base/$1 -f $2
}


gb jalali-next -f $TARGET
gb base/jalali-next -f $TARGET
gco jalali-next

gcp `get-message-hash CORE`
gcp `get-message-hash CORE_UTC`
gcp `get-message-hash JALALI`
gcp `get-message-hash JALALI_CORE`
gcp `get-message-hash ADD_LOCALE`
gcp `get-message-hash CHANGE_LOCALE`
gcp `get-message-hash TRANSFORM`
# ------ use core ------
# new use core ---------
jscodeshift -t scripts/transform/core.js src
gaa
g commit -am 'USE_CORE: use core functions'

# or existing use core
gcp `get-message-hash USE_CORE`
# ----------------------

gcp `get-message-hash PACKAGE`

#---
./scripts/build/build.sh
gaa
g commit -am 'TYPES: update types'
# or existing types
gcp `get-message-hash TYPES`
#---

gcp `get-message-hash TEST_COMMAND`

# ----------------------
jscodeshift -t scripts/transform/add-test-comments.js src
g commit -am 'TEST_COMMENTS: add comments to tests'
# or existing comments -
gcp `get-message-hash TEST_COMMENTS`
# ----------------------

gcp `get-message-hash TEST`
# run tests


gcp `get-message-hash FLOW`

# ---
y locale-snapshots
gaa
g commit -am 'SNAPSHOT: fix locale snapshots'
# or
gcp `get-message-hash SNAPSHOT`
# ---

gcp `get-message-hash README`


y jest
y lint
y flow
y lint-types

# release

g tag history-$NEXT

gcm
g reset --hard jalali-next

g reset --soft base/jalali-next
g commit -am 'support jalali'

npm version $NEXT

PACKAGE_OUTPUT_PATH=/tmp/date-fns-jalali ./scripts/build/package.sh

echo jalali-history: `git-get-hash jalali-history`
echo base/jalali-history: `git-get-hash base/jalali-history`

git branch base/jalali-history -f base/jalali-next
git branch jalali-history -f jalali-next

```