# Initial checkout
```
z:\w> mkdir evita
z:\w> cd evita
z:\w\evita> set repo_url=https://%creds.code.google.com%code.google.com/p/evita
z:\w\evita> git clone %repo_url% src
z:\w\evita> src\tools\razzle\setup-razzle.cmd
z:\w\evita> cd src
z:\w\evita\src> build\setup_ninja.cmd
z:\w\evita\src> ninja -C ..\out\Debug
```

# Workflow
1. git checkout -b BRANCH_NAME master
2. ... edit ...
3. git commit
4. git push -u origin BRANCH_NAME
5. ... code review ...
6. git checkout master
7. git merge BRANCH_NAME
8. git push
9. git push origin :BRANCH_NAME
