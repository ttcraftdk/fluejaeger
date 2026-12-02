# M0 – dokumentcommit, Issues og CI

Første commit på `main` samler udviklingspakken, M0-planen og `.gitignore`. Det offentlige repo oprettes tomt. Før første push gennemgås branch, remote, commit-id, diffstat, testresultater og commitmetadata, herunder at en privat mailadresse ikke følger med. Efter godkendelse af den konkrete push verificeres, at GitHub viser det forventede commit på `main`.

## Issue-kladder

| Titel | Opgave og accept |
|---|---|
| M0 · Opret repo og godkend dokumentcommit | Kontrollér ejer, offentlig synlighed og tom remote. Gennemgå filoversigt og commitmetadata. Luk først efter første godkendte push og verifikation af `main` på GitHub. |
| M1 · Vite, køkken og sigte | Efter særskilt M1-godkendelse oprettes `feature/m1-kitchen`. Kør build og kontrollér manuelt fast kamera, synlig riffel, pivot, mus, resize og fuldskærm. |
| M1 · Tilføj CI til push og pull requests | Tilføj CI, når Node-version, npm-lockfile, testscript og buildscript foreligger. Verificér test og build på en pull request. Link til M1-arbejdet. |
| M2 · Afklar præcision og tomme klik | Bekræft, at præcisionsbrøken bruger fluehits som tæller og affyrede skud som nævner. Afklar den særskilte statistik for træffere, hvis den også skal medregne objekter. |
| M4 · Afklar bølge- og bossdetaljer | Afklar spawn-intervaller, endeligt tilkaldsbudget for Fluekongen og combo ved bølgeskift. Brug 20 bølger og bossplaceringerne i BALANCING.md. |
| M6 · Afklar følsomhed og highscore ved pointlighed | Vælg en testbar effekt af følsomhed med fast kamera. Bekræft sortering ved pointlighed, herunder placering omkring top 10-grænsen. |
| M8 · Afklar rettigheder og manuel Pages-udgivelse | Afklar rettighedshaver, verificér tredjepartsnotitser, og indhent godkendelse af den konkrete release. Kontrollér URL og assets efter den manuelle udgivelse. |

## CI

- Tilføj `.github/workflows/ci.yml` i M1. Kør på `push` og `pull_request` med `contents: read`, projektets fastlagte Node LTS-version og den indcheckede npm-lockfile.
- Kør `npm ci`, `npm test` og `npm run build` i den rækkefølge. Tilføj Playwright-smoke, når browseropsætningen er klar. M0-dokumentcommitten gennemgår lokale dokument- og Git-kontroller.
- Bevar manuel milepælsgodkendelse sammen med grøn CI. Link GitHub-issue i den relevante PR.

## Pages

Planlæg en separat `workflow_dispatch` til M8, som kun kører fra `main` og bygger det præcise valgte commit. Kør test og build igen, og giv kun deploy-jobbet `pages: write` og `id-token: write`. Udgivelsen kræver godkendelse af det konkrete commit og efterfølgende kontrol af Pages-URL og assets. Push og merge kan udløse CI.
