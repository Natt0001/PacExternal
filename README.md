<div align="center">

<img src=".github/readme/logo.png" alt="Logo PacExternal" width="104">

# PacExternal

**Affichage et assistance personnalisables pour Roblox.**

Windows x64 &nbsp; · &nbsp; Français et anglais

<a href="https://github.com/Natt0001/PacExternal/releases/download/setup-1.0.0/PacExternal-Setup.exe"><img src=".github/readme/download-fr.svg" alt="Télécharger pour Windows" width="280" height="56"></a>

[Fonctionnalités](#fonctionnalités) &nbsp; · &nbsp; [Jeux](#jeux) &nbsp; · &nbsp; [Installation](#bien-démarrer) &nbsp; · &nbsp; [Aide](#aide-rapide) &nbsp; · &nbsp; [English](README.en.md)

</div>

<br>

![Interface de PacExternal avec des réglages d’affichage d’exemple](.github/readme/interface-fr.png)

<p align="center"><sub>Les commandes principales de chaque jeu, réunies dans un tableau de bord. Réglages présentés à titre d’exemple.</sub></p>

## Fonctionnalités

<table>
<tr>
<td width="50%" valign="top"><strong>Affichage personnalisable</strong><p>Choisissez les cadres, les noms et les traceurs affichés, ainsi que leurs couleurs.</p></td>
<td width="50%" valign="top"><strong>Assistance réglable</strong><p>Ajustez la cible, le rayon, la vitesse et le mode d’activation depuis l’interface.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Raccourcis à la carte</strong><p>Attribuez vos touches aux commandes principales et basculez entre vos options pendant l’utilisation.</p></td>
<td width="50%" valign="top"><strong>Configurations sauvegardées</strong><p>Retrouvez vos préférences au prochain lancement. Importez ou exportez vos configurations selon vos besoins.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Zone de notification</strong><p>Réduisez la fenêtre et retrouvez-la depuis son icône ou avec votre raccourci.</p></td>
<td width="50%" valign="top"><strong>Profils Roblox et Universal bêta</strong><p>Retrouvez les options adaptées à votre jeu ou essayez le mode générique sur un autre jeu Roblox.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Liste blanche permanente</strong><p>Enregistrez les comptes reconnus que vous souhaitez toujours exclure de l’affichage et de l’assistance.</p></td>
<td width="50%" valign="top"><strong>Prédictions bêta</strong><p>Activez l’anticipation des déplacements et ajustez sa force selon vos préférences.</p></td>
</tr>
</table>

<details>
<summary>Blade Ball · bêta</summary>

Activez l’assistance parry et choisissez son raccourci. Le suivi de balle affiche sa direction, sa distance et son cadre, y compris un repère hors écran.

Le mode **Adaptatif**, activé par défaut, ajuste l’anticipation à la vitesse de la balle et au ping moyen. Le mode **Manuel** permet de fixer une avance de **0 à 190 ms**. Le ping moyen et son palier sont affichés dans le profil.

Le **mode léger** réduit la charge de PacExternal pendant la partie.

Activez **Charger ma SOF automatiquement** pour charger votre capacité et reprendre le parry après sa relance. Le parry normal conserve un seul appui par arrivée de balle.

La **Macro / Clash bêta**, facultative, possède son propre raccourci : **XButton1** par défaut, personnalisable. Choisissez **Maintenir** ou **Basculer**, puis saisissez une cadence de **1 à 1 000 appuis/s demandés**. La macro répète F sans activer l’AP et fonctionne aussi pendant votre SOF, indépendamment de la distance et de la cible de la balle. Le parry normal, s’il est activé, reprend à son arrêt. Le débit réel dépend de Windows et du jeu ; les cooldowns du jeu restent présents. Une cadence élevée peut réduire les FPS.

Le **statut flottant** affiche l’état de l’AP, de la macro et de la charge SOF avec leurs raccourcis. Glissez-le pour le déplacer ; sa position est enregistrée et il reste visible lorsque la fenêtre principale est réduite. L’option **Masquer le statut dans les captures** est activée par défaut ; vérifiez le résultat dans votre logiciel de partage.

Le debug propose un **cercle de déclenchement AP**, ancré aux pieds du personnage. Son rayon évolue avec le seuil calculé de l’assistance ; il ne représente pas une portée garantie par le serveur.

Activez **Lag Ball** dans les paramètres de Blade Ball. **Smooth Ball n’est pas pris en charge.**

La **distance minimale de départ** se règle de **0 à 100 unités**. La zone augmente ensuite automatiquement avec la vitesse d’approche. À 0, la balle doit atteindre l’intérieur du personnage à faible vitesse. Le réglage reste facultatif : l’anticipation automatique est conservée par défaut.

Des ratés restent possibles à très haute vitesse et à courte distance d’un adversaire.

![Profil Blade Ball et distance minimale](.github/readme/blade-fr.png)

</details>

<details>
<summary>Vitesse de déplacement · bêta</summary>

Ajoutez un bonus de **0 à 200 studs/s** à la vitesse du jeu dans **Personnage**, ou directement sur le tableau de bord de Basketball Zero, puis cliquez sur **Appliquer**. Exemple : une base de 20 et un bonus de 30 donnent une vitesse de 50. À 0, aucun bonus n’est ajouté.

Le bonus est réappliqué si le jeu réinitialise la vitesse. **Arrêter et rétablir** ou **F12** restaure la vitesse de base. La compatibilité dépend du jeu et du personnage utilisé.

![Réglage de la vitesse de déplacement](.github/readme/local-fr.png)

Sur son tableau de bord, **Basketball Zero** dispose aussi d’un dribble personnalisé : activez-le, réglez son amplification de **×1 à ×4**, puis appliquez. ×1 conserve le geste normal ; le réglage peut ensuite être ajusté en direct. La distance obtenue dépend du déplacement et des obstacles.

</details>

<details>
<summary>Voir les raccourcis et les préférences</summary>

<br>

<table>
<tr><th>Raccourcis</th><th>Préférences</th></tr>
<tr>
<td width="50%"><img src=".github/readme/keys-fr.png" alt="Écran de personnalisation des raccourcis"></td>
<td width="50%"><img src=".github/readme/config-fr.png" alt="Préférences de langue et de fenêtre"></td>
</tr>
</table>

</details>

## Jeux

RIVALS, Arsenal, BLITZ FPS, Revolver Arena, Hypershot, One Tap, Pixel Arena, KILLSTREAK, Phantom Forces, One Shot, BloxStrike, BRM5, Basketball Zero et Blade Ball.

Les équipes suivent le profil et le mode de jeu. One Tap, Pixel Arena et One Shot sont en chacun pour soi. Dans RIVALS, les coéquipiers reconnus depuis le tableau restent mémorisés jusqu’au changement de serveur.

| Profil | À savoir |
| :--- | :--- |
| **Blade Ball · bêta** | Parry Adaptatif ou Manuel, macro indépendante, statut flottant et cercle de déclenchement. Des ratés restent possibles sur les échanges très rapides. |
| **Basketball Zero** | Bonus de vitesse et dribble personnalisé, avec amplification réglable de ×1 à ×4. |
| **BloxStrike** | Bomb Defusal : joueurs et bots, équipes automatiques. Cadres et suivi sur les adversaires visibles uniquement. |
| **BRM5** | PvP Sandbox : équipes automatiques avec les marqueurs d’alliés du jeu actifs. Les autres modes ne sont pas pris en charge. |
| **Universal · bêta** | Joueurs et équipes Roblox standard. La compatibilité varie selon le jeu ; bots et systèmes personnalisés non garantis. Préférez le profil dédié lorsqu’il existe. |

Sur Phantom Forces et BRM5, les noms de comptes et la liste blanche par compte ne sont pas disponibles.

## Bien démarrer

1. **[Téléchargez l’installateur Windows](https://github.com/Natt0001/PacExternal/releases/download/setup-1.0.0/PacExternal-Setup.exe).**
2. Lancez le fichier, puis ouvrez PacExternal depuis le raccourci créé sur votre Bureau.
3. Choisissez votre jeu et sa fenêtre, puis cliquez sur **Démarrer**.

Personnalisez ensuite l’affichage, l’assistance et les raccourcis selon vos préférences.

## Commandes

Les touches se personnalisent dans l’onglet **Raccourcis**. **F12** arrête immédiatement l’assistance et les effets locaux.

<details>
<summary>Raccourcis par défaut</summary>

| Commande | Raccourci |
| :--- | :--- |
| Afficher ou masquer l’ESP | **F6** |
| Activer ou désactiver les cadres | **F7** |
| Activer ou désactiver les traceurs | **F8** |
| Activer ou désactiver les cadres des têtes | **F9** |
| Scanner les coéquipiers RIVALS depuis le tableau | **F10** |
| Masquer ou réafficher l’application | **Ctrl + Maj + Inser** |
| Arrêter immédiatement l’assistance | **F12** |

</details>

## Aide rapide

<details>
<summary>Quand utiliser Universal bêta ?</summary>

Essayez **Universal · bêta** si votre jeu Roblox n'a pas de profil dédié. Ce mode reconnaît les personnages et équipes standard ; la compatibilité dépend du jeu. Si l'équipe n'est pas reconnue, l'assistance attend lorsque **Ignorer les coéquipiers** est actif. En chacun pour soi, vous pouvez désactiver ce filtre après vérification.

</details>

<details>
<summary>Comment mémoriser mes coéquipiers dans RIVALS ?</summary>

Activez **Ignorer les coéquipiers**, maintenez **Tab**, puis appuyez sur **F10**. Une fois le scan confirmé, les alliés restent mémorisés après les respawns et les arrivées ou départs de joueurs. Un changement de serveur réinitialise ce groupe ; la liste blanche reste enregistrée.

</details>

<details>
<summary>Comment mettre PacExternal à jour ?</summary>

Quittez complètement l’application, puis relancez-la. La mise à jour est recherchée au démarrage et vos réglages sont conservés. Si la fenêtre est réduite, utilisez **Quitter** depuis l’icône de notification.

</details>

<details>
<summary>Comment retrouver une fenêtre masquée ?</summary>

Utilisez **Ctrl + Maj + Inser**, ou cliquez sur l’icône PacExternal dans la zone de notification. Le raccourci peut être modifié dans **Raccourcis**.

</details>

<details>
<summary>Comment changer la langue ?</summary>

Ouvrez **Configurations → Langue**, choisissez français ou anglais, puis relancez PacExternal.

</details>

<br>

<div align="center">

**[Télécharger PacExternal](https://github.com/Natt0001/PacExternal/releases/download/setup-1.0.0/PacExternal-Setup.exe)** &nbsp; · &nbsp; [Notes de version](https://github.com/Natt0001/PacExternal/releases) &nbsp; · &nbsp; [Discord](https://discord.gg/3fU73mZpqg)

</div>
