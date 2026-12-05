<p align="center">
  <img src="./docs/assets/osa-neon-city.svg" alt="OSA: graffiti i opancerzona osa nad neonowym miastem" width="1200" />
</p>

# LLM Hub

**Przeglądarka modeli językowych z kartami i analizą generowaną przez Anthropic.**

Przefiltruj modele według dostawcy i tagów, a następnie otwórz kartę, by uzyskać wstępne porównanie zastosowań.

## Co znajdziesz w tej wersji

- Katalog i filtry działają w interfejsie React/Vite.
- Rozszerzona analiza przechodzi przez `POST /api/analyze`; klucz pozostaje po stronie funkcji.
- Serwer ogranicza maksymalną długość odpowiedzi i używa modelu skonfigurowanego po swojej stronie.

## Pierwszy krok

`npm install`, potem `npm run dev` dla interfejsu. Pełna analiza wymaga środowiska obsługującego funkcję oraz `ANTHROPIC_API_KEY`; ustaw prawidłowy dla konta model przez `ANTHROPIC_MODEL`.

## Granice tego wydania

Zawartość katalogu nie jest odczytem LIVE, a opisy generowane przez model nie są zweryfikowanym benchmarkiem. Sprawdzaj ceny, wersje i parametry u dostawcy.

## Zajrzyj do kodu

- [`src/App.tsx`](./src/App.tsx)
- [`api/analyze.js`](./api/analyze.js)
- [`package.json`](./package.json)

---

**OsaTechGPT · Neon City** | [Portfolio](https://osatechgpt.dev)
