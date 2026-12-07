# Osobní stránka

Responzivní osobní portfolio vytvořené pomocí sémantického HTML a CSS.

## Před odevzdáním upravte
- Nahraďte „Vaše jméno“ vlastním jménem a doplňte školu/obor.
- Upravte popis O mně, projekty a úrovně dovedností podle skutečnosti.
- Nahraďte ukázkový e-mail vlastním kontaktem.
- Ilustrační SVG můžete ponechat, nebo je nahradit vlastními obrázky; vždy zachovejte smysluplný `alt`.

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna (`min-width: 40em`, `60em`, `80em`) | Rozvržení se postupně rozšiřuje a navigace i projektové karty se přeskupují podle dostupného místa. |
| Tmavý režim (`prefers-color-scheme: dark`) | CSS proměnné přepnou barvy ploch, textu, odkazů a okrajů a `color-scheme` upraví nativní prvky. |
| Vyšší kontrast (`prefers-contrast: more`) | Zesílí okraje, odstraní stíny a zajistí výrazné podtržení odkazů pro lepší rozlišitelnost. |
| Omezený pohyb (`prefers-reduced-motion: reduce`) | Vypne plynulé rolování a zkrátí přechody a animace, aby omezil rušivý pohyb. |
| Omezená průhlednost (`prefers-reduced-transparency: reduce`) | Karty a další plochy používají neprůhledné pozadí bez rozostření. |
| Vynucené barvy (`forced-colors: active`) | Okraje a fokus používají systémové barvy, takže zůstávají viditelné i ve vysokém kontrastu. |
| Kombinace dark + more | Samostatné pravidlo pro tmavý režim se zvýšeným kontrastem nastaví černé plochy, světlý text a výrazné odkazy. |

## Kontrola přístupnosti
Před odevzdáním proveďte skutečné testy podle `ACCESSIBILITY.md` (Lighthouse, WAVE, validátor W3C, klávesnice, zvětšení a čtečka obrazovky). Výsledky a hashe opravných commitů doplňte až po jejich provedení.

## Nasazení
Větev `main` lze nasadit na GitHub Pages pomocí připraveného workflow v `.github/workflows/pages.yml`. V nastavení repozitáře zvolte **Settings → Pages → Source: GitHub Actions**.
