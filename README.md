# Osobní stránka

Osobní stránka Marka Neumanna s informacemi o projektech, zájmech a dovednostech.

## Adresa GitHub Pages

[marekneumann18.github.io/osobni-stranka](https://marekneumann18.github.io/osobni-stranka/)

Po aktivaci GitHub Pages se web nasazuje přes GitHub Actions po každém pushi do
větve `main`. Pro první nasazení musí být v nastavení repozitáře v **Settings →
Pages → Build and deployment → Source** vybráno **GitHub Actions**.

## Media rules

| Media rule | Co se mění a proč |
| --- | --- |
| `min-width: 40em`, `60em`, `80em` | Od 40em se obsah projektů skládá do dvou sloupců, od 60em do tří. Od 80em se zvětší odsazení hlavního obsahu a mezery mezi projekty. Navigace se od 40em zobrazuje v řádku. |
| `prefers-color-scheme: dark` | Při systémové volbě tmavého vzhledu se mění barvy pozadí, textu i odkazů a prohlížeč použije tmavé schéma ovládacích prvků. |
| `prefers-contrast: more` | Při požadavku na vyšší kontrast se používají černobílé plochy, výraznější okraje, podtržené odkazy a vypnou se obrázky na pozadí. |
| `prefers-color-scheme: dark` + `prefers-contrast: more` | Při obou nastaveních současně je pozadí černé, text bílý a odkazy světlé pro zachování vysokého kontrastu. |
| `prefers-reduced-motion: reduce` / `no-preference` | Při omezení pohybu se vypne plynulé rolování i pohyb karet; bez omezení se tyto jemné efekty zapnou. |
| `prefers-reduced-transparency: reduce` | Při požadavku na omezení průhlednosti mají karty plné pozadí a vypnuté rozostření. |
| `forced-colors: active` | Ve vynuceném barevném režimu používají karty, tabulka, odkazy a fokus systémové barvy, aby zůstaly zřetelné. |
