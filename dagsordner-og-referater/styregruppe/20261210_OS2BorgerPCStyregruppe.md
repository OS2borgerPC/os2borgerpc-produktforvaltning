## Dagsorden og referat
# OS2borgerPC styregruppemøde 10.12.2026

**Status**
- [x] Referat klar til godkendelse
- [x] Referat godkendt

## Mødefakta
  
**Mødenavn**: OS2borgerpc styregruppemøde  (Afholdes 1. torsdag i måneden)

**Tid**: 10.12.2026  kl. 13 - 14  

**Sted**: Virtuel


#### Deltagere:
- [x] Thor Dekov Buur
- [x] Bo Mathiasen Bladmose
- [x] Per Kjær
- [ ] Toke Leth Laursen
- [x] Agnete Moos (Produkt Owner)
- [x] Sofie Søndergaard (Produktkoordinator)


#### Afbud:
- [x] Toke Leth Laursen

#### Faciliteret af:
- [x] Agnete Moos (Mødeleder)  
- [x] Sofie Søndergaard (Referent)  
  
Evt. Observers/ Gæster: 
 
## Dagsorden
#### 1. Formalia
- 1.1 Verificering af tilstedeværelse, mødeleder og referent
- 1.2 Godkendelse af referat og dagsorden


#### 2. Temaer for dagens møde
- 2.1 **Orientering – tidsplan for levetidsforlængelse:** Arbejdet, bestilt hos KvalitetsIT, påbegyndes i starten af januar 2027 og forventes afsluttet i marts. Nye imageversioner forventes klar i starten af marts, i god tid inden Ubuntu 22.04 når end-of-life den 1. juni 2027.

- 2.2 **Præsentation af budgetforslag for 2027**

- 2.3 **Orientering – vedligeholdelseskontrakt med KvalitetsIT:** Der er behov for en vedligeholdelseskontrakt med KvalitetsIT. Det foreslås at afvente, at der i OS2-regi udarbejdes en generel standardkontrakt. Anna-Lis står for at udarbejde kontrakten i forbindelse med OS2display. Den forventes at kunne anvendes på tværs af OS2-produkter med mulighed for at tilføje et produktspecifikt afsnit.

