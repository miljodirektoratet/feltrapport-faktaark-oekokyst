# feltrapport-faktaark-oekokyst
Faktaark for delprogrammene i ØKOKYST og feltrapporter fra siste gjennomførte overvåkingsår.

**Nettside:** https://miljodirektoratet.github.io/feltrapport-faktaark-oekokyst/

Nettsiden er bygget med [Jekyll](https://jekyllrb.com/) og temaet [Just the Docs](https://just-the-docs.com/). Temaet er tilgjengelig under [MIT-lisensen](https://github.com/just-the-docs/just-the-docs/blob/main/LICENSE.txt). Nettsiden oppdateres automatisk hver gang noe merges til `main`.

Nettsiden har to typer dokumenter:

- **Faktaark** – ett faktaark per delprogram i ØKOKYST.
- **Feltrapporter** – feltrapporter fra siste gjennomførte overvåkingsår.

Hvert dokument har en egen side som viser PDF-en.


## Legg inn et nytt dokument

Alt kan gjøres i nettleseren.

1. **Last opp PDF-en**
   - Faktaark: `assets/pdf/faktaark/`
   - Feltrapporter: `assets/pdf/feltrapporter/`

   Velg **Add file** > **Upload files**. Gi filen et kort navn uten mellomrom og æøå, for eksempel `skagerrak.pdf`. Velg **Create a new branch for this commit and start a pull request**. Hvis du bare skal oppdatere pdf-ene, legg inn filer med samme navn som de gamle.

2. **Hvis det er første gang et område får en fil - Lag en `.md`-fil** i samme branch, i mappen `faktaark/` eller `feltrapporter/`, med **Add file** > **Create new file**. Filen skal bare inneholde dette:

   Faktaark, f.eks. `faktaark/skagerrak.md`:
   ```yaml
   ---
   layout: faktaark
   title: Skagerrak
   parent: Faktaark
   kode: skagerrak
   nav_order: 1
   ---
   ```

   Feltrapport, f.eks. `feltrapporter/skagerrak.md`:
   ```yaml
   ---
   layout: feltrapport
   title: Skagerrak
   parent: Feltrapporter
   kode: skagerrak
   nav_order: 1
   ---
   ```

   - **layout**: `faktaark` eller `feltrapport`.
   - **title**: Navnet som vises på nettsiden.
   - **parent**: `Faktaark` eller `Feltrapporter`. Må være skrevet helt likt.
   - **kode**: Navnet på PDF-filen, uten `.pdf`. Store og små bokstaver må stemme.
   - **nav_order**: Rekkefølgen dokumentet vises i.

   Tekst som skrives under siste `---` vises over PDF-en.

   Dropp dette steget hvis du bare oppdaterer pdf-er og de beholder samme filnavn.

3. **Hvis du legger inn feltrapporter for et nytt overvåkingsår:** I samme branch, åpne _config.yml og endre variabelen for år:
`feltrapport_aar: 2026`
Året vises automatisk på forsiden, på oversikten over feltrapporter og på feltrapportsidene.


4. **Merge** pull requesten. Nettsiden oppdateres etter noen minutter. Dokumentet får automatisk link på forsiden, på seksjonssiden og i menyen.


## Oversikt over repoet

| Mappe eller fil | Innhold |
| --- | --- |
| `assets/pdf/faktaark/` | Faktaarkene som PDF. |
| `assets/pdf/feltrapporter/` | Feltrapportene som PDF. |
| `faktaark/`, `feltrapporter/` | `index.md` for seksjonssiden og én `.md`-fil per dokument. |
| `_layouts/faktaark.html`, `_layouts/feltrapport.html` | Malene for hvordan en dokumentside ser ut. |
| `_sass/`, `_includes/`, `assets/images/` | Farger, stil og logo. |
| `_config.yml` | Innstillinger for nettsiden. |
| `.github/workflows/pages.yml` | Bygger og publiserer nettsiden. |


## Kjøre nettsiden lokalt

Krever Ruby og Bundler.

```bash
bundle install
bundle exec jekyll serve
```

Åpne http://localhost:4000.


## Første gangs oppsett

Under **Settings** > **Pages** i repoet må **Source** være satt til **GitHub Actions**.
