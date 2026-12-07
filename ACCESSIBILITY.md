# Zpráva o přístupnosti

Tento soubor je pracovní protokol. Výsledky označte až po skutečném otestování
konkrétní nasazené stránky. Nevkládejte smyšlené výsledky ani hashe commitů.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Neprovedeno | Neprovedeno |
| WAVE (Errors a Contrast Errors) | Neprovedeno | Neprovedeno |
| Test klávesnicí | Neprovedeno | Neprovedeno |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit hash) | Kritérium WCAG |
| --- | --- | --- | --- |
| Doplňte skutečný nález č. 1 | Doplňte nástroj nebo ruční test | Doplňte hash | Doplňte kritérium |
| Doplňte skutečný nález č. 2 | Doplňte nástroj nebo ruční test | Doplňte hash | Doplňte kritérium |
| Doplňte skutečný nález č. 3 | Doplňte nástroj nebo ruční test | Doplňte hash | Doplňte kritérium |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Doplňte výsledek | Neověřeno |
| prefers-contrast: more | Doplňte výsledek | Neověřeno |
| prefers-reduced-motion: reduce | Doplňte výsledek | Neověřeno |
| prefers-reduced-transparency: reduce | Doplňte výsledek | Neověřeno |
| forced-colors: active | Doplňte výsledek | Neověřeno |
| Kombinace dark + more | Doplňte výsledek | Neověřeno |

## Kontrolní seznam WCAG 2.2 A a AA

U každého kritéria doplňte skutečný stav: **Splněno**, **Nevztahuje se** nebo **Nesplněno**,
a konkrétní důvod. Stránka nebyla automaticky ani ručně otestována, proto zde nelze
poctivě předvyplnit shodu s WCAG.

### 1 Vnímatelnost
| Kritérium | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- |
| 1.1.1 Non-text Content | A | K ověření | Obrázky mají textové alternativy; ověřte jejich přesnost. |
| 1.2.1 Audio-only and Video-only (Prerecorded) | A | K ověření | Na stránce není audio ani video. |
| 1.2.2 Captions (Prerecorded) | A | K ověření | Na stránce není video. |
| 1.2.3 Audio Description or Media Alternative (Prerecorded) | A | K ověření | Na stránce není video. |
| 1.2.4 Captions (Live) | AA | K ověření | Na stránce není živé video. |
| 1.2.5 Audio Description (Prerecorded) | AA | K ověření | Na stránce není video. |
| 1.3.1 Info and Relationships | A | K ověření | Použity nadpisy, sekce, navigace a datová tabulka. |
| 1.3.2 Meaningful Sequence | A | K ověření | Pořadí obsahu v HTML odpovídá vizuálnímu pořadí. |
| 1.3.3 Sensory Characteristics | A | K ověření | Pokyny nejsou založeny pouze na tvaru, barvě či poloze. |
| 1.3.4 Orientation | AA | K ověření | Rozvržení nevyžaduje konkrétní orientaci. |
| 1.3.5 Identify Input Purpose | AA | K ověření | Stránka neobsahuje vstupní formuláře. |
| 1.4.1 Use of Color | A | K ověření | Odkazy jsou rozlišeny také podtržením. |
| 1.4.2 Audio Control | A | K ověření | Stránka nepřehrává zvuk. |
| 1.4.3 Contrast (Minimum) | AA | K ověření | Ověřte všechny kombinace barev nástrojem pro kontrast. |
| 1.4.4 Resize Text | AA | K ověření | Rozměry textu používají relativní jednotky; ověřte zvětšení. |
| 1.4.5 Images of Text | AA | K ověření | Text je skutečný text HTML, ne obrázek. |
| 1.4.10 Reflow | AA | K ověření | Ověřte šířku 320 CSS px a zvětšení. |
| 1.4.11 Non-text Contrast | AA | K ověření | Ověřte kontrast hranic a indikátoru fokusu. |
| 1.4.12 Text Spacing | AA | K ověření | Ověřte uživatelské nastavení mezer. |
| 1.4.13 Content on Hover or Focus | AA | K ověření | Stránka nezobrazuje dodatečný obsah pouze při hoveru/fokusu. |

