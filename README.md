# Mozek: jak si ho zprovoznit

Vytvořeno: 2026-12-04 · Autor: Petr Adámek, Sophia Solutions (připravil Claude)

**Mozek** je složka s poznámkami k vašim projektům. Píšete a čtete je v programu Obsidian a Claude si z nich bere kontext, takže mu nemusíte pořád znovu vysvětlovat projekt, lidi a zkratky. Co s Claudem vyřešíte, uloží zpátky pokynem **„doplň mozek“**.

Celé nastavení zabere asi 30 minut. Potřebujete:
- počítač s Windows,
- firemní účet v aplikaci Claude (desktop) s kartou **Code**,
- tuto startovací sadu. Repozitář je veřejný, účet na GitHubu nepotřebujete.

---

## 1. Nainstalujte Obsidian (5 min)

1. Stáhněte Obsidian z [obsidian.md](https://obsidian.md/download) a nainstalujte ho.
2. Účet ani licenci nepotřebujete. Obsidian je od února 2025 zdarma i pro práci ([zdroj](https://obsidian.md/blog/free-for-work/)).
3. Obsidian Sync ani Publish nezapínejte. Mozek zůstává jen na vašem disku.

## 2. Stáhněte startovací sadu (5 min)

1. Na stránce tohoto repozitáře klikněte na zelené tlačítko **Code** → **Download ZIP**.
2. ZIP rozbalte. Vznikne složka `mozek-startovaci-sada-main`, ve které je tento návod (`README.md`) a složky `mozek` a `skills`.
3. Otevřete tu složku v Průzkumníku, klikněte pravým tlačítkem do prázdného místa a zvolte **Otevřít v terminálu**.
4. V terminálu zkopírujte mozek do své uživatelské složky:

```powershell
if (Test-Path "$env:USERPROFILE\mozek") { "Složka mozek už existuje, nic nekopíruji." } else { Copy-Item -Recurse ".\mozek" "$env:USERPROFILE\mozek" }
```

5. A skill „doplň mozek“ do nastavení Clauda:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\mozek" | Out-Null; Copy-Item ".\skills\mozek\SKILL.md" "$env:USERPROFILE\.claude\skills\mozek\SKILL.md" -Force
```

Stejný příkaz použijte i později, když se skill v repozitáři aktualizuje. Váš mozek s poznámkami tím nepřepíšete.

Mozek teď máte v `C:\Users\<vaše jméno>\mozek`. Nedávejte ho do složky, která se synchronizuje do cloudu (OneDrive, Google Drive), pokud v něm budou klientská data.

**Co ve startovací sadě je:**

| Složka nebo soubor | K čemu |
|---|---|
| `00-Inbox` | všechno nové, při psaní netřídit |
| `10-Projekty` | jedna složka na projekt; je tu ukázkový projekt s fiktivními daty |
| `20-Oblasti` | trvalé agendy (SQL Server, Power BI…) |
| `30-Reference` | návody a vyřešené chyby; je tu poznámka „Jak používat mozek“ |
| `90-Archiv` | hotové věci, nemazat |
| `99-Meta` | šablony (Projekt, Meeting, Daily) a přílohy |
| `CLAUDE.md` | pravidla, podle kterých Claude s mozkem pracuje |

## 3. Otevřete mozek v Obsidianu (5 min)

1. Spusťte Obsidian a zvolte **Open folder as vault** (Otevřít složku jako trezor).
2. Vyberte `C:\Users\<vaše jméno>\mozek`.
3. Když se Obsidian zeptá na důvěryhodnost složky, potvrďte. Komunitní pluginy nepotřebujete.
4. Šablony jsou už nastavené. Ověření: otevřete novou poznámku, stiskněte `Ctrl+P`, napište **Templates: Insert template** a vyberte šablonu **Projekt**.

Prohlédněte si ukázkový projekt `10-Projekty/DEMO Reporting prodejů`. Tak vypadá hlavní poznámka projektu a zápis ze schůzky.

## 4. Napojte Clauda (5 min)

1. Otevřete aplikaci Claude a přepněte na kartu **Code**.
2. Založte novou session a jako složku vyberte `C:\Users\<vaše jméno>\mozek`.
3. Vyzkoušejte, že Claude mozek čte:

> Co víš o projektu DEMO Reporting prodejů? Uveď, ze kterých poznámek to máš.

Claude by měl odpovědět z ukázkových poznámek a říct, ze kterých souborů odpověď má.

## 5. Založte svůj první projekt (10 min)

1. Ve složce `10-Projekty` vytvořte složku projektu a v ní poznámku se stejným názvem.
2. Vložte šablonu **Projekt** a vyplňte: cíl, lidi, kdy jsou statusy, zkratky, odkazy na dokumenty.
3. Ukázkový projekt smažte nebo přesuňte do `90-Archiv`.

Tip: hlavní poznámku projektu nemusíte psát ručně. Popište Claudovi projekt vlastními slovy a požádejte ho: *„Založ v mozku poznámku projektu X podle šablony.“*

## 6. Používejte ho

Tři situace, které jsem ukazoval na SYKu:

| Situace | Co napsat Claudovi |
|---|---|
| Zápis ze schůzky | *„Z tohoto přepisu udělej zápis podle šablony Meeting a odkaž ho na projekt X.“* (vložte přepis nebo poznámky) |
| Otázka na projekt | *„Co je na projektu X otevřené? Uveď, ze kterých zápisů to máš.“* |
| Uložit, co jste vyřešili | **„doplň mozek“** |

Po „doplň mozek“ Claude nejdřív zkontroluje, co už v mozku je, a doplní jen nové. Na konci řekne, co přidal, co aktualizoval a co přeskočil.

**Návyky, které se osvědčily:**
- Nové věci do `00-Inbox`, třídit jednou týdně.
- Po každé větší práci s Claudem napsat „doplň mozek“.
- Nepilovat systém, psát poznámky. Struktura vyroste z obsahu.

**Pravidla:**
- Hesla, klíče, tokeny ani connection stringy do mozku nepatří. Zapište jen, kde se berou.
- Data různých zákazníků nemíchejte, každý zákazník má svůj projekt.
- Velké dokumenty nechte na disku projektu, do mozku jen shrnutí a odkaz.

## 7. Volitelně: přepisy schůzek z Wispr Flow

Když používáte Wispr Flow na poznámky ze schůzek, můžete ho připojit ke Claudovi jako konektor (v aplikaci Claude: Nastavení → Konektory). Pak stačí napsat:

> Najdi ve Wispr Flow poslední status projektu X a udělej z něj zápis do mozku.

Bez Wispr Flow mozek funguje stejně, přepis nebo vlastní poznámky jen vložíte do konverzace ručně. Než schůzku nahráváte, ověřte, že s tím účastníci souhlasí, u schůzek se zákazníkem i zákazník.

---

## Když něco nefunguje

| Problém | Řešení |
|---|---|
| Claude o projektu nic neví | Session je otevřená v jiné složce. Založte novou session ve složce `mozek`. |
| „doplň mozek“ nic nedělá | Skill není na místě. Musí existovat `C:\Users\<vaše jméno>\.claude\skills\mozek\SKILL.md`. Pak založte novou session. |
| Šablony se nenabízejí | Obsidian → Nastavení → Core plugins → zapnout **Templates**, složka šablon `99-Meta/Templates`. |
| Claude zapsal do špatné složky | Přesuňte poznámku v Obsidianu (odkazy se upraví samy) a řekněte mu, kam patří. |

Pomoc s nastavením: Petr Adámek. Připomínky a nápady můžete psát do **Issues** v tomto repozitáři (potřebujete k tomu účet na GitHubu).
