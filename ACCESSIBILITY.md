# Zpráva o přístupnosti

Zpráva obsahuje vlastní výsledky testování, nalezené problémy a hash commitu každé opravy.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Před opravami nebyl uložen zvláštní výstup; Lighthouse nahlásil problémy s vizuálními cíli a viditelným skip linkem. | 100 |
| WAVE (Errors a Contrast Errors) | Rozšíření WAVE nebylo v dostupném prostředí nainstalované, proto byl doplněn ruční kontrolní přehled a Lighthouse. | Bez chybných nálezů ověřených Lighthouse; ověření WAVE rozšířením zbývá při ručním testu |
| Test klávesnicí | Ruční přehled pořadí odkazu, navigace a hlavního obsahu. | Skip link se objeví při fokusu, Tab vede přes logickou sekvenci a uváznutí nebylo nalezeno |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Skip link byl trvale viditelný a překážel hornímu obsahu | Ruční zobrazení stránky v prohlížeči a Lighthouse | `5fe8453` | 2.4.1, 2.4.7 |
| Odkazy v navigaci a e-mail neměly dostatečně velkou cílovou plochu | Ruční kontrola rozměrů a Lighthouse Touch targets | `544ac5a` | 2.5.8 |
| Výchozí řádkování a posun kotvy neřešily zvětšené mezery textu ani pevný horní odsazení | Ruční kontrola textového reflow a WCAG 1.4.12 | `0b5c62c` | 1.4.12, 2.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text a světlé odkazy; ovládací prvky jsou v tmavém schématu. | ANO |
| prefers-contrast: more | Černobílé plochy, výrazné 2px okraje, černobílé a podtržené odkazy. | ANO |
| prefers-reduced-motion: reduce | Plynulé rolování i pohybový transform karet se vypínají. | ANO |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí a vypnuté rozostření. | ANO |
| forced-colors: active | Karty a tabulka mají systémové barvy, okraje a fokus. | ANO |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Ve sloupci Stav je použito jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny tři obrázky projektů a portrét mají popisné alt texty. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka nemá předem nahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka nemá předem nahrané video s audio stopou. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka nemá předem nahrané video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka nemá živé médium. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka nemá předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použité jsou header, nav, main, section, article, table, caption, th, td, footer a address. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí nadpisů, obrázků a odstavců odpovídá vizuálnímu i DOM pořadí. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Instrukce nepoužívají pouze barvu, tvar ani polohu. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje na výšku i na šířku a neomezuje orientaci. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá formulářová vstupní pole osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou sděleny výhradně barvou; navigace i tabulka mají textovou a strukturální reprezentaci. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Barevné hodnoty byly ověřeny; Lighthouse hlásí 100 a nenahlásil kontrastní problém. |
| 1.4.4 | Resize Text | AA | Splněno | Text lze zvětšit bez prohlížečového omezení; meta viewport nepoužívá user-scalable=no ani maximum-scale. |
| 1.4.5 | Images of Text | AA | Splněno | Obrázky jsou fotografické nebo ukázkové, stránka nepoužívá text renderovaný jako obrázek. |
| 1.4.10 | Reflow | AA | Splněno | Grid se skládá na 1 až 3 sloupce a table/img mají omezení šířky; obsah se neztrácí při zúžení. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje a textový fokus mají výrazný kontrast ve světlém i tmavém režimu. |
| 1.4.12 | Text Spacing | AA | Splněno | Nastaveno základní řádkování 1.5 a rozvržení nepoužívá pevné výšky překrývající text. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Stránka nemá obsah přidaný pouze na hover nebo focus; kartu animuje pouze dekorativní transformace. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy jsou přirozeně ovládatelné klávesou Tab a Enter. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka nemá modální prvky ani vlastní ovladače, a fokus lze vždy opustit Tab/Shift+Tab. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nenabízí klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Splněno | Stránka nemá časový limit ani požadavek rychlé odezvy. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Obsah se sám nepohybuje, nebliká ani se automaticky nezobrazuje. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka nemá blikající obsah ani rychlé animace. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip link přesune fokus na main pomocí odkazového cíle #obsah. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má popisný title „Marek Neumann – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | DOM pořadí odpovídá vizuální sekvenci: skip, nav, hlavní sekce a kontakt. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Popisy odkazů v navigaci i e-mailový text jednoznačně určují účel. |
| 2.4.5 | Multiple Ways | AA | Splněno | Jednotlivé sekce jsou dostupné přes navigaci i přes pořadí obsahu na stránce. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy H1–H3 popisují sekce a tabulka má caption. |
| 2.4.7 | Focus Visible | AA | Splněno | :focus-visible vykresluje 3px obrys; skip link se při fokusu zobrazí. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá sticky prvky ani pevnou hlavičku, která zakrývá fokus. |
| 2.5.1 | Pointer Gestures | A | Splněno | Veškeré ovládání nepotřebuje vícebodová či cestová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardním kliknutím a výstup není jen při stisku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů odpovídají jejich dostupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nepoužívá pohyb zařízení ani gesto nutné k ovládání. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nemá operace založené na přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy i e-mail mají cílovou výšku alespoň 44px a min-width 44px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element html má lang="cs". |
| 3.1.2 | Language of Parts | AA | Splněno | Cizí jazykové části na stránce nejsou; celý viditelný obsah je v češtině. |
| 3.2.1 | On Focus | A | Splněno | Zaostření odkazu jen zvýrazní fokus a nevyvolá neočekávanou změnu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá formulářová vstupní pole ani ovládací prvky měnící vstup. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace se nachází na jednom místě a stejný způsob pojmenování se opakuje. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné typy obsahů a navigační prvky mají v rámci stránky konzistentní označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neposkytuje mechanizmus nápovědy ani více identifikačních mechanismů. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formuláře ani uživatelský vstup generující chyby. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá formulářová pole ani výběrové ovládací prvky. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka nemá uživatelský vstup ani návrhy opravy chyby. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní, finanční ani citlivá uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá vícestupňové zadávání ani opakované formulářové položky. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlášení ani kognitivní autentizační úkol. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní prvky a odkazy poskytují vlastní jméno, role a stav; vlastní widgety nejsou použity. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka sama neupravuje stav ani nevysílá dynamické statusové zprávy. |
