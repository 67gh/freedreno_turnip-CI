# Turnip pour Android ARM64

Ce projet compile Mesa Turnip pour un appareil Adreno avec noyau KGSL et produit
un paquet pour une application compatible **Adreno Tools**. Il ne produit pas de
module Magisk. Le nom historique du ZIP contient `a660`, mais le code ne comporte
pas de réglage exclusif à l’Adreno 660. Aucun gain de performances, niveau Vulkan
ou fonctionnement dans un jeu n’est garanti par une simple compilation.

## Configuration figée

- Hôte : Linux x86_64 ; environnement de référence Ubuntu 24.04, Python 3.12.
- Cible : ARM64, Android 14/API 34 minimum, KGSL ; application avec chargeur Adreno Tools.
- Mesa : commit `9cb4a4fb42a8a067cd2250e116c6a605b527a093` (26.3.0-devel).
- NDK : r29. Les deux archives sont vérifiées par SHA-256 avant extraction.
- Compilation release `-O3`, sans LTO ni extensions Vulkan beta forcées.
- Segments ELF vérifiés pour un alignement de 16 Kio après strip et patchelf.
  Ce contrôle ne prouve pas la compatibilité de l’application et de l’appareil.

## Compiler localement

Conserver tout le projet, y compris `scripts/`, puis, sous Ubuntu 24.04 :

```bash
sudo apt-get update
sudo apt-get install -y build-essential python3-venv curl ca-certificates \
  patchelf pkg-config flex bison glslang-tools
bash ./turnip_builder.sh --check
python3 -m unittest discover -s tests -v
JOBS=4 bash ./turnip_builder.sh
```

Prévoir plusieurs Go d’espace disque et un accès réseau pour Mesa, le NDK et PyPI.
Le script crée son environnement Python privé avec des versions de dépendances
fixées ; il ne modifie pas le Python système. `--check` vérifie les outils hôtes,
pas une compilation. `--help` affiche les options. Les chemins contenant une
apostrophe, un antislash ou un saut de ligne ne sont pas acceptés.

Chaque lancement crée `turnip_workdir/run-XXXXXXXX/` à côté du script. Ce dossier
contient les logs, les sources, les outils, les fichiers Meson et, seulement en cas
de succès, `turnip_a660_final_adrenotools.zip`, son `.sha256` et `build-info.json`.
Aucune ancienne sortie n’est réutilisée. Le chemin du ZIP réussi est affiché.
Pour économiser les téléchargements, `NDK_ARCHIVE` et `MESA_ARCHIVE` peuvent
indiquer des ZIP locaux ; les mêmes empreintes restent exigées.

Les anciens dossiers de travail peuvent être supprimés manuellement après avoir
conservé les logs utiles. Ne pas supprimer un dossier pendant sa compilation.

Le répertoire `patches/` accepte des correctifs `.patch` (format `diff -u`,
niveau `-p1`) appliqués sur la source Mesa après téléchargement, avant la
compilation. Un fichier `.patch` présent sans être listé dans `patches/series`
provoque un refus explicite au préflight : aucun correctif n’est appliqué en
silence. `patches/series` liste un nom de fichier par ligne, dans l’ordre
d’application ; les lignes vides et celles commençant par `#` sont ignorées.
Chaque correctif est d’abord vérifié en mode `--dry-run` contre le commit Mesa
figé ci-dessus ; un rejet de hunk arrête la compilation avant toute étape
Meson. Le détail des vérifications et applications est conservé dans
`patches.log` du dossier d’exécution. Les correctifs `patches/0001..0008-*.patch`
sont fournis et déclarés dans `series` : ils reprennent des correctifs Mesa
upstream (autotune, a6xx, descriptors) vérifiés contre le commit figé, sans
validation matérielle sur Adreno 660.

## Installer et diagnostiquer

Importer le ZIP dans le sélecteur de pilotes de l’application compatible Adreno
Tools, selon sa documentation. Ne pas l’installer comme un module Magisk.
En cas d’échec, conserver `python.log`, `*.check.log`, `compiler.log`, `meson.log`,
`ninja.log`, `elf.log` et `build/meson-logs/` lorsqu’ils existent. Certains logs
n’existent pas si l’erreur se produit avant leur étape.

Le paquet contient `meta.json`, `vulkan.freedreno.so` et `build-info.json`.
L’empaquetage vérifie ELF64/AArch64, SONAME, dépendances reconnues, alignement et
intégrité ZIP. Les bibliothèques système reconnues doivent aussi être accessibles
dans l’espace de chargement de l’application ; seul un essai sur appareil le confirme.
`runtimeTested: false` est conservé tant que ces essais n’ont pas été réalisés.
Les témoignages historiques sont séparés dans [list.md](list.md).

## Réglages Adreno 660 (Snapdragon 888)

Ces variables sont lues par Turnip et ne sont pas modifiées automatiquement par
le ZIP : à définir dans le chargeur s’il accepte des variables par application,
sinon selon la méthode fournie par celui-ci. Les profils ci-dessous sont des
pistes à comparer sur l’Adreno 660 ; aucun gain de FPS ni baisse de chauffe n’a
été mesuré ici. Turnip reste un pilote a6xx multi-GPU : les correctifs et ces
réglages ne rendent pas le binaire exclusif au 888.

