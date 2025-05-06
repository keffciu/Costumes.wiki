# Dokumentacja Bonusów Kostiumów

## Spis Treści
- [Wprowadzenie](#wprowadzenie)
- [Bonusy](#bonusy)
  - [Zwiększone Obrażenia (DAMAGE_INCREASE)](#zwiększone-obrażenia-damage_increase)
  - [Obrona (DAMAGE_PROTECTION)](#obrona-damage_protection)
  - [Ochrona przed upadkiem (FALL_DAMAGE_REDUCTION)](#ochrona-przed-upadkiem-fall_damage_reduction)
  - [Więcej życia (HEALTH_BOOST)](#więcej-życia-health_boost)
  - [Stały efekt szybkiego kopania (MINING_EFFECT)](#stały-efekt-szybkiego-kopania-mining_effect)
  - [Po pęknięciu totemu otrzymasz siłę 2 (BROKEN_TOTEM)](#po-pęknięciu-totemu-otrzymasz-siłę-2-broken_totem)
  - [Możliwość podwójnego skoku (DOUBLE_JUMP)](#możliwość-podwójnego-skoku-double_jump)
  - [Zatrucie przeciwnika (POISON_ENEMY)](#zatrucie-przeciwnika-poison_enemy)
  - [Odporność na negatywne efekty (PROTECTION_BAD_EFFECTS)](#odporność-na-negatywne-efekty-protection_bad_effects)
  - [Szansa na cios krytyczny (CRITICAL_STRIKE)](#szansa-na-cios-krytyczny-critical_strike)
  - [Kradzież życia (LIFESTEAL)](#kradzież-życia-lifesteal)
  - [Odporność na odrzut (KNOCKBACK_RESISTANCE)](#odporność-na-odrzut-knockback_resistance)
  - [Kolczasta aura (THORNS_AURA)](#kolczasta-aura-thorns_aura)
  - [Podpalanie przeciwników (FIRE_ASPECT_HITS)](#podpalanie-przeciwników-fire_aspect_hits)
  - [Zwiększone obrażenia od strzał (ARROW_DAMAGE)](#zwiększone-obrażenia-od-strzał-arrow_damage)
  - [Odrzut od strzał (ARROW_KNOCKBACK)](#odrzut-od-strzał-arrow_knockback)
  - [Uderzenie tarczą (SHIELD_BASH)](#uderzenie-tarczą-shield_bash)

## Wprowadzenie

Ten dokument zawiera szczegółowe informacje na temat bonusów kostiumów dostępnych w systemie. Każdy bonus ma określone działanie i wartości, które wpływają na rozgrywkę.

Zostaną podane również wartości w tabelach - są one tylko i wyłącznie przykładowe, nie są to maksymalne jak i najniższe wartości.

## Bonusy

### Zwiększone Obrażenia (DAMAGE_INCREASE)

🗡️ **ID:** `DAMAGE_INCREASE`

**Opis:** Bonus zwiększający obrażenia zadawane przez gracza. Pozwala na zadawanie większych obrażeń wszystkim celom.

**Mechanika działania:**
- Bonus działa na zasadzie procentowego zwiększenia obrażeń
- Gdy gracz z aktywnym bonusem atakuje dowolny cel, obrażenia są zwiększane o określony procent
- Na przykład, przy bonusie 25%, zadawane obrażenia są o 25% większe
- Bonus działa na wszystkie rodzaje ataków wykonywanych przez gracza, zarówno wręcz jak i na odległość

**Wartości:**
| Poziom Bonusu | Wartość Procentowa | Przykład Efektu |
|---------------|-------------------|-----------------|
| Niski         | 5-15%             | Atak 10 DMG → 10.5-11.5 DMG |
| Średni        | 16-30%            | Atak 10 DMG → 11.6-13 DMG |
| Wysoki        | 31-50%            | Atak 10 DMG → 13.1-15 DMG |

**Interakcje:**
- Bonus działa kumulatywnie z innymi źródłami zwiększenia obrażeń (np. efekty mikstur, zaklęcia)
- Bonus jest stosowany przed redukcją obrażeń przez zbroję przeciwnika
- Bonus wpływa na wszystkie rodzaje obrażeń zadawanych przez gracza

### Obrona (DAMAGE_PROTECTION)

🛡️ **ID:** `DAMAGE_PROTECTION`

**Opis:** Bonus zwiększający obronę gracza. Zmniejsza otrzymywane obrażenia z dowolnego źródła.

**Mechanika działania:**
- Bonus działa na zasadzie procentowej redukcji wszystkich otrzymywanych obrażeń
- Gdy gracz z aktywnym bonusem otrzymuje obrażenia, są one zmniejszane o określony procent
- Na przykład, przy bonusie 25%, otrzymywane obrażenia są zmniejszane o 25%
- Bonus działa na wszystkie rodzaje obrażeń, niezależnie od ich źródła (ataki, upadki, ogień, itp.)

**Wartości:**
| Poziom Bonusu | Wartość Procentowa | Przykład Efektu |
|---------------|-------------------|-----------------|
| Niski         | 5-15%             | Obrażenia 10 DMG → 8.5-9.5 DMG |
| Średni        | 16-30%            | Obrażenia 10 DMG → 7-8.4 DMG |
| Wysoki        | 31-50%            | Obrażenia 10 DMG → 5-6.9 DMG |

**Interakcje:**
- Bonus działa kumulatywnie z innymi źródłami redukcji obrażeń (np. zbroja, zaklęcia ochronne)
- Bonus jest stosowany po standardowej redukcji obrażeń przez zbroję
- Bonus chroni przed wszystkimi rodzajami obrażeń, w tym obrażeniami magicznymi i środowiskowymi
- Obrażenia nigdy nie mogą spaść poniżej zera dzięki temu bonusowi

### Ochrona przed upadkiem (FALL_DAMAGE_REDUCTION)

🪶 **ID:** `FALL_DAMAGE_REDUCTION`

**Opis:** Bonus zmniejszający obrażenia otrzymywane podczas upadku z wysokości.

**Mechanika działania:**
- Bonus działa na zasadzie procentowej redukcji obrażeń od upadku
- Gdy gracz z aktywnym bonusem otrzymuje obrażenia od upadku, są one zmniejszane o określony procent
- Na przykład, przy bonusie 50%, obrażenia od upadku są zmniejszane o połowę
- Przy wystarczająco wysokiej wartości bonusu, obrażenia od upadku mogą zostać całkowicie wyeliminowane

**Wartości:**
| Poziom Bonusu | Wartość Procentowa | Przykład Efektu |
|---------------|-------------------|-----------------|
| Niski         | 10-30%            | Upadek 10 DMG → 7-9 DMG |
| Średni        | 31-60%            | Upadek 10 DMG → 4-6.9 DMG |
| Wysoki        | 61-100%           | Upadek 10 DMG → 0-3.9 DMG |

**Interakcje:**
- Bonus działa tylko na obrażenia spowodowane upadkiem
- Przy 100% redukcji, gracz jest całkowicie odporny na obrażenia od upadku
- Bonus może działać razem z innymi efektami redukującymi obrażenia od upadku (np. eliksir powolnego spadania)

### Więcej życia (HEALTH_BOOST)

❤️ **ID:** `HEALTH_BOOST`

**Opis:** Bonus zwiększający maksymalną ilość punktów życia gracza.

**Mechanika działania:**
- Bonus bezpośrednio zwiększa maksymalną wartość punktów życia gracza
- Efekt utrzymuje się tak długo, jak długo bonus jest aktywny

**Interakcje:**
- Bonus działa kumulatywnie z innymi efektami zwiększającymi zdrowie (np. eliksir zdrowia, złote jabłka)
- Po dezaktywacji bonusu, maksymalne zdrowie gracza wraca do normalnego poziomu
- Jeśli aktualne zdrowie gracza przekracza nowe maksimum po dezaktywacji, zostanie ono obniżone do nowego maksimum
- Bonus wpływa na atrybut `GENERIC_MAX_HEALTH`

### Stały efekt szybkiego kopania (MINING_EFFECT)

⛏️ **ID:** `MINING_EFFECT`

**Opis:** Bonus nadający graczowi stały efekt szybkiego kopania, zwiększający szybkość wydobycia bloków.

**Mechanika działania:**
- Bonus nadaje graczowi efekt mikstury Szybkiego Kopania (Haste)
- Efekt trwa tak długo, jak długo bonus jest aktywny (praktycznie nieskończony czas trwania)

**Wartości:**
| Poziom Bonusu | Wartość | Efekt |
|---------------|---------|-------|
| Niski         | 1       | Szybkie Kopanie I (20% szybsze kopanie) |
| Średni        | 2       | Szybkie Kopanie II (40% szybsze kopanie) |
| Wysoki        | 3-5     | Szybkie Kopanie III-V (60-100% szybsze kopanie) |

**Interakcje:**
- Bonus może być nadpisany przez silniejszy efekt Szybkiego Kopania z innych źródeł
- Efekt wpływa na szybkość niszczenia wszystkich bloków
- Efekt działa kumulatywnie z zaklęciami Wydajność (Efficiency) na narzędziach
- Przy wysokich poziomach może znacząco przyspieszyć wydobycie twardych materiałów

### Po pęknięciu totemu otrzymasz siłę 2 (BROKEN_TOTEM)

🪄 **ID:** `BROKEN_TOTEM`

**Opis:** Bonus nadający graczowi efekt Siły II po użyciu totemu nieśmiertelności.

**Mechanika działania:**
- Bonus aktywuje się w momencie, gdy gracz używa totemu nieśmiertelności, aby uniknąć śmierci
- Po aktywacji totemu, gracz otrzymuje efekt Siły II (Strength II)
- Czas trwania efektu jest określony przez wartość bonusu w sekundach

**Interakcje:**
- Bonus aktywuje się tylko wtedy, gdy totem faktycznie zapobiega śmierci gracza
- Efekt Siły II zwiększa zadawane obrażenia o 3 punkty na poziom (łącznie +6 obrażeń)
- Efekt może być nadpisany przez silniejszy efekt Siły z innych źródeł
- Efekt jest nadawany z jednosekundowym opóźnieniem po użyciu totemu
- Bonus może być szczególnie przydatny w sytuacjach PvP, dając graczowi przewagę po prawie śmiertelnym ataku

  - [Możliwość podwójnego skoku (DOUBLE_JUMP)](#możliwość-podwójnego-skoku-double_jump)

### Możliwość podwójnego skoku (DOUBLE_JUMP)

🦘 **ID:** `DOUBLE_JUMP`

**Opis:** Bonus umożliwiający wykonanie drugiego skoku w powietrzu.

**Mechanika działania:**
- Aby wykonać podwójny skok, gracz musi nacisnąć przycisk skoku (domyślnie spacja) podczas znajdowania się w powietrzu
- Po wykonaniu podwójnego skoku, umiejętność przechodzi w stan odnowienia (cooldown)
- Czas odnowienia jest określony przez wartość bonusu w sekundach
- Podczas podwójnego skoku gracz otrzymuje impuls w kierunku, w którym patrzy, z dodatkowym wzniesieniem
- Podwójny skok jest sygnalizowany dźwiękiem trzepotu skrzydeł smoka

**Interakcje:**
- Bonus nie działa w trybie kreatywnym ani w trybie obserwatora
- Bonus jest automatycznie wyłączany, gdy gracz ma założone elytry
- System regularnie sprawdza, czy gracz powinien mieć możliwość podwójnego skoku
- Bonus wykorzystuje mechanikę latania Minecrafta, ale jest natychmiast wyłączany po użyciu

### Zatrucie przeciwnika (POISON_ENEMY)

🧪 **ID:** `POISON_ENEMY`

**Opis:** Bonus dający szansę na zatrucie przeciwnika podczas ataku, zadając dodatkowe obrażenia w czasie.

**Mechanika działania:**
- Po udanym ataku, przeciwnik otrzymuje efekt trucizny
- Siła efektu trucizny (amplifier) zależy od wartości bonusu (0-2)
- Efekt trucizny trwa przez 5 sekund (100 ticków)
- Trucizna zadaje dodatkowe obrażenia w czasie, osłabiając przeciwnika

**Interakcje:**
- Działa tylko na żywe istoty (LivingEntity)
- Efekt może być nadpisany przez silniejszy efekt trucizny
- Niektóre moby (np. pająki, zombie) są odporne na truciznę
- Wartość bonusu wpływa na poziom trucizny: 0-49 = Trucizna I, 50-99 = Trucizna II, 100+ = Trucizna III

### Odporność na negatywne efekty (PROTECTION_BAD_EFFECTS)

🧪 **ID:** `PROTECTION_BAD_EFFECTS`

**Opis:** Bonus dający szansę na automatyczne usunięcie negatywnych efektów statusu.

**Mechanika działania:**
- Gdy gracz otrzymuje negatywne efekty, istnieje szansa na ich natychmiastowe usunięcie
- Szansa na usunięcie efektu jest równa wartości bonusu w procentach
- Sprawdzenie następuje z małym opóźnieniem (1 tick) po otrzymaniu obrażeń
- Bonus może usunąć wszystkie negatywne efekty jednocześnie

**Interakcje:**
- Działa na wszystkie negatywne efekty mikstur (np. trucizna, osłabienie, spowolnienie)
- Wyższa wartość bonusu zwiększa szansę na usunięcie efektów
- Bonus jest szczególnie przydatny w PvP oraz walce z mobami używającymi efektów statusu

### Szansa na cios krytyczny (CRITICAL_STRIKE)

⚔️ **ID:** `CRITICAL_STRIKE`

**Opis:** Bonus dający szansę na zadanie podwójnych obrażeń przy ataku.

**Mechanika działania:**
- Przy każdym ataku istnieje szansa na zadanie podwójnych obrażeń
- Szansa na cios krytyczny jest równa wartości bonusu w procentach
- Udany cios krytyczny jest sygnalizowany charakterystycznym dźwiękiem
- Obrażenia są dokładnie podwajane względem normalnego ataku

**Interakcje:**
- Działa ze wszystkimi rodzajami ataków wręcz
- Bonus jest niezależny od standardowego mechanizmu ciosów krytycznych w Minecraft
- Może działać razem z innymi bonusami zwiększającymi obrażenia

### Kradzież życia (LIFESTEAL)
❤️‍🩹 **ID:** `LIFESTEAL`

**Opis:** Bonus pozwalający na odzyskiwanie części zdrowia przy zadawaniu obrażeń przeciwnikom.

**Mechanika działania:**
- Gdy gracz z aktywnym bonusem zadaje obrażenia, odzyskuje część zadanych obrażeń jako punkty życia
- Ilość odzyskanego zdrowia jest równa procentowi zadanych obrażeń, określonemu przez wartość bonusu
- Na przykład, przy bonusie 20% i zadaniu 10 punktów obrażeń, gracz odzyska 2 punkty życia
- Odzyskane zdrowie nie może przekroczyć maksymalnej wartości zdrowia gracza

**Interakcje:**
- Bonus działa przy wszystkich rodzajach ataków zadawanych przez gracza
- Działa tylko wtedy, gdy gracz bezpośrednio zadaje obrażenia (nie działa np. przy obrażeniach od ognia czy trucizny)
- Efekt jest natychmiastowy i nie wymaga dodatkowych akcji ze strony gracza
- Bonus jest szczególnie skuteczny przy walce z wieloma przeciwnikami lub bossami
- Może być używany jako strategia przetrwania, pozwalając na regenerację zdrowia podczas walki

### Odporność na odrzut (KNOCKBACK_RESISTANCE)
🧱 **ID:** `KNOCKBACK_RESISTANCE`

**Opis:** Bonus zmniejszający siłę odrzutu.

**Mechanika działania:**
- Bonus bezpośrednio wpływa na atrybut odporności na odrzut gracza (GENERIC_KNOCKBACK_RESISTANCE)
- Wartość bonusu jest przeliczana z procentów na wartość atrybutu (od 0.0 do 1.0)
- Przy 100% odporności, gracz jest całkowicie niewrażliwy na odrzut

**Interakcje:**
- Działa na wszystkie źródła odrzutu (ataki mobów, graczy, eksplozje)
- Wartość bonusu jest ograniczona do maksymalnie 1.0 (100% odporności)
- Bonus wpływa na atrybut `GENERIC_KNOCKBACK_RESISTANCE`

### Kolczasta aura (THORNS_AURA)
🌵 **ID:** `THORNS_AURA`

**Opis:** Bonus odbijający część otrzymanych obrażeń z powrotem do atakującego.

**Mechanika działania:**
- Gdy gracz z aktywnym bonusem otrzymuje obrażenia, atakujący również otrzymuje obrażenia
- Ilość obrażeń zadanych atakującemu jest równa procentowi otrzymanych obrażeń, określonemu przez wartość bonusu
- Na przykład, przy bonusie 30% i otrzymaniu 10 punktów obrażeń, atakujący otrzyma 3 punkty obrażeń

**Interakcje:**
- Obrażenia są zadawane bezpośrednio po otrzymaniu ataku
- Gracz jest uznawany za źródło obrażeń zadanych przez aurę
- Bonus działa podobnie do zaklęcia Ciernie (Thorns), ale nie wymaga zbroi

### Podpalanie przeciwników (FIRE_ASPECT_HITS)
🔥 **ID:** `FIRE_ASPECT_HITS`

**Opis:** Bonus dający szansę na podpalenie przeciwnika podczas ataku.

**Mechanika działania:**
- Przy każdym ataku istnieje szansa na podpalenie przeciwnika
- Szansa na podpalenie jest równa wartości bonusu w procentach
- Podpalony przeciwnik płonie przez 3 sekundy (60 ticków)
- Jeśli przeciwnik już płonie, czas palenia zostanie przedłużony do minimum 3 sekund

**Interakcje:**
- Działa tylko na żywe istoty (LivingEntity)
- Efekt jest podobny do zaklęcia Aspect Ognia (Fire Aspect), ale działa bez konieczności posiadania zaklętej broni
- Podpalenie zadaje dodatkowe obrażenia w czasie

### Zwiększone obrażenia od strzał (ARROW_DAMAGE)
🏹 **ID:** `ARROW_DAMAGE`

**Opis:** Bonus zwiększający obrażenia zadawane przez strzały wystrzelone przez gracza.

**Mechanika działania:**
- Bonus działa na zasadzie procentowego zwiększenia obrażeń zadawanych przez strzały
- Gdy gracz z aktywnym bonusem trafia strzałą w cel, obrażenia są zwiększane o określony procent
- Na przykład, przy bonusie 25%, strzała zadająca 10 punktów obrażeń zada 12.5 punktów

**Interakcje:**
- Bonus działa tylko na strzały wystrzelone przez gracza (zwykłe i spektralne)
- Działa kumulatywnie z zaklęciami łuku (np. Moc, Ostrze)
- Bonus jest stosowany przed redukcją obrażeń przez zbroję przeciwnika
- Efekt dotyczy tylko obrażeń zadawanych bezpośrednio przez strzałę, nie wpływa na dodatkowe efekty (np. ogień)

### Odrzut od strzał (ARROW_KNOCKBACK)
↩️ **ID:** `ARROW_KNOCKBACK`

**Opis:** Bonus zwiększający siłę odrzutu przeciwników trafionych strzałami gracza.

**Mechanika działania:**
- Gdy strzała wystrzelona przez gracza z aktywnym bonusem trafia w cel, siła odrzutu jest zwiększana
- Wartość bonusu określa procentowe zwiększenie standardowego odrzutu
- Kierunek odrzutu zależy od kierunku, w którym patrzył strzelec w momencie trafienia
- Efekt jest natychmiastowy po trafieniu celu

**Interakcje:**
- Działa tylko na żywe istoty (LivingEntity)
- Bonus działa kumulatywnie z zaklęciem Odrzut (Punch) na łuku
- Zwiększony odrzut może być wykorzystany taktycznie do odsuwania przeciwników
- Efekt jest szczególnie przydatny w PvP oraz przy walce z mobami na dystans
- Siła odrzutu jest skalowana, aby zapobiec zbyt dużym wartościom przy wysokich bonusach

### Uderzenie tarczą (SHIELD_BASH)
🛡️ **ID:** `SHIELD_BASH`

**Opis:** Bonus umożliwiający odrzucanie i zadawanie obrażeń pobliskim przeciwnikom podczas blokowania tarczą.

**Mechanika działania:**
- Aktywuje się, gdy gracz blokuje tarczą i wchodzi w interakcję z inną istotą
- Odrzuca wszystkie żywe istoty w promieniu 3 bloków od gracza
- Zadaje 2 punkty obrażeń odrzuconym istotom
- Po użyciu umiejętność przechodzi w stan odnowienia (cooldown)
- Czas odnowienia jest określony przez wartość bonusu w sekundach

**Interakcje:**
- Działa tylko gdy tarcza jest aktywna (gracz blokuje) i nie jest na cooldownie
- Efekt jest sygnalizowany dźwiękiem blokowania tarczą i efektem cząsteczek
- Kierunek odrzutu zależy od względnego położenia gracza i celu
- Bonus jest szczególnie przydatny w walce z wieloma przeciwnikami na raz
- Może być używany zarówno defensywnie (do ucieczki) jak i ofensywnie (do przerwania ataku)