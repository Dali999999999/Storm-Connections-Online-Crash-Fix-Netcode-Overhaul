# NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS — Hybrid GGPO Rollback + Netcode v3.0

Proxy DLL autonome (`d3dcompiler_47.dll`) pour **`NSUNSC.exe` v1.71 (Steam Windows x64)** combinant **GGPO Rollback**, **Audio Rollback**, **Lockstep v3.0**, **Live Chat** et correctifs complets de stabilité en ligne.

> [!IMPORTANT]
> **Version du jeu requise : 1.71** (exécutable `NSUNSC.exe` Steam, Windows x64).  
> Ce dépôt public distribue **uniquement les versions binaires compilées**. Pour télécharger le mod, rendez-vous directement dans la section **[Releases](https://github.com/Dali999999999/Storm-Connections-Online-Crash-Fix-Netcode-Overhaul/releases)**.

---

## 📥 Téléchargement

1. Ouvrez la page **[Releases](https://github.com/Dali999999999/Storm-Connections-Online-Crash-Fix-Netcode-Overhaul/releases/latest)**.
2. Téléchargez **`StormConnections_HybridRollback_v3.0.zip`** (et optionnellement `SHA256SUMS.txt`).

---

## ✨ Ce qui est inclus dans la v3.0

- **GGPO Rollback hybride (jusqu'à 7–8 frames + Audio Rollback CRIWARE ADX2)** en 1v1 moddé-vs-moddé (y compris en lobby avec spectateurs via streaming de frames confirmées), avec repli transparent vers **Lockstep v3.0** (**0 surcharge rollback**) face aux joueurs non moddés.
- **Délai adaptatif + anti-saccade en plein match (`RollbackDynamicDelay = 1`)** : ajuste rapidement le délai lors des pics de ping puis redescend dès que la connexion redevient stable (ou délai manuel fixe `0..8`).
- **Soft-Stall & récupération rapide** : pacer préventif avant le mur `PredictionCap`, retransmission rapide + Gap-NACK, et `TimeSync` filtré contre les pics.
- **HUD D3D11 en combat (`Modern` / `Classic`)** : état du mode (`GGPO ROLLBACK`, `LOCKSTEP v3`, `LOCKSTEP SPEC`), ping, gigue, perte estimée, délai actif et rollback courant.
- **Correctifs de stabilité & qualité de vie** : correction du bug lobby 30/60 FPS, déduplication des slots lobby, protection contre les crashs en ligne (`SteamFriends`, `resend pool`, `lobbies`, `TaskManager`, `VFX`, `NetFes`, `QoS`, `SpSkill`), rendu DX11 faible latence, pacer 60,000 Hz sans dérive, Wi-Fi Gaming Anti-Lag, et Live Chat libre (touche `T`, `French`/`English`, émojis).

---

## 🛠️ Installation

1. Fermez complètement *NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS*.
2. Extrayez **`StormConnections_HybridRollback_v3.0.zip`** et copiez **`d3dcompiler_47.dll`** et **`netcode_config.ini`** dans le dossier contenant `NSUNSC.exe` :
   ```text
   ...\SteamLibrary\steamapps\common\NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS\
   ```
3. Lancez le jeu normalement via Steam.

---

## 🤝 Compatibilité en ligne

| Vous | Adversaire | Comportement en match |
| :--- | :--- | :--- |
| Moddé v3.0 | **Moddé v3.0** (1v1, avec ou sans spectateurs) | ✅ **GGPO Rollback + Audio Rollback** (ou **Lockstep v3** si `RollbackPolicy = Off` / ping sous le seuil `Auto` / FPS moteur différents) |
| Moddé v3.0 | **Non moddé** | ✅ Bascule automatique et transparente vers **Lockstep v3.0** (**0 surcharge rollback**, délai optimisé si vous êtes hôte, crash-fix actifs) |

---

## ⚙️ Configuration (`netcode_config.ini`)

### Section `[Rollback]`

| Clé | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `RollbackPolicy` | `Always` | `Always` (GGPO Rollback systématique en 1v1 moddé, recommandé), `Auto` (Lockstep à ping bas, GGPO au-dessus des seuils), ou `Off` (Lockstep v3 pur) |
| `RollbackDelayProfile` | `GoodPC` | Courbe adaptative quand `RollbackInputDelay = -1` : `GoodPC` (`1..7f`), `Standard` (`1..7f`), ou `LowEnd` (`3..7f`, moins de rollbacks sur petits PC) |
| `RollbackAutoRttMs` | `45` | Seuil RTT (ms) d'activation automatique du Rollback en mode `Auto` |
| `RollbackAutoJitterMs` | `8` | Seuil de gigue (ms) d'activation automatique du Rollback en mode `Auto` |
| `RollbackInputDelay` | `-1` | `-1` = adaptatif selon le RTT (`RollbackDelayProfile`), ou délai fixe manuel `0..8` (verrouille le délai dynamique) |
| `RollbackDynamicDelay` | `1` | `1` = ajuste automatiquement le délai en plein combat lors des pics de ping puis redescend au calme (`0` = délai fixe sur tout le match) |
| `RollbackMaxFrames` | `7` | Profondeur maximale de rollback (`1..7`) |
| `RollbackShowHud` | `1` | Affiche le HUD D3D11 compact en haut à droite durant les combats en ligne (`0` pour masquer) |
| `RollbackHudStyle` | `Modern` | Style du HUD en combat : `Modern` (carte compacte à 2 lignes) ou `Classic` (barre horizontale fine en haut) |
| `EnableDebugHotkeys` | `0` *(release)* | Active les raccourcis de diagnostic hors-ligne (`Ctrl+F10` SyncTest jouable) |

### Section `[LiveChat]`

| Clé | Valeur par défaut | Description |
| :--- | :--- | :--- |
| `EnableLiveChat` | `1` | Active le chat en direct libre sur le canal Steam P2P `42` |
| `LiveChatKey` | `T` | Touche pour ouvrir la barre de saisie |
| `LiveChatLanguage` | `French` | Langue de l'interface du Live Chat (`French` ou `English`) |

### Guide rapide du délai manuel (`RollbackInputDelay`)
- **< 115 ms** : `2` ou `3` frames (`4`–`5` si connexion instable)
- **116 – 180 ms** : `4` à `5` frames (`6` très stable en lobby mixte)
- **181 – 220 ms** : `6` frames
- **> 220 ms** : `7` frames

---

## 📊 Légende du HUD en combat

- **`GGPO ROLLBACK`** *(vert)* : Rollback actif — affiche `Adv` (avance de frame), `Loss`, `Jitter`, `RTT`, `Delay`, `Rollback` et l'indicateur réseau à 5 barres.
- **`ROLLBACK SYNC`** *(jaune)* : Synchronisation initiale GGPO au début du combat.
- **`LOCKSTEP v3`** *(bleu)* : Mode Lockstep v3.0 actif (adversaire non moddé ou mode `Off`/`Auto`).
- **`LOCKSTEP SPEC`** *(violet)* : Mode spectateur.
- **`DESYNC!`** *(rouge)* : Alerte checksum en cas de divergence détectée.

---

## 🔍 Intégrité (`SHA256SUMS.txt`), dépannage & désinstallation

Les empreintes SHA-256 officielles des fichiers distribués sont publiées dans [`SHA256SUMS.txt`](SHA256SUMS.txt) et dans chaque Release :

```powershell
Get-FileHash d3dcompiler_47.dll, netcode_config.ini -Algorithm SHA256
```

- **Kill-switch de sécurité (`nsunsc_no_arenas.txt`)** : créez un fichier vide `nsunsc_no_arenas.txt` à côté de `NSUNSC.exe` pour désactiver les arènes rollback tout en gardant les correctifs de crash et le Lockstep v3.0 actifs.
- **Désinstallation** : supprimez `d3dcompiler_47.dll` (et éventuellement `netcode_config.ini` / `storm_netcode.log`).

---

## 📜 Licence & avis légal

Ce logiciel est distribué sous licence **PolyForm Noncommercial 1.0.0** — voir [`LICENSE`](LICENSE) et [`NOTICE.md`](NOTICE.md).  
Utilisation **strictement non commerciale** ; toute redistribution gratuite doit conserver `LICENSE`, `NOTICE.md` et l'attribution à **Dali999999999**.
