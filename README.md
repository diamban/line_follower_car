# line_follower_car
# Robot Suiveur de Ligne (Arduino + ISIS Proteus)

Cahier des charges et conception d'un robot suiveur de ligne autonome basé sur **Arduino UNO**, piloté par un driver **L298N** et guidé par **3 capteurs infrarouges (IR)** (gauche, centre, droit), avec validation du câblage sous **ISIS Proteus**[cite: 1, 5, 7].

## Objectifs
- Suivre une ligne noire en continu sans dévier (ou s'arrêter selon l'état des capteurs)[cite: 5].
- Réaliser la simulation électrique et le câblage sous **ISIS Proteus**[cite: 5, 7].

## Architecture & Matériel
- **Microcontrôleur** : Arduino UNO (codé en C)[cite: 5, 6]
- **Driver moteur** : L298N (43 × 43 mm)[cite: 5, 9]
- **Actionneurs** : 2 moteurs DC (Ø 20 mm, L 30 mm) + 2 roues (Ø 50 mm, largeur 38 mm)[cite: 5, 8, 9]
- **Capteurs** : 3 capteurs IR (gauche, centre, droit — Ø 14 mm, L 30 mm)[cite: 5, 8, 9]
- **Alimentation** : 2 cellules Li-ion 18650 (3,7 V nominales, montées en série → 7,4 V nominal, 6 V–8 V plage)[cite: 8]
- **Châssis (dimensionnement)** : corps principal R1 (172 × 54 mm) + module capteurs R2 (24 × 42 mm)[cite: 9]

## Logique de contrôle
Boucle continue de lecture des capteurs IR (noir absorbé / blanc réfléchi) et commande différentielle des moteurs[cite: 6] :
- `C=1, R=0, L=0` : Avancer[cite: 6]
- `L=1, R=0` : Tourner à droite[cite: 6]
- `R=1, L=0` : Tourner à gauche[cite: 6]
- `C=0, R=0, L=0` / `C=1, R=1, L=1` : Stop (selon l'automate du rapport)[cite: 6]

## Brochage (Arduino UNO)
| Signal | Arduino | Cible |
| :--- | :---: | :--- |
| `IN1` – `IN4` | `2`, `3`, `4`, `5` | L298N |
| `ENB` / `ENA` | `9` / `10` | L298N |
| Capteurs IR (`S`) | `6` (Gauche), `7` (Centre), `8` (Droit) | IR G / C / D |
| Alimentation | `5V`, `GND` | L298N + 3 capteurs IR[cite: 7] |

## Contexte académique
- **Auteur** : Diamban Seydou Guindo — Licence 2, Groupe AII 21 (2025–2026)[cite: 1]
- **Établissement** : ISET de Siliana, Département Génie Électrique[cite: 1]

> **Note de relecture avant publication** : le PDF contient quelques coquilles à corriger dans le document source (notamment une introduction générale copiée d'un projet domotique/chauffage en page 4, la mention de « deux batteries 12V » en page 5 alors que le dimensionnement utilise deux Li-ion 18650 en série, et un `GND` / `5V` à vérifier sur le schéma)[cite: 4, 5, 7, 8].
