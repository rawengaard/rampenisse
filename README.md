# Rampenisse-streker

Enkel mobil webapp med sjekkliste over rampenisse-streker og en adventskalender (1.–24. desember). Kryss av «gjort» eller «uaktuell», merk favoritter, legg til egne punkter, bruk en aktivitet i kalenderen, dra dagene opp og ned, og lås dagene du er sikker på.

Alt ligger i én fil (`index.html`) uten avhengigheter eller byggesteg. Data lagres i nettleseren (localStorage) på hver enhet.

## Publisere på GitHub Pages

1. Opprett et nytt repo på GitHub (f.eks. `rampenisse`).
2. Last opp `index.html`, `.nojekyll` og `README.md` til rotmappen i repoet.
3. Gå til **Settings → Pages**.
4. Under **Build and deployment**, velg **Deploy from a branch**, branch `main` og mappe `/ (root)`, og trykk **Save**.
5. Etter et minutt er siden live på `https://<brukernavn>.github.io/rampenisse/`.

Tips: På telefonen kan du legge siden på hjemskjermen via delingsmenyen i nettleseren.

## Endre innholdet

Startlisten ligger øverst i skriptet i `index.html`, i variabelen `SEED`. Nye kategorier som legges til der, dukker automatisk opp hos de som allerede bruker appen, uten at avkrysninger forsvinner.
