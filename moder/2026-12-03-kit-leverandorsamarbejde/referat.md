# Referat af leverandørmøde med KvalitetsIT 

Dato: 03-12-2026 kl. 10:30-12

## Deltagere

**Tilstede:** Henrik, Sune, Anne, Thomas, Thomas, Agnete og Bartosz.

## Samarbejdsmodel

- Der arbejdes videre med én **main branch** og flere **feature branches**. Der indføres ikke en særskilt development branch på nuværende tidspunkt.

- Ændringer udvikles i en **feature branch** og sendes som en **pull request** til **main branch**.

- Pull-requests skal være testede testede af udvikleren inden de sendes til review.

- Kritiske forhold, herunder sikkerhedsrelaterede ændringer, håndteres særskilt og uden for den faste månedlige proces.


## Månedlig releasecyklus

- **Første mandag i hver måned:**  Agnete giver besked på [os2borgerpc@kit.dk](mailto:os2borgerpc@kit.dk) om der er review-opgaver i denne måned.

- **Anden mandag i hver måned:** 
    - KIT laver code review på indkomne opgaver. KIT etablerer en rotationsordning for ansvaret for reviews. 
    - KIT foretager et teknisk tjek af, at løsningen kan bygges og køre uden fejl. 
    - KIT tagger en ny release

- **Tredje onsdag i hver måned**:    
    - KIT idriftsætter ny release hos deres OS2borgerPC driftskunder i det aftale servicevindue.
    - Ved større release kan det aftales at Sønderborg Kommune kører den i pilotdrift i en måned, før den udrulles til andre kommuner.

## Øvrige aftaler

**Sune** undersøger hvilken dokumentation der allerede findes på release-processen. Releaseprocessen skal beskrives klart, så alle er enige om hvilke trin der skal udføres. Sune undersøger, hvilken dokumentation der allerede findes.

**Anne** undersøger om alle Thomas, Thomas, Henrik og Sune modtager mails sendt til os2borgerpc@kvalitetsit.dk

**Agnete** sørger for at Thomas, Thomas, Henrik og Sune har adgang til relevante OS2borgerpc repos med maintainer-rettigheder

**Anne** indrager produktforvalter (Agnete) ved nye kundehenvendelser. Interesserede kunder kan tilbydes et fælles introduktionsmøde, hvor produktforvaltningen præsenterer OS2-fællesskabet, og KIT orienterer om hosting og drift.

**Agnete** opretter et issue omkring ændring af core scripts import funktionen i admin-portalen. Sune og Henrik kigger på sagen og overvejer mulige løsningsmodeller. Agnete giver besked på mail når sagen er klar til at blive kigget på.



## Fakturering og kommunikation

**Udviklings- og vedligeholdelsesopgaver** faktureres til OS2BorgerPC-produktet, mens **idriftssættelse** hos kunderne hører under KIT's driftsaftaler og ikke skal faktureres som udviklingsarbejde.
