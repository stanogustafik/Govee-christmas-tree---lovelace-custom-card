[English](README.md) | **Slovensky**

# Govee Tree Card

Lovelace karta pre Home Assistant na ovládanie svetelných efektov vianočného stromčeka / svetelnej reťaze Govee. Funguje s entitou `light` z integrácie **govee2mqtt** (efekty = Govee scény). Obsahuje živý náhľad stromčeka, výber farieb, jas, obľúbené efekty ako veľké tlačidlá a vizuálny editor v Lovelace.

Karta je napísaná vo vanilla JS, bez build kroku.

## Inštalácia

### Cez HACS (vlastný repozitár)

1. V HACS otvor menu (⋮) → **Custom repositories**.
2. Pridaj `https://github.com/stanogustafik/govee-christmas-tree---lovelace-custom-card` s typom **Dashboard** (v starších verziách *Lovelace*).
3. Nájdi **Govee Tree Card** a klikni na **Download**.
4. Reštartuj prehliadač (alebo vyčisti cache). HACS pridá zdroj automaticky; ak nie, pridaj ho ručne (viď nižšie).

### Ručne

1. Stiahni `govee-tree-card.js` a skopíruj ho do `/config/www/`.
2. V **Nastavenia → Dashboardy → ⋮ → Zdroje** pridaj zdroj:
   - URL: `/local/govee-tree-card.js`
   - Typ: **JavaScript modul**
3. Obnov stránku (Ctrl+F5).

## Konfigurácia (YAML)

Minimálna konfigurácia:

```yaml
type: custom:govee-tree-card
entity: light.christmas_tree_lights
```

Úplný príklad:

```yaml
type: custom:govee-tree-card
entity: light.christmas_tree_lights
segment_prefix: light.christmas_tree_lights_segment_   # light.christmas_tree_lights_segment_001 .. _010
segment_count: 10
layout: auto                      # auto | horizontal | vertical
speed_entity: number.moja_rychlost
favorites_entity: input_text.tree_favorites
allow_edit: true
effects:                          # voliteľné: obmedzí zoznam efektov
  - Christmas Eve
  - Twinkle
favorites:                        # veľké tlačidlá
  - effect: Christmas Eve
    icon: "🎅"
    name: Vianoce
  - Twinkle
```

| Voľba | Predvolené | Popis |
|---|---|---|
| `entity` | – (povinné) | Hlavné svetlo z govee2mqtt, napr. `light.christmas_tree_lights`. Jeho zoznam efektov (`effect_list`) sa použije v karte. |
| `segment_prefix` | `light.christmas_tree_lights_segment_` | Predpona entít segmentov; číslo (`001`…) sa pripojí na koniec. |
| `segment_count` | `10` | Počet segmentov (`..._segment_001` až `..._segment_010`). Nastav `0`, ak segmenty nechceš. |
| `layout` | `auto` | `horizontal` = dlaždica 16:9, `vertical` = pod sebou, `auto` prepína pri šírke cca 600 px. |
| `effects` | všetky | Zoznam efektov, ktoré sa majú zobraziť. |
| `favorites` | predvolená sada | Obľúbené efekty ako veľké tlačidlá. Položka je názov efektu alebo objekt `{effect, icon, name}`. |
| `favorites_entity` | – | Entita `input_text`, do ktorej sa ukladajú obľúbené upravené v karte, aby boli zdieľané medzi zariadeniami. |
| `allow_edit` | `true` | Zobrazí ceruzku na úpravu obľúbených priamo v karte. |
| `speed_entity` | – | Voliteľná entita `number` pre rýchlosť; hodnota sa zapíše cez `number.set_value`. |

### Ako nastaviť obľúbené efekty

1. Zapni úpravu pomocou ikony ceruzky v karte (vyžaduje `allow_edit: true`, predvolené).
2. Klikni na **+** (nové tlačidlo) alebo na existujúce tlačidlo.
3. Do poľa **Efekt** píš ľubovoľnú časť názvu, na veľkosti písmen nezáleží (napr. `cand` nájde *Candy Cane*). Pod poľom sa zobrazí filtrovaný zoznam; klikni na efekt, ktorý chceš.
4. Voliteľne nastav emoji a vlastný názov a ulož.

Zoznam efektov karta berie z atribútu `effect_list` entity `entity` (a ak ho nemá, skúsi segmenty). Ak sa pod poľom zobrazí hláška, že zoznam sa nenašiel, skontroluj v **Vývojárske nástroje → Stavy**, že zadaná `entity` je svetlo z govee2mqtt (nie z Matteru) a má atribút `effect_list`. Obľúbené môžeš tiež zapísať priamo v YAML cez `favorites`.

### Helper pre obľúbené (`favorites_entity`)

Vytvor v **Nastavenia → Zariadenia a služby → Pomocníci** pomocníka typu **Text** a nastav **maximálnu dĺžku na 255** (maximum pre `input_text`). Obľúbené sa ukladajú ako krátky zápis do tohto poľa, takže ich môže byť obmedzený počet. Alternatívne v YAML:

```yaml
input_text:
  tree_favorites:
    name: Obľúbené efekty stromčeka
    max: 255
```

Bez `favorites_entity` sa úpravy ukladajú len lokálne v prehliadači daného zariadenia.

## Riešenie problémov

- **Verzia karty:** po obnovení stránky (Ctrl+F5) musí byť v konzole prehliadača (F12) riadok `GOVEE-TREE-CARD v1.1.0`. Ak ho nevidíš, prehliadač používa starú vyrovnávaciu pamäť.
- **„Nič nenájdené" bez písania:** v konfigurácii nenechávaj `effects: []` (prázdny zoznam) a skontroluj, že `entity` je `light.christmas_tree_lights`.
- Karta teraz pri prázdnom zozname vypíše, ktorú entitu číta a aký má stav.

## Obmedzenia

- **Rýchlosť vstavaných efektov** Govee API nevystavuje, preto ju nejde z Home Assistantu zmeniť. Posuvník rýchlosti bez `speed_entity` mení iba rýchlosť animácie náhľadu v karte.
- **Náhľad je odhad.** Animácia sa odvodzuje z názvu efektu a skutočné farby a pohyb určuje Govee. Nemusí presne zodpovedať tomu, čo svieti na stromčeku.
- **Segmenty môžu mať neznámy stav** (`unknown`/`unavailable`), kým ich nenastavíš alebo kým ich govee2mqtt nenahlási. Karta vtedy zobrazí náhradné farby.
- Karta počíta s názvami efektov a entít z govee2mqtt; pri iných názvoch uprav `segment_prefix` a `effects`.

## Licencia

MIT
