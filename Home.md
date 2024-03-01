# Build
```bash
npm --no-git-tag-version version patch && rm -fr out vscode-*.vsix ; vsce package
```