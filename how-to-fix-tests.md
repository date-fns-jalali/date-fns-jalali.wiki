- generate date comments with this script
```
jscodeshift -t scripts/transform/add-test-comments.js src
```
- commit comments
- change date comments and apply theme with this comment
```
jscodeshift -t scripts/transform/apply-test-comments.js src
```