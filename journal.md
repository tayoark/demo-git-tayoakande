# Journal TP 04

## Étape 3 - Prédiction (2026-12-08 09:13)
Je ne m'attends pas à un commit de fusion : main n'a pas bougé depuis la création de feature-a, donc Git va simplement avancer main jusqu'au dernier commit de feature-a (avance rapide).

## Étape 3 - git lg

```
* 93472f4 (HEAD -> main, feature-a) Ajoute la ligne 4 sur feature-a
* a81f64a Ajoute fichier.txt
```

## Étape 4
Git n'a pas créé de commit de fusion parce que main n'avait aucun commit propre depuis la création de feature-a : feature-a est directement devant main sur une même ligne, donc Git déplace simplement le pointeur main (avance rapide) sans rien à combiner.

## Étape 6
Le commit de fusion a 2 parents (le dernier commit de main et le dernier commit de feature-b). Vérification avec git cat-file -p HEAD | grep parent :

```
parent 8bdfe0dd0b4a744c463656fe41a8cbcca9a9cc52
parent bd55278f6240aab894950a3460a1af4c54e6edba
```

## Étape 7 - git lg

```
*   15001d1 (HEAD -> main) Merge branch 'feature-b'
|\  
| * bd55278 (feature-b) Ajoute b.txt sur feature-b
* | 8bdfe0d Ajoute notes.txt sur main
|/  
* 93472f4 (feature-a) Ajoute la ligne 4 sur feature-a
* a81f64a Ajoute fichier.txt
```

## Étape 9 - Message d'erreur exact de Git

```
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.
```

## Étape 9 - Fichier en conflit (avant résolution)

```
ligne 1
<<<<<<< HEAD
ligne 2 modifiee sur main
=======
ligne 2 modifiee sur feature-c
>>>>>>> feature-c
ligne 3
ligne 4 (feature-a)
```

## Étape 10
Résolution à la main : j'ai gardé les deux modifications dans une seule ligne cohérente, supprimé les trois marqueurs de conflit, puis git add fichier.txt.
Commande qui termine la fusion : git commit (ou git merge --continue), qui crée le commit de fusion à deux parents.
Si on oublie git add : Git refuse de committer, car le fichier reste « non fusionné » (unmerged) dans l'index. Erreur obtenue :

```
error: Committing is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit.
fatal: Exiting because of an unresolved conflict.
U	fichier.txt
```

## Étape 12 - learngitbranching, niveau 4 (Rebase Introduction)

Suite de commandes :

```
git checkout -b bugFix
git commit
git checkout main
git commit
git checkout bugFix
git rebase main
```

Ce que je retiens sur rebase : rebase rejoue mes commits, un par un, par-dessus une autre base. L'historique devient une ligne droite, sans commit de fusion.

Pourquoi le commit rejoué porte un prime (C2 devient C2') : un commit est identifié par son empreinte, calculée à partir de son contenu et de son parent. Rejoué sur un nouveau parent, c'est un nouveau commit avec une nouvelle empreinte. C2' est une copie de C2, pas C2 déplacé, et l'ancien C2 n'est plus atteint par la branche.

Quand il ne faut pas rebaser : jamais sur des commits déjà partagés (poussés sur un dépôt distant). Les rebaser réécrit l'historique : les collègues qui ont déjà les anciens commits se retrouvent avec un historique divergent et des doublons.

# Journal TP 05


## Étape 3 - Prédiction
- Prédiction : pas écrite avant la commande.
- Résultat : [origin/main], la branche distante suivie par main, enregistrée par -u.

### git remote -v
```
origin	git@github.com:tayoark/demo-git-tayoakande.git (fetch)
origin	git@github.com:tayoark/demo-git-tayoakande.git (push)
```

### git branch -vv
```
  feature-a 93472f4 Ajoute la ligne 4 sur feature-a
  feature-b bd55278 Ajoute b.txt sur feature-b
  feature-c fe8cda0 Modifie la ligne 2 sur feature-c
* main      0fdd472 [origin/main] Ajoute le journal
```

## TP 05 - Étape 7 - Prédiction et git pull
- Heure : 2026-12-17 10:28
- Prédiction : avance rapide : je n'ai aucun nouveau commit local depuis mon dernier push, seul GitHub a avancé, donc Git déplace simplement main.
```
From github.com:tayoark/demo-git-tayoakande
   f331d12..3a58485  main       -> origin/main
Updating f331d12..3a58485
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
```
- Écart : aucun

## TP 05 - Étape 8
- Prédiction : le nouveau commit sera sur origin/main, pas encore sur main.
```
* c7cb4ed Update README.md
* 3a58485 Update README.md
* f331d12 docs: ajoute le README
* 0fdd472 Ajoute le journal
*   014079c Merge branch 'feature-c'
|\  
| * fe8cda0 Modifie la ligne 2 sur feature-c
* | 7b317da Modifie la ligne 2 sur main
|/  
*   15001d1 Merge branch 'feature-b'
|\  
| * bd55278 Ajoute b.txt sur feature-b
* | 8bdfe0d Ajoute notes.txt sur main
|/  
* 93472f4 Ajoute la ligne 4 sur feature-a
* a81f64a Ajoute fichier.txt
```
- Écart : aucun


Graphe (second essai, après une nouvelle modification en ligne) :
```
* 5c099e4 (origin/main) Update README.md
* ccd1545 (HEAD -> main) docs: ajoute des idees
* e275cc9 docs: complete le README
* c7cb4ed Update README.md
* 3a58485 Update README.md
* f331d12 docs: ajoute le README
* 0fdd472 Ajoute le journal
*   014079c Merge branch 'feature-c'
|\  
| * fe8cda0 (feature-c) Modifie la ligne 2 sur feature-c
* | 7b317da Modifie la ligne 2 sur main
|/  
*   15001d1 Merge branch 'feature-b'
|\  
| * bd55278 (feature-b) Ajoute b.txt sur feature-b
* | 8bdfe0d Ajoute notes.txt sur main
|/  
* 93472f4 (feature-a) Ajoute la ligne 4 sur feature-a
* a81f64a Ajoute fichier.txt
```

## TP 05 - Étape 11
```
To github.com:tayoark/demo-git-tayoakande.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'github.com:tayoark/demo-git-tayoakande.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. Integrate the remote changes (e.g.
hint: 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

## TP 05 - Étape 13
- Heure : 2026-12-17 10:39
- Prédiction : refus, GitHub contient B1 que mon origin/main ne connaît pas.
```
To github.com:tayoark/demo-git-tayoakande.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'github.com:tayoark/demo-git-tayoakande.git'
```
- Écart : aucun

## TP 05 - Étape 14
- B1 serait effacé de GitHub : après le fetch, le bail est à jour, donc le push forcé serait accepté.

## TP 05 - Étape 15
```
Created autostash: 9e3a2c5
warning: skipped previously applied commit 100c2eb
hint: use --reapply-cherry-picks to include skipped commits
hint: Disable this message with "git config advice.skippedCherryPicks false"
Applied autostash.
[KSuccessfully rebased and updated refs/heads/main.
```
```
Everything up-to-date
```
- Il fallait corriger le message à l’étape 10, avant le premier push de X.

## TP 05 - Étape 18
- Commit : https://github.com/tayoark/demo-git-tayoakande/commit/eb280d6e197f59554977dd7c763da3b86b13aae2
- Issue : https://github.com/tayoark/demo-git-tayoakande/issues/1
