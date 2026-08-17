# EcomFly PRIVATE - Twój klon ecomfly.shop na GitHub Pages

> Zbudowane dla bartzX • działa 100% lokalnie • zero backendu • zero kosztów motywu

Klon funkcjonalności ecomfly.shop przygotowany pod Twoje use-casy:
- **iPhone flipping** - skup / sprzedaż / marża / IMEI / gwarancja
- **Vintage reselling** - lumpeksy -> Vinted / OLX, liczenie marży x3-5
- **Dowolny sklep** - fashion, beauty, kursy online, kawa specialty

## Co ma jak ecomfly.shop?

| ecomfly.shop | ten klon (PRIVATE) |
|--------------|-------------------|
| "Zbudujmy Twój sklep" + prompt | ✅ Input "Stwórz mi..." + presety |
| Motywy Luksus / Rękodzieło / Minimal / Energia / Ciepło / Smak | ✅ 5 motywów + switcher |
| Buduje: strona + produkty + checkout | ✅ Generuje sklep z 6-12 produktami z marżą |
| Sprzedaje: BLIK, karty, Paczkomaty, VAT auto | ✅ Mock checkout + liczenie zysku |
| Prowadzi: MAX Mode, testy A/B | ✅ Symulacja MAX Mode + metryki |
| Twój wspólnik w biznesie (chat) | ✅ Copilot po prawej + quick actions |
| Płatności / Wysyłka / Dokumenty | ✅ Panele w prawej kolumnie |
| Testuje kreacje, zostawia najlepszą | ✅ Symulacja w chat |

## Jak używać (dla Twoich biznesów)

### 1. iPhone Flipping
1. Wpisz w hero: `sklep z iPhone'ami - flipowanie, skup, gwarancja 12 mies`
2. Klik Buduj
3. W panelu po prawej "Dodaj iPhone (flip)" -> wpisz model, kup, sprzedaj, IMEI
4. Marża liczy się auto + badge w sklepie
5. Koszyk działa, checkout mock

Use-case: masz 3 telefony na stanie, wrzucasz je i masz gotowy link do wysłania klientowi na OLX zamiast wysyłać zdjęcia na Messenger.

### 2. Vinted Reselling
1. Prompt: `vintage reselling lumpeksy Vinted Levi Carhartt`
2. Dodaj produkt: Levi's 501 kup 35 sprzedaj 189
3. Zobacz marżę x5.4

### 3. Dodaj własne produkty
Wszystko zapisuje się w `localStorage` = prywatne, nie leci na serwer.

## Deploy na GitHub Pages (dla własnego użytku)

### Opcja A - Najprostsza (2 minuty)
1. Stwórz nowe prywatne repo: `bartzX/ecomfly-private`
2. Wrzuć zawartość folderu `/ecomfly-clone` (tylko `index.html`) do roota repo
3. GitHub > Settings > Pages > Source: `Deploy from branch` = `main` / `(root)`
4. Gotowe: `https://bartzX.github.io/ecomfly-private/`

Jesteś na branchu `arena/01a00f34-openclaw` w `bartzX/openclaw`. Ten folder jest już w repo. Możesz:
```bash
git add ecomfly-clone
git commit -m "feat: ecomfly private clone for iPhone flipping + vintage reselling"
git push origin arena/01a00f34-openclaw
```
A potem w Settings tego repo włącz Pages na ten folder.

### Opcja B - Custom Domain
- W Cloudflare dodaj CNAME `sklep` -> `bartzX.github.io`
- W repo Pages ustaw custom domain

## Stack
- Single file `index.html` ~ 600 linii
- Tailwind CDN, Vanilla JS, localStorage
- Zero build, zero npm, działa offline
- Zoptymalizowany pod mobile

## Dalej?
Możemy rozbudować:
- Import CSV z OLX / Vinted (crawl4ai)
- Prawdziwy Stripe Checkout (wpisujesz klucz testowy w panelu)
- Export jako ZIP gotowy do wysłania na produkcję
- Podpięcie n8n workflow: nowy produkt OLX -> auto dodanie do sklepu -> powiadomienie Telegram

Napisane 2026-08-17 dla bartzX z Ursynowa.
Inspiracja: ecomfly.shop - ale kod 100% Twój.
