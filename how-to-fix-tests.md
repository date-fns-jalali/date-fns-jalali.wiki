- generate date comments with this script

```
jscodeshift --extensions=ts,js --parser=ts -t scripts/transform/add-test-comments.js src
```

- commit comments
- change date comments and apply theme with this comment

```
jscodeshift --extensions=ts,js --parser=ts -t scripts/transform/apply-test-comments.js src
```
