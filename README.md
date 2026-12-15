# NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS — Hybrid GGPO Rollback + Netcode v3.0

Amélioration complète du mode en ligne pour **NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS** (PC / Steam) combinant **GGPO Rollback hybride**, **Audio Rollback**, **Lockstep v3.0**, **HUD télémétrie en combat**, **Live Chat en direct** et **correctifs complets de stabilité**.

> [!IMPORTANT]
> **Version du jeu requise : `NSUNSC.exe` v1.71 (Steam Windows x64).**  
> Aucun fichier d'origine du jeu n'est modifié sur le disque : tout fonctionne en mémoire via le proxy `d3dcompiler_47.dll`.  
> Rendez-vous sur la page **[Releases](https://github.com/Dali999999999/Storm-Connections-Online-Crash-Fix-Netcode-Overhaul/releases)** pour télécharger l'archive prête à l'emploi.

---

## Sommaire

- [Téléchargement](#téléchargement)
- [Nouveautés et différences par rapport à la v2.10](#nouveautés-et-différences-par-rapport-à-la-v210)
- [Installation et mise à jour depuis la v2.10](#installation-et-mise-à-jour-depuis-la-v210)
- [Fonctionnement hybride et compatibilité en ligne](#fonctionnement-hybride-et-compatibilité-en-ligne)
- [Guide du HUD en combat](#guide-du-hud-en-combat)
- [Guide du Live Chat (touche T)](#guide-du-live-chat-touche-t)
- [Guide complet de configuration (netcode_config.ini)](#guide-complet-de-configuration-netcode_configini)
- [Préréglages recommandés](#préréglages-recommandés)
- [Vérification SHA-256, dépannage et désinstallation](#vérification-sha-256-dépannage-et-désinstallation)
- [Licence et attribution](#licence-et-attribution)

---

## Téléchargement

1. Ouvrez **[Releases → Latest](https://github.com/Dali999999999/Storm-Connections-Online-Crash-Fix-Netcode-Overhaul/releases/latest)**.
2. Téléchargez **`StormConnections_HybridRollback_v3.0.zip`** (et `SHA256SUMS.txt` si vous souhaitez contrôler les empreintes).

---

## Nouveautés et différences par rapport à la v2.10

La **v3.0** est une refonte majeure qui ajoute le **vrai Rollback Netcode (GGPO + Audio)** au-dessus de tout ce qui existait déjà en v2.10, tout en restant rétrocompatible avec les joueurs en **Lockstep** :

| Fonctionnalité | v2.10 | v3.0 (Hybrid Rollback + Netcode) |
| :--- | :--- | :--- |
| **Type de netcode** | Lockstep uniquement (attente mutuelle à chaque frame) | **GGPO Rollback hybride (1–7 frames)** entre joueurs v3.0 + repli transparent vers **Lockstep v3.0** face aux joueurs sans mod / versions antérieures |
| **Audio Rollback** | ❌ Non | ✅ **Audio Rollback CRIWARE ADX2** : évite les sons doublés ou fantômes lors des rollbacks |
| **Délai dynamique en match** | ❌ Fixe pour tout le combat | ✅ **`RollbackDynamicDelay = 1`** : augmente le délai en cas de pic de ping puis redescend automatiquement au calme |
| **Lobbies avec spectateurs** | Lockstep uniquement | ✅ **Compatible Rollback** pour les 2 combattants grâce au streaming de frames confirmées aux spectateurs |
| **HUD télémétrie en combat** | ❌ Aucun | ✅ **HUD D3D11 en temps réel** avec 2 styles : **`Modern`** (carte compacte) ou **`Classic`** (barre fine pleine largeur) |
| **Live Chat libre** | Basique | ✅ **Interface Modern Glass (`French` / `English`)**, saisie AZERTY / accents / `Ctrl+V`, **14 émojis couleur** (`Alt+1`..`Alt+9`, shortcodes ou clic), messages natifs + toasts en combat |
| **Stabilité lobby 30 / 60 FPS** | ❌ Bug d'annonce 30 FPS possible | ✅ Empêche les fausses annonces/bascules 30 FPS en lobby, corrige la cadence fenêtrée à 30 Hz et bascule proprement en Lockstep v3 en cas de vrai désaccord 30/60 FPS |
| **Cadence & anti-gigue avancé** | Pacer 60 Hz de base | ✅ Pacer 60,000 Hz haute précision sans dérive, DXGI `MaxFrameLatency = 1`, MMCSS *Games*, Wi-Fi Gaming Anti-Lag, Fast-NACK, redondance UDP 3 frames |
| **Correctifs de crashs en ligne** | SteamFriends, Lobby, NetFes, TaskMgr, VFX, SpSkill | ✅ Tout ce qui était en v2.10 **+** protection complète du module **QoS** et garde **TaskManager::UpdateRange** |

---

## Installation et mise à jour depuis la v2.10

1. **Fermez complètement** *NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS*.
2. Ouvrez **`StormConnections_HybridRollback_v3.0.zip`**.
3. Copiez **`d3dcompiler_47.dll`** et **`netcode_config.ini`** dans le dossier d'installation du jeu, à côté de `NSUNSC.exe` :
   ```text
   ...\SteamLibrary\steamapps\common\NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS\
   ```
   *(Si vous venez de la v2.10 ou d'une version antérieure, **remplacez les deux fichiers** : `netcode_config.ini` contient les nouvelles sections `[Rollback]` et `[LiveChat]`.)*
4. Lancez le jeu normalement via Steam.

### Vérifier que le mod est actif
- Dès le premier combat en ligne, le HUD apparaît dans le coin supérieur droit (`RollbackShowHud = 1`).
- Un fichier journal **`storm_netcode.log`** est créé à côté de `NSUNSC.exe` (`EnableFileLog = 1`) avec l'état de chargement de la v3.0 et vos statistiques de match.

---

## Fonctionnement hybride et compatibilité en ligne

| Situation en match | Mode activé automatiquement | Ce que cela change pour vous |
| :--- | :--- | :--- |
| **Vous (v3.0) vs Adversaire (v3.0)** en 1v1 (avec ou sans spectateurs) | **GGPO Rollback** (`RB AUTO` / `ROLLBACK` / `RB + SPEC`) | Rollback jusqu'à `7` frames, délai très bas (`1..7f` adaptatif ou manuel), zéro gel sur les micro-pertes et audio synchronisé |
| **Vous (v3.0) vs Adversaire sans mod** (ou ancienne version `v2.x`) | **Lockstep v3.0** (`LOCKSTEP`) | Bascule automatique sans aucune surcharge rollback. Vos correctifs de crash, le rendu DX11, le Wi-Fi Anti-Lag, la redondance UDP et le délai optimisé (si vous êtes hôte) restent actifs |
| **Vous êtes spectateur** | **Lockstep Spectateur** (`LS + SPEC`) | Compatible avec les combats GGPO Rollback comme avec les combats Lockstep |
| **Match avec `RollbackPolicy = Auto` à ping très bas & stable** | **Lockstep v3.0** | En dessous des seuils `RollbackAutoRttMs` et `RollbackAutoJitterMs`, privilégie Lockstep sans rollback |
| **Désaccord moteur réel 30 FPS vs 60 FPS** | **Lockstep v3.0** | Bascule préventive avant le combat pour éviter toute désynchronisation Frame 0 |

---

## Guide du HUD en combat

Le HUD s'affiche automatiquement pendant les combats en ligne (`RollbackShowHud = 1`).  
Vous pouvez choisir son apparence dans `[Rollback]` via **`RollbackHudStyle`** :

- **`Modern`** *(par défaut)* : carte compacte sur 2 lignes en haut à droite. Idéal en 1080p, 1440p et 4K.
- **`Classic`** : barre horizontale fine et très lisible sur une seule ligne le long du bord supérieur. Recommandé sur les petites résolutions ou les écrans étroits.

### Légende des badges et indicateurs

| Élément affiché | Signification |
| :--- | :--- |
| **`RB AUTO`** *(vert)* | Rollback GGPO actif avec ajustement dynamique du délai (`RollbackDynamicDelay = 1`) |
| **`ROLLBACK`** *(vert)* | Rollback GGPO actif avec délai fixe pour le match (`RollbackDynamicDelay = 0` ou `RollbackInputDelay >= 0`) |
| **`RB + SPEC`** *(vert)* | Rollback GGPO actif en présence de spectateurs dans le lobby |
| **`SYNC`** *(jaune)* | Synchronisation initiale GGPO au tout début du combat (quelques dixièmes de seconde) |
| **`LOCKSTEP`** *(bleu)* | Mode Lockstep v3.0 actif (adversaire sans mod, `RollbackPolicy = Off`, ou `Auto` sous seuil) |
| **`LS + SPEC`** *(violet)* | Vous regardez le combat en tant que spectateur |
| **`DESYNC!`** *(rouge)* | Alerte en cas de divergence détectée sur le checksum du jeu |
| **`DIRECT` / `RELAY` / `N/A`** | Type de connexion Steam P2P (`DIRECT` = pair-à-pair direct ; `RELAY` = via relais Steam SDR) |
| **`LIVE` / `WAIT`** | État temps réel du flux réseau |
| **`RTT` / `BASE`** | Ping courant mesuré en ms (`BASE` si la mesure est encore basée sur le ping initial) |
| **`DELAY`** | Délai d'entrée actif en frames (`XF`, ex. `2F`, `4F`) |
| **`ADV`** | Avance/retard d'horloge relatif par rapport à l'adversaire (en frames) |
| **`JITTER`** | Gigue réseau (variation du ping en ms) |
| **`LOSS`** | Pourcentage estimé de paquets perdus |
| **`ROLLBACK`** | Profondeur du dernier rollback courant (ex. `0F`..`7F`) + barres de qualité réseau (1 à 5 barres) |

---

## Guide du Live Chat (touche T)

Le Live Chat vous permet d'écrire librement à tout moment en **Match Personnalisé**, **Classé** et **Amical** (clavier AZERTY complet, accents, copier-coller `Ctrl+V`).  
Les messages sont transmis sur le canal Steam P2P `42` : les joueurs non moddés ne subissent aucune gêne ni crash.

### Options dans `[LiveChat]`
- **`EnableLiveChat`** (`1` = activé, `0` = désactivé)
- **`LiveChatKey`** : touche pour ouvrir/fermer la barre de saisie (`T` par défaut ; exemples : `T`, `Y`, `U`, `F8`, `TAB`, `INSERT`, ou code virtuel hexadécimal comme `0x54`)
- **`LiveChatLanguage`** : langue de l'interface du Live Chat :
  - **`French`** *(par défaut)*
  - **`English`**

### Émojis rapides et raccourcis (`14` émojis couleur)
Lorsque la barre de chat est ouverte, vous pouvez cliquer sur un émoji, utiliser **`Alt+1` à `Alt+9`**, ou taper son shortcode :

| Raccourci | Émoji | Shortcodes acceptés |
| :---: | :---: | :--- |
| **`Alt+1`** | 😂 | `:lol:`, `:haha:` |
| **`Alt+2`** | 😭 | `:cry:`, `:sad:` |
| **`Alt+3`** | 🔥 | `:fire:`, `:lit:` |
| **`Alt+4`** | 💀 | `:skull:`, `:dead:` |
| **`Alt+5`** | 👍 | `:gg:`, `:ok:` |
| **`Alt+6`** | 👎 | `:no:`, `:rip:` |
| **`Alt+7`** | ❤️ | `:heart:`, `:love:` |
| **`Alt+8`** | 😡 | `:mad:`, `:angry:` |
| **`Alt+9`** | 😱 | `:omg:`, `:shock:` |
| *Clic / texte* | 👏 | `:clap:`, `:wp:` |
| *Clic / texte* | 🤝 | `:shake:`, `:respect:` |
| *Clic / texte* | 😎 | `:cool:`, `:ez:` |
| *Clic / texte* | 🙏 | `:pray:`, `:pls:` |
| *Clic / texte* | 👀 | `:eyes:`, `:sus:` |

---

## Guide complet de configuration (`netcode_config.ini`)

Modifiez `netcode_config.ini` à côté de `NSUNSC.exe` (le jeu lit ce fichier au démarrage).  
Si le fichier est supprimé, le mod le recrée automatiquement avec ses valeurs par défaut.

### 1. Section `[Rollback]` *(paramètres principaux)*

| Clé | Défaut | Valeurs possibles | Effet |
| :--- | :---: | :--- | :--- |
| **`RollbackPolicy`** | `Always` | `Always`, `Auto`, `Off` | `Always` active GGPO Rollback sur tous les 1v1 moddé-vs-moddé *(recommandé)*. `Auto` reste en Lockstep sous les seuils ping/gigue et passe en Rollback au-dessus. `Off` force Lockstep v3 pur |
| **`RollbackDelayProfile`** | `GoodPC` | `GoodPC`, `Standard`, `LowEnd` | Courbe de délai automatique quand `RollbackInputDelay = -1` (voir détail ci-dessous) |
| **`RollbackInputDelay`** | `-1` | `-1` ou `0..8` | `-1` = délai adaptatif selon le ping réel et le profil. `0..8` = délai fixe en frames (négocié en `max(local, adversaire)`, désactive `RollbackDynamicDelay`) |
| **`RollbackDynamicDelay`** | `1` | `1` ou `0` | Actif si `RollbackInputDelay = -1`. `1` augmente vite le délai lors des pics réseau/stalls et le redescend en douceur au calme *(recommandé)*. `0` garde le délai calculé au début du match |
| **`RollbackMaxFrames`** | `7` | `1..7` | Nombre maximal de frames que GGPO peut ré-simuler lors d'un rollback *(laisser à `7`)* |
| **`RollbackAutoRttMs`** | `45` | entier (ms) | Seuil de ping à partir duquel `RollbackPolicy = Auto` engage le Rollback |
| **`RollbackAutoJitterMs`** | `8` | entier (ms) | Seuil de gigue à partir duquel `RollbackPolicy = Auto` engage le Rollback |
| **`RollbackShowHud`** | `1` | `1` ou `0` | Affiche (`1`) ou masque (`0`) le HUD télémétrie en combat en ligne |
| **`RollbackHudStyle`** | `Modern` | `Modern`, `Classic` | `Modern` = carte 2 lignes en haut à droite ; `Classic` = barre fine pleine largeur en haut |
| **`EnableDebugHotkeys`** | `0` | `0` ou `1` | Laissez à **`0`** en ligne. (`1` active les outils de diagnostic hors ligne `F9` / `F10` / `Shift+F10` / `Ctrl+F10`) |
| **`SimLatencyMs`**, **`SimJitterMs`**, **`SimPacketLossPct`** | `0` | `0` en jeu normal | Simulateur de mauvaise connexion pour tests uniquement — **laisser à `0` en ligne** |
| **`LoopbackLocalPort`**, **`LoopbackPeerPort`** | `0` | `0` en jeu normal | Ports UDP loopback pour tests locaux — **laisser à `0` en ligne** |

#### Détail des profils `RollbackDelayProfile` (à 60 FPS quand `RollbackInputDelay = -1`)
- **`GoodPC`** *(par défaut)* : `< 30 ms` → `1f` · `30..115 ms` → `2f` · `116..135 ms` → `3f` · `136..150 ms` → `4f` · `151..180 ms` → `5f` · `181..220 ms` → `6f` · `> 220 ms` → `7f`
- **`Standard`** : courbe équilibrée `1..7f`
- **`LowEnd`** *(petits PC / CPU juste)* : réduit le nombre de frames à ré-simuler (`< 65 ms` → `3f` · `65..115 ms` → `4f` · `116..180 ms` → `5f` · `181..211 ms` → `6f` · `> 211 ms` → `7f`)

#### Repère si vous préférez un délai fixe (`RollbackInputDelay >= 0`)
- **Ping `< 115 ms`** : `2` ou `3` frames (`4`–`5` si instable)
- **Ping `116 – 180 ms`** : `4` à `5` frames (`6` très confortable en lobby mixte)
- **Ping `181 – 220 ms`** : `6` frames
- **Ping `> 220 ms`** : `7` frames

---

### 2. Section `[LiveChat]`

| Clé | Défaut | Valeurs possibles | Effet |
| :--- | :---: | :--- | :--- |
| **`EnableLiveChat`** | `1` | `1` ou `0` | Active ou désactive le chat en direct (Canal 42) |
| **`LiveChatKey`** | `T` | Touche ou hex (`0x54`) | Raccourci pour ouvrir la zone de texte en lobby ou en combat |
| **`LiveChatLanguage`** | `French` | `French`, `English` | Change la langue de l'interface du Live Chat |

---

### 3. Section `[General]`

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| **`EnableConsole`** | `0` | `1` ouvre une fenêtre console de debug ; `0` = silencieux *(recommandé)* |
| **`EnableFileLog`** | `1` | Écrit le journal `storm_netcode.log` sans bloquer le jeu (`0` pour désactiver les logs disque) |
| **`EnableNetcodeOverhaul`** | `1` | Active l'ensemble des optimisations netcode (`0` conserve uniquement les crash-fixes et proxy DX11) |

---

### 4. Section `[CrashFix]`

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| **`FixOnlinePersonaCrash`** | `1` | Active les protections contre les crashs en ligne (`SteamFriends`, sockets UDP, slots lobby, clavier virtuel, `TaskManager`, VFX, `NetFes`, `SpSkill`, `QoS`) |
| **`FixLobbyWaitDeadlock`** | `1` | Débloque la fenêtre infinie *« Merci de patienter »* et stabilise les lobbies Endless / Personnalisés |

---

### 5. Section `[InputDelay]` *(utilisé en mode Lockstep v3)*

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| **`EnableCustomDelay`** | `1` | Active le calcul optimisé du délai en Lockstep v3 (`0` = délai d'origine du jeu) |
| **`DelayMode`** | `1` | `1` = délai aller simple intelligent compatible avec tous les adversaires *(recommandé)* ; `2` = mode direct entre pairs moddés ; `0` = délai vanilla |
| **`ForcedDelayFrames`** | `-1` | `-1` = adaptatif selon le RTT ; `1..16` = force un délai fixe en Lockstep |
| **`MinDelayFrames`** | `1` | Plancher minimal du délai négocié en Lockstep (`1` frame minimum) |
| **`MaxDelayClamp`** | `16` | Plafond maximal du délai en Lockstep (`16` évite les gels même à 300+ ms) |
| **`JitterMarginMs`** | `2` | Marge anti-gigue ajoutée au calcul aller simple en Lockstep (`0..10` ms) |

---

### 6. Section `[LowLatencyRender]`

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| **`EnableLowLatencyRender`** | `1` | Force la file d'attente DXGI à `MaxFrameLatency` (`-16,7 ms` à `-33,3 ms` d'input lag en moins) + priorité GPU temps réel |
| **`MaxFrameLatency`** | `1` | Taille max de la file DXGI en combat (`1` recommandé) |
| **`EnableSchedulerBoost`** | `1` | Désactive EcoQoS / Timer-Coalescing (Win 11), verrouille le timer noyau à 1 ms, enregistre le thread principal en MMCSS *Games* et évite le blocage sur le Cœur 0 |
| **`EnablePrecisionFramePacer`** | `1` | Remplace la boucle imprécise du jeu par un pacer `WaitableTimer` haute précision (`60,000 Hz` ou `30,000 Hz`) |
| **`BypassNon60HzVsyncJudder`** | `0` | `0` garde la VSync sans déchirement *(recommandé)*. Passez à `1` uniquement si vous jouez en fenêtré sur écran 75/100/144/165 Hz et ressentez des saccades VSync |

---

### 7. Section `[PacketRedundancy]` *(utilisé en mode Lockstep v3)*

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| **`EnablePacketRedundancy`** | `1` | Ajoute les frames récentes dans chaque paquet UDP Lockstep pour absorber la perte de paquets sans gel |
| **`RedundancyFrameDepth`** | `3` | Nombre de frames précédentes répétées dans chaque paquet |
| **`MaxResendBatch`** | `3` | Nombre maximal de frames renvoyées en rafale |

---

### 8. Section `[JitterAndStallGovernance]` *(utilisé en mode Lockstep v3)*

| Clé | Défaut | Effet |
| :--- | :---: | :--- |
| **`EnableWifiGamingMode`** | `1` | Désactive temporairement le scan Wi-Fi de fond Windows (~toutes les 65 s) et active le mode *Media Streaming* pendant que le jeu tourne (restauré à la fermeture) |
| **`EnableDynamicPeerAutoTune`** | `1` | Ajoute automatiquement `+1` / `+2` frames en revanche si le combat précédent en Lockstep avait beaucoup de stalls réseau |
| **`EnableMicroJitterPoll`** | `1` | Sondage QPC haute précision autour du passage de frame pour éviter des micro-attentes inutiles d'une frame complète |
| **`MicroJitterSpinUs`** | `1100` | Budget max de micro-attente QPC en microsecondes |
| **`FastNackRecovery`** | `1` | Demande de retransmission accélérée espacée selon le ping réel dès qu'une frame manque |
| **`SuppressShortOverlay`** | `1` | Masque le message sombre *« Communication en cours... »* sur les micro-coupures inférieures à `OverlayThresholdFrames` |
| **`OverlayThresholdFrames`** | `180` | Durée en frames (~3,0 s à 60 FPS) avant d'afficher l'écran *« Communication en cours... »* en cas de vraie coupure |

---

## Préréglages recommandés

### 1. Configuration recommandée (par défaut — PC standard/gaming)
Ne changez rien : les réglages fournis dans `netcode_config.ini` (`RollbackPolicy = Always`, `RollbackDelayProfile = GoodPC`, `RollbackInputDelay = -1`, `RollbackDynamicDelay = 1`, `RollbackHudStyle = Modern`, `LiveChatLanguage = French`) conviennent à la grande majorité des joueurs.

### 2. Petit PC / PC portable (réduire la charge CPU du rollback)
```ini
[Rollback]
RollbackDelayProfile = LowEnd

[LiveChat]
LiveChatLanguage = French
```

### 3. Préférence interface anglaise + HUD barre fine en haut (`Classic`)
```ini
[LiveChat]
LiveChatLanguage = English

[Rollback]
RollbackHudStyle = Classic
```

---

## Vérification SHA-256, dépannage et désinstallation

### Contrôler vos fichiers avec `SHA256SUMS.txt`
Dans PowerShell (à l'intérieur du dossier du jeu) :
```powershell
Get-FileHash d3dcompiler_47.dll, netcode_config.ini -Algorithm SHA256
```
Comparez le résultat avec le fichier **`SHA256SUMS.txt`** fourni dans la Release.

### Dépannage rapide
- **Le jeu démarre mais rien ne change :** vérifiez que `d3dcompiler_47.dll` est bien **dans le même dossier que `NSUNSC.exe`** (et pas dans un sous-dossier) et que Windows n'a pas bloqué le fichier téléchargé (clic droit → *Propriétés* → *Débloquer* si présent).
- **Tester sans les arènes rollback (sans supprimer la DLL) :** créez un fichier vide nommé **`nsunsc_no_arenas.txt`** à côté de `NSUNSC.exe`. Le mod passe en **Lockstep v3.0 + tous les crash-fixes** sans allouer d'arènes rollback.
- **Un bug ou une désync survient :** envoyez votre fichier **`storm_netcode.log`** (créé à côté de `NSUNSC.exe`).

### Désinstallation
1. Fermez le jeu.
2. Supprimez **`d3dcompiler_47.dll`** (et si vous le souhaitez **`netcode_config.ini`** et **`storm_netcode.log`**) du dossier du jeu.

---

## Licence et attribution

Distribué sous licence **PolyForm Noncommercial 1.0.0** — voir [`LICENSE`](LICENSE) et [`NOTICE.md`](NOTICE.md).  
Usage **strictement non commercial** ; toute redistribution gratuite doit conserver `LICENSE`, `NOTICE.md` et l'attribution à **Dali999999999**.

*NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS et ses marques appartiennent à leurs propriétaires respectifs. Projet communautaire non officiel sans affiliation avec Bandai Namco Entertainment ni CyberConnect2.*
