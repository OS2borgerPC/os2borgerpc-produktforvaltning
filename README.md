# OS2BorgerPC Produktforvaltning

Dette repository understøtter produktforvaltningen for OS2BorgerPC.  
Her samles centrale dokumenter, beslutninger og arbejdsgrundlag, så der er én fælles og transparent kilde for styring og koordinering.

## Versionsstyring, transparens og sporbarhed i produktforvaltning

OS2BorgerPC har valgt at understøtte versionsstyring, transparens og sporbarhed i produktforvaltningen ved at flytte beslutnings- og styringsdokumentation til Git, således at denne dokumentation kan knyttes direkte til ændringer i kildekode, contribution-guidelines og konfigurationsfiler.

Dette betyder i praksis følgende:

Der etableres et forvaltningsrepository i produktets Git-organisation til håndtering af:

- Dagsordner og mødereferater
- Strategi, visioner, roadmaps og udviklingsplaner
- Intern opgavestyring og opfølgning i produktsamarbejdet
- Der linkes fra produktets dokumentationssite til produktforvaltningsrepo

## Præsentationer

Marp-præsentationer bruger det fælles tema i `dokumenter/os2-presentation/os2.css`,
som er registreret til Marp-udvidelsen i VS Code. Åbn repository-roden som
workspace for at bruge temaet i forhåndsvisning og eksport.

For at bygge præsentationen om leverandørsamarbejde fra repository-roden:

```sh
npx @marp-team/marp-cli --theme-set dokumenter/os2-presentation/os2.css --allow-local-files --pdf dokumenter/2026-12-03-kit-leverandorsamarbejde/slides.md
```



