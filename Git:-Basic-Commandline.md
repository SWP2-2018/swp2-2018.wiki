
clone
---

```sh
git clone <repo> [<dir>]
```

Klont das Repository von der Url. Standardmäßig in einen Ordner, welcher gleich heißt. Mit `<dir>` kann optional ein eigener Ordnername vorgegeben werden.

### Beispiel

```console
sven212@212TP ~ % git clone https://github.com/sven212/dotfiles.git
Cloning into 'dotfiles'...
remote: Counting objects: 61, done.
remote: Total 61 (delta 0), reused 0 (delta 0), pack-reused 61
Unpacking objects: 100% (61/61), done.
```

checkout
---

```sh
git checkout [-b] <branch>
git checkout <fileName>
```

Der erste Befehl switcht ohne `-b` den Branch auf einen bestehenden Branch. Mit `-b` wir eine neuer Branch erstellt. Der zweite Befehl holt sich die angegeben Datei vom remote und ersetzt die lokale Datei.

### Beispiel

```console
sven212@212TP ~/dotfiles (git)-[master] % git checkout -b desktop
Switched to a new branch 'desktop'
sven212@212TP ~/dotfiles (git)-[desktop] % git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```

branch
---

```sh
git branch --list -a
```

Listet alle Branches sowohl lokal auch als Remote auf. Mit `*` wird der aktuelle Branch markiert.

```console
sven212@212TP ~/dev/Cypher_Companion (git)-[backend-dev_sven] % git branch --list -a
* backend-dev_sven
  master
  remotes/origin/HEAD -> origin/master
  remotes/origin/backend-dev_irman
  remotes/origin/backend-dev_sven
  remotes/origin/felix-frontend
  remotes/origin/master
```

status
---

```sh
git status
```

Zeigt den aktuellen Status des Repositorys/Branch. Zum Beispiel welche Dateien geändert wurden und deren StagingStatus

### Beispiel

```console
sven212@212TP ~/dev/swp2-2018-docker (git)-[master] % git status
On branch master
Your branch is up to date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   init.sh

no changes added to commit (use "git add" and/or "git commit -a")
```

add
---

```sh
git add .|<fileName>
```

Dadurch können Datei gestaged und dadurch für einen commit vorgemerkt werden. Mit `.` werden alle Dateien gestaged. Alternativ können auch einzelnde Dateinamen angegeben werden zum stagen. Bei Erfolg wird kein Output gegeben.

commit
---

```sh
git commit -m "message"
```

Commited Dateien, welche via `add` vorgemerkt wurden.

### Beispiel

```console
sven212@212TP ~/dev/backend (git)-[backend-dev_sven] % git commit -m "added Readme"
[backend-dev_sven 04e508b] added Readme
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 backend/README.md
```

push
---

```sh
git push <remote> <branch>
```

Pusht den branch an das Remote mit gleichen Namen, Wenn es den branch im Remote nicht gibt, wird dieser erstellt.

### Beispiel

```console
sven212@212TP ~/dev/backend (git)-[backend-dev_sven] % git push origin backend-dev_sven
Counting objects: 4, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 373 bytes | 373.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0)
To ssh://code.everfall.de:2322/ubiquitous-2018/Cypher_Companion.git
   37c4214..04e508b  backend-dev_sven -> backend-dev_sven
```

pull
---

```sh
git pull 
```

Holt Änderungen vom Remote und versucht sie ins lokale zu mergen.

###Beispiel

```console
sven212@212TP ~/dev/swp2-2018-docker (git)-[master] % git pull
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (3/3), done.
From github.com:SWP2-2018/swp2-2018-docker
   81d774d..42e55c6  master     -> origin/master
Updating 81d774d..42e55c6
Fast-forward
 schema.sql | 312 +++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++-------
 1 file changed, 286 insertions(+), 26 deletions(-)
```

cherry-pick
---
```sh
git cherry-pick [-n] <commithash>
```

Holt sich den angegebenen Commit in den Branch. Mit `-n` können auch nur die Änderungen eines Commits geholt werden.

```console
sven212@212TP ~/dev/Cypher_Companion (git)-[frontent-experimentell] % git cherry-pick 04e508b331
[frontent-experimentell 49aa800] added Readme
 Date: Tue Apr 24 15:08:14 2018 +0200
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 backend/README.md
```

log
---

```sh
git log
```

Zeigt eine Auflistung der Commits im aktuellen Branch dar.

### Beispiel

```console
sven212@212TP ~/dev/swp2-2018-docker (git)-[master] % git log
commit 42e55c6aeb215cff09cafffcbd5de1a90b9c3a25 (HEAD -> master, origin/master, origin/HEAD)
Author: Wo0T <github@rootbox.me>
Date:   Mon Apr 23 15:08:34 2018 +0200

    Changed sql schema

commit 81d774d33dff56cbe41cb042df00af0a08ebd3b6
Merge: a3bae55 1c9da1c
Author: Falk Schulze <Falk2704@users.noreply.github.com>
Date:   Mon Apr 23 09:36:49 2018 +0200

    Merge pull request #1 from SWP2-2018/dev
    
    Added SQL-Init and Mariadb persistence

:
```