| Profil à essayer | Variables | Comportement documenté dans Mesa |
|---|---|---|
| Équilibré (défaut) | aucune, ou `TU_AUTOTUNE_ALGO=bandwidth` | autotune estime la bande passante SYSMEM/GMEM ; choix par défaut. |
| Adaptatif mesuré | `TU_AUTOTUNE_ALGO=profiled` | mesure les durées réelles des render passes et ajuste le mode ; peut augmenter la variance des FPS. |
| Favoriser GMEM | `TU_AUTOTUNE_ALGO=prefer_gmem` | choisit GMEM sauf preuve forte du contraire ; le tuilage peut coûter cher. |
| Favoriser SYSMEM | `TU_AUTOTUNE_ALGO=prefer_sysmem` | choisit SYSMEM sauf preuve forte du contraire. Mesa force déjà ce choix pour DXVK/vkd3d via sa driconf interne. |
| Limiter les micro-blocages | `TU_AUTOTUNE_FLAGS=preempt_optimize` | réduit le temps non préemptible (quitte à baisser la performance du render pass) ; occupe les deux derniers compteurs de performance GPU. |

`TU_AUTOTUNE_FLAGS` accepte aussi `tune_small` (tune aussi les render passes à
peu de draw calls) et `big_gmem` (forçage utilisé pour les tests ; tend à être
moins performant d’après Mesa), combinables par virgule. Les algorithmes
acceptés sont exactement `bandwidth`, `profiled`, `profiled_imm`,
`prefer_sysmem` et `prefer_gmem` ; une valeur inconnue laisse le défaut.

Pour diagnostiquer ou isoler un artefact, `TU_DEBUG=startup` journalise la
configuration retenue, `TU_DEBUG=sysmem` ou `gmem` force un mode, et `nolrz`,
`nolrzfc`, `nobin`, `nobinmerging`, `noubwc` ou `hiprio` désactivent/orientent
des fonctions précises. `TU_DEBUG_FILE` permet de basculer à chaud certaines
options (liste dans la documentation Mesa). `FD_DEV_FEATURES` (par exemple
`has_fs_tex_prefetch=0`) surcharge des propriétés du GPU : à réserver au
diagnostic, car cela peut dégrader ou casser le rendu.

Pour la chauffe, ce pilote n’expose pas de régulateur thermique dédié : plafonner
les FPS ou la résolution dans le jeu est plus prévisible qu’empiler des variables.
Comparer un seul réglage à la fois, à scène et réglages identiques, en relevant
FPS, stabilité, température/sous-fréquencement et autonomie ; revenir au défaut
en cas d’artefact. Forcer les fréquences maximales via KGSL (`PWR_MAX`) n’est pas
inclus dans ce build et augmente en général la consommation et la chauffe.

## GitHub Actions et versions

Lancement manuel, ou les 1er et 15 à **05:20 UTC** (06:20 à Libreville), avec
retards possibles du service. Le workflow lance le bon script, teste les régressions
et conserve les logs même en cas d’échec. Les publications sont sérialisées.
Seule la branche `main` publie ; une autre branche conserve ses artifacts.

Chaque build publié dispose d’un tag `turnip-<run_id>-<attempt>`. La release
historique `github_run` est aussi mise à jour. Son `update.json` pointe vers le ZIP
du tag propre au build, afin de conserver la correspondance manifeste/binaire.
`versionCode` reste une chaîne décimale, comme dans l’ancien contrat, et contient
l’horodatage Unix en millisecondes. Les clients doivent comparer numériquement
avec une capacité 64 bits ; aucun client de mise à jour n’est livré ici.
`packageVersion` inclut cet horodatage, le commit Mesa et l’identité du run.

Les builds programmés recompilent **la révision figée**, pas automatiquement le
nouveau `main` de Mesa. Pour changer de source, revoir ensemble `MESA_COMMIT`,
`MESA_SHA256`, les options Meson et les dépendances, puis refaire les tests et
la compilation. Une empreinte différente doit être expliquée avant de la changer.
Les versions système, horodatages et chemins peuvent varier : il s’agit de sources
identifiables, pas d’une promesse de ZIP identiques octet pour octet.

## Maintenance et provenance

Respecter [AGENTS.md](AGENTS.md), le journal d’analyse et le journal des verdicts
pour toute modification. Le projet dérive de `ilhan-athn7/freedreno_turnip-CI` ;
l’archive fournie comporte l’origine Git `67gh/freedreno_turnip-CI`. Les instructions
ci-dessus utilisent cette copie complète, pas un ancien script téléchargé ailleurs.
Voir [changelog.md](changelog.md), [Mesa](https://gitlab.freedesktop.org/mesa/mesa),
[NDK r29](https://github.com/android/ndk/releases/tag/r29) et le
[format Adreno Tools](https://github.com/bylaws/libadrenotools/blob/master/tools/ADPKG.md).
