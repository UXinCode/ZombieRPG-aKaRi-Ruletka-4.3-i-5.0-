# ZombieRPG aKaRi | Ruletka

Autorska ruletka AP pod **Zombie Plague 4.3** i **Zombie Plague 5.0**.  
Pisana pod mój serwer ZombieRPG. Prace nad serwerem wstrzymałem — kod zostawiam publicznie.

**Autor:** aKaRi  
**Discord:** amator94  
**Wersja:** RPG aKaRi edit 4.3 / 5.0

---

## Co robi

Losowanie raz na rundę. Osobna pula dla ludzi i dla zombie. Koszt: **50 AP**.

- 1 los / runda / gracz
- „Nic” też zdejmuje AP
- rzadkie dropy mają własny %
- MOTD ze spisem: LOS | OPIS | SZANSA

---

## Menu `/los`
ZombieRPG aKaRi | Ruletka
» Pula: Ludzie
» Koszt: 50 AP
» Twoje AP: 120
» Los w rundzie: Dostepny

Zakrec ruletka
Informacje
Wyjscie

text---

## Komendy
/los
/ruletka
/losinfo
/ruletkainfo
text---

## Pula ludzie

| LOS | OPIS | SZANSA |
|-----|------|--------|
| Nic | Tracisz AP | 18% |
| Pakiet AP | +80 AP | 16% |
| Zastrzyk HP | +50 HP | 14% |
| Grawitka | Mniejsza grawitacja | 10% |
| Sprint | +100 Speed | 10% |
| Niewidka | Widoczny w 50% | 8% |
| Cichy | Brak dźwięku kroków | 8% |
| Quad HS | 15 s same HS | 6% |
| Uścisk Boga | Spowalnia zombie 1.5 s | 5% |
| Skarbiec | 1.5x AP za killa | 5% |

## Pula zombie

| LOS | OPIS | SZANSA |
|-----|------|--------|
| Nic | Tracisz AP | 18% |
| Zastrzyk HP | +500 HP | 16% |
| Speed | +50 Speed | 14% |
| Szybkość | +90 Speed | 12% |
| Cichy | Brak dźwięku kroków | 12% |
| Niewidzialność | Słabiej widoczny | 10% |
| Bomba tykająca | Wybuch po 5 s | 10% |
| Pancerz wstrząsów | Brak knockbacku i LM | 5% |
| Cień | E na humana: TP + 200 HP | 3% |

---

## Wersje

| Plik | Mod |
|------|-----|
| `RPG_Roulette_ZP43.sma` | ZP 4.3 (`zombieplague.inc`) |
| `RPG_Roulette_ZP50.sma` | ZP 5.0 (`zp50_core`, `zp50_ammopacks`, `zp50_class_nemesis`) |

Nie ładuj obu naraz.

---

## Instalacja

1. Wrzuć `.sma` do `addons/amxmodx/scripting`
2. Skompiluj z include danej wersji ZP
3. `.amxx` po głównym pluginie ZP w `plugins.ini`
4. Zmiana mapy

Prefix czatu:

```pawn
#define PREFIX "[ZombieRPG | Ruletka]"
```
Koszt i szanse zmieniasz w #define / tablicach g_iHumanChance / g_iZombieChance.

Wymagania
AMXX 1.8.3 / 1.9 · HamSandwich · Fakemeta · Engine · Fun · ZP 4.3 albo ZP 5.0
Kod do użytku i edycji pod własny serwer.
