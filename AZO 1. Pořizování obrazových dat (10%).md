# AZO 1. Pořizování obrazových dat  (10%)
###### tags: `AZO`, `PA172`

:::warning

* Zdroje a detektory záření
* Kamery a jejich vlastnosti
* Druhy šumu
* Kódování, přenos a ukládání obrazu
* Formování obrazu v optických soustavách
    * optické rozlišení
    * PSF
    * optické vady
    * mikroskopy a teleskopy
* Detekce vícerozměrných obrazových dat
    * 3D data
    * spektrální data
    * časové série
* Automatizace pořizování obrazové informace.
:::

## Zdroje a detektory záření

### Zdroje záření
:::success
***Zdroj záření***
Objekt vysílající elektromagnetické záření.

> [color=#1167b1] <span style="color: black"> Podle charakteristiky měření mluvíme buď o **elektromagnetických vlnách** nebo **fotonech** (většinou u pořizování obrazu).

Dělení: 
* Podle typu zdroje:
    * Umělé (např.: LED, žárovka, rentgenový přístroj, rádiový vysílač) 
    * Přirozené (např.: slunce, světluška, radioaktivní rozpad)
* Podle charakteristiky vyzařování:
    * Monochromatické (záření obsahuje jednu vlnovou délku)
    * Multispektrální (záření obsahuje více vlnových délek)
* Podle rozsahu vlnových délek ve kterých zdroj vyzařuje
    * Gamma (~1-10 pm)
    * X-ray (~10 pm - 10 nm)
    * Ultrafialový (~10-400 nm)
    * Světelný (~380-750 nm)
    * Telpelný/infračervený (~700-1000 nm)
    * Microvlnný (~0.3-300 mm)
    * Rádiový (>30cm)

> [color=#1167b1] <span style="color: black"> Mezi světelné zdroje často uvažujeme blízké UV a IR.
:::

### Detektory záření
:::success
***Detektor záření***
Elektronické zařízení schopné zaznamenávat intenzitu elektromagnetického záření
| **Dimenze** | **Druh obrazu** | **Příklad Detektoru** | **Využití** |
| :- |:- |:- |:- |
| 0D |Jedna hodnota| PMT (photo-multiplier-tube)| Jednotlivé měření|
|1D|Pole hodnot|Line-scan kamera| Rychlé snímání velkých ploch pomocí posunu kamery |
|2D| 2D mřížka hodnot | Fotoaparát (viditelné světlo, UV, IR),NMR (nuclear magnetic resonance), Ultrazvukový detektor, X-ray detector, Detektor elektronů| Fotografie, Microskopie... /EDITOR: většina detekce záření kde se snímá nějaká plocha|
|3D| 3D mřížka hodnot / Jednotlivé body v prosotru | Laser-scan, 3D ultrazvuk, Magnetická rezonance | Analýza tvaru objektů, medicínské skenování... 

> [color=#1167b1] <span style="color: black"> Detektory lze rozšířit o vlnovou délku a čas, při každém rozšíření se zvýší dimenzionalita dat. 
:::
#### Příklady detektorů
:::info
***Lidské oko***
:::
:::info
***Fotochemický detektor***
:::
:::info
***Photo-multiplier-tupe (PMT)***

:::
    
:::info
***CCD***

:::
:::info
***CMOS***

:::





