# Files
## \users\foo\_netrc
```
machine github.com login eval1749 password __PASSWORD__
```
## \users\foo\.gitconfig
```
[push]
	default = simple
[core]
	autocrlf = false
	filemode = false
```
## razzle.cmd
```
: since python dosn't recognize 65001(UTF-8), we use 1252(ISO-8859-1)
chcp 1252
title VC Razzle

doskey /macrofile=alias.txt

: if exist d:\archives\sys\x86\gnu path d:\bin;d:\archives\sys\x86\gnu;%evita%;%path%;d:\w\depot_tools

path d:\bin;%path%;

: Add depot tools
path %path%;d:\w\depot_tools

: workaround for BUILD.gn rebuild
PATH %PATH%;d:\w\depot_tools\python276_bin


: Add Unix tools
path %path%;d:\w\depot_tools\git-2.7.4-64_bin\usr\bin

path %path%;c:\Program Files\Java\jre7\bin
path %path%;k:\archives\sys\x86\gnu
path %path%;c:\bin

: For ~/.netrc
: See http://dev.chromium.org/developers/how-tos/get-the-code
set HOME=%USERPROFILE%
set TMP=d:\tmp
set TEMP=d:\tmp

: http://dev.chromium.org/developers/how-tos/build-instructions-windows
set DEPOT_TOOLS_WIN_TOOLCHAIN=0
set GYP_MSVS_VERSION=2015
set GYP_MSVS_OVERRIDE_PATH=C:\Program Files (x86)\Microsoft Visual Studio 14.0

: build/vs_toolchain.py still doesn't work with VS2015.
: set DEPOT_TOOLS_WIN_TOOLCHAIN=1
: set GYP_MSVS_VERSION=2015

PATH %PATH%;C:\Program Files (x86)\Graphviz2.38\bin

call "%VS140COMNTOOLS%..\..\VC\vcvarsall.bat" x64
cd %vcinstalldir%

: Remove trailing backslash
if "%WindowsSdkDir:~-1%"=="\" set WindowsSdkDir=%WindowsSdkDir:~,-1%
```

# aliases.txt
```
l=ls -F $*
ll=ls -lFA $*
la=ls -FA $*
..=cd ..
...=cd ..\..
....=cd ..\..\..
.....=cd ..\..\..\..
edit=evita $*
```