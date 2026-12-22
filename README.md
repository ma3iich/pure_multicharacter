<details name="langue">
<summary><picture><img src="https://img.shields.io/badge/Langue-Fran%C3%A7ais-2ea44f?style=for-the-badge&labelColor=0D0D0D" alt="Français"></picture></summary>

<div align="center">

<sub>🧩 <b>Suite Pure</b> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure-target">Pure-Target</a> (menu clic droit) &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_inventory">Pure Inventory</a> (inventaire) &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_clothing">Pure Clothing</a> (vêtements) &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_appearance">Pure Appearance</a> (apparence) &nbsp;·&nbsp; <b>Pure Multicharacter</b> (personnages)</sub>

# Pure Multicharacter

**Le choix du personnage dans un studio de cinéma, la fiche du perso et la première arrivée en ville.**<br>
Remplace qb-multicharacter ou esx_multicharacter sans rien casser. QBCore, Qbox, ESX ou standalone.

[![FiveM](https://img.shields.io/badge/FiveM-resource-F26722?logo=fivem&logoColor=white)](https://fivem.net)
[![Lua](https://img.shields.io/badge/Lua-5.4-2C2D72?logo=lua&logoColor=white)](https://www.lua.org)
[![Framework](https://img.shields.io/badge/framework-standalone%20%7C%20QBCore%20%7C%20Qbox%20%7C%20ESX-6e7681)](#-installation)
[![Langues](https://img.shields.io/badge/langues-9-6e7681)](#-langues)
[![Licence](https://img.shields.io/badge/licence-payante%20%C2%B7%20escrow-c62a3c)](LICENSE)
[![YouTube](https://img.shields.io/badge/YouTube-Vid%C3%A9o-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ueXuH60kVcQ)
[![Discord](https://img.shields.io/badge/Discord-Aide-5865F2?logo=discord&logoColor=white)](https://discord.gg/pYBV2hbgXA)

**[🛒 Acheter sur Tebex](https://pure.tebex.store/package/7895822)** &nbsp;·&nbsp;
**[⬇️ Télécharger (Keymaster)](https://portal.cfx.re/assets/granted-assets)** &nbsp;·&nbsp;
**[📦 Installation](#-installation)** &nbsp;·&nbsp;
**[⚙️ Configuration](#%EF%B8%8F-configuration)** &nbsp;·&nbsp;
**[👮 Slots et admins](#-slots-admins-et-logout)** &nbsp;·&nbsp;
**[🔌 Exports](#-exports-et-événements)** &nbsp;·&nbsp;
**[❓ FAQ](#-faq)**

<a href="https://www.youtube.com/watch?v=ueXuH60kVcQ"><img src="https://i.ytimg.com/vi/ueXuH60kVcQ/maxresdefault.jpg" width="720" alt="Pure Multicharacter"></a>

<sub>Fait par <a href="https://github.com/ma3iich">ma3iich</a></sub>

</div>

---

## ✨ Fonctionnalités

<table>
  <tr>
    <td width="50%">🎬 <b>Studio de cinéma</b><br><sub>Les persos côte à côte devant un fond vert, éclairés par des projecteurs. Le perso survolé s'illumine, la caméra va vers celui qu'on choisit.</sub></td>
    <td width="50%">⚡ <b>Rapide</b><br><sub>Un clic sur n'importe quel perso, ou ◀ ▶ et les flèches du clavier. Une fiche compacte : nom, âge, nationalité, métier, argent.</sub></td>
  </tr>
  <tr>
    <td>📝 <b>Fiche propre</b><br><sub>Prénom, nom, date de naissance (âge minimum et maximum), sexe, et une nationalité à choisir dans une liste avec recherche (262 pays traduits dans chaque langue).</sub></td>
    <td>👮 <b>Slots et admins</b><br><sub>1 perso par joueur et pas de suppression par défaut. Les admins ont des slots illimités et peuvent supprimer. Tout se règle.</sub></td>
  </tr>
  <tr>
    <td>✈️ <b>Première arrivée</b><br><sub>Le nouveau perso se crée dans le studio avec Pure Appearance, puis arrive à Los Santos en avion (cinématique d'intro de GTA Online, avec SON perso au hublot, passable avec ESPACE), un écran « Bienvenue » avec le nom de ton serveur à l'atterrissage, puis il apparaît à l'aéroport (point réglable). Un perso qui a déjà joué revient où il était.</sub></td>
    <td>🚪 <b>/logout réglable</b><br><sub>Retour au choix du perso : admins seulement, tout le monde, ou des groupes (modos, animateurs…) avec une permission ACE.</sub></td>
  </tr>
  <tr>
    <td>🔒 <b>Seul pendant le choix</b><br><sub>Chaque joueur est dans son propre monde pendant le choix et la création : personne ne le voit.</sub></td>
    <td>🎨 <b>Entièrement réglable</b><br><sub>Taille du menu, côté de la fiche, logo, police, couleurs, et même le studio (lumières, fond, espacement). 9 langues.</sub></td>
  </tr>
  <tr>
    <td>🔥 <b>Scènes décorées</b><br><sub>Le studio, ou une scène de nuit sur la plage : paillote, feu de camp, persos assis ou debout. Crée tes propres scènes dans config.lua (objets, lumières, poses, caméra).</sub></td>
    <td>🛒 <b>Objets de départ</b><br><sub>Le nouveau perso achète ses premiers objets avec un budget (3 000 $ par défaut). Le serveur vérifie tout : prix, quantités, budget, un seul achat.</sub></td>
  </tr>
  <tr>
    <td>🚕 <b>Choix du lieu en taxi</b><br><sub>Assis à l'arrière d'un taxi, le joueur choisit sur une tablette : dernière position, Los Santos, Paleto, Sandy, aéroport… Lieux réglables.</sub></td>
    <td>✅ <b>Tout s'active ou se coupe</b><br><sub>Scène, avion, écran de bienvenue, passagers, magasin, taxi, dernière position : chaque option a son interrupteur.</sub></td>
  </tr>
  <tr>
    <td>🖼️ <b>Écran de chargement de GTA V</b><br><sub>Les 25 images du jeu (fond + perso détouré) qui glissent et pivotent comme dans GTA V, avec le logo du serveur en bas à gauche. Mets tes propres images si tu veux.</sub></td>
    <td>⌨️ <b>FAQ, règlement, touches, musique</b><br><sub>Menu à droite : FAQ, règlement, nouveautés et un clavier qui montre à quoi sert chaque touche (celles des autres scripts sont trouvées toutes seules). Lecteur de musique, astuces, liens Discord / boutique.</sub></td>
  </tr>
</table>

---

## 📋 Dépendances

| Ressource | Obligatoire | Remarques |
| --- | --- | --- |
| [oxmysql](https://github.com/overextended/oxmysql) | ✅ | |
| [ox_lib](https://github.com/overextended/ox_lib) | ✅ | |
| qb-core / qbx_core / es_extended | facultatif | sans framework : mode standalone |
| [pure_appearance](https://github.com/ma3iich/pure_appearance) | conseillé | création dans le studio et apparence de chaque perso ; illenium-appearance, qb-clothing ou (ESX) esx_skin + skinchanger marchent aussi |
| [pure_inventory](https://github.com/ma3iich/pure_inventory) ou ox_inventory | facultatif | donne les objets de départ |

Le studio utilise un fond vert du jeu ajouté en 2024 : le serveur doit tourner en **game build 3258 ou plus** (`sv_enforceGameBuild 3258` dans `server.cfg`).

---

## 📦 Installation

1. Après l'achat sur [Tebex](https://pure.tebex.store/package/7895822), télécharge `pure_multicharacter` dans ton [Keymaster](https://portal.cfx.re/assets/granted-assets) (portal.cfx.re > Granted Assets) et mets le dossier dans tes `resources`. Garde-le tel quel : le fichier `.fxap` est obligatoire (certains clients FTP l'oublient).
2. **Retire qb-multicharacter** (supprime le dossier ou son `ensure`). Pure Multicharacter prend sa place.
   **Qbox :** dans `qbx_core/config/client.lua`, mets `useExternalCharacters = true` (sinon le menu de Qbox s'ouvre à la place, et la console du serveur te le rappelle).
   **ESX :** retire le dossier `esx_multicharacter` (pas seulement son `ensure` : ESX regarde si le dossier existe). Pure Multicharacter se présente à ESX sous ce nom, donc ESX passe tout seul en mode multi-personnage (sinon la console du serveur te dit quoi changer). Les persos déjà créés par esx_multicharacter sont gardés. `esx_identity` peut rester ou partir : le formulaire du studio le remplace. Pour arrêter Pure Multicharacter sur ESX, supprime son dossier (comme pour esx_multicharacter, un simple `ensure` retiré laisse ESX attendre un choix de perso).
   **Retire aussi qb-loading** (ou ton écran de chargement, `loadscreen` sur Qbox, `esx_loadingscreen` sur ESX) : FiveM n'en garde qu'un. Pour garder le tien, supprime les 3 lignes `loadscreen` de `fxmanifest.lua`.
3. Dans `server.cfg` :
   ```cfg
   sv_enforceGameBuild 3258
   ensure oxmysql
   ensure ox_lib
   ensure qb-core              # ou qbx_core / es_extended, rien en standalone
   ensure pure_appearance      # conseillé
   ensure pure_multicharacter
   ```
4. Démarre le serveur. Avec qb-core ou Qbox, les persos restent dans la table `players`. Avec ESX, dans `users` (comme esx_multicharacter : `char1:licence`, `char2:licence`…). En standalone, la table `pure_characters` se crée toute seule.
5. Ouvre `config.lua` pour la langue, le look du menu, les slots et le point d'arrivée.

---

## ⚙️ Configuration

Tout est dans `config.lua`, avec une explication à côté de chaque réglage.

| Réglage | Rôle |
| --- | --- |
| `Config.Locale` | langue : `en`, `fr`, `es`, `de`, `it`, `pt`, `nl`, `pl`, `tr` |
| `Config.Framework` | `auto` (qbx_core, qb-core ou es_extended s'il tourne, sinon standalone) |
| `Config.Esx` | ESX : préfixe des persos (`char`), taille donnée aux nouveaux persos (180 cm), format de la date de naissance (`auto` = celui d'esx_identity) |
| `Config.Ui` | taille du menu (`scale`), côté de la fiche (`side`), `logo`, police (`font`), couleurs (`colors`) |
| `Config.LoadingScreen` | écran de chargement : `logo` (en bas à gauche), images (`screens` : `'gta'` = les 25 de GTA V, `'custom'` = les tiennes, trouvées toutes seules : un dossier par image dans `web/loading/custom/` (1, 2, 3…) avec `background.jpg` et/ou `character.png` détouré, puis redémarrer), ordre, durée, astuces (`tips`), `faq` / `rules` / `changelog` (écrits dans la config ou un lien https vers un .json, relu toutes les 10 min), touches (`keys` : trouvées toutes seules + les tiennes, clavier azerty / qwerty / qwertz), menu (`menu` : `'right'` = colonne à droite sous la musique, `'top'` = barre en haut à gauche), musique (`music`), liens (`links` : Discord, boutique, TikTok, YouTube, Instagram) |
| `Config.Slots` / `Config.AllowDelete` | persos par joueur, suppression autorisée ou non |
| `Config.AdminAce` / `Config.AdminSlots` / `Config.AdminCanDelete` | qui est admin, ses slots, sa suppression |
| `Config.MinAge` / `Config.MaxAge` | âge du perso |
| `Config.Nationalities` | `{}` = les 262 pays de la langue, ou ta propre liste |
| `Config.StarterItems` | objets donnés à un nouveau perso (`{}` = ceux du framework, sans ce que vend le magasin de départ, ex. le téléphone) |
| `Config.LogoutCommand` / `Config.LogoutAllowed` | commande de retour au choix du perso, et qui peut l'utiliser |
| `Config.Spawn` | arrivée d'un nouveau perso (aéroport par défaut) |
| `Config.SpawnLastPosition` | un perso qui a déjà joué revient où il était |
| `Config.Instance` | chaque joueur seul dans son monde pendant le choix |
| `Config.Arrival` | arrivée en avion d'un nouveau perso : activée, passable, musique, passagers, heure / météo pendant la scène, écran de bienvenue (nom du serveur, texte, moment) |
| `Config.Selection` / `Config.Scenes` | scène du choix des persos (`studio`, `beach`, `random`…) et tes propres scènes : objets, lumières, poses, caméra, heure, météo |
| `Config.Creation` | où le nouveau perso fait son apparence : le studio éclairé, la scène du choix, ou n'importe quel lieu (ex. un magasin de vêtements) |
| `Config.StartingShop` | magasin des objets de départ (sur fond noir) : activé, budget, objets (prix, maximum), argent restant rendu ou non |
| `Config.SpawnSelector` | choix du lieu dans le taxi : activé, `show` = à chaque connexion (`'always'`) ou seulement à la création du perso (`'creation'`, ensuite il revient à sa dernière position), carte « dernière position », taxi, lieux |
| `Config.SkyCamera` | caméra qui descend du ciel jusqu'au perso (la transition de GTA V) quand le taxi n'est pas affiché : activée, aussi pour un nouveau perso ou non (`newCharacters`) |
| `Config.Studio` | réglages avancés du studio : lumières, fond, rideaux, espacement des persos |
| `Config.CheckUpdates` | contrôle des mises à jour : une ligne dans la console quand une nouvelle version sort (à retélécharger dans ton Keymaster) |

---

## 👮 Slots, admins et /logout

- **Admin** = joueur qui a la permission ACE de `Config.AdminAce` (`command` par défaut, donc `group.admin`).
- **Slots :** `Config.Slots` pour les joueurs, `Config.AdminSlots` pour les admins (affiché « illimité »).
- **Suppression :** `Config.AllowDelete` pour les joueurs, `Config.AdminCanDelete` pour les admins, toujours avec une confirmation.
- **/logout** (`Config.LogoutAllowed`) :
  - `'admin'` : admins seulement (par défaut) ;
  - `'everyone'` : tout le monde ;
  - une liste de permissions, par exemple `{ 'logout' }`, puis dans `server.cfg` :
    ```cfg
    add_ace group.mod logout allow
    add_ace group.animator logout allow
    ```

---

## 🌍 Langues

Anglais, français, espagnol, allemand, italien, portugais, néerlandais, polonais et turc, dans `locales/`, avec la liste des pays dans chaque langue.
Pour ajouter la tienne : copie `locales/en.json` en `locales/xx.json`, traduis, puis `Config.Locale = 'xx'`. Un texte manquant s'affiche en anglais.

---

## 🔌 Exports et événements

| Côté | Export / événement | Rôle |
| --- | --- | --- |
| serveur | `exports.pure_multicharacter:GetCharacter(source)` | le perso joué : `{ id, firstname, lastname, birthdate, gender, nationality }` ou `nil` |
| serveur | `exports.pure_multicharacter:GetCharacterId(source)` | seulement son `id` (le `citizenid` avec qb-core / Qbox, le numéro de place avec ESX) |
| serveur | `exports.pure_multicharacter:Logout(source)` | renvoie le joueur au choix du perso |
| client | `exports.pure_multicharacter:GetCharacter()` | le perso joué, même forme |
| client | événement `pure_multicharacter:client:loaded` (perso, nouveau) | le joueur est en jeu avec ce perso |
| serveur | événement `pure_multicharacter:server:loaded` (source, perso) | standalone : un perso vient d'être choisi |
| serveur | state bag `Player(source).state.pmc` | standalone : le perso joué, lisible partout (protégé : si un joueur le change, le serveur remet le vrai) |

Repris de qb-multicharacter : l'événement `qb-multicharacter:client:chooseChar` ouvre le choix du perso.

---

## ❓ FAQ

<details><summary><b>Écran noir quelques secondes à la connexion</b></summary>
C'est normal : le studio se charge sous l'aéroport avant d'apparaître.
</details>

<details><summary><b>Garder mon écran de chargement</b></summary>
Supprime les 3 lignes qui commencent par <code>loadscreen</code> dans <code>fxmanifest.lua</code>.
</details>

<details><summary><b>Mettre mes images dans l'écran de chargement</b></summary>
1. Dans <code>web/loading/custom/</code>, crée un dossier par image : <code>1</code>, <code>2</code>, <code>3</code>…<br>
2. Mets dedans <code>background.jpg</code> (n'importe quelle image : un lieu, une capture de ton serveur) et/ou <code>character.png</code> (un perso détouré, PNG à fond transparent). Un perso seul se pose sur un fond de GTA V. <code>character-left.png</code> ou <code>character-center.png</code> = le côté du perso (à droite sinon).<br>
3. Redémarre le serveur. Rien à écrire dans la config. Seulement tes images : <code>screens = { 'custom' }</code>.<br>
Logo : <code>logo.png</code> dans ce dossier et <code>logo = 'logo.png'</code>. Musique : <code>music.tracks</code>.
</details>

<details><summary><b>Le studio n'a pas de fond vert</b></summary>
Le serveur n'est pas en game build 3258 ou plus : ajoute <code>sv_enforceGameBuild 3258</code> dans <code>server.cfg</code>.
</details>

<details><summary><b>Changer l'arrivée des nouveaux persos</b></summary>
Mets tes coordonnées (x, y, z, direction) dans <code>Config.Spawn</code>.
</details>

<details><summary><b>Et qb-spawn / qb-apartments ?</b></summary>
Ils ne sont pas utilisés : un nouveau perso arrive à <code>Config.Spawn</code>, un perso qui a déjà joué revient où il était.
</details>

<details><summary><b>Qbox ou ESX ?</b></summary>
Qbox : oui, détecté tout seul (persos dans la table <code>players</code>, objets de départ de <code>qbx_core/config/shared.lua</code>). Mets juste <code>useExternalCharacters = true</code> dans <code>qbx_core/config/client.lua</code>.<br>
ESX : oui (ESX Legacy), détecté tout seul : persos dans <code>users</code> au format d'esx_multicharacter (les siens sont gardés), nationalité rangée dans <code>metadata</code>. Retire juste le dossier <code>esx_multicharacter</code>. L'apparence marche avec pure_appearance, illenium-appearance ou esx_skin + skinchanger.
</details>

<details><summary><b>Où signaler un bug ?</b></summary>
Viens sur le <a href="https://discord.gg/pYBV2hbgXA">Discord</a> et ouvre un ticket, avec la console du serveur et la console F8.
</details>

---

## 📜 Licence

Pure Multicharacter est un script **payant** ([LICENSE](LICENSE)), vendu sur [Tebex](https://pure.tebex.store/package/7895822) et livré par l'escrow de Cfx.re (ton Keymaster). Un achat = le droit de l'utiliser sur les serveurs de ton compte Cfx.re et de modifier ce qui reste ouvert (`config.lua`, `locales/`, tes images). Interdit : le partager, le revendre ou le republier, modifié ou non. Copyright © 2026 ma3iich. La police Poppins est sous licence SIL OFL 1.1 (`web/fonts/OFL.txt`).

</details>

<details name="langue" open>
<summary><picture><img src="https://img.shields.io/badge/Language-English-2ea44f?style=for-the-badge&labelColor=0D0D0D" alt="English"></picture></summary>

<div align="center">

<sub>🧩 <b>Pure suite</b> &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure-target">Pure-Target</a> (right-click menu) &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_inventory">Pure Inventory</a> (inventory) &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_clothing">Pure Clothing</a> (clothing) &nbsp;·&nbsp; <a href="https://github.com/ma3iich/pure_appearance">Pure Appearance</a> (appearance) &nbsp;·&nbsp; <b>Pure Multicharacter</b> (characters)</sub>

# Pure Multicharacter

**Character selection in a film studio, the character form and the first arrival in town.**<br>
Replaces qb-multicharacter or esx_multicharacter without breaking anything. QBCore, Qbox, ESX or standalone.

[![FiveM](https://img.shields.io/badge/FiveM-resource-F26722?logo=fivem&logoColor=white)](https://fivem.net)
[![Lua](https://img.shields.io/badge/Lua-5.4-2C2D72?logo=lua&logoColor=white)](https://www.lua.org)
[![Framework](https://img.shields.io/badge/framework-standalone%20%7C%20QBCore%20%7C%20Qbox%20%7C%20ESX-6e7681)](#-installation-1)
[![Languages](https://img.shields.io/badge/languages-9-6e7681)](#-languages)
[![License](https://img.shields.io/badge/license-paid%20%C2%B7%20escrow-c62a3c)](LICENSE)
[![YouTube](https://img.shields.io/badge/YouTube-Video-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ueXuH60kVcQ)
[![Discord](https://img.shields.io/badge/Discord-Help-5865F2?logo=discord&logoColor=white)](https://discord.gg/pYBV2hbgXA)

**[🛒 Buy on Tebex](https://pure.tebex.store/package/7895822)** &nbsp;·&nbsp;
**[⬇️ Download (Keymaster)](https://portal.cfx.re/assets/granted-assets)** &nbsp;·&nbsp;
**[📦 Installation](#-installation-1)** &nbsp;·&nbsp;
**[⚙️ Configuration](#%EF%B8%8F-configuration-1)** &nbsp;·&nbsp;
**[👮 Slots and admins](#-slots-admins-and-logout)** &nbsp;·&nbsp;
**[🔌 Exports](#-exports-and-events)** &nbsp;·&nbsp;
**[❓ FAQ](#-faq-1)**

<a href="https://www.youtube.com/watch?v=ueXuH60kVcQ"><img src="https://i.ytimg.com/vi/ueXuH60kVcQ/maxresdefault.jpg" width="720" alt="Pure Multicharacter"></a>

<sub>Made by <a href="https://github.com/ma3iich">ma3iich</a></sub>

</div>

---

## ✨ Features

<table>
  <tr>
    <td width="50%">🎬 <b>Film studio</b><br><sub>Characters side by side in front of a green screen, lit by studio lights. The hovered character lights up, the camera moves to the one you pick.</sub></td>
    <td width="50%">⚡ <b>Fast</b><br><sub>One click on any character, or ◀ ▶ and the keyboard arrows. A compact sheet: name, age, nationality, job, money.</sub></td>
  </tr>
  <tr>
    <td>📝 <b>Clean form</b><br><sub>First name, last name, birth date (minimum and maximum age), sex, and a nationality picked from a searchable list (262 countries translated in every language).</sub></td>
    <td>👮 <b>Slots and admins</b><br><sub>1 character per player and no delete by default. Admins get unlimited slots and can delete. Everything is configurable.</sub></td>
  </tr>
  <tr>
    <td>✈️ <b>First arrival</b><br><sub>The new character is created in the studio with Pure Appearance, then flies into Los Santos (GTA Online intro cutscene, with THEIR character at the window, skippable with SPACE), a « Welcome » screen with your server's name at the landing, then appears at the airport (configurable). A character that already played comes back where they left.</sub></td>
    <td>🚪 <b>Configurable /logout</b><br><sub>Back to the character selection: admins only, everyone, or groups (moderators, animators…) with an ACE permission.</sub></td>
  </tr>
  <tr>
    <td>🔒 <b>Alone during the selection</b><br><sub>Each player is in their own world during the selection and the creation: nobody sees them.</sub></td>
    <td>🎨 <b>Fully configurable</b><br><sub>Menu size, sheet side, logo, font, colors, and even the studio (lights, background, spacing). 9 languages.</sub></td>
  </tr>
  <tr>
    <td>🔥 <b>Decorated scenes</b><br><sub>The studio, or a night scene on the beach: beach hut, campfire, characters sitting or standing. Make your own scenes in config.lua (props, lights, poses, camera).</sub></td>
    <td>🛒 <b>Starting items</b><br><sub>A new character buys their first items with a budget ($3,000 by default). The server checks everything: prices, amounts, budget, one purchase only.</sub></td>
  </tr>
  <tr>
    <td>🚕 <b>Spawn selector in a taxi</b><br><sub>Sitting in the back of a taxi, the player picks on a tablet: last location, Los Santos, Paleto, Sandy, airport… Configurable locations.</sub></td>
    <td>✅ <b>Everything can be turned off</b><br><sub>Scene, plane, welcome screen, passengers, shop, taxi, last location: every option has its own switch.</sub></td>
  </tr>
  <tr>
    <td>🖼️ <b>GTA V loading screen</b><br><sub>The 25 pictures of the game (background + cut-out character) that slide and turn like in GTA V, with the server logo at the bottom left. Use your own pictures if you want.</sub></td>
    <td>⌨️ <b>FAQ, rules, keys, music</b><br><sub>Menu at the right: FAQ, rules, changelog and a keyboard that shows what each key does (the keys of your other scripts are found by themselves). Music player, tips, Discord / store links.</sub></td>
  </tr>
</table>

---

## 📋 Dependencies

| Resource | Required | Notes |
| --- | --- | --- |
| [oxmysql](https://github.com/overextended/oxmysql) | ✅ | |
| [ox_lib](https://github.com/overextended/ox_lib) | ✅ | |
| qb-core / qbx_core / es_extended | optional | without a framework: standalone mode |
| [pure_appearance](https://github.com/ma3iich/pure_appearance) | recommended | creation in the studio and one appearance per character; illenium-appearance, qb-clothing or (ESX) esx_skin + skinchanger also work |
| [pure_inventory](https://github.com/ma3iich/pure_inventory) or ox_inventory | optional | gives the starter items |

The studio uses a green screen added to the game in 2024: the server must run **game build 3258 or newer** (`sv_enforceGameBuild 3258` in `server.cfg`).

---

## 📦 Installation

1. After buying it on [Tebex](https://pure.tebex.store/package/7895822), download `pure_multicharacter` from your [Keymaster](https://portal.cfx.re/assets/granted-assets) (portal.cfx.re > Granted Assets) and put the folder in your `resources`. Keep it as it is: the `.fxap` file is required (some FTP clients skip it).
2. **Remove qb-multicharacter** (delete the folder or its `ensure`). Pure Multicharacter takes its place.
   **Qbox:** in `qbx_core/config/client.lua`, set `useExternalCharacters = true` (otherwise the Qbox menu opens instead, and the server console reminds you).
   **ESX:** remove the `esx_multicharacter` folder (not only its `ensure`: ESX checks whether the folder exists). Pure Multicharacter introduces itself to ESX under that name, so ESX switches to multicharacter mode by itself (otherwise the server console tells you what to change). Characters already made with esx_multicharacter are kept. `esx_identity` can stay or go: the studio form replaces it. To stop using Pure Multicharacter on ESX, delete its folder (like esx_multicharacter, only removing the `ensure` leaves ESX waiting for a character choice).
   **Remove qb-loading too** (or your loading screen, `loadscreen` on Qbox, `esx_loadingscreen` on ESX): FiveM keeps only one. To keep yours, delete the 3 `loadscreen` lines of `fxmanifest.lua`.
3. In `server.cfg`:
   ```cfg
   sv_enforceGameBuild 3258
   ensure oxmysql
   ensure ox_lib
   ensure qb-core              # or qbx_core / es_extended, nothing in standalone
   ensure pure_appearance      # recommended
   ensure pure_multicharacter
   ```
4. Start the server. With qb-core or Qbox, characters stay in the `players` table. With ESX, in `users` (like esx_multicharacter: `char1:license`, `char2:license`…). In standalone, the `pure_characters` table is created by itself.
5. Open `config.lua` for the language, the look of the menu, the slots and the arrival point.

---

## ⚙️ Configuration

Everything is in `config.lua`, with an explanation next to each setting.

| Setting | What it does |
| --- | --- |
| `Config.Locale` | language: `en`, `fr`, `es`, `de`, `it`, `pt`, `nl`, `pl`, `tr` |
| `Config.Framework` | `auto` (qbx_core, qb-core or es_extended when it runs, otherwise standalone) |
| `Config.Esx` | ESX: character prefix (`char`), height given to new characters (180 cm), date of birth format (`auto` = the one of esx_identity) |
| `Config.Ui` | menu size (`scale`), sheet side (`side`), `logo`, `font`, `colors` |
| `Config.LoadingScreen` | loading screen: `logo` (bottom left), pictures (`screens`: `'gta'` = the 25 of GTA V, `'custom'` = yours, found by themselves: one folder per picture in `web/loading/custom/` (1, 2, 3…) with `background.jpg` and/or a cut-out `character.png`, then restart), order, time, tips (`tips`), `faq` / `rules` / `changelog` (written in the config or an https link to a .json, read again every 10 min), keys (`keys`: found by themselves + yours, azerty / qwerty / qwertz keyboard), menu (`menu`: `'right'` = column at the right under the music, `'top'` = bar at the top left), music (`music`), links (`links`: Discord, store, TikTok, YouTube, Instagram) |
| `Config.Slots` / `Config.AllowDelete` | characters per player, delete allowed or not |
| `Config.AdminAce` / `Config.AdminSlots` / `Config.AdminCanDelete` | who is admin, their slots, their delete |
| `Config.MinAge` / `Config.MaxAge` | age of the character |
| `Config.Nationalities` | `{}` = the 262 countries of the language, or your own list |
| `Config.StarterItems` | items given to a new character (`{}` = the framework ones, without what the starting shop sells, ex. the phone) |
| `Config.LogoutCommand` / `Config.LogoutAllowed` | command back to the character selection, and who can use it |
| `Config.Spawn` | arrival of a new character (airport by default) |
| `Config.SpawnLastPosition` | a character that already played comes back where they left |
| `Config.Instance` | each player alone in their world during the selection |
| `Config.Arrival` | arrival by plane of a new character: on / off, skippable, music, passengers, hour / weather during the scene, welcome screen (server name, text, timing) |
| `Config.Selection` / `Config.Scenes` | scene of the character selection (`studio`, `beach`, `random`…) and your own scenes: props, lights, poses, camera, hour, weather |
| `Config.Creation` | where a new character makes their appearance: the lit studio, the selection scene, or any place (ex. a clothing shop) |
| `Config.StartingShop` | starting items shop (on a black screen): on / off, budget, items (price, maximum), money left given back or not |
| `Config.SpawnSelector` | spawn selector in the taxi: on / off, `show` = every time a character is played (`'always'`) or only after the creation (`'creation'`, then back at the last location), « last location » card, taxi, locations |
| `Config.SkyCamera` | camera that comes down from the sky to the character (the GTA V switch) when the taxi is not shown: on / off, also for a new character or not (`newCharacters`) |
| `Config.Studio` | advanced studio settings: lights, background, curtains, spacing of the characters |
| `Config.CheckUpdates` | update check: one line in the console when a new version is out (download it again from your Keymaster) |

---

## 👮 Slots, admins and /logout

- **Admin** = player with the ACE permission of `Config.AdminAce` (`command` by default, so `group.admin`).
- **Slots:** `Config.Slots` for players, `Config.AdminSlots` for admins (shown as "unlimited").
- **Delete:** `Config.AllowDelete` for players, `Config.AdminCanDelete` for admins, always with a confirmation.
- **/logout** (`Config.LogoutAllowed`):
  - `'admin'`: admins only (default);
  - `'everyone'`: all players;
  - a list of permissions, for example `{ 'logout' }`, then in `server.cfg`:
    ```cfg
    add_ace group.mod logout allow
    add_ace group.animator logout allow
    ```

---

## 🌍 Languages

English, French, Spanish, German, Italian, Portuguese, Dutch, Polish and Turkish, in `locales/`, with the list of countries in each language.
To add yours: copy `locales/en.json` to `locales/xx.json`, translate it, then `Config.Locale = 'xx'`. A missing text is shown in English.

---

## 🔌 Exports and events

| Side | Export / event | What it does |
| --- | --- | --- |
| server | `exports.pure_multicharacter:GetCharacter(source)` | the played character: `{ id, firstname, lastname, birthdate, gender, nationality }` or `nil` |
| server | `exports.pure_multicharacter:GetCharacterId(source)` | only its `id` (the `citizenid` with qb-core / Qbox, the slot number with ESX) |
| server | `exports.pure_multicharacter:Logout(source)` | sends the player back to the character selection |
| client | `exports.pure_multicharacter:GetCharacter()` | the played character, same shape |
| client | event `pure_multicharacter:client:loaded` (character, isNew) | the player is in game with this character |
| server | event `pure_multicharacter:server:loaded` (source, character) | standalone: a character was just picked |
| server | state bag `Player(source).state.pmc` | standalone: the played character, readable anywhere (protected: if a player changes it, the server puts the real one back) |

Kept from qb-multicharacter: the event `qb-multicharacter:client:chooseChar` opens the character selection.

---

## ❓ FAQ

<details><summary><b>Black screen for a few seconds when joining</b></summary>
That's normal: the studio loads under the airport before it shows up.
</details>

<details><summary><b>Keep my loading screen</b></summary>
Delete the 3 lines that start with <code>loadscreen</code> in <code>fxmanifest.lua</code>.
</details>

<details><summary><b>Put my pictures in the loading screen</b></summary>
1. In <code>web/loading/custom/</code>, make a folder per picture: <code>1</code>, <code>2</code>, <code>3</code>…<br>
2. Put in it <code>background.jpg</code> (any picture: a place, a screenshot of your server) and/or <code>character.png</code> (a cut-out character, PNG with a transparent background). A character alone stands on a background of GTA V. <code>character-left.png</code> or <code>character-center.png</code> = its side (right otherwise).<br>
3. Restart the server. Nothing to write in the config. Only your pictures: <code>screens = { 'custom' }</code>.<br>
Logo: <code>logo.png</code> in this folder and <code>logo = 'logo.png'</code>. Music: <code>music.tracks</code>.
</details>

<details><summary><b>The studio has no green screen</b></summary>
The server is not on game build 3258 or newer: add <code>sv_enforceGameBuild 3258</code> to <code>server.cfg</code>.
</details>

<details><summary><b>Change where new characters arrive</b></summary>
Put your coordinates (x, y, z, heading) in <code>Config.Spawn</code>.
</details>

<details><summary><b>What about qb-spawn / qb-apartments?</b></summary>
They are not used: a new character arrives at <code>Config.Spawn</code>, a character that already played comes back where they left.
</details>

<details><summary><b>Qbox or ESX?</b></summary>
Qbox: yes, found by itself (characters in the <code>players</code> table, starter items of <code>qbx_core/config/shared.lua</code>). Just set <code>useExternalCharacters = true</code> in <code>qbx_core/config/client.lua</code>.<br>
ESX: yes (ESX Legacy), found by itself: characters in <code>users</code> in the esx_multicharacter format (its characters are kept), nationality saved in <code>metadata</code>. Just remove the <code>esx_multicharacter</code> folder. Appearance works with pure_appearance, illenium-appearance or esx_skin + skinchanger.
</details>

<details><summary><b>Where do I report a bug?</b></summary>
Join the <a href="https://discord.gg/pYBV2hbgXA">Discord</a> and open a ticket, with the server console and the F8 console.
</details>

---

## 📜 License

Pure Multicharacter is a **paid** script ([LICENSE](LICENSE)), sold on [Tebex](https://pure.tebex.store/package/7895822) and delivered by the Cfx.re escrow (your Keymaster). One purchase = the right to run it on the servers of your Cfx.re account and to change what stays open (`config.lua`, `locales/`, your pictures). Not allowed: sharing, reselling or republishing it, modified or not. Copyright © 2026 ma3iich. The Poppins font is under the SIL OFL 1.1 license (`web/fonts/OFL.txt`).

</details>
