[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Parameterstudie und Optimierung der Gasturbinen-Abhitzerückgewinnungsanlagen (WHRU) G05-GW-23-01 und 02 der Booster-Gasverdichter (Excel), Rhourde-Nouss

**Zentrale Erdgasaufbereitungsanlage Rhourde-Nouss, Südostalgerien**

<p align="center">
  <img src="images/figure1_whru_schematic.png" alt="Schematische Darstellung der Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02" width="900">
  <br>
  <em>Abbildung 1: Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02 der Booster-Gasverdichter, schematische Darstellung (nicht maßstäblich).</em>
</p>



> Dieses Repository ist nur eine Vorschau auf einige Ergebnisse des in Excel entwickelten Modells (es ist keine Arbeitsmappe beigefügt).

## Inhaltsverzeichnis

- [Überblick](#überblick)
- [Methoden](#methoden)
- [Wichtigste Ergebnisse](#wichtigste-ergebnisse)
  - [1 - Gasmassenstrom](#1---variation-des-gasmassenstroms)
  - [2 - Ölmassenstrom](#2---variation-des-ölmassenstroms)
  - [3 - Gaseintrittstemperatur](#3---variation-der-gaseintrittstemperatur)
  - [4 - Referenztemperatur T0](#4---variation-der-referenztemperatur-t0)
  - [5 - Öldruckverlust](#5---variation-des-öldruckverlusts)
  - [Zusammenfassung der Sensitivitäten](#zusammenfassung-der-sensitivitäten)
- [Optimierung](#optimierung-stufen-1-und-2)
  - [Formulierung](#formulierung)
  - [Leistungserhaltungsfaktor](#leistungserhaltungsfaktor)
  - [Ergebnisse: Ölmassenstrom](#1---ölmassenstrom)
  - [Ergebnisse: Gasmassenstrom](#2---gasmassenstrom)
  - [Ergebnisse: Gaseintrittstemperatur](#3---gaseintrittstemperatur)
  - [Variation des Leistungserhaltungsfaktors](#variation-des-leistungserhaltungsfaktors)
    - [Ölmassenstrom](#variation-ölmassenstrom)
    - [Gasmassenstrom](#variation-gasmassenstrom)
    - [Gaseintrittstemperatur](#variation-gaseintrittstemperatur)
    - [Vergleich der drei Parameter](#vergleich-der-drei-parameter)
    - [Einfluss der Obergrenze der Ölaustrittstemperatur](#einfluss-der-obergrenze-der-ölaustrittstemperatur)
    - [Schlussfolgerungen der Variation](#schlussfolgerungen-der-variation)
  - [Stufe 2: die drei Parameter gemeinsam](#stufe-2-die-drei-parameter-gemeinsam)
  - [Schlussfolgerungen der Optimierung](#schlussfolgerungen-der-optimierung)
  - [Schlussfolgerungen](#schlussfolgerungen-der-optimierung)
- [Werkzeuge](#werkzeuge)
- [Kompetenzen](#kompetenzen)
- [Hinweise](#hinweise)

## Überblick

Die Abhitzerückgewinnungsanlagen (WHRU) G05-GW-23-01 und 02 gewinnen Wärme aus dem Abgas der Gasturbinen zurück, die die Booster-Gasverdichter in der zentralen Erdgasaufbereitungsanlage Rhourde-Nouss antreiben. In jeder WHRU erhitzt das heiße Rauchgas den Wärmeträgerölkreislauf, der die Aufkocher der Regenerationskolonne der Sauergasentfernungsanlage (AGRU) versorgt.

Dieses Projekt ist ein Excel-Modell der WHRU, das für den installierten Wärmeübertrager (feste Geometrie) bewertet, wie die Betriebsparameter Folgendes beeinflussen:

- die **Exergievernichtung**, Ė_Destruction (kW),
- den **exergetischen Wirkungsgrad**, η_ex (%),
- den **exergetischen Gesamtwirkungsgrad**, ψ (%), der zusätzlich die mit dem Kaminabgas verlorene Exergie anrechnet,
- den **thermischen Wirkungsgrad**, η_Th (%).

Fünf Studien, bei denen jeweils nur ein Parameter variiert wurde, wurden um einen gemeinsamen Basisfall durchgeführt: Abgasmassenstrom, Wärmeträgerölmassenstrom, Abgaseintrittstemperatur, Referenztemperatur (Umgebungstemperatur) T0 und öldruckseitiger Druckverlust ΔP. Für jeden Fall wurde das Wärmeübertragungsproblem mit der ε-NTU-Methode gelöst, und die Exergiebilanz sowie die Wirkungsgrade wurden aus den resultierenden Temperaturen und Drücken ausgewertet. Dasselbe Modell wurde anschließend für eine Optimierung unter Nebenbedingungen der drei Betriebsparameter verwendet, auf die die Anlage Einfluss nehmen kann (Ölmassenstrom, Gasmassenstrom und Gaseintrittstemperatur), zunächst einzeln und dann gemeinsam, bei fester Geometrie des Wärmeübertragers.

**Ergebnisse des Basisfalls** (T0 = 25 °C)

| Größe | Wert |
|---|---|
| Wärmeleistung Q | 12436 kW |
| UA (gesamt, beide Rohrgruppen) | 82,5 kW/K |
| Wirksamkeit ε / NTU | 0,918 / 2,61 |
| Gasaustrittstemperatur | 176,05 °C |
| Ölaustrittstemperatur | 166,73 °C |
| Exergievernichtung Ė_destruction | 2825,3 kW |
| Exergetischer Wirkungsgrad η_ex | 56,90 % |
| Exergetischer Gesamtwirkungsgrad ψ | 49,96 % |
| Thermischer Wirkungsgrad η_Th | 72,28 % |

**Wichtigste Erkenntnisse**

- Die Exergievernichtung wird von der übertragenen Wärmeleistung und vom Temperaturabstand zwischen Gas und Öl bestimmt: Sie steigt über den Bereich des Gasmassenstroms um etwa 45,5 % und über den Bereich der Gaseintrittstemperatur um etwa 44,0 %.
- Der thermische Wirkungsgrad ist gleich ε × (T_g,in − T_o,in)/(T_g,in − T0). Er sinkt um 4,1 Prozentpunkte, wenn der Gasmassenstrom von −20 % auf +20 % steigt (der Wärmekapazitätsstrom des Gases wächst schneller als UA), und steigt über den Bereich des Ölmassenstroms nur um 1,6 Prozentpunkte.
- Die Referenztemperatur T0 hat den stärksten Einfluss auf beide Wirkungsgrade (η_ex sinkt um 11,0 Prozentpunkte und η_Th steigt um 5,3 Prozentpunkte zwischen 5 und 45 °C), es handelt sich jedoch um eine Änderung des Referenzzustands und nicht des Anlagenverhaltens.
- Ein niedrigerer Ölmassenstrom (niedrigerer ΔP) verbessert η_ex und ψ, auf Kosten einer geringeren Wärmeleistung und einer höheren Ölaustrittstemperatur.
- Optimierung (Stufe 1): Wenn die Wärmeleistung höchstens um 2 % sinken darf, bringt nur der Ölmassenstrom einen nennenswerten Gewinn (η_ex 56,90 → 58,05 %, ψ 49,96 → 50,30 %, Ė_destruction −111 kW), erzielt durch Absenken des Ölmassenstroms von 202,8 auf 146,7 kg/s. In allen Fällen ist die Wärmeleistungsbedingung die bindende; das Ergebnis ist daher ein Zielkonflikt zwischen Wärmeleistung und exergetischem Wirkungsgrad und keine kostenlose Verbesserung.
- Variation des Leistungserhaltungsfaktors: Lässt man die Wärmeleistung um 0,5 % bis 5 % sinken (φ = 0,995 bis 0,95), so wächst der Gewinn beim Ölmassenstrom mit abnehmendem Grenznutzen und sättigt bei +0,37 Prozentpunkten ψ, sobald die Ölaustrittstemperatur 177 °C erreicht, während die Gewinne durch Gasmassenstrom und Gaseintrittstemperatur linear wachsen (etwa +0,05 Prozentpunkte ψ je 1 % aufgegebener Wärmeleistung) und bis zu 5 % unter diesem Wert bleiben.
- Optimierung (Stufe 2): Die gemeinsame Optimierung von Ölmassenstrom, Gasmassenstrom und Gaseintrittstemperatur bei φ = 0,98 (Obergrenze der Ölaustrittstemperatur 177 °C) steigert ψ um +0,50 Prozentpunkte, gegenüber +0,34 allein durch den Ölmassenstrom. Das Maximieren von η_ex oder das Minimieren von Ė_destruction liefert eine andere Lösung (mehr Gasmassenstrom, Gaseintrittstemperatur an der unteren Schranke), die ψ unter den Basisfall senkt; ψ ist daher die verlässliche Zielgröße.

## Methoden

### Basisfall

Alle Studien variieren einen einzelnen Parameter und halten jede andere Eingangsgröße auf dem unten angegebenen Basiswert.

| Eingangsgröße | Basiswert |
|---|---|
| Abgasmassenstrom | 28,25 kg/s |
| Abgaseintrittstemperatur | 570 °C (843,15 K) |
| Wärmeträgerölmassenstrom | 202,78 kg/s |
| Öleintrittstemperatur | 141 °C |
| Druckverlust auf der Ölseite | 80 kPa |
| Referenztemperatur (Umgebungstemperatur) T0 | 25 °C (298,15 K) |
| Referenzdruck P0 | 101,325 kPa |

**Fluideigenschaften.** Das Abgas ist ein Turbinenabgasgemisch (hauptsächlich N2, O2, CO2, H2O und Spuren unverbrannter Kohlenwasserstoffe), dessen spezifische Wärmekapazität aus den NIST-Shomate-Gleichungen für jede Komponente ermittelt und massengemittelt wurde: c_p,gas = 1,1175 kJ/(kg·K), R_mix = 0,2932 kJ/(kg·K). Das Wärmeträgeröl hat eigene Kennwerte, die aus den Stoffwertetabellen von Therminol® 55 entnommen und auf die Öleigenschaften bei den Betriebsbedingungen der Anlage interpoliert wurden. (Die Stoffwerte sind in allen Studien konstant.)

### Wärmeübertragungsmodell (ε-NTU)

Für jeden Fall wird die folgende Rechenkette neu berechnet (der Gasstrom ist der Strom mit dem kleineren Wärmekapazitätsstrom):

$$C_g = \dot m_g \cdot c_{p,g},\qquad C_o = \dot m_o \cdot c_{p,o},\qquad C_r = \frac{C_{min}}{C_{max}}$$

Der Wärmeübertrager hat zwei Rohrgruppen mit unterschiedlichen berippten Flächen. Jede Gruppe ist eine Reihenschaltung von Widerständen (in K/kW), bezogen auf ihre eigene Fläche, und die Gruppen arbeiten parallel, sodass sich ihre Leitwerte addieren:

$$R_{group} = R_{gas} + R_{wall} + R_{fouling} + R_{oil},\qquad UA = \sum_{groups} \frac{1}{R_{group}},\qquad NTU = \frac{UA}{C_{min}}$$

$$R_{gas} = \frac{1}{\eta_o \cdot h_o \cdot A_o},\quad R_{oil} = \frac{1}{h_i \cdot A_i},\quad R_{fouling} = \frac{R_{f,i}}{A_i},\quad R_{wall} = \frac{\ln(D_o/D_i)}{2\pi \cdot k \cdot L}$$

Dabei ist η_o der rippenkorrigierte Oberflächenwirkungsgrad der Gasseite und A_o die berippte Außenfläche; alle Widerstände sind auf dieselbe Gruppe bezogen.

$$Q = \varepsilon \cdot C_{min} \cdot \left(T_{g,in} - T_{o,in}\right),\qquad T_{g,out} = T_{g,in} - \frac{Q}{C_g},\qquad T_{o,out} = T_{o,in} + \frac{Q}{C_o}$$

Dabei ist ε die aus NTU und C_r ermittelte Gegenstrom-Wirksamkeit. Die Filmwiderstände hängen vom Massenstrom ihres jeweiligen Stroms ab: Der gasseitige Widerstand skaliert mit ṁ_g^−0,65 und der ölseitige Filmkoeffizient mit ṁ_o^0,8 (turbulente Strömung). UA, NTU und ε wurden daher bei jeder Änderung eines Massenstroms neu berechnet. Die ölseitige Filmtemperatur am heißen Ende der ersten Rohrgruppe wird zusätzlich als Grenzwertprüfung ausgewertet.

### Leistungskennzahlen

**Thermischer Wirkungsgrad**: die vom Öl aufgenommene Wärmeleistung, geteilt durch die maximale Wärme, die das Gas abgeben könnte, wenn es auf die Referenztemperatur abgekühlt würde.

$$\eta_{Th} = \frac{Q}{\dot m_g \cdot c_{p,g} \cdot \left(T_{g,in} - T_0\right)} = \varepsilon \cdot \frac{T_{g,in} - T_{o,in}}{T_{g,in} - T_0}$$

Bei gegebener Öleintrittstemperatur kann dieser Wirkungsgrad den Wert $(T_{g,in} - T_{o,in})/(T_{g,in} - T_0)$ nicht überschreiten, der im Basisfall etwa 78,7 % beträgt.

**Exergievernichtung und exergetischer Wirkungsgrad**: Die Stromexergien sind thermomechanisch, mit konstanten spezifischen Wärmekapazitäten. Die vom Öl aufgenommene Exergie wird abzüglich der hydraulischen Arbeit (Pumparbeit) ṁ_oil·ΔP/ρ_oil angesetzt, die im Basisfall etwa 20,5 kW beträgt.

$$\Delta\dot{E}x_{oil,net} = \dot m_o \cdot c_{p,o}\left[(T_{o,out}-T_{o,in}) - T_0\ln\frac{T_{o,out}}{T_{o,in}}\right] - \frac{\dot m_o \cdot \Delta P}{\rho_{oil}}$$

$$\Delta\dot{E}x_{gas} = \dot m_g\left\lbrace c_{p,g}\left[(T_{g,in}-T_{g,out}) - T_0\ln\frac{T_{g,in}}{T_{g,out}}\right] + R_{mix} \cdot T_0\ln\frac{P_{g,in}}{P_0}\right\rbrace $$

$$\dot E_{Destruc} = \Delta\dot{E}x_{gas} - \Delta\dot{E}x_{oil,net},\qquad \eta_{ex} = \frac{\Delta\dot{E}x_{oil,net}}{\Delta\dot{E}x_{gas}}$$

Der Gaseintrittsdruck ist P0 zuzüglich eines gasseitigen Druckverlusts, der mit ṁ_g² und mit der absoluten Gastemperatur skaliert; das Gas verlässt die Anlage bei P0.

**Exergetischer Gesamtwirkungsgrad ψ**: η_ex setzt die Nutzexergie ins Verhältnis zu der Exergie, die das Gas abgibt, und ignoriert daher die Exergie, die mit dem Kaminabgas austritt. ψ setzt dieselbe Nutzexergie ins Verhältnis zur gesamten Exergie, die mit dem Abgas in die Anlage eintritt:

$$\psi = \frac{\Delta\dot{E}x_{oil,net}}{\dot{E}x_{gas,in}} = \eta_{ex} \cdot \frac{\Delta\dot{E}x_{gas}}{\dot{E}x_{gas,in}} = 1 - \frac{\dot E_{destruc} + \dot{E}x_{stack}}{\dot{E}x_{gas,in}}$$

Ėx_gas,in ist die Strömungsexergie des Abgases am WHRU-Eintritt bezogen auf (T0, P0), und Ėx_stack = Ėx_gas,in − ΔĖx_gas ist die Exergie des die Anlage verlassenden Gases. Im Basisfall teilen sich die mit dem Gas eintretenden 7466 kW auf in 50,0 % Nutzexergie, die das Öl aufnimmt, 37,8 % vernichtete Exergie und 12,2 % mit dem Kaminabgas verlorene Exergie. Eine Änderung, die das Gas lediglich heißer austreten lässt, kann η_ex erhöhen, ohne ψ zu erhöhen; daher ist ψ die bevorzugte Zielgröße für die Optimierung.

### Öldruckverlust und Ölmassenstrom

Die Geometrie des Wärmeübertragers ist fest; der Ölmassenstrom folgt daher aus dem ölseitigen Druckverlust über ein auf den Basisfall bezogenes Potenzgesetz:

$$\dot m_{oil} = \dot m_{ref}\left(\frac{\Delta P}{\Delta P_{ref}}\right)^{1/n},\qquad \dot m_{ref} = 202{,}78\ \text{kg/s},\ \Delta P_{ref} = 80\ \text{kPa},\ n = 2$$

Der Exponent n = 2 entspricht einer voll turbulenten Strömung.

### Studiendesign

| # | Parameter | Bereich | Basisfall | Punkte | Schrittweite |
|---|---|---|---|---|---|
| 1 | Abgasmassenstrom | 22,6 bis 33,9 kg/s (−20 % bis +20 %) | 28,25 kg/s | 21 | 0,565 kg/s |
| 2 | Wärmeträgerölmassenstrom | 162,2 bis 243,3 kg/s (−20 % bis +20 %) | 202,78 kg/s | 21 | etwa 4,06 kg/s |
| 3 | Abgaseintrittstemperatur | 520 bis 620 °C (−50 K bis +50 K) | 570 °C | 21 | 5 K |
| 4 | Referenztemperatur T0 | 5 bis 45 °C (278,15 bis 318,15 K) | 25 °C | 21 | 2 K |
| 5 | Öldruckverlust ΔP | 35 bis 135 kPa (134,1 bis 263,4 kg/s) | 80 kPa | 21 | 5 kPa |

Was in jeder Studie neu berechnet wurde:

1. **Gasmassenstrom**: Wärmekapazitätsstrom des Gases, gasseitiger Filmwiderstand, UA, NTU, ε, Q, beide Austrittstemperaturen, Gaseintrittsdruck, anschließend Exergien und Wirkungsgrade.
2. **Ölmassenstrom**: ölseitiger Filmwiderstand, UA, NTU, ε, Q, beide Austrittstemperaturen, Öldruckverlust, anschließend Exergien und Wirkungsgrade.
3. **Gaseintrittstemperatur**: Q und beide Austrittstemperaturen (UA, NTU und ε ändern sich nicht, da die Stoffwerte konstant sind), anschließend Exergien und Wirkungsgrade.
4. **Referenztemperatur T0**: nur die Exergiegrößen und die Definitionen der Wirkungsgrade. Die Wärmeübertragungsrechnung (UA, ε, Q, Austrittstemperaturen) hängt nicht von T0 ab und wurde daher einmal gelöst.
5. **Öldruckverlust**: der Ölmassenstrom aus dem obigen Potenzgesetz, anschließend dieselbe Rechenkette wie in Studie 2.

### Konsistenzprüfungen

- η_Th muss in jedem Fall unter der thermodynamischen Obergrenze (T_g,in − T_o,in)/(T_g,in − T0) bleiben und gleich ε mal dieser Obergrenze sein.
- Ė_destruction = ΔĖx_gas − ΔĖx_oil,net; die Exergieänderungen von Gas und Öl wurden auf die erwartete Skalierung mit Wärmeleistung und Temperaturen geprüft.
- Die Trends wurden mit analytischen Erwartungen verglichen: Ė_destruc linear in T0 (Steigung Ṡ_gen = 9,41 kW/K, zuzüglich des konstanten Pumpterms von 20,5 kW) und η_Th ∝ 1/(T_g,in − T0) bei festem Q.

## Wichtigste Ergebnisse

In jeder Abbildung zeigt die linke rote Kurve den Verlauf der Exergievernichtung Ė_Destruction über dem veränderten Betriebsparameter. Die Kurven rechts zeigen den Verlauf des exergetischen Wirkungsgrads η_ex (rot) und des thermischen Wirkungsgrads η_Th (blau) über dem veränderten Betriebsparameter. Die Tabellen geben zusätzlich die Wärmeleistung Q und den exergetischen Gesamtwirkungsgrad ψ an.

### 1 - Variation des Gasmassenstroms

Der Abgasmassenstrom wurde um −20 % bis +20 % um 28,25 kg/s variiert.

<p align="center">
  <img src="images/1_gas_flow_variation.png.png" alt="1 - Variation des Gasmassenstroms" width="900">
  <br>
  <em>Abbildung 1: Exergetischer Wirkungsgrad (η<sub>ex</sub>), thermischer Wirkungsgrad (η<sub>Th</sub>) und Exergievernichtung (Ė<sub>destruction</sub>) in Abhängigkeit von der Variation des Abgasmassenstroms.</em>
</p>

| Punkt | Gasmassenstrom (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginn (−20 %) | 22,6 | 10228 | 2296,4 | 56,86 | 50,78 | 74,31 |
| Basisfall | 28,25 | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Ende (+20 %) | 33,9 | 14491 | 3342,3 | 56,82 | 48,97 | 70,19 |

- Die **Exergievernichtung** steigt nahezu linear (+45,5 % vom niedrigsten zum höchsten Massenstrom). Die Wärmeleistung wächst um etwa 42 % bei ähnlichem Temperaturabstand, sodass mehr Irreversibilität erzeugt wird. Die Steigung flacht leicht ab (von 53,5 auf 51,2 kW pro Schritt), da die Wirksamkeit sinkt.
- Der **exergetische Wirkungsgrad** ist gegenüber dem Gasmassenstrom nahezu unempfindlich (56,86 bis 56,82 %, mit einem flachen Maximum von 56,90 % um den Basisfall): Über den Bereich steigt die Ölaustrittstemperatur um 8,8 K und die Gasaustrittstemperatur um 22,5 K, und ΔĖx_oil,net und ΔĖx_gas wachsen proportional.
- Der **exergetische Gesamtwirkungsgrad** sinkt um 1,81 Prozentpunkte, weil das Gas heißer austritt und die mit dem Kaminabgas verlorene Exergie sich fast verdoppelt (von 637 auf 1242 kW).
- Der **thermische Wirkungsgrad** sinkt um 4,12 Prozentpunkte. Die Wirksamkeit fällt von 0,944 auf 0,892, weil UA (75,5 bis 88,4 kW/K) langsamer wächst als der Wärmekapazitätsstrom des Gases.

### 2 - Variation des Ölmassenstroms

Der Wärmeträgerölmassenstrom wurde um −20 % bis +20 % um 202,78 kg/s variiert, wobei der ölseitige Filmwiderstand bei jedem Massenstrom neu berechnet wurde.

<p align="center">
  <img src="images/2_oil_flow_variation.png.png" alt="2 - Variation des Ölmassenstroms" width="900">
  <br>
  <em>Abbildung 2: Exergetischer Wirkungsgrad (η<sub>ex</sub>), thermischer Wirkungsgrad (η<sub>Th</sub>) und Exergievernichtung (Ė<sub>destruction</sub>) in Abhängigkeit von der Variation des Wärmeträgerölmassenstroms.</em>
</p>

| Punkt | Ölmassenstrom (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginn (−20 %) | 162,2 | 12274 | 2750,4 | 57,69 | 50,22 | 71,34 |
| Basisfall | 202,78 | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Ende (+20 %) | 243,3 | 12545 | 2885,3 | 56,23 | 49,64 | 72,91 |

- Die **Exergievernichtung** steigt um 4,9 %, und die Kurve flacht bei hohem Massenstrom ab (von 8,6 auf 5,6 kW pro Schritt). Ein größerer Ölmassenstrom verringert die Temperaturerhöhung des Öls (31,7 K auf 21,6 K), sodass die Wärmeleistung bei einer niedrigeren mittleren Öltemperatur aufgenommen wird und der Temperaturabstand zwischen Gas und Öl wächst.
- Der **exergetische Wirkungsgrad** sinkt (1,46 Prozentpunkte) aus demselben Grund, und die Pumpleistung steigt von 10,5 auf 35,5 kW.
- Der **exergetische Gesamtwirkungsgrad** sinkt um 0,58 Prozentpunkte: Die vom Öl aufgenommene Nettoexergie nimmt ab, während auch die Kaminexergie sinkt (von 966 auf 874 kW), da das Gas kühler austritt.
- Der **thermische Wirkungsgrad** steigt um 1,58 Prozentpunkte. Ein höherer Ölmassenstrom verbessert den ölseitigen Filmkoeffizienten, sodass UA von 78,7 auf 85,3 kW/K und die Wirksamkeit von 0,906 auf 0,926 steigt; der Gewinn bleibt begrenzt, weil das Gas der Strom mit der kleineren Wärmekapazität ist.

Ein niedrigerer Ölmassenstrom verbessert den exergetischen Wirkungsgrad, erhöht aber die Ölaustrittstemperatur (bis 172,7 °C bei −20 %) und die Ölfilmtemperatur (268 °C bei −20 % gegenüber 251 °C im Basisfall), die durch die thermische Stabilität des Öls und die Auslegungstemperatur der Aufkocher begrenzt sind.

### 3 - Variation der Gaseintrittstemperatur

Die Abgaseintrittstemperatur wurde um −50 K bis +50 K um 570 °C variiert.

<p align="center">
  <img src="images/3_gas_inlet_temperature_variation.png.png" alt="3 - Variation der Gaseintrittstemperatur" width="900">
  <br>
  <em>Abbildung 3: Exergetischer Wirkungsgrad (η<sub>ex</sub>), thermischer Wirkungsgrad (η<sub>Th</sub>) und Exergievernichtung (Ė<sub>destruction</sub>) in Abhängigkeit von der Variation der Abgaseintrittstemperatur.</em>
</p>

| Punkt | Gaseintrittstemperatur | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginn (−50 K) | 520 °C (793 K) | 10987 | 2326,3 | 58,40 | 50,56 | 70,31 |
| Basisfall | 570 °C (843 K) | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Ende (+50 K) | 620 °C (893 K) | 13886 | 3350,1 | 55,63 | 49,39 | 73,93 |

- Die **Exergievernichtung** steigt über den Bereich um etwa 44 %, und die Steigung wächst mit der Temperatur (48,6 auf 53,5 kW pro Schritt). Ein heißeres Gas überträgt mehr Wärme und vergrößert den Temperaturabstand zwischen Gas und Öl, sodass mehr Entropie erzeugt wird.
- Der **exergetische Wirkungsgrad** sinkt um etwa 2,8 Prozentpunkte aus demselben Grund: Die Wärme wird über einen größeren Temperaturunterschied übertragen. ψ sinkt um 1,17 Prozentpunkte.
- Der **thermische Wirkungsgrad** steigt (3,62 Prozentpunkte) mit abnehmender Steigung. Die Wirksamkeit ist konstant (0,918), da UA, C_r und NTU nicht von der Gastemperatur abhängen; η_Th folgt daher der Obergrenze (T_g,in − T_o,in)/(T_g,in − T0), die von 76,6 % auf 80,5 % steigt.

### 4 - Variation der Referenztemperatur T0

Die Referenztemperatur wurde von 5 bis 45 °C um 25 °C variiert. Nur der Referenzzustand ändert sich; die Wärmeübertragungsrechnung ist in jedem Fall dieselbe.

<p align="center">
  <img src="images/4_reference_temperature_T0_variation.png.png" alt="4 - Variation der Referenztemperatur T0" width="900">
  <br>
  <em>Abbildung 4: Exergetischer Wirkungsgrad (η<sub>ex</sub>), thermischer Wirkungsgrad (η<sub>Th</sub>) und Exergievernichtung (Ė<sub>destruction</sub>) in Abhängigkeit von der Variation der Referenztemperatur T<sub>0</sub>.</em>
</p>

| Punkt | T0 | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|
| Beginn | 5 °C (278,15 K) | 12436 | 2637,2 | 62,05 | 52,97 | 69,73 |
| Basisfall | 25 °C (298,15 K) | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Ende | 45 °C (318,15 K) | 12436 | 3013,5 | 51,09 | 46,06 | 75,04 |

- Der **thermische Wirkungsgrad** steigt (5,31 Prozentpunkte), weil die Wärmeleistung unverändert bleibt, während die maximale Wärme, die das Gas bei Abkühlung auf T0 abgeben könnte, kleiner wird. Dies ist eine Änderung der Referenz und keine tatsächliche Verbesserung der Anlage.
- Die **Exergievernichtung** steigt linear mit T0 (etwa 9,4 kW pro K), da sie gleich T0 mal der Entropieerzeugungsrate (9,41 kW/K) zuzüglich eines konstanten Terms in Höhe der Pumpleistung (20,5 kW) ist.
- Der **exergetische Wirkungsgrad** sinkt (etwa 0,27 Prozentpunkte pro K), weil eine wärmere Umgebung die Exergie der an das Öl (141 bis 167 °C) abgegebenen Wärme stärker verringert als die des heißen Gases. ψ sinkt über den Bereich um 6,92 Prozentpunkte.

Der angegebene exergetische Wirkungsgrad sollte daher stets zusammen mit der verwendeten Referenztemperatur (hier 25 °C) genannt werden.

### 5 - Variation des Öldruckverlusts

Der ölseitige Druckverlust wurde von 35 bis 135 kPa variiert. Der zugehörige Ölmassenstrom folgt aus dem Potenzgesetz mit n = 2, und die Wärmeübertragungsrechenkette wurde an jedem Punkt neu berechnet.

<p align="center">
  <img src="images/5_oil_pressure_drop_variation.png.png" alt="5 - Variation des Öldruckverlusts" width="900">
  <br>
  <em>Abbildung 5: Exergetischer Wirkungsgrad (η<sub>ex</sub>), thermischer Wirkungsgrad (η<sub>Th</sub>) und Exergievernichtung (Ė<sub>destruction</sub>) in Abhängigkeit von der Variation des Öldruckverlusts (ΔP).</em>
</p>

| Punkt | ΔP (kPa) | Ölmassenstrom (kg/s) | Q (kW) | Ė_destruction (kW) | η_ex (%) | ψ (%) | η_Th (%) |
|---|---|---|---|---|---|---|---|
| Beginn | 35 | 134,1 | 12104 | 2681,0 | 58,37 | 50,36 | 70,35 |
| Basisfall | 80 | 202,78 | 12436 | 2825,3 | 56,90 | 49,96 | 72,28 |
| Ende | 135 | 263,4 | 12586 | 2912,3 | 55,91 | 49,46 | 73,16 |

- Die **Exergievernichtung** steigt um etwa 8,6 % (+231 kW), und die Kurve flacht bei hohem ΔP ab (von 25,1 auf 6,5 kW pro Schritt). Der höhere Massenstrom verringert die Temperaturerhöhung des Öls und damit die mittlere Temperatur, bei der das Öl die Wärme aufnimmt. Der Druckverlustterm liefert einen kleinen Beitrag (etwa 6 kW bei 35 kPa bis etwa 45 kW bei 135 kPa).
- Der **exergetische Wirkungsgrad** sinkt aus denselben Gründen um 2,47 Prozentpunkte, mit abnehmenden Änderungen bei höherem ΔP; ψ sinkt um 0,90 Prozentpunkte.
- Der **thermische Wirkungsgrad** steigt um 2,81 Prozentpunkte, weil die Wirksamkeit von 0,894 auf 0,929 steigt, da sich der ölseitige Filmkoeffizient verbessert, mit abnehmendem Zuwachs. Die Ölaustrittstemperatur sinkt von 178,9 auf 161,0 °C.

Ein höherer ΔP bringt daher wenig thermischen Nutzen (4,0 % mehr Wärmeleistung über den gesamten Bereich) und kostet exergetischen Wirkungsgrad und Pumpleistung. Der niedrigste ΔP, der die Öl-Austritts- und Filmtemperaturen innerhalb ihrer Grenzen hält, ist der naheliegende Kandidat für den Optimierungsschritt.

### Zusammenfassung der Sensitivitäten

Änderung vom Anfang bis zum Ende jedes Variationsbereichs:

| # | Parameter (Bereich) | Δ Q | Δ Ė_destruction | Δ η_ex | Δ ψ | Δ η_Th |
|---|---|---|---|---|---|---|
| 1 | Gasmassenstrom (22,6 bis 33,9 kg/s) | +41,7 % | +45,5 % | −0,03 Prozentpunkte | −1,81 Prozentpunkte | −4,12 Prozentpunkte |
| 2 | Ölmassenstrom (162,2 bis 243,3 kg/s) | +2,2 % | +4,9 % | −1,46 Prozentpunkte | −0,58 Prozentpunkte | +1,58 Prozentpunkte |
| 3 | Gaseintrittstemperatur (520 bis 620 °C) | +26,4 % | +44,0 % | −2,77 Prozentpunkte | −1,17 Prozentpunkte | +3,62 Prozentpunkte |
| 4 | T0 (5 bis 45 °C) | 0 % | +14,3 % | −10,97 Prozentpunkte | −6,92 Prozentpunkte | +5,31 Prozentpunkte |
| 5 | Öl-ΔP (35 bis 135 kPa) | +4,0 % | +8,6 % | −2,47 Prozentpunkte | −0,90 Prozentpunkte | +2,81 Prozentpunkte |

## Optimierung (Stufen 1 und 2)

### Formulierung

Die installierte Geometrie ist fest, daher sind die Entscheidungsvariablen ausschließlich Betriebsparameter. In Stufe 1 wird jeder der drei Parameter, auf die die Anlage Einfluss nehmen kann, einzeln optimiert, wobei die übrigen Eingangsgrößen auf dem Basiswert und T0 = 25 °C liegen. Stufe 2 optimiert die drei Parameter gemeinsam. Das Modell wird mit dem Excel-Solver (Verfahren GRG Nichtlinear) gelöst, und jeder Parameter wird für drei Zielgrößen optimiert, jeweils nacheinander:

1. den exergetischen Wirkungsgrad η_ex maximieren,
2. die Exergievernichtung Ė_destruction minimieren,
3. den exergetischen Gesamtwirkungsgrad ψ maximieren.

| Entscheidungsvariable | Basisfall | Schranken |
|---|---|---|
| Ölmassenstrom ṁ_oil | 202,78 kg/s (ΔP = 80 kPa) | 134,1 bis 263,4 kg/s (ΔP = 35 bis 135 kPa) |
| Gasmassenstrom ṁ_gas | 28,25 kg/s | 22,6 bis 33,9 kg/s (±20 %) |
| Gaseintrittstemperatur T_g,in | 570 °C | 520 bis 620 °C (±50 K) |

Da keine Daten zur Aufkocher-Wärmeleistung vorliegen, wird die Leistung, die die Anlage weiterhin erbringen muss, relativ zur Wärmeleistung des Basisfalls ausgedrückt. Für jeden Fall gelten dieselben Nebenbedingungen:

| Nebenbedingung | Grenzwert |
|---|---|
| Leistungserhaltung | Q ≥ φ × Q_base, mit φ = 0,98 im Referenzfall (höchstens 2 % unter der Wärmeleistung des Basisfalls) und φ variiert von 1,00 bis 0,95 |
| Ölaustrittstemperatur, untere Grenze | T_o,out ≥ T_o,out,base − 2 K |
| Ölaustrittstemperatur, obere Grenze | T_o,out ≤ 177 °C (an den Aufkochern geforderte Temperatur) |
| Ölfilmtemperatur | ≤ 320 °C (Modellgrenze am heißen Ende der ersten Rohrgruppe) |
| Reynolds-Zahl auf der Ölseite | Re ≥ 10 000 (voll turbulente Strömung) |
| Gasaustrittstemperatur | T_g,out ≥ 120 °C |

### Leistungserhaltungsfaktor

**Definition.** Der Leistungserhaltungsfaktor φ ist der Anteil der Wärmeleistung des Basisfalls, den die optimierte Anlage weiterhin an das Öl abgeben muss:

$$Q \ge \varphi \cdot Q_{base},\qquad Q_{base} = 12436\ \text{kW}$$

Q_base ist die Wärmeleistung im Betriebspunkt des Basisfalls. φ ist weder eine Entscheidungsvariable noch ein Ergebnis: Es ist ein Parameter, den der Ingenieur vor dem Start der Optimierung wählt. φ = 1 bedeutet „die volle Wärmeleistung des Basisfalls beibehalten“ und φ = 0,98 bedeutet „die Wärmeleistung darf um bis zu 2 % sinken“. Die folgenden Tabellen verwenden φ = 0,98 als Referenzfall, und die [Variation des Leistungserhaltungsfaktors](#variation-des-leistungserhaltungsfaktors) variiert ihn von 1,00 bis 0,95.

**Warum er nötig ist.** Die drei Zielgrößen (η_ex, Ė_destruction und ψ) messen, wie gut die Exergie genutzt wird. Keine von ihnen sagt aus, ob die Aufkocher noch die benötigte Wärme erhalten, und eine Aufkocher-Wärmeleistung liegt nicht vor. φ vertritt diese Anforderung: „mindestens den Anteil φ von dem zurückgewinnen, was die Anlage heute zurückgewinnt“. Ohne ihn würde der Optimierer jeden Parameter einfach bis an seine Schranke fahren, denn in den Studien 1 bis 3 senkt jede Änderung, die die Exergiekennzahlen verbessert, auch die zurückgewonnene Wärmeleistung.

**Wie er in der Optimierung wirkt.**

1. Die Nebenbedingung Q ≥ φ·Q_base legt den zulässigen Bereich fest. Jeder Parameter darf sich nur so weit von seinem Basiswert entfernen, bis die Wärmeleistung φ·Q_base erreicht.
2. Da sich die Zielgrößen weiter verbessern, wenn Wärmeleistung aufgegeben wird, liegt das Optimum auf dem Rand Q = φ·Q_base (die Nebenbedingung ist „aktiv“), sofern nicht zuvor eine andere Grenze erreicht wird: die Obergrenze der Ölaustrittstemperatur von 177 °C oder eine Variablenschranke.
3. φ legt daher fest, wie weit entlang des Zielkonflikts zwischen Wärmeleistung und exergetischem Wirkungsgrad das Optimum liegt. Er ändert nicht das Modell, sondern nur den ausgewählten Punkt. Im Sensitivitätsbericht des Solvers ist der Lagrange-Multiplikator dieser Nebenbedingung der Grenzgewinn je aufgegebenem kW Wärmeleistung (nahe φ = 0,98 für den Ölmassenstrom etwa 0,08 Prozentpunkte ψ je 100 kW).

**Wärmeleistung, die für jeden Wert von φ aufgegeben werden darf** (Q_base = 12436 kW):

| φ | Mindestwärmeleistung φ·Q_base (kW) | Aufgebbare Wärmeleistung (kW) | Anteil an Q_base |
|---|---|---|---|
| 1,000 | 12436 | 0 | 0,0 % |
| 0,995 | 12374 | 62 | 0,5 % |
| 0,990 | 12312 | 124 | 1,0 % |
| 0,985 | 12250 | 187 | 1,5 % |
| 0,980 | 12188 | 249 | 2,0 % |
| 0,975 | 12125 | 311 | 2,5 % |
| 0,970 | 12063 | 373 | 3,0 % |
| 0,950 | 11814 | 622 | 5,0 % |

**Zusammenhang mit dem befeuerten Erhitzer (eine Schlussfolgerung, keine Anlagendaten).** Das Modell enthält nur die WHRU; φ begrenzt daher die Wärmeleistung der WHRU und nicht die Aufkocher-Wärmeleistung D. Benötigen die Aufkocher eine feste Wärmeleistung D und hebt der nachgeschaltete befeuerte Erhitzer (Fired Heater) das Öl vom WHRU-Austritt auf die geforderte Vorlauftemperatur an, so liefert der befeuerte Erhitzer D − Q, und eine Absenkung von φ verlagert genau (1 − φ)·Q_base an Wärmeleistung auf ihn. Als Größenordnung gelte: Das Öl verlässt den befeuerten Erhitzer mit 177 °C und kehrt mit 141 °C bei Basis-Ölmassenstrom zur WHRU zurück; der Ölkreislauf führt dann D = ṁ_oil · c_p,oil · (177 − 141) ≈ 17,4 MW, wovon die WHRU etwa 71 % und der befeuerte Erhitzer etwa 29 % (4963 kW) liefert.

| φ | WHRU-Wärmeleistung φ·Q_base (kW) | Anteil der WHRU an D | Wärmeleistung des befeuerten Erhitzers D − Q (kW) | Befeuerter Erhitzer im Vergleich zum Basisfall |
|---|---|---|---|---|
| 1,000 | 12436 | 71,5 % | 4963 | 0 |
| 0,995 | 12374 | 71,1 % | 5025 | +62 kW (+1,3 %) |
| 0,990 | 12312 | 70,8 % | 5088 | +124 kW (+2,5 %) |
| 0,985 | 12250 | 70,4 % | 5150 | +187 kW (+3,8 %) |
| 0,980 | 12188 | 70,0 % | 5212 | +249 kW (+5,0 %) |
| 0,975 | 12125 | 69,7 % | 5274 | +311 kW (+6,3 %) |
| 0,970 | 12063 | 69,3 % | 5336 | +373 kW (+7,5 %) |
| 0,950 | 11814 | 67,9 % | 5585 | +622 kW (+12,5 %) |

- φ ist nicht der Anteil der WHRU an D. Bei φ = 1 beträgt dieser Anteil etwa 71 %, nicht 100 %; φ ist der Anteil der eigenen Basis-Wärmeleistung der WHRU, der beibehalten wird.
- Die Aufteilung gilt nur, wenn D fest bleibt. Beim Ölmassenstrom des Optimums für φ = 0,98 (146,7 kg/s) würde dasselbe D eine Ölrücklauftemperatur von etwa 127 °C statt 141 °C bedeuten, was das Modell nicht abbildet, weil die Öleintrittstemperatur festgelegt ist.
- Die Temperaturen 177 °C und 141 °C sind die in diesem Modell verwendeten. Die tatsächliche Aufkocher-Wärmeleistung muss diese Schätzung ersetzen, bevor die Tabelle für Entscheidungen herangezogen wird.

**Wie er die Ergebnisse beeinflusst.**

- **Bei φ = 1 wird nichts gewonnen.** Der Basisfall ist das Optimum, da Q steigt und ψ sinkt, jeweils monoton mit jedem der drei Parameter.
- **Eine Absenkung von φ verbessert die Exergiekennzahlen stets, aber der Gewinn unterscheidet sich je nach Parameter.** Beim Ölmassenstrom wächst er mit abnehmendem Grenznutzen und endet, wenn die Ölaustrittstemperatur 177 °C erreicht (φ ≈ 0,977); unterhalb dieses Werts hat φ keine Wirkung. Beim Gasmassenstrom und bei der Gaseintrittstemperatur wächst er linear mit der aufgegebenen Wärmeleistung.
- **Die Optimalwerte verschieben sich mit φ.** So sinkt beispielsweise das Optimum des Ölmassenstroms von 202,8 kg/s bei φ = 1 auf 146,7 kg/s bei φ = 0,98 und das Optimum der Gaseintrittstemperatur von 570 °C auf 561,4 °C.
- **Die Rangfolge der Parameter könnte sich bei größeren Wärmeleistungsverlusten ändern.** Im untersuchten Bereich (bis φ = 0,95) ist der Ölmassenstrom der wirksamste Hebel. Gasmassenstrom und Gaseintrittstemperatur gewinnen weiter linear hinzu und würden erst ab einem Wärmeleistungsverlust von etwa 7 % aufholen (lineare Extrapolation).
- **Seine Wirkung konkurriert mit der Grenze der Ölaustrittstemperatur.** Die verwendete Grenze (hier 177 °C) kann ebenso wichtig sein wie φ, siehe [Einfluss der Obergrenze der Ölaustrittstemperatur](#einfluss-der-obergrenze-der-ölaustrittstemperatur).

**Was φ nicht ist.** Er ist kein Wirkungsgrad und nicht der thermische Wirkungsgrad η_Th, der die Wärmeleistung geteilt durch die Wärme ist, die das Gas bis auf T0 abgeben könnte. Er ist auch keine Aussage, dass die Aufkocher zufriedengestellt sind. Eine Änderung von 2 % liegt wahrscheinlich in der Größenordnung der Unsicherheit einer modellbasierten Schätzung der Wärmeleistung; Unterschiede dieser Größe sollten daher nicht als genaue Vorhersagen gelesen werden. Sobald die Aufkocher-Wärmeleistung verfügbar ist, wird die φ-Nebenbedingung durch die tatsächliche Wärmeleistungsanforderung und die Zielgröße durch die Kosten für Brennstoff und Pumpleistung ersetzt.

### 1 - Ölmassenstrom

Entscheidungsvariable: ṁ_oil. Alle drei Zielgrößen führen zum selben Optimum.

| Größe | Basisfall | Optimierter Fall |
|---|---|---|
| Ölmassenstrom (kg/s) | 202,78 | 146,69 |
| Öldruckverlust (kPa) | 80,0 | 41,9 |
| η_ex, maximiert (%) | 56,90 | 58,05 |
| Ė_destruction, minimiert (kW) | 2825,3 | 2714,5 |
| ψ, maximiert (%) | 49,96 | 50,30 |
| Wärmeleistung Q (kW) | 12436 | 12188 |
| Gasaustrittstemperatur (°C) | 176,05 | 183,93 |
| Ölaustrittstemperatur (°C) | 166,73 | 175,86 |

Der Ölmassenstrom sinkt um 28 %, die Pumpleistung von 20,5 auf 7,8 kW, und das Öl tritt 9,1 K heißer aus, immer noch 1,1 K unter der Grenze von 177 °C.

### 2 - Gasmassenstrom

Entscheidungsvariable: ṁ_gas. Alle drei Zielgrößen führen zum selben Optimum.

| Größe | Basisfall | Optimierter Fall |
|---|---|---|
| Gasmassenstrom (kg/s) | 28,25 | 27,59 |
| η_ex, maximiert (%) | 56,90 | 56,90 |
| Ė_destruction, minimiert (kW) | 2825,3 | 2764,5 |
| ψ, maximiert (%) | 49,96 | 50,06 |
| Wärmeleistung Q (kW) | 12436 | 12188 |
| Gasaustrittstemperatur (°C) | 176,05 | 174,74 |
| Ölaustrittstemperatur (°C) | 166,73 | 166,22 |

η_ex ist praktisch unabhängig vom Gasmassenstrom (56,86 bis 56,82 % über den gesamten Bereich); für diese Zielgröße fährt der Optimierer daher lediglich bis an die Wärmeleistungsgrenze; der Gewinn ist nicht signifikant.

### 3 - Gaseintrittstemperatur

Entscheidungsvariable: T_g,in. Alle drei Zielgrößen führen zum selben Optimum.

| Größe | Basisfall | Optimierter Fall |
|---|---|---|
| Gaseintrittstemperatur (°C) | 570 | 561,42 |
| η_ex, maximiert (%) | 56,90 | 57,14 |
| Ė_destruction, minimiert (kW) | 2825,3 | 2737,8 |
| ψ, maximiert (%) | 49,96 | 50,06 |
| Wärmeleistung Q (kW) | 12436 | 12188 |
| Gasaustrittstemperatur (°C) | 176,05 | 175,35 |
| Ölaustrittstemperatur (°C) | 166,73 | 166,22 |

### Wohin die Eintrittsexergie fließt

Exergiebilanz des in die Anlage eintretenden Gases (kW und Anteil an Ėx_gas,in), Basisfall und optimierte Fälle:

| Fall | Ėx_gas,in (kW) | Nutzexergie, ΔĖx_oil,net | Vernichtet, Ė_destruction | Mit dem Kaminabgas verloren |
|---|---|---|---|---|
| Basisfall | 7466 | 3730 (50,0 %) | 2825 (37,8 %) | 911 (12,2 %) |
| Optimum Ölmassenstrom | 7466 | 3756 (50,3 %) | 2715 (36,4 %) | 996 (13,3 %) |
| Optimum Gasmassenstrom | 7290 | 3650 (50,1 %) | 2764 (37,9 %) | 876 (12,0 %) |
| Optimum Gaseintrittstemperatur | 7291 | 3650 (50,1 %) | 2738 (37,6 %) | 903 (12,4 %) |

### Variation des Leistungserhaltungsfaktors

Jeder der drei Parameter wurde für φ = 1,00; 0,995; 0,99; 0,985; 0,98; 0,975; 0,97 und 0,95 neu optimiert, wobei alle übrigen Nebenbedingungen unverändert blieben (einschließlich T_o,out ≤ 177 °C). Die drei Zielgrößen (η_ex maximieren, Ė_destruction minimieren, ψ maximieren) führen für jeden Parameter und jedes φ zum selben Optimum, mit einer Ausnahme beim Gasmassenstrom bei φ = 0,95 (siehe Hinweis unten). Wo die aktive Grenze „Wärmeleistung“ lautet, gilt für das Optimum Q = φ·Q_base. Die Zeile φ = 0,98 ist der Referenzfall der vorherigen Tabellen.

#### Variation: Ölmassenstrom

| φ | ṁ_oil* (kg/s) | ΔP* (kPa) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Aktive Grenze |
|---|---|---|---|---|---|---|---|---|---|
| 1,000 | 202,78 | 80,0 | 12436 | 176,05 | 166,73 | 56,90 | 2825,3 | 49,96 | – (Basisfall) |
| 0,995 | 185,10 | 66,7 | 12374 | 178,02 | 169,05 | 57,22 | 2795,3 | 50,08 | Wärmeleistung |
| 0,990 | 170,25 | 56,4 | 12312 | 179,99 | 171,34 | 57,51 | 2767,1 | 50,17 | Wärmeleistung |
| 0,985 | 157,60 | 48,3 | 12250 | 181,96 | 173,61 | 57,79 | 2740,3 | 50,25 | Wärmeleistung |
| 0,980 | 146,69 | 41,9 | 12188 | 183,93 | 175,86 | 58,05 | 2714,5 | 50,30 | Wärmeleistung |
| 0,975 | 141,66 | 39,0 | 12156 | 184,94 | 177,00 | 58,17 | 2701,7 | 50,33 | T_o,out = 177 °C |
| 0,970 | 141,66 | 39,0 | 12156 | 184,94 | 177,00 | 58,17 | 2701,7 | 50,33 | T_o,out = 177 °C |
| 0,950 | 141,66 | 39,0 | 12156 | 184,94 | 177,00 | 58,17 | 2701,7 | 50,33 | T_o,out = 177 °C |

<p align="center">
  <img src="images/6_phi_sweep_oil_flow.png" alt="6 - Variation des Leistungserhaltungsfaktors, Ölmassenstrom" width="900">
  <br>
  <em>Abbildung 6: Exergetischer Wirkungsgrad (η<sub>ex</sub>), Exergievernichtung (Ė<sub>destruction</sub>) und exergetischer Gesamtwirkungsgrad (ψ) im Optimum des Ölmassenstroms in Abhängigkeit vom Leistungserhaltungsfaktor φ.</em>
</p>

Ab φ = 0,975 erreicht die Ölaustrittstemperatur die Grenze von 177 °C bei 141,66 kg/s (die Grenze löst die Wärmeleistungsbedingung bei φ = 0,977 ab), sodass sich das Optimum nicht mehr ändert.

#### Variation: Gasmassenstrom

| φ | ṁ_gas* (kg/s) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Aktive Grenze |
|---|---|---|---|---|---|---|---|---|
| 1,000 | 28,25 | 12436 | 176,05 | 166,73 | 56,90 | 2825,3 | 49,96 | – (Basisfall) |
| 0,995 | 28,09 | 12374 | 175,72 | 166,60 | 56,90 | 2810,1 | 49,99 | Wärmeleistung |
| 0,990 | 27,92 | 12312 | 175,39 | 166,47 | 56,90 | 2794,9 | 50,01 | Wärmeleistung |
| 0,985 | 27,76 | 12250 | 175,07 | 166,34 | 56,90 | 2779,7 | 50,04 | Wärmeleistung |
| 0,980 | 27,59 | 12188 | 174,74 | 166,22 | 56,90 | 2764,5 | 50,06 | Wärmeleistung |
| 0,975 | 27,43 | 12125 | 174,41 | 166,09 | 56,90 | 2749,3 | 50,09 | Wärmeleistung |
| 0,970 | 27,27 | 12063 | 174,09 | 165,96 | 56,90 | 2734,2 | 50,12 | Wärmeleistung |
| 0,950 | 26,62 | 11814 | 172,80 | 165,44 | 56,90 | 2673,8 | 50,22 | Wärmeleistung |

<p align="center">
  <img src="images/7_phi_sweep_gas_flow.png" alt="7 - Variation des Leistungserhaltungsfaktors, Gasmassenstrom" width="900">
  <br>
  <em>Abbildung 7: Exergetischer Wirkungsgrad (η<sub>ex</sub>), Exergievernichtung (Ė<sub>destruction</sub>) und exergetischer Gesamtwirkungsgrad (ψ) im Optimum des Gasmassenstroms in Abhängigkeit vom Leistungserhaltungsfaktor φ.</em>
</p>

η_ex verläuft über dem Gasmassenstrom flach (56,90 % in jeder Zeile). Aus diesem Grund liegt bei φ = 0,95 das Maximum von η_ex allein bei 27,16 kg/s statt bei 26,62 kg/s, ein Unterschied in η_ex von weniger als 0,01 Prozentpunkten.

#### Variation: Gaseintrittstemperatur

| φ | T_g,in* (°C) | Q (kW) | T_gas,out (°C) | T_oil,out (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Aktive Grenze |
|---|---|---|---|---|---|---|---|---|
| 1,000 | 570,00 | 12436 | 176,05 | 166,73 | 56,90 | 2825,3 | 49,96 | – (Basisfall) |
| 0,995 | 567,86 | 12374 | 175,88 | 166,60 | 56,96 | 2803,4 | 49,98 | Wärmeleistung |
| 0,990 | 565,71 | 12312 | 175,70 | 166,47 | 57,02 | 2781,4 | 50,01 | Wärmeleistung |
| 0,985 | 563,57 | 12250 | 175,53 | 166,34 | 57,08 | 2759,6 | 50,04 | Wärmeleistung |
| 0,980 | 561,42 | 12188 | 175,35 | 166,22 | 57,14 | 2737,8 | 50,06 | Wärmeleistung |
| 0,975 | 559,27 | 12125 | 175,17 | 166,09 | 57,20 | 2716,0 | 50,09 | Wärmeleistung |
| 0,970 | 557,13 | 12063 | 175,00 | 165,96 | 57,26 | 2694,3 | 50,11 | Wärmeleistung |
| 0,950 | 548,55 | 11814 | 174,30 | 165,44 | 57,51 | 2607,9 | 50,21 | Wärmeleistung |

<p align="center">
  <img src="images/8_phi_sweep_gas_inlet_temperature.png" alt="8 - Variation des Leistungserhaltungsfaktors, Gaseintrittstemperatur" width="900">
  <br>
  <em>Abbildung 8: Exergetischer Wirkungsgrad (η<sub>ex</sub>), Exergievernichtung (Ė<sub>destruction</sub>) und exergetischer Gesamtwirkungsgrad (ψ) im Optimum der Gaseintrittstemperatur in Abhängigkeit vom Leistungserhaltungsfaktor φ.</em>
</p>

#### Vergleich der drei Parameter

Änderung gegenüber dem Basisfall im Optimum jedes Parameters (Basisfall: η_ex = 56,90 %, Ė_destruction = 2825,3 kW, ψ = 49,96 %):

| φ | Δψ Ölmassenstrom (Prozentpunkte) | Δψ Gasmassenstrom (Prozentpunkte) | Δψ Gaseintrittstemperatur (Prozentpunkte) | ΔĖ Ölmassenstrom (kW) | ΔĖ Gasmassenstrom (kW) | ΔĖ Gaseintrittstemperatur (kW) | Δη_ex Ölmassenstrom (Prozentpunkte) | Δη_ex Gasmassenstrom (Prozentpunkte) | Δη_ex Gaseintrittstemperatur (Prozentpunkte) |
|---|---|---|---|---|---|---|---|---|---|
| 0,995 | +0,12 | +0,03 | +0,02 | −30 | −15 | −22 | +0,32 | 0,00 | +0,06 |
| 0,990 | +0,21 | +0,05 | +0,05 | −58 | −30 | −44 | +0,61 | 0,00 | +0,12 |
| 0,985 | +0,29 | +0,08 | +0,08 | −85 | −46 | −66 | +0,89 | 0,00 | +0,18 |
| 0,980 | +0,34 | +0,10 | +0,10 | −111 | −61 | −88 | +1,15 | 0,00 | +0,24 |
| 0,975 | +0,37 | +0,13 | +0,13 | −124 | −76 | −109 | +1,27 | 0,00 | +0,30 |
| 0,970 | +0,37 | +0,16 | +0,15 | −124 | −91 | −131 | +1,27 | 0,00 | +0,36 |
| 0,950 | +0,37 | +0,26 | +0,25 | −124 | −152 | −217 | +1,27 | 0,00 | +0,61 |

#### Einfluss der Obergrenze der Ölaustrittstemperatur

Das Optimum des Ölmassenstroms hängt von der Obergrenze der Ölaustrittstemperatur (der von den Aufkochern akzeptierten Temperatur) ebenso ab wie von φ. Die Tabelle gibt den niedrigsten durch jede Grenze zulässigen Ölmassenstrom an; dort endet das Optimum, sobald φ niedrig genug ist:

| Obergrenze Ölaustritt | Niedrigster zulässiger ṁ_oil (kg/s) | ΔP (kPa) | Erreichte Wärmeleistung (% von Q_base) | η_ex (%) | Ė_destruction (kW) | ψ (%) | T_gas,out (°C) |
|---|---|---|---|---|---|---|---|
| ≤ 177 °C | 141,66 | 39,0 | 97,74 % | 58,17 | 2701,7 | 50,33 | 184,94 |
| ≤ 170 °C | 178,65 | 62,1 | 99,29 % | 57,35 | 2783,4 | 50,12 | 178,84 |

Bei einer Grenze von 177 °C ist die Wärmeleistung bis hinunter zu φ = 0,977 die aktive Nebenbedingung, und der Gewinn beträgt +0,37 Prozentpunkte ψ. Bei einer Grenze von 170 °C übernimmt die Öltemperatur bereits bei φ = 0,993 die Begrenzung, und der Gewinn beträgt nur +0,16 Prozentpunkte. Unterhalb dieser Werte von φ hängt das Ergebnis nicht mehr von φ ab.

#### Schlussfolgerungen der Variation

- **φ wählt einen Punkt auf einer Zielkonfliktkurve; er ist kein Ergebnis.** Jede Zeile unterhalb von φ = 1 gibt Wärmeleistung auf (62 bis 622 kW) im Austausch für einen kleinen Gewinn an exergetischem Wirkungsgrad: Der größte ψ-Gewinn, +0,37 Prozentpunkte, entspricht etwa 28 kW Exergie für 280 kW aufgegebene Wärme.
- **Der Ölmassenstrom hat einen abnehmenden Grenznutzen.** Die ersten 1 % aufgegebener Wärmeleistung bringen +0,21 Prozentpunkte ψ und die zweiten 1 % nur +0,13 Prozentpunkte. Der Gewinn endet bei +0,37 Prozentpunkten, wenn der Ölaustritt 177 °C erreicht, bei 141,66 kg/s (ΔP = 39,0 kPa).
- **Gasmassenstrom und Gaseintrittstemperatur liefern lineare, aber kleine Gewinne**, etwa +0,05 Prozentpunkte ψ je 1 % Wärmeleistung. Bei φ = 0,95 erreichen sie +0,26 und +0,25 Prozentpunkte, etwa 70 % des Maximums des Ölmassenstroms; bei Extrapolation des linearen Trends würden sie dieses erst nach Aufgabe von etwa 7 % der Wärmeleistung erreichen.
- **Der Ölmassenstrom ist bis zu einem Wärmeleistungsverlust von 5 % der wirksamste Hebel.** Seine Absenkung spart Pumpleistung (20,5 auf 7,0 kW bei 141,66 kg/s) und überträgt die Wärme an ein heißeres Öl, während Gasmassenstrom und Gaseintrittstemperatur lediglich die zugeführte Exergie verringern.
- **Ė_destruction und η_ex können den Gewinn überzeichnen.** Bei φ = 0,95 liefert die Gaseintrittstemperatur die größte Verringerung von Ė_destruction (−217 kW), aber nur einen ψ-Gewinn von +0,25 Prozentpunkten, weil Ė_destruction sinkt, wenn weniger Exergie in die Anlage eintritt. Ihr η_ex-Gewinn (+0,61 Prozentpunkte) ist außerdem etwa 2,4-mal so groß wie ihr ψ-Gewinn. ψ ist die konservativste der drei Kennzahlen.
- **Die Ölaustrittsgrenze ist ebenso wichtig wie φ** (siehe vorherige Tabelle): 177 °C erlauben +0,37 Prozentpunkte ψ und 170 °C nur +0,16 Prozentpunkte.
- **Die Aufkocherseite ist nicht modelliert.** Ist der Aufkocherbedarf fest, muss jedes hier aufgegebene kW Wärmeleistung vom nachgeschalteten befeuerten Erhitzer geliefert werden; die Ergebnisse sind daher ein Zielkonflikt, der anhand der Aufkocher-Wärmeleistung und der Brennstoffkosten zu beurteilen ist, und keine Empfehlung, die zurückgewonnene Wärme zu verringern.

### Stufe 2: die drei Parameter gemeinsam

In Stufe 2 sind der Ölmassenstrom, der Gasmassenstrom und die Gaseintrittstemperatur gleichzeitig Entscheidungsvariablen. Die Schranken sind die der Tabelle in Stufe 1, die Nebenbedingungen sind dieselben (Wärmeleistung Q ≥ φ · Q_base mit φ = 0,98, Ölaustrittstemperatur ≤ 177 °C), und ebenso die drei Zielgrößen. Der Lauf mit einer Obergrenze der Ölaustrittstemperatur von 170 °C wird am Ende dieses Abschnitts als Sensitivität angegeben.

**Ergebnisse (φ = 0,98, Obergrenze der Ölaustrittstemperatur 177 °C)**

| Größe | Basisfall | η_ex max. und Ė_destruction min. (gleiches Optimum) | ψ max. |
|---|---|---|---|
| Ölmassenstrom ṁ_oil (kg/s) | 202,78 | 142,04 | 142,04 |
| Öldruckverlust (kPa) | 80,0 | 39,3 | 39,3 |
| Gasmassenstrom ṁ_gas (kg/s) | 28,25 | 33,05 | 24,90 |
| Gaseintrittstemperatur T_g,in (°C) | 570 | 520,0 | 619,0 |
| η_ex (%) | 56,90 | 59,49 | 56,92 |
| Ė_destruction (kW) | 2825,3 | 2565,1 | 2851,0 |
| ψ (%) | 49,96 | 49,72 | 50,46 |
| Wärmeleistung Q (kW) | 12436 | 12188 | 12188 |
| Gasaustrittstemperatur (°C) | 176,05 | 190,01 | 180,88 |
| Ölaustrittstemperatur (°C) | 166,73 | 177,00 | 177,00 |
| Pumpleistung (kW) | 20,5 | 7,1 | 7,1 |
| Mit dem Kaminabgas verlorene Exergie (kW) | 911 | 1244 | 848 |
| Aktive Grenzen | – | Wärmeleistung, Ölaustritt 177 °C, untere Schranke von T_g,in | Wärmeleistung, Ölaustritt 177 °C |

**Wie die Lösung zustande kommt.** Die Wärmeleistungsbedingung und die Obergrenze der Ölaustrittstemperatur sind gemeinsam aktiv und legen beide den Ölmassenstrom fest: ṁ_oil = φ · Q_base / (c_p,oil · (T_o,out,max − T_o,in)) = 142,04 kg/s. In Stufe 1, wo nur der Ölmassenstrom frei war, stoppte die Wärmeleistungsgrenze die Absenkung bei 146,69 kg/s, wobei das Öl mit 175,86 °C austrat. Hier halten Gasmassenstrom und Gaseintrittstemperatur die Wärmeleistung bei φ · Q_base, sodass der Ölmassenstrom weiter sinken kann, bis der Ölaustritt 177 °C erreicht (Pumpleistung 7,1 kW gegenüber 7,8 kW in Stufe 1). Sobald ṁ_oil festliegt, sind Gasmassenstrom und Gaseintrittstemperatur durch die Wärmeleistungsanforderung Q = φ · Q_base verknüpft, sodass der Optimierer nur noch einen Punkt auf einer eindimensionalen Zielkonfliktkurve zwischen beiden wählt:

| ṁ_gas (kg/s) | T_g,in (°C) | η_ex (%) | Ė_destruction (kW) | ψ (%) | Mit dem Kaminabgas verlorene Exergie (kW) |
|---|---|---|---|---|---|
| 24,90 | 619,0 | 56,92 | 2851,0 | 50,46 | 848 |
| 26,00 | 601,8 | 57,35 | 2801,7 | 50,44 | 900 |
| 27,50 | 580,7 | 57,88 | 2740,8 | 50,37 | 971 |
| 29,00 | 561,9 | 58,37 | 2686,2 | 50,25 | 1043 |
| 31,00 | 539,8 | 58,96 | 2622,0 | 50,02 | 1142 |
| 33,05 | 520,0 | 59,49 | 2565,1 | 49,72 | 1244 |

Entlang dieser Kurve steigt η_ex und Ė_destruction sinkt, wenn der Gasmassenstrom zunimmt und die Gaseintrittstemperatur abnimmt, bis T_g,in ihre untere Schranke von 520 °C erreicht. ψ durchläuft ein flaches Maximum bei 24,9 kg/s und 619 °C und nimmt dann ab, weil der größere und kältere Gasstrom die Anlage immer noch mit mehr Exergie verlässt (1244 kW mit dem Kaminabgas verloren im η_ex-Optimum, 848 kW im ψ-Optimum, 911 kW im Basisfall). Das ψ-Maximum liegt nur etwa 1 K unter der Obergrenze der Gaseintrittstemperatur von 620 °C, und ψ an dieser Schranke ist bis auf 0,001 Prozentpunkte gleich. In der Nähe des Maximums ist ψ sehr flach: Eine Erhöhung des Gasmassenstroms um 1 kg/s senkt ψ nur um 0,013 Prozentpunkte, sodass der genaue Gasmassenstrom und die genaue Gaseintrittstemperatur des ψ-Optimums schlecht bestimmt sind, der Ölmassenstrom dagegen nicht.

**Einfluss der Obergrenze der Ölaustrittstemperatur auf das Optimum von Stufe 2**

| Obergrenze Ölaustritt | Zielgröße | ṁ_oil (kg/s) | ṁ_gas (kg/s) | T_g,in (°C) | η_ex (%) | ψ (%) | Ė_destruction (kW) | T_gas,out (°C) | Pumpleistung (kW) |
|---|---|---|---|---|---|---|---|---|---|
| 177 °C | η_ex und Ė_destruction | 142,04 | 33,05 | 520,0 | 59,49 | 49,72 | 2565,1 | 190,01 | 7,1 |
| 177 °C | ψ | 142,04 | 24,90 | 619,0 | 56,92 | 50,46 | 2851,0 | 180,88 | 7,1 |
| 170 °C | η_ex und Ė_destruction | 176,32 | 32,31 | 520,0 | 58,78 | 49,89 | 2589,7 | 182,46 | 13,5 |
| 170 °C | ψ | 176,32 | 26,61 | 586,8 | 56,94 | 50,23 | 2793,0 | 177,00 | 13,5 |

Bei der Grenze von 170 °C liegt der Ölmassenstrom stattdessen bei 176,32 kg/s statt 142,04 kg/s fest (dieselbe Beziehung mit einer Grenze von 170 °C), was die Pumpleistung von 7,1 auf 13,5 kW erhöht. Das ψ-Optimum liegt dann bei 26,61 kg/s und 586,8 °C, abseits der Schranken, und der Gewinn an ψ ist kleiner (+0,27 gegenüber +0,50 Prozentpunkten).

**Schlussfolgerungen zu Stufe 2**

- **Die Zielgrößen stimmen nicht mehr überein.** In Stufe 1 führten sie zum selben Optimum. Hier wählen η_ex und Ė_destruction die Ecke der Zielkonfliktkurve (Gasmassenstrom +17 %, Gaseintrittstemperatur an ihrer Schranke von −50 K), während ψ das Maximum nahe dem anderen Ende wählt (Gasmassenstrom −11,9 %, Gaseintrittstemperatur +49,0 K).
- **Das Optimum von η_ex und Ė_destruction ist keine Verbesserung.** η_ex steigt um 2,59 Prozentpunkte und Ė_destruction sinkt um 260 kW (9,2 %), aber ψ (49,72 %) liegt unter dem Basisfall (49,96 %), und die mit dem Kaminabgas verlorene Exergie steigt um 333 kW. Bei gleicher Wärmeleistung gibt ein kälterer und größerer Gasstrom innerhalb der Anlage weniger Exergie ab, was η_ex und Ė_destruction beschönigt, aber mehr Exergie in den Kamin schickt.
- **ψ ist die verlässliche Zielgröße.** Sein Optimum liefert +0,50 Prozentpunkte ψ bei der Grenze von 177 °C (+0,27 Prozentpunkte bei 170 °C) und senkt die mit dem Kaminabgas verlorene Exergie um 63 kW. Seine Ė_destruction (2851,0 kW) liegt 26 kW über dem Basisfall, was zeigt, dass das Minimieren von Ė_destruction nicht gleichbedeutend mit dem Maximieren von ψ ist.
- **Die gemeinsame Optimierung der drei Parameter bringt gegenüber dem Ölmassenstrom allein wenig.** Bei gleichem φ und gleicher Grenze liefert der Ölmassenstrom allein +0,34 Prozentpunkte ψ bei 177 °C, Stufe 2 fügt also etwa +0,16 Prozentpunkte hinzu. Bei 170 °C liefert der Ölmassenstrom allein +0,16 Prozentpunkte und Stufe 2 +0,27 Prozentpunkte, ein Zuwachs von etwa +0,11 Prozentpunkten.
- **Die Lösung erfordert Gasbedingungen, die die Turbine möglicherweise nicht liefern kann.** Gasmassenstrom und Gaseintrittstemperatur werden vom Betriebspunkt der Turbine bestimmt und sind nicht unabhängig; ob die optimalen Kombinationen erreichbar sind (Teillast, Bypass oder Mischung), wurde nicht geprüft.
- **Das Ergebnis hängt von φ und von der Grenze der Ölaustrittstemperatur ab**, wie in Stufe 1, und die Aufkocherseite ist nicht modelliert.

### Schlussfolgerungen der Optimierung

- **Die Wärmeleistungsbedingung entscheidet über das Optimum, nicht die Zielgröße.** In allen drei Läufen ist die Nebenbedingung Q ≥ 0,98 Q_base aktiv, sodass die drei Zielgrößen für jeden Parameter denselben Wert liefern und die Optima dieselbe Wärmeleistung haben (12188 kW). Die übrigen Nebenbedingungen sind nicht aktiv. Die Ölaustrittstemperatur kommt ihrer Grenze am nächsten (1,1 K unter 177 °C im Optimum des Ölmassenstroms).
- **Wird die volle Wärmeleistung beibehalten, bleibt nichts zu optimieren.** Q und Ė_destruction steigen und ψ sinkt monoton mit dem Ölmassenstrom, dem Gasmassenstrom und der Gaseintrittstemperatur (Studien 1 bis 3; auch η_ex sinkt, außer beim Gasmassenstrom, wo er flach verläuft), sodass bei Q ≥ Q_base der Basisfall für jeden von ihnen das Optimum ist. Jeder Exergiegewinn kostet daher Wärmeleistung: Die Ergebnisse sind ein Zielkonflikt zwischen Wärmeleistung und exergetischem Wirkungsgrad.
- **Der Ölmassenstrom ist der einzige Parameter mit einem nennenswerten Gewinn.** Seine Absenkung von 202,78 auf 146,69 kg/s (ΔP von 80 auf 41,9 kPa) erhöht η_ex um 1,15 Prozentpunkte und ψ um 0,34 Prozentpunkte und senkt Ė_destruction um 111 kW (3,9 %). Der Preis sind 249 kW weniger zurückgewonnene Wärmeleistung und ein um 9,1 K heißerer Ölaustritt.
- **ψ liefert ein konservativeres Bild als η_ex.** Der η_ex-Gewinn (1,15 Prozentpunkte) ist etwa 3,3-mal so groß wie der ψ-Gewinn (0,34 Prozentpunkte), weil das Gas 7,9 K heißer austritt und die mit dem Kaminabgas verlorene Exergie von 911 auf 996 kW steigt. η_ex erkennt diesen Verlust nicht.
- **Gasmassenstrom und Gaseintrittstemperatur liefern keinen umsetzbaren Gewinn.** Sie ergeben jeweils etwa +0,1 Prozentpunkte ψ, und η_ex bleibt beim Gasmassenstrom unverändert. Sie werden vom Betriebspunkt der Turbine bestimmt; sie zu ändern bedeutet daher Teillastbetrieb oder einen Gas-Bypass, und ein Bypass verlagert Exergie außerhalb der Systemgrenze der Anlage, an der ψ ausgewertet wird.
- **Stufe 2 bestätigt, dass ψ die verlässliche Zielgröße ist.** Gemeinsam optimiert, fügen die drei Parameter dem Ölmassenstrom allein nur etwa +0,16 Prozentpunkte ψ hinzu (bei der Grenze von 177 °C), und das Optimum von η_ex und Ė_destruction senkt ψ unter den Basisfall.
- **Die Aufkocherseite ist nicht modelliert.** Die Öleintrittstemperatur wird bei 141 °C gehalten, und eine Aufkocher-Wärmeleistung lag nicht vor. Ein niedrigerer Ölmassenstrom ist nur akzeptabel, wenn der Aufkocherkreislauf mit der verringerten Umwälzung betrieben werden kann, und die von der WHRU aufgegebenen 249 kW Wärmeleistung müssen dann vom nachgeschalteten befeuerten Erhitzer geliefert werden. Die eingesparte Pumpleistung (12,8 kW) ist deutlich kleiner als diese.

Die Variation des Leistungserhaltungsfaktors und Stufe 2 oben zeigen, wie diese Schlussfolgerungen von φ und von der Grenze der Ölaustrittstemperatur abhängen. Die Szenarioläufe über T0 werden später ergänzt.

## Werkzeuge

- **Microsoft Excel**: verwendet für den Aufbau des Wärmeübertragungs- und Exergiemodells sowie für Parametertabellen und Berechnungen.
- **Excel-Solver (GRG Nichtlinear)**: verwendet zur Durchführung der Optimierung unter Nebenbedingungen mit dem Sensitivitätsbericht.
- **Veusz**: verwendet für wissenschaftliche Diagramme von Ė_destruction, η_ex und η_Th für jede Parameterstudie sowie der Optimierungszielgrößen über dem Leistungserhaltungsfaktor.

## Kompetenzen

- Modellierung von Wärmeübertragern (ε-NTU- und LMTD-Methode, in Reihe und parallel geschaltete Wärmewiderstände auf Basis der berippten Fläche, Skalierung des Filmkoeffizienten mit dem Massenstrom).
- Exergie- und Zweite-Hauptsatz-Analyse von Wärmerückgewinnungsanlagen.
- Nichtlineare Optimierung unter Nebenbedingungen (Excel-Solver, GRG Nichtlinear).
- Parameter- und Sensitivitätsstudien mit konsistenten Basisfällen
- Umgang mit thermodynamischen Stoffdaten für Rauchgas (NIST Shomate) und Wärmeträgeröl
- Excel-Modellierung und Verifikation der Ergebnisse.
- Wissenschaftliche Datenvisualisierung mit Veusz.
- Technische Dokumentation von Ingenieurergebnissen.

## Hinweise

- Die Eingangsdaten sind bereinigt; es sind keine vertraulichen Anlagen- oder Herstellerdaten enthalten.
- Dieses Repository ist nur eine Vorschau auf einige Ergebnisse des in Excel entwickelten Modells (es ist keine Arbeitsmappe beigefügt).
- Die installierte Geometrie ist fest, daher werden nur Betriebsparameter betrachtet.
- Gas- und Öleigenschaften sind in allen Studien konstant.
- Der Leistungserhaltungsfaktor φ ist eine Modellierungsentscheidung im Teil der Optimierung unter Nebenbedingungen, die getroffen wurde, weil keine Daten zur Aufkocher-Wärmeleistung vorliegen; die Optima hängen direkt von ihm ab.
- Die Obergrenze der Ölaustrittstemperatur (177 °C) bestimmt das Optimum ebenfalls, in Stufe 1 und in Stufe 2.
- Alle Werte sind Modellergebnisse und keine Anlagenmessungen.
