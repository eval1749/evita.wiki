# Git-Credential-Manager-for-Windows
* http://crrev.com/c/617502 win_toolchain: avoid dialog from GCM post git 2.14 on Windows

git\mingw64\libexec\git-core
git-credential-manager.exe uses GitHub.Authentication.exe@1.3.0
But the directory doesn't have GitHub.Authentication.exe

C:\Program Files (x86)\Microsoft Visual Studio\2017\Enterprise\Common7\IDE\CommonExtensions\Microsoft\TeamFoundation\Team Explorer\Git\mingw32\libexec\git-core has GitHub.Authentication.exe@1.2.0

# Initial checkout
```
z:\w> mkdir evita
z:\w> cd evita
z:\w\evita> git clone https://github.com/eval1749/evita.git src
z:\w\evita> gclient config --verbose --name=src --deps-file=.DEPS.git git+https://github.com/eval1749/evita.git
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

# %HOME%\_netrc
```
machine github.com
login ~~~email address~~~
password ~~~passowrd~~~
```
