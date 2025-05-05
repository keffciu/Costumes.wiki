# Dokumentacja Bonusów Kostiumów

## Spis Treści
- [Wprowadzenie](#wprowadzenie)
- [Bonusy](#bonusy)
  - [Zwiększone Obrażenia (DAMAGE_INCREASE)](#zwiększone-obrażenia-damage_increase)
  - [Obrona (DAMAGE_PROTECTION)](#obrona-damage_protection)

## Wprowadzenie

Ten dokument zawiera szczegółowe informacje na temat bonusów kostiumów dostępnych w systemie. Każdy bonus ma określone działanie i wartości, które wpływają na rozgrywkę.

## Bonusy

### Zwiększone Obrażenia (DAMAGE_INCREASE)

🗡️ **ID:** `DAMAGE_INCREASE`

**Opis:** Bonus zwiększający obrażenia zadawane przez gracza. Pozwala na zadawanie większych obrażeń wszystkim celom.

**Mechanika działania:**
- Bonus działa na zasadzie procentowego zwiększenia obrażeń
- Gdy gracz z aktywnym bonusem atakuje dowolny cel, obrażenia są zwiększane o określony procent
- Na przykład, przy bonusie 25%, zadawane obrażenia są o 25% większe
- Bonus działa na wszystkie rodzaje ataków wykonywanych przez gracza, zarówno wręcz jak i na odległość

**Wartości przykładowe:**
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

**Wartości przykładowe:**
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
