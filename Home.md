## How to use this repo

### 1. Sync with upstream:

```
$ git remote add facebook https://github.com/facebook/create-react-app.git
$ git fetch --all
$ git checkout master
$ git merge facebook/master && git push
```

### 2. Create a patched version

```
$ git checkout v3.0.1
$ git checkout -b 3.0.1-patched
```

Show diffs we applied last time

```
$ git log --pretty=oneline 3.0.1-patched
740c45029d6b0547fb6f6221caa2760f07842cf6 (origin/3.0.1-patched, 3.0.1-patched) Change repository
076160b1ccb4ce4374e9992566b4a9b8aaefd55b Rename package to @iov/browser-extension-react-scripts
17f51d8885c06e5e27050540ff11ea50e3c61fb1 [3.0.1] Update chrome extension config to 3.0.1
57ef103440c24e41b0d7dc82b7ad7fc1dc817eca (HEAD, tag: v3.0.1, tag: react-scripts@3.0.1, tag: react-error-overlay@5.1.6, tag: react-dev-utils@9.0.1, tag: react-app-polyfill@1.0.1, tag: eslint-config-react-app@4.0.1, tag: create-react-app@3.0.1, tag: babel-preset-react-app@9.0.0) Publish
0905b51525c4ef6154cfe579d51ff4f090e883ca Prepare 3.0.1 release
```

Cherry-pick them (from old to new)

```
$ git cherry-pick 17f51d88 076160b1 740c4502
```

and resolve merge conflicts. Add a commit bumping the version and

```
$ git push
```

### 3. Publish to npm

1. Login using `npm login` (once per machine)
2. Run `(cd packages/react-scripts && npm publish)`