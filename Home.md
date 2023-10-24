Usuario iTC@MSI MINGW64 ~
$ git config --global user.name "Adrian"

Usuario iTC@MSI MINGW64 ~
$ git config --global user.name
Adrian

Usuario iTC@MSI MINGW64 ~
$ git config --global user.email ajvalverde@utpl.edu.ec

Usuario iTC@MSI MINGW64 ~
$ git config --global user.email ajvalverde4@utpl.edu.ec

Usuario iTC@MSI MINGW64 ~
$ git config --global user.email
ajvalverde4@utpl.edu.ec

Usuario iTC@MSI MINGW64 ~
$ cd '/c/Programacion/GIT HUB'

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB
$ git clone https://github.com/Ad2r5/APEB1-Taller1.git
Cloning into 'APEB1-Taller1'...
remote: Enumerating objects: 43, done.
remote: Counting objects: 100% (43/43), done.
remote: Compressing objects: 100% (32/32), done.
remote: Total 43 (delta 4), reused 25 (delta 2), pack-reused 0
Receiving objects: 100% (43/43), 955.81 KiB | 1.23 MiB/s, done.
Resolving deltas: 100% (4/4), done.

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB
$ git status
fatal: not a git repository (or any of the parent directories): .git

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB
$ cd ./APEB1-Taller1/

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ gti status
bash: gti: command not found

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        netbeans/

no changes added to commit (use "git add" and/or "git commit -a")

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git add .

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git commit -a -m "Primer Commit"
[main 83e3735] Primer Commit
 8 files changed, 1987 insertions(+)
 create mode 100644 netbeans/MiPrimerPrograma/build.xml
 create mode 100644 netbeans/MiPrimerPrograma/manifest.mf
 create mode 100644 netbeans/MiPrimerPrograma/nbproject/build-impl.xml
 create mode 100644 netbeans/MiPrimerPrograma/nbproject/genfiles.properties
 create mode 100644 netbeans/MiPrimerPrograma/nbproject/project.properties
 create mode 100644 netbeans/MiPrimerPrograma/nbproject/project.xml
 create mode 100644 netbeans/MiPrimerPrograma/src/miprimerprograma/MiPrimerPrograma.java

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git push
Enumerating objects: 17, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 16 threads
Compressing objects: 100% (12/12), done.
Writing objects: 100% (15/15), 15.79 KiB | 1.97 MiB/s, done.
Total 15 (delta 1), reused 1 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/Ad2r5/APEB1-Taller1.git
   a8e80b7..83e3735  main -> main

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        netbeans/proyecto01/

no changes added to commit (use "git add" and/or "git commit -a")

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git add.
git: 'add.' is not a git command. See 'git --help'.

The most similar command is
        add

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git add .

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git -a -m "Primer commit"
unknown option: -a
usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           [--config-env=<name>=<envvar>] <command> [<args>]

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git commit -a -m "Primer commit"
[main 2b08f3b] Primer commit
 8 files changed, 1987 insertions(+)
 create mode 100644 netbeans/proyecto01/build.xml
 create mode 100644 netbeans/proyecto01/manifest.mf
 create mode 100644 netbeans/proyecto01/nbproject/build-impl.xml
 create mode 100644 netbeans/proyecto01/nbproject/genfiles.properties
 create mode 100644 netbeans/proyecto01/nbproject/project.properties
 create mode 100644 netbeans/proyecto01/nbproject/project.xml
 create mode 100644 netbeans/proyecto01/src/proyecto01/Proyecto01.java

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ status
bash: status: command not found

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git push
Enumerating objects: 18, done.
Counting objects: 100% (18/18), done.
Delta compression using up to 16 threads
Compressing objects: 100% (13/13), done.
Writing objects: 100% (15/15), 15.79 KiB | 5.26 MiB/s, done.
Total 15 (delta 2), reused 1 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/Ad2r5/APEB1-Taller1.git
   83e3735..2b08f3b  main -> main

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git add .

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git commit -a -m "segundo commit "
[main 9ac3181] segundo commit
 1 file changed, 1 insertion(+), 1 deletion(-)

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git push
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 16 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (7/7), 555 bytes | 555.00 KiB/s, done.
Total 7 (delta 3), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To https://github.com/Ad2r5/APEB1-Taller1.git
   2b08f3b..9ac3181  main -> main

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   .gitignore

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        netbeans/Proyecto02/

no changes added to commit (use "git add" and/or "git commit -a")

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git add.
git: 'add.' is not a git command. See 'git --help'.

The most similar command is
        add

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git add .

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git commit -a -m "tercer commit trabajando con Git y GitHubClassroom"
[main 95d0cf7] tercer commit trabajando con Git y GitHubClassroom
 8 files changed, 1987 insertions(+)
 create mode 100644 netbeans/Proyecto02/build.xml
 create mode 100644 netbeans/Proyecto02/manifest.mf
 create mode 100644 netbeans/Proyecto02/nbproject/build-impl.xml
 create mode 100644 netbeans/Proyecto02/nbproject/genfiles.properties
 create mode 100644 netbeans/Proyecto02/nbproject/project.properties
 create mode 100644 netbeans/Proyecto02/nbproject/project.xml
 create mode 100644 netbeans/Proyecto02/src/proyecto02/Proyecto02.java

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git push
Enumerating objects: 18, done.
Counting objects: 100% (18/18), done.
Delta compression using up to 16 threads
Compressing objects: 100% (13/13), done.
Writing objects: 100% (15/15), 15.86 KiB | 5.29 MiB/s, done.
Total 15 (delta 2), reused 1 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/Ad2r5/APEB1-Taller1.git
   9ac3181..95d0cf7  main -> main

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

Usuario iTC@MSI MINGW64 /c/Programacion/GIT HUB/APEB1-Taller1 (main)
$
