# Domov

Sdilene datove uloziste pro domaci asistenty — Claude Code pluginy [Pompo](https://github.com/paffkaDigital/pompo) (zahrada) a [Rendl](https://github.com/paffkaDigital/rendl) (kuchyne).

Kazdy plugin uklada data samostatne. Toto repo je umoznuje mit pohromade — zalohovana v gitu, sdilena mezi uzivateli a pristupna vsem pluginum najednou.

## Struktura

```
chaloupka/            # nazev si zvol libovolne
├── pompo/            # data zahradniho asistenta
│   ├── profil.md
│   ├── persona.md
│   ├── rostliny/
│   ├── vysevy/
│   ├── inventar/
│   ├── mista/
│   ├── prace/
│   └── denik/
├── rendl/            # data kuchynskeho asistenta
│   ├── profil.md
│   ├── persona.md
│   ├── recepty/
│   ├── sklad/
│   ├── jidelnicky/
│   └── nakupy/
└── sdilene/          # volitelne — data sdilena mezi pluginy
```

Data se naplni automaticky pri onboardingu kazdeho pluginu. Prazdne adresare staci vytvorit predem.

## Nastaveni

### 1. Vytvor repo

```bash
mkdir -p ~/moje-data/{pompo,rendl,sdilene}
cd ~/moje-data
git init
git branch -m main
```

### 2. Nasmeruj pluginy na repo

Kazdy plugin cte cestu k datum z konfiguracniho souboru. Vytvor je rucne:

**Pompo** (`~/.config/pompo/config.md`):

```markdown
---
pompo_home: "/absolutni/cesta/k/moje-data/pompo"
---

# Konfigurace Pompa

- **Datovy adresar:** /absolutni/cesta/k/moje-data/pompo
```

**Rendl** (`~/.config/rendl/config.md`):

```markdown
---
rendl_home: "/absolutni/cesta/k/moje-data/rendl"
---

# Konfigurace Rendla

- **Datovy adresar:** /absolutni/cesta/k/moje-data/rendl
```

> **Pozor:** Pouzij absolutni cesty (ne `~` nebo `$HOME`).

### 3. Spust onboarding

Po nastaveni konfigurace spust Claude Code session s obema pluginy. Kazdy plugin pri prvnim kontaktu spusti onboarding a vytvori potrebne soubory v tebou zvolenem adresari.

### 4. (Volitelne) Pridej remote

```bash
cd ~/moje-data
git add -A
git commit -m "Initial setup"
git remote add origin <tvoje-repo-url>
git push -u origin main
```

## Sdileni mezi uzivateli

Pokud chces sdilet data s dalsim clovekem (partner, rodina):

1. Pridej je jako collaboratora na GitHub/GitLab repo
2. Naklonuji si repo: `git clone <repo-url> ~/moje-data`
3. Vytvoří si sve konfiguracni soubory (viz krok 2) ukazujici na svou lokalní kopii
4. Synchronizace pres `git pull` / `git push`

> **Tip:** Domluvte se, kdo edituje co, aby nevznikaly merge konflikty v .md souborech.

## Pridani dalsich pluginu

Repo je pripravene na rust. Pro novy plugin staci:

1. Vytvorit adresar v repo (`mkdir ~/moje-data/novy-plugin`)
2. Nastavit config pluginu aby ukazoval na tento adresar
3. Commitnout a pushnout

## Bez sdileneho repo

Pluginy fungují i bez sdileneho repo — kazdy si uklada data do `~/.config/{plugin}/` ve vychozim nastaveni. Sdilene repo je volitelna nadstavba.
