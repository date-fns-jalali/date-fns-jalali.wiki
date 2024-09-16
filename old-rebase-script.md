```bash
TARGET=date-fns/master


git-get-hash () {
    git rev-parse --short $1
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

git-rebase-with-base core $TARGET
git-rebase-with-base js-code-shift $TARGET
git-rebase-with-base jalali-core core
git-rebase-with-base fa-locale jalali-core

gco use-core
g reset --hard js-code-shift
jscodeshift -t scripts/transform/core.js src
gaa
g commit -am 'use core functions'
grb --onto core js-code-shift
yarn jest

gco use-jalali-core
g reset --hard use-core
grb fa-locale

git-rebase-with-base pkg use-jalali-core

gco fix-typings
g reset --hard pkg
./scripts/build/build.sh
g commit -am 'update types'

git-rebase-with-base fix-test-shift fix-typings
gco add-comment
g reset --hard fix-test-shift
jscodeshift -t scripts/transform/add-test-comments.js src
g commit -am 'add comments to tests'
git-rebase-with-base fix-tests add-comment
git-rebase-with-base fix-flow fix-tests
git-rebase-with-base fix-locale-snapshot fix-flow
y locale-snapshots test
git-rebase-with-base fix-readme fix-locale-snapshot

#gco fix-locale-snapshot
#g reset --hard fix-flow
#y locale-snapshots
#g commit -am 'fix locale snapshots'

gcm
g reset --hard fix-readme

y jest
y lint
y flow
y lint-types


g reset --soft base/core
g commit -am 'support jalali'

npm version v2.13.0-0
PACKAGE_OUTPUT_PATH=/tmp/date-fns-jalali ./scripts/build/package.sh



git push origin --force core js-code-shift jalali-core fa-locale use-core use-jalali-core pkg fix-typings fix-tests fix-flow fix-locale-snapshot master
git push my --force core js-code-shift jalali-core fa-locale use-core use-jalali-core pkg fix-typings fix-tests fix-flow fix-locale-snapshot master
```
