# Dokumentacja Bonusów Kostiumów

## Spis Treści
- [Wprowadzenie](#wprowadzenie)
- [Bonusy](#bonusy)
  - [Zwiększone Obrażenia (DAMAGE_INCREASE)](#zwiększone-obrażenia-damage_increase)
  - [Obrona (DAMAGE_PROTECTION)](#obrona-damage_protection)
  - [Ochrona przed upadkiem (FALL_DAMAGE_REDUCTION)](#ochrona-przed-upadkiem-fall_damage_reduction)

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