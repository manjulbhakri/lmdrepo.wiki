git commit -m "LMDR-0000 Revert Add wordpress tmp directory"
mbhakr@dlumbhakr53645 MINGW64 /c/xampp/apps/wordpress
$ echo "# lmdrepo" >> README.md

Init : 
mbhakr@dlumbhakr53645 MINGW64 /c/xampp/apps/wordpress
$ git init

Add Remote Repo Path  : 
$ git remote add origin https://github.com/manjulbhakri/lmdrepo.git

ignore files : 
git rm --cached temp/*

Commit : 
$ git commit -m "LMDR-0000 Revert Add wordpress tmp directory"


Status : 
 git status

Add File and Folder : 
git add licenses/*
git add README.txt

Push :  
git push -u origin master
