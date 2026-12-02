# Assets

## Branding v1.0 – M6

Logoet er AI-genereret og brugergodkendt. Registrér kilden i Credits. De afledte ikoner og UI-farver er forslag. Angiv ingen eksklusive rettigheder til AI-outputtet.

- Designkilde: `design/branding/fluejaeger-original.png` (1774 × 887, 1.954.053 B). Placeringen holder originalen uden for spillets public-mappe.
- Responsive logoer i `public/branding/`: 480 × 240 (36.466 B), 960 × 480 (97.122 B) og 1600 × 800 (184.158 B), alle WebP.
- Ikoner i `public/branding/`: `favicon.ico` (9.486 B, 16/32/48 px) og PNG ved 32 (2.789 B), 192 (66.037 B) og 512 px (342.402 B). Brug ICO og 32 px til browseren. Bevar de større forslag til senere brug.

Placér logoet centralt over de fire menuknapper i M6. Bevar motivet, farverne og 2:1-formatet, vis hele billedet og sigt efter maks. 900 CSS-px. Brug `srcset` med layoutets faktiske `sizes` og alt-tekst «Fluejæger», eller tom alt-tekst ved en identisk synlig overskrift. Sørg for plads til rigtige HTML-knapper og tydeligt tastaturfokus. Foreslået palette med mørk baggrund `#171310`, træbrun `#70452B`, gul `#FFD04A`, orange `#F58220`, rød `#D92D20` og lys tekst `#FFF3D6`. Brug retrotypografi med systemfont-fallback og verificér kontrast.

Brug browser-title «Fluejæger», `import.meta.env.BASE_URL` til public-URL'er og `%BASE_URL%branding/favicon.ico` i Vites HTML. Ved reel initialisering kan et mindre logo ledsage «Indlæser køkkenet…». Fjern status ved succes, og vis fejl med mulighed for nyt forsøg. Frihold sigtet under gameplay. Ikonerne kræver ingen PWA.

[GitHub-issue #1](https://github.com/ttcraftdk/fluejaeger/issues/1) følger implementering og manuel accept.
Proceduregenererede modeller, teksturer, lyd og original musik. Ingen kopier af eksisterende spil, musik eller beskyttede assets. PS1 er stilreference, ikke brug af brand-assets. Dokumentér tredjepartsbiblioteker og licenser i credits/THIRD_PARTY_NOTICES. Begræns partikler, teksturstørrelser og lydniveau. Dansk humor med cooldown; undgå at kommentarer dækker sigtet.
