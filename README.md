# FPV·RIS — Radio Intelligence System
## Guide d'installation complet v2.0

---

## 📁 Structure du projet

```
fpv-ris/
│
├── fpv-ris-dashboard.html     ← Web App principale (PC / tablette)
├── fpv-ris-mobile.html        ← PWA Mobile (Android / iOS)
├── README.md                  ← Ce fichier
│
└── lua/
    └── SCRIPTS/
        ├── TELEMETRY/
        │   └── FPVRIS.lua     ← Écran télémétrie mono (RadioMaster Pocket)
        └── WIDGETS/
            └── FPVRIS/
                └── main.lua   ← Widget couleur (TX16S, Boxer)
```

---

## 🎮 1. Installation EdgeTX Lua

### Méthode : Carte SD / USB

1. **Connecte ta radio à ton PC** via USB ou retire la carte SD.

2. **Copie les fichiers Lua :**

   Pour **RadioMaster Pocket** (écran mono, script télémétrie) :
   ```
   lua/SCRIPTS/TELEMETRY/FPVRIS.lua
   → /SCRIPTS/TELEMETRY/FPVRIS.lua  (sur la SD de la radio)
   ```

   Pour **TX16S / Boxer** (écran couleur, widget) :
   ```
   lua/SCRIPTS/WIDGETS/FPVRIS/main.lua
   → /SCRIPTS/WIDGETS/FPVRIS/main.lua  (sur la SD de la radio)
   ```

3. **Ajoute les sons d'alerte** (optionnel mais recommandé) :
   ```
   /SOUNDS/fr/warn.wav   ← ton fichier "attention"
   /SOUNDS/fr/crit.wav   ← ton fichier "critique"
   /SOUNDS/fr/sos.wav    ← ton fichier "retour immédiat"
   ```
   💡 Tu peux utiliser TTS online pour générer les fichiers WAV.

---

### Activation sur RadioMaster Pocket (TELEMETRY screen)

1. Long press **[SYS]** → aller dans **Display**
2. Sélectionner un écran → **Script**
3. Choisir **FPVRIS**
4. Retourner → Long press **[TELE]** pour afficher

---

### Activation sur TX16S (WIDGET)

1. Long press **[SYS]** → **Screen Setup**
2. Ajouter un widget → sélectionner **FPV·RIS**
3. Configurer les options (mAh, cellules, seuils)

---

### Configuration des sensors télémétrie

Le script lit les sensors standards ExpressLRS / Betaflight :

| Sensor EdgeTX | Données          | Source           |
|--------------|------------------|------------------|
| `GPS`        | Position GPS     | GPS Betaflight   |
| `Dist`       | Distance home    | Calculé EdgeTX   |
| `Alt`        | Altitude (m)     | GPS / Baro       |
| `GSpd`       | Vitesse sol      | GPS              |
| `VFAS`       | Tension pack     | ESC / VBAT       |
| `Curr`       | Courant (A)      | Sensor courant   |
| `Capa`       | mAh utilisés     | Calculé EdgeTX   |
| `1RSS`       | RSSI Antenne 1   | ELRS             |
| `2RSS`       | RSSI Antenne 2   | ELRS             |
| `RQly`       | Link Quality %   | ELRS             |
| `RSNR`       | SNR (dB)         | ELRS             |
| `Sats`       | Satellites GPS   | GPS              |

> ⚠️ **Important** : Active la télémétrie dans Betaflight (Ports → UART avec Telemetry)
> et dans EdgeTX (Model Setup → Internal RF → ELRS → Telemetry ON)

---

## 🌐 2. Lancer la Web App (Dashboard PC)

### Option A — Fichier local (simple)

```bash
# Ouvre directement dans ton navigateur
open fpv-ris-dashboard.html
# ou double-clic sur le fichier
```

### Option B — Serveur local (recommandé)

```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .

# Puis ouvrir : http://localhost:8080/fpv-ris-dashboard.html
```

### Option C — GitHub Pages (accès partout)

```bash
git init
git add .
git commit -m "FPV-RIS v2.0"
git branch -M main
git remote add origin https://github.com/TON_USERNAME/fpv-ris.git
git push -u origin main

# Activer GitHub Pages → Settings → Pages → main branch
# URL : https://TON_USERNAME.github.io/fpv-ris/fpv-ris-dashboard.html
```

---

## 📱 3. Installer l'app Mobile (PWA)

### Android (Chrome)

1. Ouvrir `fpv-ris-mobile.html` dans Chrome
2. Menu (⋮) → **"Ajouter à l'écran d'accueil"**
3. L'app s'installe comme une vraie application

### iOS (Safari)

1. Ouvrir `fpv-ris-mobile.html` dans Safari
2. Bouton partage → **"Sur l'écran d'accueil"**
3. Confirmer l'installation