Indtil standardkontrakten er på plads, har produktforvaltningen aftalt følgende praktiske arbejdsdeling med KvalitetsIT: [Læs om den praktiske arbejdsdeling](https://github.com/OS2borgerPC/os2borgerpc-produktforvaltning/blob/main/moder/2026-12-03-kit-leverandorsamarbejde/praktisk-arbejdsdeling-med-kvalitetsit.md.md)

- 2.4 **Orientering – nødvendigt teknisk vedligehold af admin-sitet:** Admin-sitets afhængigheder skal opdateres, herunder Django til en nyere hovedversion og Python, for at sikre fortsat understøttelse og sikkerhed. Der indhentes et tilbud fra KvalitetsIT på opgaven.

- 2.5 **Beslutningspunkt – ændret mødefrekvens for koordinationsgruppen:** Styregruppen bedes tage stilling til forslaget om, at koordinationsgruppen fremover mødes hver 8. uge. I måneder uden koordinationsgruppemøde afholdes en aktivitet for alle medlemmer. [Læs beslutningsforslaget](../../beslutninger/2026-12-08-aendring-af-moedefrekvens-for-koordinationsgruppen.md).


#### 3. Evt og kik til næste møde
- 3.1 Næste Styregruppemøde: 



#### Links til evt. mødepræsentation og baggrundsmateriale

#### Link til beslutningslogs



 
## Mødereferat

> #### 1. Formalia
> - 1.1 Verificering af tilstedeværelse, mødeleder og referent
> - 1.2 Godkendelse af referat og dagsorden

Tilstedeværelse, mødeleder og referent blev verificeret.
Referatet godkendt.



> #### 2. Temaer for dagens møde
> - 2.1 **Orientering – tidsplan for levetidsforlængelse:** Arbejdet, bestilt hos KvalitetsIT, påbegyndes i starten af januar 2027 og forventes afsluttet i marts. Nye imageversioner forventes klar i starten af marts, i  god tid inden Ubuntu 22.04 når end-of-life den 1. juni 2027.

Arbejdet hos KvalitetsIT påbegyndes i januar 2027 og forventes afsluttet i marts. Nye imageversioner forventes klare i marts, inden Ubuntu 22.04 når end-of-life den 1. juni 2027.

Produktforvaltningen i Sønderborg Kommune har IT-praktikant som ekstra ressource til test og validering af leverancer fra KvalitetsIT i 1. kvartal 2027. 

> - 2.2 **Præsentation af budgetforslag for 2027**

Foreløbigt regnskab for 2026 og første udkast til 2027 budget blev præsenteret. 

Sofie fratræder sin rolle i produktforvaltningen. Agnetes ressource fastholdes på 12 timer.
Dermed falder udgifterne til koordinering.

Der er til udvikling afsat midler til den allerede bestilte image-opgradering hos KvalitetsIT. 

Til vedligehold foreslås det at afsætte 200.000 kr. til opgradering af afhængigheder i os2borgerpc-admin. Agnete indhenter tilbud fra KvalitetsIT som præsenteres på næste styregruppemøde.

Produktet har fået flere tilslutninger, som medfører ekstra økonomi. Med det foreliggende budget er der en forventet balance på 277.000 kr. ved udgangen af 2027.

Per spurgte, om der bør være en øremærkning på version 3. Thor var enig heri.

Agnete opdaterer budgettet og tager det med som punkt på næste styregruppemøde i januar.


> - 2.3 **Orientering – vedligeholdelseskontrakt med KvalitetsIT:** Der er behov for en vedligeholdelseskontrakt med KvalitetsIT. Det foreslås at afvente, at der i OS2-regi udarbejdes en generel standardkontrakt. Anna-Lis står for at udarbejde kontrakten i forbindelse med OS2display. Den forventes at kunne anvendes på tværs af OS2-produkter med mulighed for at tilføje et produktspecifikt afsnit.

> Indtil standardkontrakten er på plads, har produktforvaltningen aftalt følgende praktiske arbejdsdeling med KvalitetsIT: [Læs om den praktiske arbejdsdeling](https://github.com/OS2borgerPC/os2borgerpc-produktforvaltning/blob/main/moder/2026-12-03-kit-leverandorsamarbejde/praktisk-arbejdsdeling-med-kvalitetsit.md.md)


Produktforvaltningen og KvalitetsIT har aftalt en samarbejdsmodel der gør det muligt at initiere nyudvikling i produktet:

- Første mandag i måneden: Aftale, hvad der skal releases.
- Anden mandag i måneden: Klargøre releasen.
- Tredje mandag i måneden: Udrulle releasen til KvalitetsITs driftskunder.

Der etableres dermed en releasecyklus, der køres hver måned.
Alt afregnes som time and material.

> - 2.4 **Orientering – nødvendigt teknisk vedligehold af admin-sitet:** Admin-sitets afhængigheder skal opdateres, herunder Django til en nyere hovedversion og Python, for at sikre fortsat understøttelse og sikkerhed. Der indhentes et tilbud fra KvalitetsIT på opgaven.

Agnete indhenter et tilbud fra KvalitetsIT på at opgradere admin-sitets afhængigheder, herunder Django til en nyere hovedversion og Python. Opgraderingen skal sikre fortsat understøttelse og sikkerhed.


> - 2.5 **Beslutningspunkt – ændret mødefrekvens for koordinationsgruppen:** Styregruppen bedes tage stilling til forslaget om, at koordinationsgruppen fremover mødes hver 8. uge. I måneder uden koordinationsgruppemøde afholdes en aktivitet for alle medlemmer. [Læs beslutningsforslaget](../../beslutninger/2026-12-08-aendring-af-moedefrekvens-for-koordinationsgruppen.md).

Koordinationsgruppen foreslås fremover at mødes hver ottende uge. I måneder uden koordinationsgruppemøde afholdes en aktivitet for alle medlemmer, såsom scriptværksted eller erfaringsudveksling.

Koordinationsgruppemødet bruges til beslutninger og indstillinger til styregruppen samt til at vælge emnet for værkstedsmøder. Der udsendes et nyhedsbrev før hver aktivitet.

Per bemærkede behovet for at sikre, at Agnetes arbejdspres ikke øges. Der er interesse for erfaringsudveksling blandt teknikerne, og flere medlemmer skal bidrage. Aktiviteten skal skabe gensidig videndeling, relevans for deltagerne og bedre kommunikation.

Punktet blev besluttet.

> #### 3. Evt og kik til næste møde
> - 3.1 Næste Styregruppemøde:

Næste møde er torsdag den 7. januar 2027.
Agnete har indkaldt til styregruppemøder for 2027.




 
  ---
