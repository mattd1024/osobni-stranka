# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 94 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors (1 Alert: skip link) | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Chyběl výrazný fokus a skrytí skip-linku | Všechny odkazy dostupné přes Tab, viditelný fokus |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Chybějící výrazný obrys zaměření (`:focus-visible`) | Test klávesnicí | `288f24d` | 2.4.7 |
| Malá klikací plocha odkazů v navigaci | Ruční kontrola WCAG 2.2 | `7915fe2` | 2.5.8 |
| Chybějící styly pro odkaz přeskočení navigace (`.skip-link`) | WAVE / test klávesnicí | `3b93eca` | 2.4.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí (`#121212`), světlý text a světle modré odkazy | Ano |
| prefers-contrast: more | Černobílý kontrast AAA, 2px rámečky karet a podtržené odkazy | Ano |
| prefers-reduced-motion: reduce | Vypnuté animace `fadeIn`, přechody a plynulé rolování | Ano |
| prefers-reduced-transparency: reduce | Plné pozadí karet bez průhlednosti a `backdrop-filter` | Ano |
| forced-colors: active | Systémové barvy (`Canvas`, `CanvasText`, `LinkText`) a okraje karet | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky na stránce mají atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není zvukový ani obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná videa. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce nejsou žádná videa. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce nejsou žádná videa. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `footer`), nadpisy `h1`–`h3` a tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu pořadí čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný text neodkazuje pouze na barvu, tvar nebo umístění. |
| 1.3.4 | Orientation | AA | Splněno | Web funguje na výšku i na šířku bez uzamčení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou formulářové vstupy. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou jen v barvě, odkazy jsou odlišeny i kontextem a v kontrastním režimu podtržením. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu i odkazů je nad 4,5:1 ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Při přiblížení na 200 % se žádný obsah neztratí ani nepřekrývá. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý obsahový text je zapsán jako skutečný HTML text. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px (400 % zoom) se obsah zalomí do jednoho sloupce bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet (`--border`) a obrysy fokusu (`:focus-visible`) mají dostatečný kontrast. |
| 1.4.12 | Text Spacing | AA | Splněno | Při zvýšení řádkování a rozestupů písmen a slov se text neořízne. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce nejsou žádné vyskakovací bubliny ani tooltipy. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Celá stránka i všechny odkazy jsou ovladatelné klávesnicí (`Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus nikde neuvízne a lze projít celou stránkou tam i zpět (`Shift+Tab`). |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá jednopísmenné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Animace `fadeIn` trvá 0,5 s a neběží ve smyčce. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné blikající prvky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku `body` je odkaz `.skip-link` pro přeskočení navigace. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný `<title>Matěj David – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí `Tab` sleduje logickou strukturu od skip-linku po patičku. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Text každého odkazu jednoznačně určuje jeho cíl. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkový web, nikoli sadu více stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny sekce mají jasné nadpisy (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`). |
| 2.4.7 | Focus Visible | AA | Splněno | Interaktivní prvky mají viditelný obrys díky `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Na strance není pevná lišta, která by zakrývala prvek s fokusem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až při uvolnění tlačítka myši (`click`). |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů se shodují s jejich přístupným názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nereaguje na pohyb zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou prvky ovládané přetahováním. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají `min-width: 24px`, `min-height: 24px` a `padding`. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk stránky je určen atributem `lang="cs"` na `html`. |
| 3.1.2 | Language of Parts | AA | Splněno | Názvy programovacích jazyků (Java, Python, C#) jsou v češtině běžně užívané. |
| 3.2.1 | On Focus | A | Splněno | Zaměření odkazu klávesnicí nevyvolá neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka s jednou navigací. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy a karty projektů mají jednotný styl a chování. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Na stránce není opakovaný blok nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formuláře. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neumožňuje odesílání žádných dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce neprobíhá zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity nativní sémantické značky HTML (`a`, `nav`, `table`, `th`, `address`). |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje žádné dynamicke stavové zprávy. |