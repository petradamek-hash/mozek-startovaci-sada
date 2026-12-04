---
name: mozek
description: >
  Projde aktuální konverzaci, zjistí, co už je v mozku (Obsidian složka s poznámkami) uloženo,
  a doplní jen to nové, do správné složky a podle konvencí mozku. Použij vždy, když uživatel
  řekne „doplň mozek“, „ulož to do mozku“, „zapiš poznatky“ nebo „aktualizuj poznámky“, nebo
  když v konverzaci padlo něco, co by za měsíc nikdo nedohledal: rozhodnutí a jejich důvody,
  čísla, technické pasti, postupy. Nepoužívej na pouhé čtení mozku, na to stačí Read a Grep.
---

# Doplň mozek

Cílem není zapsat, co jsme dělali, ale **uchovat to, co by se jinak muselo znovu zjistit.**
Konverzace zmizí, mozek zůstane.

## Krok 1: Najdi mozek

V tomto pořadí:
1. Pracovní složka session, pokud obsahuje `CLAUDE.md` a složky `00-Inbox` a `10-Projekty`.
2. Proměnná prostředí `MOZEK`, pokud je nastavená.
3. `%USERPROFILE%\mozek` (např. `C:\Users\jmeno\mozek`).
4. Jinak se zeptej, kde mozek je. Nic nezakládej na odhadnutém místě.

Přečti `CLAUDE.md` v mozku a drž se jeho pravidel.

## Krok 2: Zjisti konvence

Vylistuj složky první úrovně a podívej se na frontmatter existujících poznámek stejného druhu
(`typ:`). Nevymýšlej vlastní konvence. Zápisy ze schůzek piš podle
`99-Meta/Templates/Meeting.md`.

## Krok 3: Posbírej kandidáty z konverzace

Sbírej:
- rozhodnutí **a jejich důvod**
- čísla, měření, výsledky
- technické pasti a chyby, které stály čas, i s řešením
- postupy a příkazy, které fungovaly
- odkazy na dokumenty, kontakty, systémy
- opravy dřívějších omylů

Nesbírej: mezikroky, věci dohledatelné jinde (git, kalendář), úvahy, které nevedly k závěru.

## Krok 4: Zjisti, co už uloženo je

To je jádro skillu. Pro každého kandidáta prohledej mozek (`Grep`) na klíčové pojmy, čísla
i synonyma a rozhodni:

| Nález | Akce |
|---|---|
| poznámka existuje a fakt v ní je | přeskoč |
| poznámka existuje, fakt chybí | doplň do ní |
| poznámka má rozpornou verzi | oprav a napiš, co se změnilo a kdy |
| k tématu nic není | založ novou poznámku |

## Krok 5: Zařaď

- Projekt → `10-Projekty/<projekt>/`, trvalá agenda → `20-Oblasti`, návod nebo vyřešená chyba → `30-Reference`.
- Když místo není jasné → `00-Inbox` a řekni to.
- Jedna poznámka na téma, ne na každé zjištění.

## Krok 6: Zapiš

- Dnešní datum zjisti příkazem (`Get-Date -Format yyyy-MM-dd`), ne z konverzace.
- Nová poznámka: frontmatter `typ: reference`, `zdroj: Claude – souhrn z konverzací`,
  `aktualizováno: RRRR-MM-DD`. Název poznámky podle tématu. Odkazy `[[wikilinky]]` na projekt a související poznámky.
- Existující poznámka: zachovej obsah, jen doplň nebo oprav a posuň `aktualizováno`. Nikdy ji nepřepisuj celou.
- Piš tak, aby to bylo srozumitelné bez kontextu konverzace.

## Krok 7: Shrň

Napiš, do kterého mozku jsi zapisoval, a pak ve třech skupinách: **přidáno** (co a kam),
**aktualizováno**, **přeskočeno, protože už uloženo**.

## Bezpečnost

- Hesla, klíče, tokeny a connection stringy do mozku nikdy. Zapiš jen, že přístup existuje a kde se bere.
- Nemíchej data různých zákazníků.
- Nic nemaž a necommituj.