### Accès depuis n'importe où

Si hébergé sur GitHub Pages, l'URL fonctionne directement sur mobile.

---

## ⚙️ 4. Configuration recommandée par modèle

### Pack 4S 1300mAh (Freestyle 5")
```lua
CFG.pack_mah       = 1300
CFG.cells          = 4
CFG.warn_cell_v    = 3.60
CFG.crit_cell_v    = 3.50
CFG.return_reserve = 0.25   -- 25%
```

### Pack 4S 1800mAh (Long range)
```lua
CFG.pack_mah       = 1800
CFG.cells          = 4
CFG.warn_cell_v    = 3.65   -- plus prudent
CFG.return_reserve = 0.30   -- 30% pour long range
CFG.avg_return_spd = 6.0    -- plus rapide en rentrant
```

### Pack 6S 1000mAh (Racing)
```lua
CFG.pack_mah       = 1000
CFG.cells          = 6
CFG.warn_cell_v    = 3.70   -- racing = punchier
CFG.return_reserve = 0.20
```

---

## 🔌 5. Connexion Bluetooth / WiFi (optionnel)

Pour connecter la Web App à la radio en temps réel :

### Via ESP32 sur la radio (Yaapu Bridge)
```
Radio → UART Telemetry → ESP32 → WiFi/BT → Web App
```

### Via câble USB (Companion)
```
Radio → USB → EdgeTX Companion → Forward Telemetry → App
```

### Via MSP (Betaflight MSP over BT)
```
FC → BT Module (HC-05/BN-220) → Mobile App WebBluetooth API
```

---

## 🚀 6. Wow Factor : 3 idées virales

### 💡 1. "Ghost Flight" — Replay 3D AR
**Concept :** Après chaque vol, générer un replay 3D basé sur les données GPS + attitude (roll/pitch/yaw).
Afficher la trajectoire en réalité augmentée depuis la camera du téléphone.
Le drone "fantôme" refait son vol sur le terrain réel.
**Tech :** Three.js + DeviceOrientation API + GPS logs
**Viral potentiel :** Partage TikTok/Instagram, chaque clip = contenu unique

### 💡 2. "Battle Mode" — Duel de pilotes
**Concept :** Deux pilotes sur la même zone WiFi comparent leurs scores de pilotage en temps réel.
Dashboard split-screen, classement live, effets de victoire.
**Tech :** WebSocket local (un des téléphones = serveur)
**Viral potentiel :** Compétitions terrain, stories Instagram, défis communauté

### 💡 3. "AI Debrief" — Coach IA post-vol
**Concept :** Après le vol, uploader le log CSV EdgeTX.
L'IA (via Anthropic API) analyse les données et génère un debrief vocal/textuel :
_"Tu as été trop agressif sur les 2 premières minutes, tes inputs roll étaient saccadés.
À T+4:30 tu aurais dû rentrer selon ta marge batterie."_
**Tech :** Claude API + parseur CSV EdgeTX + Text-to-Speech
**Viral potentiel :** "Mon IA m'a critiqué après mon vol" = gold pour la communauté FPV

---

## 📋 7. Checklist déploiement terrain

- [ ] Fichiers Lua copiés sur SD radio
- [ ] Script activé dans Display / Widgets
- [ ] Sensors télémétrie vérifiés (bind + vol test court)
- [ ] Web app accessible depuis mobile (URL GitHub Pages ou local)
- [ ] Pack configuré correctement (cellules, mAh)
- [ ] Sons d'alerte testés (`warn.wav`, `crit.wav`, `sos.wav`)
- [ ] Mode Démo testé sur mobile avant le terrain
- [ ] GPS lock confirmé (≥8 satellites)

---

## 🛠️ Troubleshooting

**Sensors affichent "—" sur la radio :**
→ Vérifier que la télémétrie est activée dans EdgeTX Model Setup
→ Vérifier que Betaflight envoie la télémétrie (Ports → UART)

**Distance toujours à 0 :**
→ Le sensor `Dist` est calculé par EdgeTX à partir du GPS.
→ Faire un "Discover sensors" après avoir armé à l'extérieur.

**Alertes sonores muettes :**
→ Vérifier que `/SOUNDS/fr/warn.wav` existe sur la SD
→ Ou changer `voice_alerts = false` et utiliser uniquement le buzzer

**Lua script ne s'affiche pas :**
→ Vérifier le chemin exact : `/SCRIPTS/TELEMETRY/FPVRIS.lua`
→ Majuscules importantes sur certains systèmes de fichiers

---

*FPV·RIS v2.0 — Made for pilots, by pilots 🚀*
*Compatible: EdgeTX 2.7+ · ExpressLRS · Betaflight 4.x+*