### 2 Ovladatelnost
| Kritérium | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- |
| 2.1.1 Keyboard | A | K ověření | Navigační odkazy lze ovládat klávesnicí. |
| 2.1.2 No Keyboard Trap | A | K ověření | Stránka nemá vlastní interaktivní widgety. |
| 2.1.4 Character Key Shortcuts | A | K ověření | Nejsou definovány klávesové zkratky. |
| 2.2.1 Timing Adjustable | A | K ověření | Obsah nemá časový limit. |
| 2.2.2 Pause, Stop, Hide | A | K ověření | Není zde automaticky se pohybující ani aktualizovaný obsah. |
| 2.3.1 Three Flashes or Below Threshold | A | K ověření | Stránka neobsahuje blikající obsah. |
| 2.4.1 Bypass Blocks | A | K ověření | Skip link přeskočí navigaci na hlavní obsah. |
| 2.4.2 Page Titled | A | K ověření | Dokument má smysluplný titulek. |
| 2.4.3 Focus Order | A | K ověření | Pořadí fokusu vychází z pořadí DOM. |
| 2.4.4 Link Purpose (In Context) | A | K ověření | Texty odkazů popisují cíl nebo funkci. |
| 2.4.5 Multiple Ways | AA | K ověření | Navigace a přímé odkazy na sekce poskytují orientaci; ověřte požadavky zadání. |
| 2.4.6 Headings and Labels | AA | K ověření | Nadpisy popisují jednotlivé sekce. |
| 2.4.7 Focus Visible | AA | K ověření | Fokus má výrazný obrys. |
| 2.4.11 Focus Not Obscured (Minimum) | AA | K ověření | Není použita pevně ukotvená překrývající hlavička. |
| 2.5.1 Pointer Gestures | A | K ověření | Nejsou vyžadována vícedotyková gesta. |
| 2.5.2 Pointer Cancellation | A | K ověření | Odkazy se aktivují standardním kliknutím. |
| 2.5.3 Label in Name | A | K ověření | Viditelné texty odkazů jsou jejich přístupnými názvy. |
| 2.5.4 Motion Actuation | A | K ověření | Ovládání pohybem zařízení se nepoužívá. |
| 2.5.7 Dragging Movements | AA | K ověření | Není vyžadováno přetahování. |
| 2.5.8 Target Size (Minimum) | AA | K ověření | Navigační odkazy mají minimální výšku; ověřte všechny cíle. |

### 3 Srozumitelnost
| Kritérium | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- |
| 3.1.1 Language of Page | A | K ověření | Kořenový element má `lang="cs"`. |
| 3.1.2 Language of Parts | AA | K ověření | Jinojazyčné části doplňte atributem `lang`, pokud se objeví. |
| 3.2.1 On Focus | A | K ověření | Fokus sám nemění kontext. |
| 3.2.2 On Input | A | K ověření | Stránka neobsahuje vstupní ovládací prvky. |
| 3.2.3 Consistent Navigation | AA | K ověření | Stránka má jednu konzistentní navigaci. |
| 3.2.4 Consistent Identification | AA | K ověření | Stejné funkce mají konzistentní označení. |
| 3.2.6 Consistent Help | A | K ověření | Stránka neposkytuje mechanismus nápovědy. |
| 3.3.1 Error Identification | A | K ověření | Stránka neobsahuje formulář ani validaci vstupů. |
| 3.3.2 Labels or Instructions | A | K ověření | Stránka neobsahuje vstupní pole. |
| 3.3.3 Error Suggestion | AA | K ověření | Stránka neobsahuje formulář. |
| 3.3.4 Error Prevention (Legal, Financial, Data) | AA | K ověření | Neprovádějí se právní, finanční ani datové transakce. |
| 3.3.7 Redundant Entry | A | K ověření | Stránka nevyžaduje opakované zadávání údajů. |
| 3.3.8 Accessible Authentication (Minimum) | AA | K ověření | Stránka neobsahuje přihlašování. |

### 4 Robustnost
| Kritérium | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- |
| 4.1.2 Name, Role, Value | A | K ověření | Použity nativní HTML odkazy, navigace a tabulka. |
| 4.1.3 Status Messages | AA | K ověření | Stránka nemá dynamické stavové zprávy. |
