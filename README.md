# Filtre PoE 2

Logiciel Windows gratuit et en français pour Path of Exile 2, pensé pour les débutants.

**[Télécharger la dernière version](https://github.com/Plaidgm/filtre-poe2/releases/latest)**

## Ce qu'il fait

![La barre de farm, la fiche de comparaison et la liste des objets les plus chers](images/overlay.png)

*Images du logiciel avec des objets d'exemple.*

- **Comparer avant d'acheter** : souris sur un objet, `Ctrl + C`, et une fiche s'affiche à côté de ta souris. En vert ce que tu gagnes, en rouge ce que tu perds par rapport à ce que tu portes. Elle disparaît quand tu bouges la souris.
- **Prix d'un objet** : `Ctrl + C` sur une monnaie, une essence ou un unique donne son prix estimé. Sur un équipement, un deuxième `Ctrl + C` permet de le chercher sur le site officiel.
- **Filtre de loot en 3 étapes** : tu choisis ce que tu veux voir au sol, une couleur et un son, puis tu l'installes dans le jeu. Les listes d'objets précieux se remplissent avec les prix du marché. Tu peux aussi trier l'équipement par rareté et par tier.
- **Overlay de farm** : une barre en haut de l'écran avec le temps de ta map, ce qu'elle t'a rapporté, le total de ta session et ton gain par heure. À côté, la liste de tes 6 objets les plus chers.
- **Une barre qui ne gêne pas** : tu la déplaces où tu veux, horizontale ou verticale, tu choisis sa taille et sa transparence.
- **Apparence** : six ambiances, et toutes les couleurs au choix.

## Comparer un équipement

<img src="images/equipement.png" alt="La fenêtre où l'on enregistre l'équipement porté" width="360">

1. Lance l'overlay, puis clique sur le casque dans la barre (il s'ouvre tout seul la première fois).
2. Dans ton inventaire, mets la souris sur chaque objet que tu portes et fais `Ctrl + C`. Ils se rangent tout seuls.
3. Devant un objet à acheter : souris dessus, `Ctrl + C`. C'est tout.

Le pourcentage compare les statistiques. Ce n'est pas un calcul de dégâts complet : pour ça, utilise Path of Building.

## Le filtre de loot

![La première étape du filtre de loot](images/filtre.png)

## Installation

1. Télécharge le fichier `Filtre-PoE2-Windows-1.10.0.zip` et dézippe-le.
2. Double-clique sur `Filtre PoE2.exe`. Il n'y a rien à installer.
3. Si Windows affiche « Windows a protégé votre ordinateur », c'est parce que le logiciel n'est pas signé : clique sur « Informations complémentaires », puis « Exécuter quand même ».

Il faut Windows 10 ou 11 à jour. Pour l'overlay, mets le jeu en « Windowed Fullscreen ».

## Vérifier que tu as le vrai logiciel

Cette page est la **seule officielle**. Si tu as trouvé le logiciel ailleurs, ne le lance pas : il a pu être modifié.

Chaque version a une empreinte (SHA-256), écrite dans ses notes. Pour la vérifier, ouvre PowerShell dans le dossier du zip et tape :

```powershell
Get-FileHash .\Filtre-PoE2-Windows-1.10.0.zip
```

Le code affiché doit être exactement le même que celui des notes.

## Bon à savoir

- Le logiciel n'envoie aucune touche au jeu et ne lit pas sa mémoire. En map, il lit le nom de l'objet sous ta souris quand tu cliques dessus, avec une seule image par clic. Le presse-papiers n'est lu qu'au moment où il change.
- GGG ne valide aucun outil à l'avance.
- Les prix sont des estimations : vérifie avant de vendre.
- Tes réglages restent sur ton PC.

## Aide

Discord PoE débutant : https://discord.gg/gEgv25nM5x

## Licence

© 2026 Plaidzmc. Tous droits réservés. Le logiciel est gratuit et tu peux partager le lien de cette page. Le modifier, le revendre ou le remettre en ligne ailleurs est interdit sans accord. Le détail est dans [LICENCE.txt](LICENCE.txt).

## Crédits

Prix : [poe2scout.com](https://poe2scout.com). Noms français et statistiques : données d'Exiled Exchange 2 (licence MIT). Valeurs des statistiques : Path of Building 2 (licence MIT). Liste des maps : données de PoEformance2 (licence MIT). Construit avec [Neutralinojs](https://neutralino.js.org). Les licences sont dans le fichier `LICENCES.txt` du zip.

Ce logiciel n'est pas affilié à Grinding Gear Games.
