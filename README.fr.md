[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Étude paramétrique et optimisation des unités de récupération de chaleur (WHRU) des turbines à gaz G05-GW-23-01 et 02 des compresseurs de gaz booster (Excel), Rhourde-Nouss

**Centre de traitement du gaz naturel de Rhourde-Nouss, sud-est de l'Algérie**

<p align="center">
  <img src="images/figure1_whru_schematic.png" alt="Vue schématique des unités de récupération de chaleur G05-GW-23-01 et 02" width="900">
  <br>
  <em>Figure 1 : Unités de récupération de chaleur G05-GW-23-01 et 02 des compresseurs de gaz booster, vue schématique (hors échelle).</em>
</p>



> Ce dépôt n'est qu'un aperçu de certains résultats du modèle développé sous Excel (aucun classeur n'est joint).

## Table des matières

- [Aperçu](#aperçu)
- [Méthodes](#méthodes)
- [Résultats principaux](#résultats-principaux)
  - [1 - Débit de gaz](#1---variation-du-débit-de-gaz)
  - [2 - Débit d'huile](#2---variation-du-débit-dhuile)
  - [3 - Température d'entrée du gaz](#3---variation-de-la-température-dentrée-du-gaz)
  - [4 - Température de référence T0](#4---variation-de-la-température-de-référence-t0)
  - [5 - Perte de charge côté huile](#5---variation-de-la-perte-de-charge-côté-huile)
  - [Synthèse de sensibilité](#synthèse-de-sensibilité)
- [Optimisation](#optimisation-niveaux-1-et-2)
  - [Formulation](#formulation)
  - [Facteur de maintien de la charge thermique](#facteur-de-maintien-de-la-charge-thermique)
  - [Résultats : débit d'huile](#1---débit-dhuile)
  - [Résultats : débit de gaz](#2---débit-de-gaz)
  - [Résultats : température d'entrée du gaz](#3---température-dentrée-du-gaz)
  - [Balayage du facteur de maintien de la charge thermique](#balayage-du-facteur-de-maintien-de-la-charge-thermique)
    - [Débit d'huile](#balayage-du-débit-dhuile)
    - [Débit de gaz](#balayage-du-débit-de-gaz)
    - [Température d'entrée du gaz](#balayage-de-la-température-dentrée-du-gaz)
    - [Comparaison des trois paramètres](#comparaison-des-trois-paramètres)
    - [Effet de la limite supérieure de température de sortie de l'huile](#effet-de-la-limite-supérieure-de-température-de-sortie-de-lhuile)
    - [Conclusions du balayage](#conclusions-du-balayage)
  - [Niveau 2 : les trois paramètres ensemble](#niveau-2--les-trois-paramètres-ensemble)
  - [Conclusions de l'optimisation](#conclusions-de-loptimisation)
  - [Conclusions](#conclusions-de-loptimisation)
- [Outils](#outils)
- [Compétences](#compétences)
- [Remarques](#remarques)

## Aperçu

Les unités de récupération de chaleur (WHRU) G05-GW-23-01 et 02 récupèrent la chaleur des gaz d'échappement des turbines à gaz qui entraînent les compresseurs de gaz booster au centre de traitement du gaz naturel de Rhourde-Nouss. Dans chaque WHRU, les fumées chaudes réchauffent la boucle d'huile caloporteuse qui alimente les rebouilleurs de la colonne de régénération de l'unité de décarbonatation (AGRU).

Ce projet est un modèle Excel de la WHRU qui évalue, pour l'échangeur installé (géométrie fixe), l'effet des paramètres opératoires sur :

- le taux de **destruction d'exergie**, Ė_Destruction (kW),
- le **rendement exergétique**, η_ex (%),
- le **rendement exergétique global**, ψ (%), qui impute en outre l'exergie perdue avec le gaz de cheminée,
- le **rendement thermique**, η_Th (%).

Cinq études paramétriques, menées en ne faisant varier qu'un paramètre à la fois, ont été réalisées autour d'un cas de base commun : débit des gaz d'échappement, débit d'huile caloporteuse, température d'entrée des gaz d'échappement, température de référence (ambiante) T0 et perte de charge côté huile ΔP. Pour chaque cas, le problème de transfert de chaleur a été résolu par la méthode ε-NTU, et le bilan d'exergie ainsi que les rendements ont été évalués à partir des températures et pressions obtenues. Le même modèle a ensuite servi à une optimisation sous contraintes des trois paramètres opératoires sur lesquels l'exploitant peut agir (débit d'huile, débit de gaz et température d'entrée du gaz), d'abord un à un, puis ensemble, avec la géométrie de l'échangeur fixée.

**Résultats du cas de base** (T0 = 25 °C)

| Grandeur | Valeur |
|---|---|
| Charge thermique Q | 12436 kW |
| UA (globale, les deux groupes de tubes) | 82,5 kW/K |
| Efficacité ε / NTU | 0,918 / 2,61 |
| Température de sortie du gaz | 176,05 °C |
| Température de sortie de l'huile | 166,73 °C |
| Destruction d'exergie Ė_destruction | 2825,3 kW |
| Rendement exergétique η_ex | 56,90 % |
| Rendement exergétique global ψ | 49,96 % |
| Rendement thermique η_Th | 72,28 % |

**Principaux constats**

- La destruction d'exergie est déterminée par la charge thermique transférée et par l'écart de température entre le gaz et l'huile : elle augmente d'environ 45,5 % sur la plage de débit de gaz et d'environ 44,0 % sur la plage de température d'entrée du gaz.
- Le rendement thermique est égal à ε × (T_g,in − T_o,in)/(T_g,in − T0). Il baisse de 4,1 points de pourcentage lorsque le débit de gaz passe de −20 % à +20 % (le débit de capacité thermique du gaz croît plus vite que UA) et n'augmente que de 1,6 point de pourcentage sur la plage de débit d'huile.
- La température de référence T0 a l'effet le plus fort sur les deux rendements (η_ex baisse de 11,0 points de pourcentage et η_Th augmente de 5,3 points de pourcentage entre 5 et 45 °C), mais il s'agit d'un changement d'état de référence et non d'un changement de comportement de l'unité.
- Un débit d'huile plus faible (ΔP plus faible) améliore η_ex et ψ, au prix d'une charge thermique plus faible et d'une température de sortie de l'huile plus élevée.
- Optimisation (niveau 1) : lorsque la charge thermique peut baisser d'au plus 2 %, seul le débit d'huile procure un gain significatif (η_ex 56,90 → 58,05 %, ψ 49,96 → 50,30 %, Ė_destruction −111 kW), obtenu en réduisant le débit d'huile de 202,8 à 146,7 kg/s. Dans tous les cas, la contrainte de charge thermique est la contrainte limitante ; le résultat est donc un compromis entre charge thermique et rendement exergétique, et non une amélioration gratuite.
- Balayage du facteur de maintien de la charge thermique : en laissant la charge thermique baisser de 0,5 % à 5 % (φ = 0,995 à 0,95), on constate que le gain du débit d'huile croît avec des rendements décroissants et sature à +0,37 point de pourcentage de ψ lorsque la sortie d'huile atteint 177 °C, alors que les gains du débit de gaz et de la température d'entrée du gaz croissent linéairement (environ +0,05 point de pourcentage de ψ par 1 % de charge cédée) et restent inférieurs à cette valeur jusqu'à 5 %.
- Optimisation (niveau 2) : l'optimisation conjointe du débit d'huile, du débit de gaz et de la température d'entrée du gaz à φ = 0,98 (limite de sortie d'huile 177 °C) augmente ψ de +0,50 point de pourcentage, contre +0,34 pour le débit d'huile seul. Maximiser η_ex ou minimiser Ė_destruction donne une autre solution (plus de débit de gaz, température d'entrée du gaz à sa borne inférieure) qui fait passer ψ sous la valeur du cas de base ; ψ est donc l'objectif fiable.

## Méthodes

### Cas de base

Toutes les études font varier un seul paramètre et maintiennent toutes les autres données d'entrée à la valeur du cas de base ci-dessous.

| Donnée d'entrée | Valeur de base |
|---|---|
| Débit des gaz d'échappement | 28,25 kg/s |
| Température d'entrée des gaz d'échappement | 570 °C (843,15 K) |
| Débit d'huile caloporteuse | 202,78 kg/s |
| Température d'entrée de l'huile caloporteuse | 141 °C |
| Perte de charge côté huile | 80 kPa |
| Température de référence (ambiante) T0 | 25 °C (298,15 K) |
| Pression de référence P0 | 101,325 kPa |

**Propriétés des fluides.** Le gaz d'échappement est un mélange d'échappement de turbine (principalement N2, O2, CO2, H2O et des traces d'hydrocarbures imbrûlés) dont la chaleur massique est obtenue à partir des équations de Shomate du NIST pour chaque composant, pondérée en masse : c_p,gas = 1,1175 kJ/(kg·K), R_mix = 0,2932 kJ/(kg·K). L'huile caloporteuse possède ses propres paramètres, tirés des tables de propriétés du Therminol® 55 et interpolés pour retrouver les propriétés de l'huile aux conditions de fonctionnement de l'unité. (Les propriétés sont constantes dans toutes les études.)

### Modèle de transfert de chaleur (ε-NTU)

Pour chaque cas, la chaîne suivante est recalculée (le courant de gaz est le courant de plus faible débit de capacité thermique) :

$$C_g = \dot m_g \cdot c_{p,g},\qquad C_o = \dot m_o \cdot c_{p,o},\qquad C_r = \frac{C_{min}}{C_{max}}$$

L'échangeur comporte deux groupes de faisceaux tubulaires aux surfaces à ailettes différentes. Chaque groupe est une série de résistances (en K/kW) rapportées à sa propre surface, et les groupes fonctionnent en parallèle, de sorte que leurs conductances s'additionnent :

$$R_{group} = R_{gas} + R_{wall} + R_{fouling} + R_{oil},\qquad UA = \sum_{groups} \frac{1}{R_{group}},\qquad NTU = \frac{UA}{C_{min}}$$

$$R_{gas} = \frac{1}{\eta_o \cdot h_o \cdot A_o},\quad R_{oil} = \frac{1}{h_i \cdot A_i},\quad R_{fouling} = \frac{R_{f,i}}{A_i},\quad R_{wall} = \frac{\ln(D_o/D_i)}{2\pi \cdot k \cdot L}$$

Ici, η_o est le rendement de surface (corrigé de l'effet d'ailette) côté gaz et A_o la surface extérieure à ailettes ; toutes les résistances sont rapportées au même groupe.

$$Q = \varepsilon \cdot C_{min} \cdot \left(T_{g,in} - T_{o,in}\right),\qquad T_{g,out} = T_{g,in} - \frac{Q}{C_g},\qquad T_{o,out} = T_{o,in} + \frac{Q}{C_o}$$

Ici, ε est l'efficacité à contre-courant obtenue à partir de NTU et C_r. Les résistances de film dépendent du débit de leur propre courant : la résistance côté gaz varie comme ṁ_g^−0,65 et le coefficient de film côté huile comme ṁ_o^0,8 (écoulement turbulent). UA, NTU et ε ont donc été recalculés à chaque variation de débit. La température de film côté huile à l'extrémité chaude du premier groupe de tubes est également évaluée comme vérification de limite.

### Indicateurs de performance

**Rendement thermique** : la charge thermique récupérée par l'huile divisée par la chaleur maximale que le gaz pourrait céder s'il était refroidi jusqu'à la température de référence.

$$\eta_{Th} = \frac{Q}{\dot m_g \cdot c_{p,g} \cdot \left(T_{g,in} - T_0\right)} = \varepsilon \cdot \frac{T_{g,in} - T_{o,in}}{T_{g,in} - T_0}$$

Pour une température d'entrée d'huile donnée, ce rendement ne peut pas dépasser $(T_{g,in} - T_{o,in})/(T_{g,in} - T_0)$, soit environ 78,7 % dans le cas de base.

**Destruction d'exergie et rendement exergétique** : les exergies des courants sont thermomécaniques, avec des chaleurs massiques constantes. L'exergie gagnée par l'huile est prise nette du travail hydraulique (de pompage), ṁ_oil·ΔP/ρ_oil, qui vaut environ 20,5 kW dans le cas de base.

$$\Delta\dot{E}x_{oil,net} = \dot m_o \cdot c_{p,o}\left[(T_{o,out}-T_{o,in}) - T_0\ln\frac{T_{o,out}}{T_{o,in}}\right] - \frac{\dot m_o \cdot \Delta P}{\rho_{oil}}$$

$$\Delta\dot{E}x_{gas} = \dot m_g\left\lbrace c_{p,g}\left[(T_{g,in}-T_{g,out}) - T_0\ln\frac{T_{g,in}}{T_{g,out}}\right] + R_{mix} \cdot T_0\ln\frac{P_{g,in}}{P_0}\right\rbrace $$

$$\dot E_{Destruc} = \Delta\dot{E}x_{gas} - \Delta\dot{E}x_{oil,net},\qquad \eta_{ex} = \frac{\Delta\dot{E}x_{oil,net}}{\Delta\dot{E}x_{gas}}$$

La pression d'entrée du gaz est P0 augmentée d'une perte de charge côté gaz qui varie comme ṁ_g² et comme la température absolue du gaz ; le gaz sort à P0.

**Rendement exergétique global ψ** : η_ex rapporte l'exergie utile à l'exergie que le gaz cède, et ignore donc l'exergie qui part avec le gaz de cheminée. ψ rapporte la même exergie utile à toute l'exergie qui entre dans l'unité avec le gaz d'échappement :

$$\psi = \frac{\Delta\dot{E}x_{oil,net}}{\dot{E}x_{gas,in}} = \eta_{ex} \cdot \frac{\Delta\dot{E}x_{gas}}{\dot{E}x_{gas,in}} = 1 - \frac{\dot E_{destruc} + \dot{E}x_{stack}}{\dot{E}x_{gas,in}}$$

Ėx_gas,in est l'exergie de flux du gaz d'échappement à l'entrée de la WHRU par rapport à (T0, P0) et Ėx_stack = Ėx_gas,in − ΔĖx_gas est l'exergie du gaz quittant l'unité. Dans le cas de base, les 7466 kW qui entrent avec le gaz se répartissent en 50,0 % d'exergie utile gagnée par l'huile, 37,8 % détruite et 12,2 % perdue avec le gaz de cheminée. Un changement qui fait seulement sortir le gaz plus chaud peut augmenter η_ex sans augmenter ψ ; ψ est donc l'objectif privilégié pour l'optimisation.

### Perte de charge côté huile et débit d'huile

La géométrie de l'échangeur est fixe ; le débit d'huile découle donc de la perte de charge côté huile par une loi de puissance rapportée au cas de base :

$$\dot m_{oil} = \dot m_{ref}\left(\frac{\Delta P}{\Delta P_{ref}}\right)^{1/n},\qquad \dot m_{ref} = 202{,}78\ \text{kg/s},\ \Delta P_{ref} = 80\ \text{kPa},\ n = 2$$

L'exposant n = 2 correspond à un écoulement pleinement turbulent.

### Plan des études

| # | Paramètre | Plage | Cas de base | Points | Pas |
|---|---|---|---|---|---|
| 1 | Débit des gaz d'échappement | 22,6 à 33,9 kg/s (−20 % à +20 %) | 28,25 kg/s | 21 | 0,565 kg/s |
| 2 | Débit d'huile caloporteuse | 162,2 à 243,3 kg/s (−20 % à +20 %) | 202,78 kg/s | 21 | environ 4,06 kg/s |
| 3 | Température d'entrée des gaz d'échappement | 520 à 620 °C (−50 K à +50 K) | 570 °C | 21 | 5 K |
| 4 | Température de référence T0 | 5 à 45 °C (278,15 à 318,15 K) | 25 °C | 21 | 2 K |
| 5 | Perte de charge côté huile ΔP | 35 à 135 kPa (134,1 à 263,4 kg/s) | 80 kPa | 21 | 5 kPa |

Ce qui a été recalculé dans chaque étude :

1. **Débit de gaz** : débit de capacité thermique du gaz, résistance de film côté gaz, UA, NTU, ε, Q, les deux températures de sortie, pression d'entrée du gaz, puis exergies et rendements.
2. **Débit d'huile** : résistance de film côté huile, UA, NTU, ε, Q, les deux températures de sortie, perte de charge côté huile, puis exergies et rendements.
3. **Température d'entrée du gaz** : Q et les deux températures de sortie (UA, NTU et ε ne changent pas car les propriétés sont constantes), puis exergies et rendements.
4. **Température de référence T0** : uniquement les termes d'exergie et les définitions des rendements. Le calcul de transfert de chaleur (UA, ε, Q, températures de sortie) ne dépend pas de T0 ; il a donc été résolu une seule fois.
5. **Perte de charge côté huile** : le débit d'huile issu de la loi de puissance ci-dessus, puis la même chaîne que dans l'étude 2.

### Vérifications de cohérence

- η_Th doit rester inférieur au plafond thermodynamique (T_g,in − T_o,in)/(T_g,in − T0) dans tous les cas, et être égal à ε fois ce plafond.
- Ė_destruction = ΔĖx_gas − ΔĖx_oil,net ; les variations d'exergie du gaz et de l'huile ont été vérifiées par rapport à la variation attendue avec la charge thermique et les températures.
- Les tendances ont été comparées à des attentes analytiques : Ė_destruc linéaire en T0 (pente Ṡ_gen = 9,41 kW/K, plus le terme constant de pompage de 20,5 kW), et η_Th ∝ 1/(T_g,in − T0) à Q constant.

## Résultats principaux

Dans chaque figure, la courbe de gauche en rouge montre le profil de destruction d'exergie Ė_Destruction en fonction du paramètre opératoire modifié. La courbe de droite montre le profil du rendement exergétique η_ex (rouge) et du rendement thermique η_Th (bleu) en fonction du paramètre opératoire modifié. Les tableaux donnent aussi la charge thermique Q et le rendement exergétique global ψ.

### 1 - Variation du débit de gaz

Le débit des gaz d'échappement a été varié de −20 % à +20 % autour de 28,25 kg/s.

<p align="center">
  <img src="images/1_gas_flow_variation.png.png" alt="1 - Variation du débit de gaz" width="900">
  <br>
  <em>Figure 1 : Rendement exergétique (η<sub>ex</sub>), rendement thermique (η<sub>Th</sub>) et destruction d'exergie (Ė<sub>destruction</sub>) en fonction de la variation du débit des gaz d'échappement.</em>
</p>

| Point | Débit de gaz (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Début (−20 %) | 22,6 | 10228 | 2296,4 | 56,86 | 50,78 | 74,31 |
| Cas de base | 28,25 | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Fin (+20 %) | 33,9 | 14491 | 3342,3 | 56,82 | 48,97 | 70,19 |

- La **destruction d'exergie** augmente de façon quasi linéaire (+45,5 % du débit le plus faible au plus élevé). La charge thermique croît d'environ 42 % pour un écart de température similaire, de sorte que davantage d'irréversibilité est générée. La pente s'aplatit légèrement (de 53,5 à 51,2 kW par pas) à mesure que l'efficacité diminue.
- Le **rendement exergétique** est presque insensible au débit de gaz (56,86 à 56,82 %, avec un maximum plat de 56,90 % autour du cas de base) : sur la plage, la température de sortie de l'huile augmente de 8,8 K et celle du gaz de 22,5 K, et ΔĖx_oil,net et ΔĖx_gas croissent proportionnellement.
- Le **rendement exergétique global** diminue de 1,81 point de pourcentage, car le gaz sort plus chaud et l'exergie perdue avec le gaz de cheminée presque double (de 637 à 1242 kW).
- Le **rendement thermique** diminue de 4,12 points de pourcentage. L'efficacité passe de 0,944 à 0,892 parce que UA croît (75,5 à 88,4 kW/K) plus lentement que le débit de capacité thermique du gaz.

### 2 - Variation du débit d'huile

Le débit d'huile caloporteuse a été varié de −20 % à +20 % autour de 202,78 kg/s, la résistance de film côté huile étant recalculée à chaque débit.

<p align="center">
  <img src="images/2_oil_flow_variation.png.png" alt="2 - Variation du débit d'huile" width="900">
  <br>
  <em>Figure 2 : Rendement exergétique (η<sub>ex</sub>), rendement thermique (η<sub>Th</sub>) et destruction d'exergie (Ė<sub>destruction</sub>) en fonction de la variation du débit d'huile caloporteuse.</em>
</p>

| Point | Débit d'huile (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Début (−20 %) | 162,2 | 12274 | 2750,4 | 57,69 | 50,22 | 71,34 |
| Cas de base | 202,78 | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Fin (+20 %) | 243,3 | 12545 | 2885,3 | 56,23 | 49,64 | 72,91 |

- La **destruction d'exergie** augmente de 4,9 % et la courbe s'aplatit aux forts débits (de 8,6 à 5,6 kW par pas). Un débit d'huile plus élevé réduit l'élévation de température de l'huile (31,7 K à 21,6 K), de sorte que la charge thermique est reçue à une température moyenne de l'huile plus basse et que l'écart de température entre le gaz et l'huile s'élargit.
- Le **rendement exergétique** diminue (1,46 point de pourcentage) pour la même raison, et la puissance de pompage passe de 10,5 à 35,5 kW.
- Le **rendement exergétique global** diminue de 0,58 point de pourcentage : l'exergie nette gagnée par l'huile diminue, tandis que l'exergie du gaz de cheminée diminue aussi (de 966 à 874 kW) parce que le gaz sort plus froid.
- Le **rendement thermique** augmente de 1,58 point de pourcentage. Un débit d'huile plus élevé améliore le coefficient de film côté huile, de sorte que UA passe de 78,7 à 85,3 kW/K et l'efficacité de 0,906 à 0,926 ; le gain reste limité car le gaz est le courant de plus faible capacité thermique.

Réduire le débit d'huile améliore le rendement exergétique, mais élève la température de sortie de l'huile (jusqu'à 172,7 °C à −20 %) et la température de film de l'huile (268 °C à −20 % contre 251 °C dans le cas de base), qui sont limitées par la stabilité thermique de l'huile et par la température de conception des rebouilleurs.

### 3 - Variation de la température d'entrée du gaz

La température d'entrée des gaz d'échappement a été variée de −50 K à +50 K autour de 570 °C.

<p align="center">
  <img src="images/3_gas_inlet_temperature_variation.png.png" alt="3 - Variation de la température d'entrée du gaz" width="900">
  <br>
  <em>Figure 3 : Rendement exergétique (η<sub>ex</sub>), rendement thermique (η<sub>Th</sub>) et destruction d'exergie (Ė<sub>destruction</sub>) en fonction de la variation de la température d'entrée des gaz d'échappement.</em>
</p>

| Point | Température d'entrée du gaz | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Début (−50 K) | 520 °C (793 K) | 10987 | 2326,3 | 58,40 | 50,56 | 70,31 |
| Cas de base | 570 °C (843 K) | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Fin (+50 K) | 620 °C (893 K) | 13886 | 3350,1 | 55,63 | 49,39 | 73,93 |

- La **destruction d'exergie** augmente d'environ 44 % sur la plage, et la pente croît avec la température (48,6 à 53,5 kW par pas). Un gaz plus chaud transfère plus de chaleur et élargit l'écart de température entre le gaz et l'huile, de sorte que davantage d'entropie est générée.
- Le **rendement exergétique** diminue d'environ 2,8 points de pourcentage pour la même raison : la chaleur est délivrée à travers un écart de température plus grand. ψ diminue de 1,17 point de pourcentage.
- Le **rendement thermique** augmente (3,62 points de pourcentage) avec une pente décroissante. L'efficacité est constante (0,918), car UA, C_r et NTU ne dépendent pas de la température du gaz ; η_Th suit donc le plafond (T_g,in − T_o,in)/(T_g,in − T0), qui passe de 76,6 % à 80,5 %.

### 4 - Variation de la température de référence T0

La température de référence a été variée de 5 à 45 °C autour de 25 °C. Seul l'état de référence change ; le calcul de transfert de chaleur est le même dans chaque cas.

<p align="center">
  <img src="images/4_reference_temperature_T0_variation.png.png" alt="4 - Variation de la température de référence T0" width="900">
  <br>
  <em>Figure 4 : Rendement exergétique (η<sub>ex</sub>), rendement thermique (η<sub>Th</sub>) et destruction d'exergie (Ė<sub>destruction</sub>) en fonction de la variation de la température de référence T<sub>0</sub>.</em>
</p>

| Point | T0 | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Début | 5 °C (278,15 K) | 12436 | 2637,2 | 62,05 | 52,97 | 69,73 |
| Cas de base | 25 °C (298,15 K) | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Fin | 45 °C (318,15 K) | 12436 | 3013,5 | 51,09 | 46,06 | 75,04 |

- Le **rendement thermique** augmente (5,31 points de pourcentage) parce que la charge thermique est inchangée alors que la chaleur maximale que le gaz pourrait céder en étant refroidi jusqu'à T0 diminue. Il s'agit d'un changement de référence et non d'une amélioration réelle de l'unité.
- La **destruction d'exergie** augmente linéairement avec T0 (environ 9,4 kW par K), puisqu'elle est égale à T0 fois le taux de génération d'entropie (9,41 kW/K), plus un terme constant égal à la puissance de pompage (20,5 kW).
- Le **rendement exergétique** diminue (environ 0,27 point de pourcentage par K) parce qu'un environnement plus chaud réduit davantage l'exergie de la chaleur délivrée à l'huile (141 à 167 °C) que celle du gaz chaud. ψ diminue de 6,92 points de pourcentage sur la plage.

Le rendement exergétique indiqué doit donc toujours être cité avec la température de référence utilisée (25 °C ici).

### 5 - Variation de la perte de charge côté huile

La perte de charge côté huile a été variée de 35 à 135 kPa. Le débit d'huile correspondant découle de la loi de puissance avec n = 2, et la chaîne de transfert de chaleur a été recalculée à chaque point.

<p align="center">
  <img src="images/5_oil_pressure_drop_variation.png.png" alt="5 - Variation de la perte de charge côté huile" width="900">
  <br>
  <em>Figure 5 : Rendement exergétique (η<sub>ex</sub>), rendement thermique (η<sub>Th</sub>) et destruction d'exergie (Ė<sub>destruction</sub>) en fonction de la variation de la perte de charge côté huile (ΔP).</em>
</p>

| Point | ΔP (kPa) | Débit d'huile (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|---|
| Début | 35 | 134,1 | 12104 | 2681,0 | 58,37 | 50,36 | 70,35 |
| Cas de base | 80 | 202,78 | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Fin | 135 | 263,4 | 12586 | 2912,3 | 55,91 | 49,46 | 73,16 |

- La **destruction d'exergie** augmente d'environ 8,6 % (+231 kW) et la courbe s'aplatit aux fortes ΔP (de 25,1 à 6,5 kW par pas). Le débit plus élevé réduit l'élévation de température de l'huile et donc la température moyenne à laquelle l'huile reçoit la chaleur. Le terme de perte de charge ajoute une faible contribution (environ 6 kW à 35 kPa à environ 45 kW à 135 kPa).
- Le **rendement exergétique** diminue de 2,47 points de pourcentage pour les mêmes raisons, avec des variations décroissantes aux ΔP plus élevées ; ψ diminue de 0,90 point de pourcentage.
- Le **rendement thermique** augmente de 2,81 points de pourcentage, car l'efficacité passe de 0,894 à 0,929 à mesure que le coefficient de film côté huile s'améliore, avec des rendements décroissants. La température de sortie de l'huile passe de 178,9 à 161,0 °C.

Une ΔP plus élevée n'apporte donc que peu de bénéfice thermique (4,0 % de charge thermique en plus sur toute la plage) et coûte du rendement exergétique et de la puissance de pompage. La ΔP la plus basse qui maintient les températures de sortie et de film de l'huile dans leurs limites est le candidat naturel pour l'étape d'optimisation.

### Synthèse de sensibilité

Variation entre le début et la fin de chaque plage de variation (écarts de rendement en points de pourcentage) :

| # | Paramètre (plage) | Δ Q | Δ Ė_destruction | Δ η_ex | Δ ψ | Δ η_Th |
|---|---|---|---|---|---|---|
| 1 | Débit de gaz (22,6 à 33,9 kg/s) | +41,7 % | +45,5 % | −0,03 point | −1,81 point | −4,12 points |
| 2 | Débit d'huile (162,2 à 243,3 kg/s) | +2,2 % | +4,9 % | −1,46 point | −0,58 point | +1,58 point |
| 3 | Température d'entrée du gaz (520 à 620 °C) | +26,4 % | +44,0 % | −2,77 points | −1,17 point | +3,62 points |
| 4 | T0 (5 à 45 °C) | 0 % | +14,3 % | −10,97 points | −6,92 points | +5,31 points |
| 5 | ΔP huile (35 à 135 kPa) | +4,0 % | +8,6 % | −2,47 points | −0,90 point | +2,81 points |

## Optimisation (niveaux 1 et 2)

### Formulation

La géométrie installée est fixe ; les variables de décision sont donc uniquement des paramètres opératoires. Au niveau 1, chacun des trois paramètres sur lesquels l'exploitant peut agir est optimisé seul, les autres données d'entrée étant à la valeur du cas de base et T0 = 25 °C. Le niveau 2 optimise les trois paramètres ensemble. Le modèle est résolu avec le Solveur Excel (méthode GRG non linéaire) et chaque paramètre est optimisé pour trois objectifs, un à la fois :

1. maximiser le rendement exergétique η_ex,
2. minimiser la destruction d'exergie Ė_destruction,
3. maximiser le rendement exergétique global ψ.

| Variable de décision | Cas de base | Bornes |
|---|---|---|
| Débit d'huile ṁ_oil | 202,78 kg/s (ΔP = 80 kPa) | 134,1 à 263,4 kg/s (ΔP = 35 à 135 kPa) |
| Débit de gaz ṁ_gas | 28,25 kg/s | 22,6 à 33,9 kg/s (±20 %) |
| Température d'entrée du gaz T_g,in | 570 °C | 520 à 620 °C (±50 K) |

Aucune donnée de charge des rebouilleurs n'étant disponible, le service que l'unité doit continuer à assurer est exprimé par rapport à la charge thermique du cas de base. Chaque cas est soumis aux mêmes contraintes :

| Contrainte | Limite |
|---|---|
| Maintien de la charge thermique | Q ≥ φ × Q_base, avec φ = 0,98 dans le cas de référence (au plus 2 % sous la charge thermique du cas de base) et φ balayé de 1,00 à 0,95 |
| Température de sortie de l'huile, inférieure | T_o,out ≥ T_o,out,base − 2 K |
| Température de sortie de l'huile, supérieure | T_o,out ≤ 177 °C (température requise aux rebouilleurs) |
| Température de film de l'huile | ≤ 320 °C (limite du modèle à l'extrémité chaude du premier groupe de tubes) |
| Nombre de Reynolds côté huile | Re ≥ 10 000 (écoulement pleinement turbulent) |
| Température de sortie du gaz | T_g,out ≥ 120 °C |

### Facteur de maintien de la charge thermique

**Définition.** Le facteur de maintien de la charge thermique φ est la fraction de la charge thermique du cas de base que l'unité optimisée doit encore fournir à l'huile :

$$Q \ge \varphi \cdot Q_{base},\qquad Q_{base} = 12436\ \text{kW}$$

Q_base est la charge thermique au point de fonctionnement du cas de base. φ n'est ni une variable de décision ni un résultat : c'est un paramètre que l'ingénieur choisit avant de lancer l'optimisation. φ = 1 signifie « conserver toute la charge thermique du cas de base » et φ = 0,98 signifie « la charge thermique peut baisser jusqu'à 2 % ». Les tableaux ci-dessous utilisent φ = 0,98 comme cas de référence, et le [balayage du facteur de maintien de la charge thermique](#balayage-du-facteur-de-maintien-de-la-charge-thermique) le fait varier de 1,00 à 0,95.

**Pourquoi il est nécessaire.** Les trois objectifs (η_ex, Ė_destruction et ψ) mesurent la qualité de l'utilisation de l'exergie. Aucun ne dit si les rebouilleurs reçoivent encore la chaleur dont ils ont besoin, et aucune charge des rebouilleurs n'est disponible. φ tient lieu de cette exigence : « récupérer au moins φ de ce que l'unité récupère aujourd'hui ». Sans lui, l'optimiseur pousserait simplement chaque paramètre jusqu'à sa borne, car dans les études 1 à 3, tout changement qui améliore les indicateurs d'exergie réduit aussi la charge thermique récupérée.

**Comment il intervient dans l'optimisation.**

1. La contrainte Q ≥ φ·Q_base définit le domaine admissible. Chaque paramètre ne peut s'écarter de sa valeur de base que jusqu'à ce que la charge thermique atteigne φ·Q_base.
2. Comme les objectifs continuent de s'améliorer à mesure que la charge thermique est cédée, l'optimum se situe sur la frontière Q = φ·Q_base (la contrainte est « active »), sauf si une autre limite est atteinte avant : la limite de sortie d'huile de 177 °C ou une borne de variable.
3. φ fixe donc jusqu'où, le long du compromis entre charge thermique et rendement exergétique, l'optimum est placé. Il ne modifie pas le modèle, seulement le point retenu. Dans le rapport de sensibilité du Solveur, le multiplicateur de Lagrange de cette contrainte est le gain marginal par kW de charge cédée (près de φ = 0,98 pour le débit d'huile, environ 0,08 point de pourcentage de ψ par 100 kW).

**Charge thermique pouvant être cédée pour chaque valeur de φ** (Q_base = 12436 kW) :

| φ | Charge thermique minimale φ·Q_base (kW) | Charge pouvant être cédée (kW) | Part de Q_base |
|---|---|---|---|
| 1,000 | 12436 | 0 | 0,0 % |
| 0,995 | 12374 | 62 | 0,5 % |
| 0,990 | 12312 | 124 | 1,0 % |
| 0,985 | 12250 | 187 | 1,5 % |
| 0,980 | 12188 | 249 | 2,0 % |
| 0,975 | 12125 | 311 | 2,5 % |
| 0,970 | 12063 | 373 | 3,0 % |
| 0,950 | 11814 | 622 | 5,0 % |

**Lien avec le four de chauffe (une déduction, pas une donnée d'usine).** Le modèle ne contient que la WHRU ; φ contraint donc la charge thermique de la WHRU et non la charge D des rebouilleurs. Si les rebouilleurs exigent une charge D fixe et que le four de chauffe en aval relève l'huile depuis la sortie de la WHRU jusqu'à la température d'alimentation requise, le four de chauffe fournit D − Q, et abaisser φ lui transfère exactement (1 − φ)·Q_base de charge. À titre d'ordre de grandeur, prenons l'huile quittant le four de chauffe à 177 °C et retournant à la WHRU à 141 °C avec le débit d'huile du cas de base : le circuit d'huile transporte alors D = ṁ_oil · c_p,oil · (177 − 141) ≈ 17,4 MW, dont la WHRU fournit environ 71 % et le four de chauffe environ 29 % (4963 kW).

| φ | Charge de la WHRU φ·Q_base (kW) | Part de la WHRU dans D | Charge du four de chauffe D − Q (kW) | Four de chauffe par rapport au cas de base |
|---|---|---|---|---|
| 1,000 | 12436 | 71,5 % | 4963 | 0 |
| 0,995 | 12374 | 71,1 % | 5025 | +62 kW (+1,3 %) |
| 0,990 | 12312 | 70,8 % | 5088 | +124 kW (+2,5 %) |
| 0,985 | 12250 | 70,4 % | 5150 | +187 kW (+3,8 %) |
| 0,980 | 12188 | 70,0 % | 5212 | +249 kW (+5,0 %) |
| 0,975 | 12125 | 69,7 % | 5274 | +311 kW (+6,3 %) |
| 0,970 | 12063 | 69,3 % | 5336 | +373 kW (+7,5 %) |
| 0,950 | 11814 | 67,9 % | 5585 | +622 kW (+12,5 %) |

- φ n'est pas la part de la WHRU dans D. À φ = 1, cette part est d'environ 71 %, et non 100 % ; φ est la fraction de la charge thermique de base propre à la WHRU qui est conservée.
- La répartition n'est valable que si D reste fixe. Au débit d'huile de l'optimum à φ = 0,98 (146,7 kg/s), le même D impliquerait une température de retour de l'huile d'environ 127 °C au lieu de 141 °C, ce que le modèle ne représente pas car la température d'entrée de l'huile est fixée.
- Les températures 177 °C et 141 °C sont celles utilisées dans ce modèle. La charge réelle des rebouilleurs doit remplacer cette estimation avant que le tableau ne serve à des décisions.

**Comment il influence les résultats.**

- **À φ = 1, rien n'est gagné.** Le cas de base est l'optimum, car Q augmente et ψ diminue de façon monotone avec chacun des trois paramètres.
- **Abaisser φ améliore toujours les indicateurs d'exergie, mais le gain diffère selon le paramètre.** Pour le débit d'huile, il croît avec des rendements décroissants et s'arrête lorsque la température de sortie de l'huile atteint 177 °C (φ ≈ 0,977) ; en dessous de cette valeur, φ n'a plus d'effet. Pour le débit de gaz et la température d'entrée du gaz, il croît linéairement avec la charge cédée.
- **Les valeurs optimales évoluent avec φ.** Par exemple, l'optimum du débit d'huile passe de 202,8 kg/s à φ = 1 à 146,7 kg/s à φ = 0,98, et l'optimum de la température d'entrée du gaz de 570 °C à 561,4 °C.
- **Le classement des paramètres pourrait changer si l'on cède davantage de charge thermique.** Sur la plage étudiée (jusqu'à φ = 0,95), le débit d'huile est le levier le plus efficace. Le débit de gaz et la température d'entrée du gaz continuent de gagner linéairement et ne le rattraperaient qu'au-delà d'une cession d'environ 7 % de la charge (extrapolation linéaire).
- **Son effet entre en concurrence avec la limite de sortie de l'huile.** La limite utilisée (177 °C ici) peut compter autant que φ, voir [l'effet de la limite supérieure de température de sortie de l'huile](#effet-de-la-limite-supérieure-de-température-de-sortie-de-lhuile).

**Ce que φ n'est pas.** Ce n'est pas un rendement, ni le rendement thermique η_Th, qui est la charge thermique divisée par la chaleur que le gaz pourrait céder jusqu'à T0. Ce n'est pas non plus une assurance que les rebouilleurs sont satisfaits. Une variation de 2 % est probablement du même ordre que l'incertitude d'une estimation de charge fondée sur un modèle ; des écarts de cette taille ne doivent donc pas être lus comme des prédictions précises. Si la charge des rebouilleurs devient disponible, la contrainte φ est remplacée par l'exigence de charge réelle et l'objectif par le coût du combustible et de la puissance de pompage.

### 1 - Débit d'huile

Variable de décision : ṁ_oil. Les trois objectifs conduisent au même optimum.

| Grandeur | Cas de base | Cas optimisé |
|---|---|---|
| Débit d'huile (kg/s) | 202,78 | 146,69 |
| Perte de charge côté huile (kPa) | 80,0 | 41,9 |
| η_ex, maximisé (%) | 56,90 | 58,05 |
| Ė_destruction, minimisée (kW) | 2825,3 | 2714,5 |
| ψ, maximisé (%) | 49,96 | 50,30 |
| Charge thermique Q (kW) | 12436 | 12188 |
| Température de sortie du gaz (°C) | 176,05 | 183,93 |
| Température de sortie de l'huile (°C) | 166,73 | 175,86 |

Le débit d'huile baisse de 28 %, la puissance de pompage passe de 20,5 à 7,8 kW et l'huile sort 9,1 K plus chaude, soit encore 1,1 K sous la limite de 177 °C.

### 2 - Débit de gaz

Variable de décision : ṁ_gas. Les trois objectifs conduisent au même optimum.

| Grandeur | Cas de base | Cas optimisé |
|---|---|---|
| Débit de gaz (kg/s) | 28,25 | 27,59 |
| η_ex, maximisé (%) | 56,90 | 56,90 |
| Ė_destruction, minimisée (kW) | 2825,3 | 2764,5 |
| ψ, maximisé (%) | 49,96 | 50,06 |
| Charge thermique Q (kW) | 12436 | 12188 |
| Température de sortie du gaz (°C) | 176,05 | 174,74 |
| Température de sortie de l'huile (°C) | 166,73 | 166,22 |

η_ex est pratiquement indépendant du débit de gaz (56,86 à 56,82 % sur toute la plage) ; pour cet objectif, l'optimiseur ne fait donc que rejoindre la limite de charge thermique ; le gain n'est pas significatif.

### 3 - Température d'entrée du gaz

Variable de décision : T_g,in. Les trois objectifs conduisent au même optimum.

| Grandeur | Cas de base | Cas optimisé |
|---|---|---|
| Température d'entrée du gaz (°C) | 570 | 561,42 |
| η_ex, maximisé (%) | 56,90 | 57,14 |
| Ė_destruction, minimisée (kW) | 2825,3 | 2737,8 |
| ψ, maximisé (%) | 49,96 | 50,06 |
| Charge thermique Q (kW) | 12436 | 12188 |
| Température de sortie du gaz (°C) | 176,05 | 175,35 |
| Température de sortie de l'huile (°C) | 166,73 | 166,22 |

### Où va l'exergie d'entrée

Bilan d'exergie du gaz entrant dans l'unité (kW et part de Ėx_gas,in), cas de base et cas optimisés :

| Cas | Ėx_gas,in (kW) | Utile, ΔĖx_oil,net | Détruite, Ė_destruction | Perdue avec le gaz de cheminée |
|---|---|---|---|---|
| Cas de base | 7466 | 3730 (50,0 %) | 2825 (37,8 %) | 911 (12,2 %) |
| Optimum du débit d'huile | 7466 | 3756 (50,3 %) | 2715 (36,4 %) | 996 (13,3 %) |
| Optimum du débit de gaz | 7290 | 3650 (50,1 %) | 2764 (37,9 %) | 876 (12,0 %) |
| Optimum de la température d'entrée du gaz | 7291 | 3650 (50,1 %) | 2738 (37,6 %) | 903 (12,4 %) |

### Balayage du facteur de maintien de la charge thermique

Chacun des trois paramètres a été ré-optimisé pour φ = 1,00 ; 0,995 ; 0,99 ; 0,985 ; 0,98 ; 0,975 ; 0,97 et 0,95, toutes les autres contraintes restant inchangées (y compris T_o,out ≤ 177 °C). Les trois objectifs (maximiser η_ex, minimiser Ė_destruction, maximiser ψ) conduisent au même optimum pour chaque paramètre et chaque φ, avec une exception pour le débit de gaz à φ = 0,95 (voir la note ci-dessous). Lorsque la limite active est « Charge thermique », l'optimum a Q = φ·Q_base. La ligne φ = 0,98 est le cas de référence des tableaux précédents.

#### Balayage du débit d'huile

| φ | ṁ_oil* (kg/s) | ΔP* (kPa) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Limite active |
|---|---|---|---|---|---|---|---|---|---|
| 1,000 | 202,78 | 80,0 | 12436 | 176,05 | 166,73 | 56,90 | 2825,3 | 49,96 | – (cas de base) |
| 0,995 | 185,10 | 66,7 | 12374 | 178,02 | 169,05 | 57,22 | 2795,3 | 50,08 | Charge thermique |
| 0,990 | 170,25 | 56,4 | 12312 | 179,99 | 171,34 | 57,51 | 2767,1 | 50,17 | Charge thermique |
| 0,985 | 157,60 | 48,3 | 12250 | 181,96 | 173,61 | 57,79 | 2740,3 | 50,25 | Charge thermique |
| 0,980 | 146,69 | 41,9 | 12188 | 183,93 | 175,86 | 58,05 | 2714,5 | 50,30 | Charge thermique |
| 0,975 | 141,66 | 39,0 | 12156 | 184,94 | 177,00 | 58,17 | 2701,7 | 50,33 | T_o,out = 177 °C |
| 0,970 | 141,66 | 39,0 | 12156 | 184,94 | 177,00 | 58,17 | 2701,7 | 50,33 | T_o,out = 177 °C |
| 0,950 | 141,66 | 39,0 | 12156 | 184,94 | 177,00 | 58,17 | 2701,7 | 50,33 | T_o,out = 177 °C |

<p align="center">
  <img src="images/6_phi_sweep_oil_flow.png" alt="6 - Balayage du facteur de maintien de la charge thermique, débit d'huile" width="900">
  <br>
  <em>Figure 6 : Rendement exergétique (η<sub>ex</sub>), destruction d'exergie (Ė<sub>destruction</sub>) et rendement exergétique global (ψ) à l'optimum du débit d'huile en fonction du facteur de maintien de la charge thermique φ.</em>
</p>

À partir de φ = 0,975, la température de sortie de l'huile atteint la limite de 177 °C à 141,66 kg/s (la limite prend le relais de la charge thermique à φ = 0,977), de sorte que l'optimum ne change plus.

#### Balayage du débit de gaz

| φ | ṁ_gas* (kg/s) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Limite active |
|---|---|---|---|---|---|---|---|---|
| 1,000 | 28,25 | 12436 | 176,05 | 166,73 | 56,90 | 2825,3 | 49,96 | – (cas de base) |
| 0,995 | 28,09 | 12374 | 175,72 | 166,60 | 56,90 | 2810,1 | 49,99 | Charge thermique |
| 0,990 | 27,92 | 12312 | 175,39 | 166,47 | 56,90 | 2794,9 | 50,01 | Charge thermique |
| 0,985 | 27,76 | 12250 | 175,07 | 166,34 | 56,90 | 2779,7 | 50,04 | Charge thermique |
| 0,980 | 27,59 | 12188 | 174,74 | 166,22 | 56,90 | 2764,5 | 50,06 | Charge thermique |
| 0,975 | 27,43 | 12125 | 174,41 | 166,09 | 56,90 | 2749,3 | 50,09 | Charge thermique |
| 0,970 | 27,27 | 12063 | 174,09 | 165,96 | 56,90 | 2734,2 | 50,12 | Charge thermique |
| 0,950 | 26,62 | 11814 | 172,80 | 165,44 | 56,90 | 2673,8 | 50,22 | Charge thermique |

<p align="center">
  <img src="images/7_phi_sweep_gas_flow.png" alt="7 - Balayage du facteur de maintien de la charge thermique, débit de gaz" width="900">
  <br>
  <em>Figure 7 : Rendement exergétique (η<sub>ex</sub>), destruction d'exergie (Ė<sub>destruction</sub>) et rendement exergétique global (ψ) à l'optimum du débit de gaz en fonction du facteur de maintien de la charge thermique φ.</em>
</p>

η_ex est plat par rapport au débit de gaz (56,90 % dans chaque ligne). Pour cette raison, à φ = 0,95, le maximum de η_ex seul se situe à 27,16 kg/s au lieu de 26,62 kg/s, soit un écart de η_ex de moins de 0,01 point de pourcentage.

#### Balayage de la température d'entrée du gaz

| φ | T_g,in* (°C) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Limite active |
|---|---|---|---|---|---|---|---|---|
| 1,000 | 570,00 | 12436 | 176,05 | 166,73 | 56,90 | 2825,3 | 49,96 | – (cas de base) |
| 0,995 | 567,86 | 12374 | 175,88 | 166,60 | 56,96 | 2803,4 | 49,98 | Charge thermique |
| 0,990 | 565,71 | 12312 | 175,70 | 166,47 | 57,02 | 2781,4 | 50,01 | Charge thermique |
| 0,985 | 563,57 | 12250 | 175,53 | 166,34 | 57,08 | 2759,6 | 50,04 | Charge thermique |
| 0,980 | 561,42 | 12188 | 175,35 | 166,22 | 57,14 | 2737,8 | 50,06 | Charge thermique |
| 0,975 | 559,27 | 12125 | 175,17 | 166,09 | 57,20 | 2716,0 | 50,09 | Charge thermique |
| 0,970 | 557,13 | 12063 | 175,00 | 165,96 | 57,26 | 2694,3 | 50,11 | Charge thermique |
| 0,950 | 548,55 | 11814 | 174,30 | 165,44 | 57,51 | 2607,9 | 50,21 | Charge thermique |

<p align="center">
  <img src="images/8_phi_sweep_gas_inlet_temperature.png" alt="8 - Balayage du facteur de maintien de la charge thermique, température d'entrée du gaz" width="900">
  <br>
  <em>Figure 8 : Rendement exergétique (η<sub>ex</sub>), destruction d'exergie (Ė<sub>destruction</sub>) et rendement exergétique global (ψ) à l'optimum de la température d'entrée du gaz en fonction du facteur de maintien de la charge thermique φ.</em>
</p>

#### Comparaison des trois paramètres

Variation par rapport au cas de base à l'optimum de chaque paramètre (cas de base : η_ex = 56,90 %, Ė_destruction = 2825,3 kW, ψ = 49,96 %) :

| φ | Δψ débit d'huile (points de pourcentage) | Δψ débit de gaz (points de pourcentage) | Δψ température d'entrée du gaz (points de pourcentage) | ΔĖ débit d'huile (kW) | ΔĖ débit de gaz (kW) | ΔĖ température d'entrée du gaz (kW) | Δη_ex débit d'huile (points de pourcentage) | Δη_ex débit de gaz (points de pourcentage) | Δη_ex température d'entrée du gaz (points de pourcentage) |
|---|---|---|---|---|---|---|---|---|---|
| 0,995 | +0,12 | +0,03 | +0,02 | −30 | −15 | −22 | +0,32 | 0,00 | +0,06 |
| 0,990 | +0,21 | +0,05 | +0,05 | −58 | −30 | −44 | +0,61 | 0,00 | +0,12 |
| 0,985 | +0,29 | +0,08 | +0,08 | −85 | −46 | −66 | +0,89 | 0,00 | +0,18 |
| 0,980 | +0,34 | +0,10 | +0,10 | −111 | −61 | −88 | +1,15 | 0,00 | +0,24 |
| 0,975 | +0,37 | +0,13 | +0,13 | −124 | −76 | −109 | +1,27 | 0,00 | +0,30 |
| 0,970 | +0,37 | +0,16 | +0,15 | −124 | −91 | −131 | +1,27 | 0,00 | +0,36 |
| 0,950 | +0,37 | +0,26 | +0,25 | −124 | −152 | −217 | +1,27 | 0,00 | +0,61 |

#### Effet de la limite supérieure de température de sortie de l'huile

L'optimum du débit d'huile dépend de la limite supérieure imposée à la température de sortie de l'huile (la température acceptée par les rebouilleurs) autant que de φ. Le tableau donne le débit d'huile le plus bas autorisé par chaque limite, c'est-à-dire là où l'optimum aboutit dès que φ est assez bas :

| Limite de sortie d'huile | Débit d'huile minimal autorisé ṁ_oil (kg/s) | ΔP (kPa) | Charge atteinte (% de Q_base) | η_ex (%) | Ė_destruction (kW) | ψ (%) | T_gas,out (°C) |
|---|---|---|---|---|---|---|---|
| ≤ 177 °C | 141,66 | 39,0 | 97,74 % | 58,17 | 2701,7 | 50,33 | 184,94 |
| ≤ 170 °C | 178,65 | 62,1 | 99,29 % | 57,35 | 2783,4 | 50,12 | 178,84 |

Avec une limite de 177 °C, la charge thermique est la contrainte active jusqu'à φ = 0,977 et le gain est de +0,37 point de pourcentage de ψ. Avec une limite de 170 °C, la température de l'huile prend le relais dès φ = 0,993 et le gain n'est que de +0,16 point de pourcentage. En dessous de ces valeurs de φ, le résultat ne dépend plus de φ.

#### Conclusions du balayage

- **φ sélectionne un point sur une courbe de compromis ; ce n'est pas un résultat.** Chaque ligne sous φ = 1 cède de la charge thermique (62 à 622 kW) en échange d'un faible gain de rendement exergétique : le plus grand gain de ψ, +0,37 point de pourcentage, correspond à environ 28 kW d'exergie pour 280 kW de chaleur cédée.
- **Le débit d'huile présente des rendements décroissants.** Le premier 1 % de charge cédée donne +0,21 point de pourcentage de ψ et le deuxième 1 % seulement +0,13 point de pourcentage. Le gain s'arrête à +0,37 point de pourcentage lorsque la sortie d'huile atteint 177 °C, à 141,66 kg/s (ΔP = 39,0 kPa).
- **Le débit de gaz et la température d'entrée du gaz donnent des gains linéaires mais faibles**, environ +0,05 point de pourcentage de ψ par 1 % de charge. À φ = 0,95, ils atteignent +0,26 et +0,25 point de pourcentage, soit environ 70 % du maximum du débit d'huile ; en extrapolant la tendance linéaire, ils ne l'atteindraient qu'après avoir cédé environ 7 % de la charge.
- **Le débit d'huile est le levier le plus efficace jusqu'à une cession de 5 % de la charge.** Le réduire économise de la puissance de pompage (20,5 à 7,0 kW à 141,66 kg/s) et délivre la chaleur à une huile plus chaude, alors que le débit de gaz et la température d'entrée du gaz ne font que réduire l'exergie fournie.
- **Ė_destruction et η_ex peuvent surestimer le gain.** À φ = 0,95, la température d'entrée du gaz donne la plus forte réduction de Ė_destruction (−217 kW) mais un gain de ψ de seulement +0,25 point de pourcentage, car Ė_destruction diminue quand moins d'exergie entre dans l'unité. Son gain de η_ex (+0,61 point de pourcentage) vaut aussi environ 2,4 fois son gain de ψ. ψ est le plus prudent des trois indicateurs.
- **La limite de sortie de l'huile compte autant que φ** (voir le tableau précédent) : 177 °C permet +0,37 point de pourcentage de ψ et 170 °C seulement +0,16 point de pourcentage.
- **Le côté rebouilleurs n'est pas modélisé.** Si la demande des rebouilleurs est fixe, chaque kW de charge cédé ici doit être fourni par le four de chauffe en aval ; les résultats sont donc un compromis à juger au regard de la charge des rebouilleurs et du coût du combustible, et non une recommandation de réduire la chaleur récupérée.

### Niveau 2 : les trois paramètres ensemble

Au niveau 2, le débit d'huile, le débit de gaz et la température d'entrée du gaz sont simultanément les variables de décision. Les bornes sont celles du tableau du niveau 1, les contraintes sont les mêmes (charge thermique Q ≥ φ · Q_base avec φ = 0,98, température de sortie de l'huile ≤ 177 °C), de même que les trois objectifs. L'essai avec une limite de sortie d'huile de 170 °C est donné à la fin de cette section à titre de sensibilité.

**Résultats (φ = 0,98, limite de sortie d'huile 177 °C)**

| Grandeur | Cas de base | η_ex max. et Ė_destruction min. (même optimum) | ψ max. |
|---|---|---|---|
| Débit d'huile ṁ_oil (kg/s) | 202,78 | 142,04 | 142,04 |
| Perte de charge côté huile (kPa) | 80,0 | 39,3 | 39,3 |
| Débit de gaz ṁ_gas (kg/s) | 28,25 | 33,05 | 24,90 |
| Température d'entrée du gaz T_g,in (°C) | 570 | 520,0 | 619,0 |
| η_ex (%) | 56,90 | 59,49 | 56,92 |
| Ė_destruction (kW) | 2825,3 | 2565,1 | 2851,0 |
| ψ (%) | 49,96 | 49,72 | 50,46 |
| Charge thermique Q (kW) | 12436 | 12188 | 12188 |
| Température de sortie du gaz (°C) | 176,05 | 190,01 | 180,88 |
| Température de sortie de l'huile (°C) | 166,73 | 177,00 | 177,00 |
| Puissance de pompage (kW) | 20,5 | 7,1 | 7,1 |
| Exergie perdue avec le gaz de cheminée (kW) | 911 | 1244 | 848 |
| Limites actives | – | charge thermique, sortie d'huile 177 °C, borne inférieure de T_g,in | charge thermique, sortie d'huile 177 °C |

**Construction de la solution.** La contrainte de charge thermique et la limite de sortie de l'huile sont actives ensemble et fixent toutes deux le débit d'huile : ṁ_oil = φ · Q_base / (c_p,oil · (T_o,out,max − T_o,in)) = 142,04 kg/s. Au niveau 1, où seul le débit d'huile était libre, la limite de charge thermique arrêtait la réduction à 146,69 kg/s, avec une huile sortant à 175,86 °C. Ici, le débit de gaz et la température d'entrée du gaz maintiennent la charge thermique à φ · Q_base, de sorte que le débit d'huile peut baisser davantage, jusqu'à ce que la sortie d'huile atteigne 177 °C (puissance de pompage 7,1 kW contre 7,8 kW au niveau 1). Une fois ṁ_oil fixé, le débit de gaz et la température d'entrée du gaz sont liés par l'exigence de charge thermique Q = φ · Q_base ; l'optimiseur ne choisit donc qu'un point sur une courbe de compromis à une dimension entre les deux :

| ṁ_gas (kg/s) | T_g,in (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Exergie perdue avec le gaz de cheminée (kW) |
|---|---|---|---|---|---|
| 24,90 | 619,0 | 56,92 | 2851,0 | 50,46 | 848 |
| 26,00 | 601,8 | 57,35 | 2801,7 | 50,44 | 900 |
| 27,50 | 580,7 | 57,88 | 2740,8 | 50,37 | 971 |
| 29,00 | 561,9 | 58,37 | 2686,2 | 50,25 | 1043 |
| 31,00 | 539,8 | 58,96 | 2622,0 | 50,02 | 1142 |
| 33,05 | 520,0 | 59,49 | 2565,1 | 49,72 | 1244 |

Le long de cette courbe, η_ex augmente et Ė_destruction diminue à mesure que le débit de gaz croît et que la température d'entrée du gaz baisse, jusqu'à ce que T_g,in atteigne sa borne inférieure de 520 °C. ψ passe par un maximum plat à 24,9 kg/s et 619 °C, puis diminue, parce que le gaz plus abondant et plus froid quitte tout de même l'unité avec plus d'exergie (1244 kW perdus avec le gaz de cheminée à l'optimum de η_ex, 848 kW à l'optimum de ψ, 911 kW dans le cas de base). Le maximum de ψ se situe seulement environ 1 K sous la limite supérieure de 620 °C de la température d'entrée du gaz, et ψ à cette borne est identique à 0,001 point de pourcentage près. Près du maximum, ψ est très plat : une augmentation de 1 kg/s du débit de gaz ne diminue ψ que de 0,013 point de pourcentage ; le débit de gaz et la température d'entrée du gaz exacts de l'optimum de ψ sont donc mal définis, contrairement au débit d'huile.

**Effet de la limite de température de sortie de l'huile sur l'optimum du niveau 2**

| Limite de sortie d'huile | Objectif | ṁ_oil (kg/s) | ṁ_gas (kg/s) | T_g,in (°C) | η_ex (%) | ψ (%) | Ė_destruction (kW) | T_gas,out (°C) | Puissance de pompage (kW) |
|---|---|---|---|---|---|---|---|---|---|
| 177 °C | η_ex et Ė_destruction | 142,04 | 33,05 | 520,0 | 59,49 | 49,72 | 2565,1 | 190,01 | 7,1 |
| 177 °C | ψ | 142,04 | 24,90 | 619,0 | 56,92 | 50,46 | 2851,0 | 180,88 | 7,1 |
| 170 °C | η_ex et Ė_destruction | 176,32 | 32,31 | 520,0 | 58,78 | 49,89 | 2589,7 | 182,46 | 13,5 |
| 170 °C | ψ | 176,32 | 26,61 | 586,8 | 56,94 | 50,23 | 2793,0 | 177,00 | 13,5 |

Avec la limite de 170 °C, le débit d'huile est fixé à 176,32 kg/s au lieu de 142,04 kg/s (la même relation avec une limite de 170 °C), ce qui fait passer la puissance de pompage de 7,1 à 13,5 kW. L'optimum de ψ se situe alors à 26,61 kg/s et 586,8 °C, loin des bornes, et le gain de ψ est plus faible (+0,27 contre +0,50 point de pourcentage).

**Conclusions du niveau 2**

- **Les objectifs ne s'accordent plus.** Au niveau 1, ils conduisaient au même optimum. Ici, η_ex et Ė_destruction retiennent le coin de la courbe de compromis (débit de gaz +17 %, température d'entrée du gaz à sa borne de −50 K), tandis que ψ retient le maximum proche de l'autre extrémité (débit de gaz −11,9 %, température d'entrée du gaz +49,0 K).
- **L'optimum de η_ex et Ė_destruction n'est pas une amélioration.** η_ex augmente de 2,59 points de pourcentage et Ė_destruction diminue de 260 kW (9,2 %), mais ψ (49,72 %) est inférieur au cas de base (49,96 %) et l'exergie perdue avec le gaz de cheminée augmente de 333 kW. À charge thermique égale, un gaz plus froid et plus abondant cède moins d'exergie à l'intérieur de l'unité, ce qui flatte η_ex et Ė_destruction, mais envoie davantage d'exergie à la cheminée.
- **ψ est l'objectif fiable.** Son optimum donne +0,50 point de pourcentage de ψ à la limite de 177 °C (+0,27 point de pourcentage à 170 °C) et réduit de 63 kW l'exergie perdue avec le gaz de cheminée. Sa Ė_destruction (2851,0 kW) est supérieure de 26 kW à celle du cas de base, ce qui montre que minimiser Ė_destruction n'équivaut pas à maximiser ψ.
- **Optimiser les trois paramètres ensemble apporte peu par rapport au débit d'huile seul.** À même φ et même limite, le débit d'huile seul donne +0,34 point de pourcentage de ψ à 177 °C ; le niveau 2 ajoute donc environ +0,16 point de pourcentage. À 170 °C, le débit d'huile seul donne +0,16 point de pourcentage et le niveau 2 +0,27 point de pourcentage, soit un apport d'environ +0,11 point de pourcentage.
- **La solution exige des conditions de gaz que la turbine ne peut peut-être pas fournir.** Le débit de gaz et la température d'entrée du gaz sont fixés par le point de fonctionnement de la turbine et ne sont pas indépendants ; la possibilité d'obtenir les combinaisons optimales (charge partielle, by-pass ou mélange) n'a pas été vérifiée.
- **Le résultat dépend de φ et de la limite de sortie de l'huile**, comme au niveau 1, et le côté rebouilleurs n'est pas modélisé.

### Conclusions de l'optimisation

- **La contrainte de charge thermique décide de l'optimum, pas l'objectif.** Dans les trois essais, la contrainte Q ≥ 0,98 Q_base est active ; les trois objectifs donnent donc la même valeur de chaque paramètre, et les optima ont la même charge thermique (12188 kW). Les autres contraintes ne sont pas actives. La température de sortie de l'huile est la plus proche de sa limite (1,1 K sous 177 °C à l'optimum du débit d'huile).
- **Conserver toute la charge thermique ne laisse rien à optimiser.** Q et Ė_destruction augmentent, et ψ diminue, de façon monotone avec le débit d'huile, le débit de gaz et la température d'entrée du gaz (études 1 à 3 ; η_ex diminue aussi, sauf pour le débit de gaz où il est plat) ; avec Q ≥ Q_base, le cas de base est donc l'optimum pour chacun d'eux. Tout gain d'exergie coûte donc de la charge thermique : les résultats sont un compromis entre charge thermique et rendement exergétique.
- **Le débit d'huile est le seul paramètre à gain significatif.** Le réduire de 202,78 à 146,69 kg/s (ΔP de 80 à 41,9 kPa) augmente η_ex de 1,15 point de pourcentage et ψ de 0,34 point de pourcentage, et diminue Ė_destruction de 111 kW (3,9 %). Le prix est de 249 kW de charge récupérée en moins et d'une sortie d'huile plus chaude de 9,1 K.
- **ψ donne une lecture plus prudente que η_ex.** Le gain de η_ex (1,15 point de pourcentage) vaut environ 3,3 fois le gain de ψ (0,34 point de pourcentage), parce que le gaz sort 7,9 K plus chaud et que l'exergie perdue avec le gaz de cheminée passe de 911 à 996 kW. η_ex ne voit pas cette perte.
- **Le débit de gaz et la température d'entrée du gaz ne donnent aucun gain exploitable.** Ils donnent chacun environ +0,1 point de pourcentage de ψ, et η_ex est inchangé pour le débit de gaz. Ils sont fixés par le point de fonctionnement de la turbine ; les modifier suppose donc un fonctionnement en charge partielle ou un by-pass de gaz, et un by-pass déplace de l'exergie hors de la frontière de l'unité où ψ est évalué.
- **Le niveau 2 confirme que ψ est l'objectif fiable.** Optimisés ensemble, les trois paramètres n'ajoutent qu'environ +0,16 point de pourcentage de ψ au débit d'huile seul (à la limite de 177 °C), et l'optimum de η_ex et Ė_destruction fait passer ψ sous le cas de base.
- **Le côté rebouilleurs n'est pas modélisé.** La température d'entrée de l'huile est maintenue à 141 °C et aucune charge des rebouilleurs n'était disponible. Un débit d'huile plus faible n'est acceptable que si le circuit des rebouilleurs peut fonctionner avec la circulation réduite, et les 249 kW de charge cédés par la WHRU doivent alors être fournis par le four de chauffe en aval. La puissance de pompage économisée (12,8 kW) est bien inférieure à cette valeur.

Le balayage du facteur de maintien de la charge thermique et le niveau 2 ci-dessus montrent comment ces conclusions dépendent de φ et de la limite de sortie de l'huile. Les essais de scénarios sur T0 seront ajoutés ultérieurement.

## Outils

- **Microsoft Excel** : utilisé pour l'établissement du modèle de transfert de chaleur et d'exergie, les tableaux paramétriques et les calculs.
- **Solveur Excel (GRG non linéaire)** : utilisé pour réaliser l'optimisation sous contraintes avec le rapport de sensibilité.
- **Veusz** : utilisé pour les tracés scientifiques de Ė_destruction, η_ex et η_Th pour chaque étude paramétrique, et des objectifs d'optimisation en fonction du facteur de maintien de la charge thermique.

## Compétences

- Modélisation d'échangeurs de chaleur (méthodes ε-NTU et DTLM, résistances thermiques en série et en parallèle sur base de surface à ailettes, variation du coefficient de film avec le débit).
- Analyse exergétique et du second principe d'équipements de récupération de chaleur.
- Optimisation non linéaire sous contraintes (Solveur Excel, GRG non linéaire).
- Études paramétriques et de sensibilité avec des cas de base cohérents
- Gestion des propriétés thermodynamiques des fumées (NIST Shomate) et de l'huile caloporteuse
- Modélisation sous Excel et vérification des résultats.
- Visualisation scientifique de données avec Veusz.
- Documentation technique de résultats d'ingénierie.

## Remarques

- Les données d'entrée sont anonymisées ; aucune donnée confidentielle d'usine ou de fournisseur n'est incluse.
- Ce dépôt n'est qu'un aperçu de certains résultats du modèle développé sous Excel (aucun classeur n'est joint).
- La géométrie installée est fixe ; seuls les paramètres opératoires sont donc considérés.
- Les propriétés du gaz et de l'huile sont constantes dans toutes les études.
- Le facteur de maintien de la charge thermique φ est un choix de modélisation utilisé dans la partie d'optimisation sous contraintes, fait parce qu'aucune donnée de charge des rebouilleurs n'est disponible ; les optima en dépendent directement.
- La limite de température de sortie de l'huile (177 °C) conditionne aussi l'optimum, au niveau 1 comme au niveau 2.
- Toutes les valeurs sont des résultats de modèle et non des mesures d'usine.
