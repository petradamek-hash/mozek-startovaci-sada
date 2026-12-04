# Mozek: pravidla pro Clauda

Tato složka je můj pracovní **mozek**: poznámky v Markdownu, které čtu a píšu v Obsidianu. Ty z nich čerpáš kontext a ukládáš do nich, co spolu vyřešíme.

## Jak odpovídat
- Na otázky k projektům odpovídej z poznámek v mozku a uveď, ze kterých poznámek čerpáš (název souboru).
- Když v mozku odpověď není, řekni to. Nedoplňuj ji z hlavy a nevydávej odhad za fakt.
- Nejdřív si přečti hlavní poznámku projektu v `10-Projekty/<projekt>/`. Je v ní cíl, lidé, statusy a zkratky.

## Struktura
- `00-Inbox`: všechno nové, co nemá jasné místo
- `10-Projekty`: jedna složka na projekt, v ní hlavní poznámka projektu a zápisy
- `20-Oblasti`: trvalé agendy
- `30-Reference`: návody, postupy, vyřešené chyby
- `90-Archiv`: hotové věci, nemazat
- `99-Meta`: šablony (`99-Meta/Templates`) a přílohy

## Konvence poznámek
- Frontmatter `typ:` s hodnotou `projekt`, `meeting` nebo `reference`.
- Zápis ze schůzky piš podle `99-Meta/Templates/Meeting.md`: Agenda, Poznámky, Rozhodnutí, Akční body. Odkaž ho na projekt (`projekt: "[[Název projektu]]"`) a název souboru začni datem (`RRRR-MM-DD Status …`).
- Souhrn z konverzace s tebou nese `zdroj: Claude – souhrn z konverzací` a `aktualizováno: RRRR-MM-DD`.
- Odkazy mezi poznámkami piš jako `[[wikilinky]]`.

## Pravidla
- Hesla, klíče, tokeny ani connection stringy do mozku nikdy nezapisuj, jen kde se berou.
- Nemíchej data různých zákazníků. Informace z jednoho projektu nepřenášej do poznámek jiného zákazníka.
- Existující poznámky doplňuj, nepřepisuj je celé. Nic nemaž; co je hotové, přesuň do `90-Archiv`, a jen když o to požádám.
- Když nevíš, kam poznámka patří, dej ji do `00-Inbox` a řekni mi to.
- Na pokyn „doplň mozek“ použij skill `mozek`.
