# Deltagere

**Tilstede:** Henrik, Sune, Anne, Thomas, Thomas, Agnete og Bartosz.

# Beslutninger

1. Der arbejdes videre med én **main branch** og flere **feature branches**. Der indføres ikke en særskilt development branch på nuværende tidspunkt.

2. Ændringer udvikles i en **feature branch** og sendes som en **pull request** til **main branch**.

3. **Code review** afholdes fast den anden mandag i hver måned og bestilles via [os2borgerpc@kit.dk](mailto:os2borgerpc@kit.dk). KIT etablerer en rotationsordning for ansvaret for reviews.

4. Ved code review foretages som minimum et teknisk tjek af, at løsningen kan bygges og køre uden fejl.

5. **Release** og **idriftssættelse** blev defineret som to adskilte processer:
   - **Release** er tagging af en ny version på GitHub.
   - **Idriftssættelse** er udrulning af versionen hos kunderne.

6. Mindre ændringer kan gå direkte fra **release** til **idriftssættelse**. Større ændringer kan eventuelt først afprøves i Sønderborg som pilot.

7. Kritiske forhold, herunder sikkerhedsrelaterede ændringer, håndteres særskilt og uden for den faste månedlige proces.

8. **Udviklings- og vedligeholdelsesopgaver** faktureres til OS2BorgerPC-produktet, mens **idriftssættelse** hos kunderne hører under KIT's driftsaftaler og ikke skal faktureres som udviklingsarbejde.

9. Kommunikation kan fortsat samles på **os2borgerpc@kit.dk**, selvom udvikling og drift holdes adskilt internt.

10. **Releaseprocessen** skal beskrives tydeligere, herunder håndtering af **tags**, **changelog** og de konkrete trin i processen. Sune undersøger, hvilken dokumentation der allerede findes.

11. Der blev peget på et fremtidigt behov for automatisering i **CI-processerne**, eksempelvis automatisk kontrol af **changelog** i forbindelse med pull requests.

12. Ved nye kundehenvendelser skal den produktansvarlige inddrages tidligt. Der er desuden behov for en fast onboardingprocedure eller checkliste.

13. Nye kunder kan tilbydes et fælles introduktionsmøde, hvor produktforvaltningen præsenterer OS2-fællesskabet, og KIT orienterer om hosting og drift.

14. Der arbejdes videre med en ændring af **core scripts**, da den nuværende løsning gør det vanskeligt at teste nye versioner inden en egentlig release.

15. Målet er, at **core scripts** fremover skal kunne styres via en **commit hash** uden krav om et release-tag. Ændringen vil også påvirke grupper, sikkerhedsscripts og joblog.

16. Ændringen af **core scripts** skal beskrives i en **ADR (Architecture Decision Record)**. Fremover skal større arkitekturbeslutninger dokumenteres på samme måde.

17. Den produktansvarlige opretter et GitHub-issue, der beskriver kravene til og udfordringerne med **core scripts**. Herefter vurderer Henrik de mulige løsningsmodeller.

18. Agnete sørger for, at relevante deltagere får GitHub-adgang med de nødvendige **maintain-rettigheder** til de relevante projekter.
