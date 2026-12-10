# Prosjekt--Server

Målet er å bygge et lite domenemiljø der SERVER01 leverer domenetjenester, DNS og en delt filressurs, mens CLIENT01 brukes til å bevise at tjenestene fungerer fra en klient.

Komponent	  -      verdi	Formål

Server  :            	AD DS, DNS og labens filressurs

Klient :             	Domenemedlemskap og klienttester

Domene	 :              Identitet og sentral administrasjon

[Labnett / switch / virtuelt nettverk] :	Forbindelse mellom server og klient

DNS på klienten	[Serverens IP-adresse]	:  Finne domenetjenester ved navn

Filressurs	[ \\SERVER01\Felles]	:     Kontrollere gruppebasert tilgang



Sjekkpunkt 1 – servergrunnmur, nettverk og domene

Steg 1 – navn og fast IPv4

Etter serevreinstallasjon, sett opp  datamskinnavn , og konfigurer fast IPV-4 addresse og DNS  med kontroll panel.

Ettrepå kontrollerte konfigurasjonen med kommand : 

hostname  : viser datamaskinen navn

ipconfig  \all  : kontroller ip- adresse, subnettmaske og DNS .

Get- Date : kontroller at dato og klokkeslett er riktig.

<img width="447" height="147" alt="image" src="https://github.com/user-attachments/assets/20b4263d-78ab-46fe-bb8a-2d307ba83ef8" />

<img width="441" height="267" alt="image" src="https://github.com/user-attachments/assets/21845113-fdc1-4c97-b75a-07900a710a9c" />


Steg 2 – installer AD DS og DNS

Jeg installerte Active Directory og Domain services og DNS .

jeg gikk denne stegen :
Server manager - Add Roles and features - Role based or feature-based installasjon - Add features - install 

promoter serveren til domenekontroller :
I serever manager - klikket på flagget øverst.

velgte  promote this server to a Domain controller .

add a new forest og gi kubendata.local navn 

velgte DNS server og  global catalog 
opprett et DSRM-passord 
ettrpå kontroller instillingene  og ferdig installasjon.
serveren starter automatisk på nytt

STEG 3 - første helsesjekk etter omstart 

kontrollerte at AD DS og DNS fungerer med denne kommanden :

Get- Service DNS     

status er Running 

Get-Service NTDS 

ser Running 

Testet Domenet 

nslookup kubendata.local 

Testet serverenavnet 

jeg kjørte den  kommand:
nslookup WIN-52F8SAT5AKP

Testet SRV-poster 

nslookup -type=SRV _1dap.-tcp.dc._msdcs.kubendata.local

En SRV-post hjelper klienten å finne domenekontrolleren


Etterpå kontrollerte domenekontrolleren
dcdiag

Alt er fungerer og jeg fikk resulatet .

<img width="356" height="278" alt="image" src="https://github.com/user-attachments/assets/746e8b04-a079-4734-a64a-0e2e3bcc4d2b" />

<img width="302" height="262" alt="image" src="https://github.com/user-attachments/assets/7d20e5ce-f1de-48c5-a82c-6e116f73e5cb" />



STEG 4- undersøk domenet med Powershell 

 jeg kjørte denne kommandoene til å hente informasjonom Active Directory
 
 Get-ADDomain
 
 jeg kan se informasjon om domenet.
 
<img width="482" height="259" alt="image" src="https://github.com/user-attachments/assets/1c572e90-52ed-4c32-86f1-46c6e1390ae3" />

 Get-ADForest
 
 viser informasjon om Actice Directory Forest 
 Etterpå brukte 
 
 (Get-ADDomain).DNSRoot
 
 (Get-ADDomain).DistinguishedName
 
 Det viser domen og katalogstien til et objekt .
 
 <img width="547" height="282" alt="image" src="https://github.com/user-attachments/assets/9d90ee07-f964-42f6-9d36-1083b434a9e2" />

STEG 5 - Forbered CLIENT01 

Kontroller først at klienten bruker SERVER01. Test domenenavn og servernavn før domenemedlemskap. Etter innmelding starter jeg klienten på nytt og kontrollerer at datamaskinobjektet finnes i AD.

jeg ping hverandre  men jeg fikk  feil ,serveren og Clienten ikke kommunisere sammeen .
Etterpå jeg sjekket IPv-4 og DNS , og jeg har to lab switch me samme navn . 
jeg byttet en Lab switch navn ,med Lab_Switch , og sett opp riktig IPv4 og DNS .
etterpå det fungerer og kommunisere sammen .

På CLIENT01  kjørte jeg 

ipconfig /all  

jeg fikk IPv-4 , DNS 

nslookup kubendata.local

<img width="353" height="275" alt="image" src="https://github.com/user-attachments/assets/c21c9c42-dba3-4461-b702-e6333f20eaa1" />

nslookup WIN-52F8SAT5AKP

<img width="230" height="117" alt="image" src="https://github.com/user-attachments/assets/dbbe355d-fe79-475e-ab09-fbe59e6ccd9f" />

 testene fungerer og jeg fikk svar .
 
STEG 6 - meld CLIENT01 inn i domenet

koblet CLIENT01 til kubendata.local 

på Client01 i setting - system -about - Advanced system settings - endre - Domain - gi navn  kubendata.local 
 og stratet CLIENT01 på nytt og det fungerer.

 <img width="280" height="266" alt="image" src="https://github.com/user-attachments/assets/ac2b20f0-818a-42d9-9c36-305d2ca31803" />

Etterpå på SERVEREN jeg kjørte :

Get-ADComputer neha    

men det gikk feil 

 <img width="586" height="113" alt="image" src="https://github.com/user-attachments/assets/d5a08aed-3142-4c64-90fa-2b963bf4ebec" />

etterpå jeg kjørte 

Get-ADComputer DESKTOP-2BIRNRS 

 og denne fungerer fordi før jeg brukte bruker og etterpå jeg brukte Client matamaskinen navn .

Get-ADComputer  DESKTOP-2BIRNRS -Properties DistinguishedName 

CLIENT01 finnes i Active Directory

<img width="389" height="281" alt="image" src="https://github.com/user-attachments/assets/76a1b158-54fe-4137-b1a7-3543f07f941a" />


 Sjekkpunkt 2     Bygg katalogen 

 En OU organiserer objekter og kan avgrense administrasjon og Group Policy. En OU gir ikke i seg selv tilgang til en filressurs. En global sikkerhetsgruppe samler brukere etter rolle eller avdeling.
 
Steg 1- OU- struktur 
Opprettet en OU strktur -

Bedrift - 

Brukere -

        - Administrasjon 
        
        - support 
        
Bedrift - Datamaskiner

          Grupper
          
der jeg lagde en OU unit , det er tomt men klarer ikke å slette , så jeg gikk navn not-in-use 

<img width="335" height="283" alt="image" src="https://github.com/user-attachments/assets/c0bec365-ac22-4e98-9218-ba9fd3a904d1" />

Ettrepå flytt CLIENT01 til i OU for datamaskiner 

CLIENT 01
- Marie Hansen - move - Bedrift - Datamaskiner

<img width="312" height="280" alt="image" src="https://github.com/user-attachments/assets/07d15b83-5603-4b66-b2fc-19d8d3b180fd" />

  Steg -2 
 Opprett fire  testbrukere
 
jeg opprettet brukere i Administrasjon og Support 

Bedrift - Brukere- Administrasjon-new - user - Name - Password 

Bedrift - Brukere- Support -new - user - Name - Password 

<img width="323" height="281" alt="image" src="https://github.com/user-attachments/assets/3105f7e2-9ae9-4858-a433-d4927124a08d" />


<img width="343" height="280" alt="image" src="https://github.com/user-attachments/assets/3937d209-ea46-45c2-bd12-bcb11908f3fa" />

Steg 3 – globale grupper

Opprette grupper  GG-Administrasjon , GG-Support

Bedrift - Gupper -new - Group 

<img width="311" height="280" alt="image" src="https://github.com/user-attachments/assets/f9d1b6f8-c176-4199-8973-8f5ff5488e65" />


og sjekket med powershell det er på riktig OU

Brukte denne kommand - Get-ADGroupMember GG-Support

og jeg fikk svar med alle member navn .

<img width="337" height="278" alt="image" src="https://github.com/user-attachments/assets/c21c23f7-bd79-4f9b-b773-cafd61d2bf9e" />


Sjekkpunkt-3 

STEG 1-  Domenelokale  ressursgrupper 

Jeg opprette domenlokale ressursgrupper 

-DL-Felles-Administrasjon-RW

-DL-Felles-Support-RW

Jeg lagde  med denne steg
Kubendata.local- Bedrift -Grupper -new-group - domain local group -ok

<img width="368" height="282" alt="image" src="https://github.com/user-attachments/assets/52863f3a-297e-4ff5-a400-6e142fa724bf" />


Etterpå jeg lagde den GG inn i Domenlokal gruppe. 
jeg går denne stegene 
DL-Felles-Administrasjon-RW- memberes - add -GG-Administrasjon- apply 

<img width="245" height="275" alt="image" src="https://github.com/user-attachments/assets/728916ec-85f7-4ade-97b6-fe7a3034d0c3" />


STEG 2 - Opprett og del en ressurs.

Lagte en delt mappe i 
This PC- Windows -c - create Felles mappe  

Inn i Felles lagse to maapper -Administrasjon og Support

Etterpå dele den mappe til Domenlokal gruppe med Administrasjon og Support.

Administrasjon mapper - Properties- sharing -Advanced sharing- share this folder- share name - Aministrasjon og Support- permissions- add -DL-felles -Administrasjon -RW og etterpå med Support- ok 

<img width="397" height="283" alt="image" src="https://github.com/user-attachments/assets/df9c2f22-dd81-4d5b-996a-2e6245d9a0df" />


Steg 3 – test både tillatelse og avslag

Fra CLIENT01 tester jeg : en bruker som skal få tilgang

logg in med Administrasjon- Brukere Mona khan med jeg ikke få tilgang  , det står feil bruker eller brukernavn .men henne er brukere i Administrasjon .

Etterpå jeg kjørte mona.khan og brukte passord og fikk tilgang 
jeg kjørte whoami og fikk jeg svar mona.khan

Etterpå kjørte whoami /groups 

og jeg fikk group informasjon

<img width="596" height="347" alt="image" src="https://github.com/user-attachments/assets/05e4c067-4578-4d48-aaa7-0160d6d87fa9" />

en bruker som ikke skal få tilgang
Etter logg ut , jeg prøved å loggin med annen bruker -hvem som ikke har tilgang i OU- brukere 
med klarer ikke å logg in det står Brukernavnet eller passordet er feil .


STEG -4 : Les rettighetskjeden 

I Domenet Kubendata.local , Adam er medlem av GG-Administrasjon. 
Denne globale gruppen er medlem av DL-Felles -Administrasjon-RW . 
Den domenlokale gruppen har modify rettigheter til den delte mappen  Administrasjon på Server01. 

 Sofia er medlem av GG-Support, som er medlem av DL-Felles-Support-RW .
 
 Derfor har Sofia tilgang til Support-mappen ,men ikke får tilgang til Administrasjon-mappen.

 Dette viser hvordan AGDLP- prinsippet fungerer: Account - Global group - Domain Local Group - Permission.
 
Globalgruppen beskriver hvem brukerne er; den domenelokale gruppen knyttes til ressursens tillatelser.
Dermed kan tilganger administreres gjennom grupper i stedet for direkte på enkeltbrukere.


Sjekkpunkt -4 : Group Policy og sentral administrasjon

En Group Policy Object (GPO) er en samling innstillinger for brukere eller datamaskiner. Opprett en GPO med en eller to trygge innstillinger som er synlige eller på annen måte kontrollerbare på CLIENT01, for eksempel automatisk låsing etter inaktivitet. Koble GPO-en til riktig OU.

Steg 1 – lag en tydelig GPO

Jeg opprettet GPO-Support-innstillinger på SERVER01 og koblet den til Support OU i kubendata.local. 

Group Policy and Management -kubendata.local-Brukere- Support-lagde en GPO-Support-Instilling.

<img width="451" height="283" alt="image" src="https://github.com/user-attachments/assets/64da19b2-6d50-4277-929e-b7d6b5cd4a4c" />


Jeg valgte en brukeinnstilling som kan kontrolleres på CLIENT01  .

I GPO-Support-Instillinger : user configuration- policies-Administrative Templates- control panel -personalization
og velgte den to -Prevent changing theme 

Prevent changing color and appearance.

<img width="413" height="268" alt="image" src="https://github.com/user-attachments/assets/413445bb-4c38-4729-bc1b-e469988547ce" />

Steg 2 – verifiser fra klienten

gpupdate ber klienten behandle policy på nytt. 
gpresult viser hvilke policyer som faktisk gjelder.

Deretter gikk jeg til CLIENT01 og kjørte 

Jeg brukte gpupdate/force for å oppdatere gruppepolicy 

gpresult/r for å kontrollere at GPO-en ble brukt.

<img width="342" height="266" alt="image" src="https://github.com/user-attachments/assets/9fb78291-9328-4448-8625-eeeb1b5c840b" />


Steg 3 – se på kontosikkerhet

Jeg undersøkte passordpolicy og kontolåspolicy i Default Domain Policy på SERVER01. Jeg så på krav til passordlengde,passordkomleksitet og kontolåsing . 
Jeg kontrollerte også medlemskap i Domain Admin med powershell .Dette viser 

hvordan domenet beskytter brukerkontoer og følger prinsippet om minste privilegum.

Først jeg Kjører powershell på server01 - 

Get-ADGroupMember "Domain Admins"

og jeg fikk Domain Admin name  og account name 

<img width="646" height="290" alt="image" src="https://github.com/user-attachments/assets/0c29e0d8-4c0a-4f0d-9a2e-889e69f968f3" />

Etterpå jeh kjørte denne kommand -

Get-ADPrincipalGroupMembership "Adam" | Select-Object Name 

og det står not cannot  find an object with identity 'Adam'

Etterpå jeg sjekket member liste med kommand -

Get-ADUser -Filter * | Select-Object Name,SamAccountName

og jeg fant alle brukere med bruker navn 

<img width="524" height="285" alt="image" src="https://github.com/user-attachments/assets/899bdbf6-0862-4f2a-b3c1-5cb7eec92a1d" />

Etterpå jeg kjørte denne kommand 

Get-ADPrincipalGroupMembership "adam.khan" | Select-Object Name 

og jeg fått svar .

<img width="938" height="202" alt="image" src="https://github.com/user-attachments/assets/f570c6ef-0f3e-4884-a5df-586d9b977a4d" />

Sjekkpunkt 5 – logging, sikkerhet og systematisk feilsøking

STEG-1 Event viewer

Jeg logget in på CLIENT01 -
Åpnet Event viewer og gikk til windows
( windows logs- eventvwr.msc.)
Windows-logger - sikkerhet 

Jeg fant en innloggingshendelse med Event ID 4624 .Dette betyr at innloggingen var vellykket. Jeg undersøkte brukernavn ,tidspunkt og Logon Type. Sikkerhetsloggen gir sporbarhet og hjelper oss med å kontrollere hvem som logger inn på maskinen.

<img width="390" height="282" alt="image" src="https://github.com/user-attachments/assets/16a6bb2f-ebe2-42dc-9ee7-0e1f7b0a80bd" />

Steg 2 – enkel sikkerhetskontroll

medlemskap i privilegerte grupper 
jeg sjekket i  ADUC 

kubendata.local- users - Domain Admins -members 

jeg can se bruker har Administrator privilege 

navn - Administrator       kubendata.local/users 

<img width="324" height="281" alt="image" src="https://github.com/user-attachments/assets/b55397f7-6fc7-4638-a047-ba36a0c4d566" />

unødvendige eller gamle testkontoer
Har er brukere i  SEREVER01  - jeg gikk med denne steg 

kubendata.local - users 

admin ,Guest det er gamle kontoer og Administator kontor er bruker jeg .

passord-/kontolåsepolicy

Jeg sjekket passord og kontoiåsepolicy i Group Policy Management -
Default Domain Policy -Edit -computer configuration -Policies - Window settings -Security settings - Account Policies - Password Policy - Account Lokout Policy 

 jeg  funnet  har passord og kontoiåsepolicy. 

Windows Firewall-profil

På CLIENT01 med kontrollpanel jeg sjekket windows Defender Firewall er aktivert, og dette bidrar til å beskytte datamaskinen mot uønsket nettverkstrafikkk.

<img width="431" height="280" alt="image" src="https://github.com/user-attachments/assets/d2ad2349-1437-4a04-8060-8323a02dfa8d" />

vanlige brukere ikke er lokale administratorer på CLIENT01
Jeg kontrollerte gruppen Administratorer på CLIENT01 . Jeg undersøkte om vanlige brukere har lokale administratorrettigheter. Vanlige brukere skal ikke ha slike rettigheter fordi det kan gi unødvendig tilgang til systemet. 
jeg gikk med denne stegen 

CLIENT01- Datamskinbehandling -Lokale brukere og  grupper - Grupper - Administrator - Medlemmer fanen     her jeg kan si Administarorer og kontoer.

<img width="475" height="284" alt="image" src="https://github.com/user-attachments/assets/05b013ac-2347-40f1-8dde-47e2e1be868c" />

Steg 3 – kontrollert feil

Feilsøk en kontrollert feil.
Jeg valgte å teste feil DNS på CLIENT01 .

CLIENT01 - hadde feil DNS- innstilling.

Jeg brukte nslookup kubendata.local for å kontrollere om klienten fant domenet. 
Jeg oppdaget at DNS ikke fungerte som forventet.

<img width="355" height="282" alt="image" src="https://github.com/user-attachments/assets/d8938ab2-3452-4529-a3de-4549ed2d5f09" />

Derreter satte jeg DNS tilbake til SEREVER01 og testet på nytt , og jeg fant alle domene. 
Etter rettingen fungerte DNS oppslaget .
derfor riktig DNS er viktig for kommunikasjon mellom klienten og domenekontrolleren. 

<img width="618" height="282" alt="image" src="https://github.com/user-attachments/assets/9ccbaa75-5d71-4289-bdc8-5cf7401b2ffb" />


Sjekkpunkt 6 – kontrollert restart og helsesjekk

Steg 1 – dokumenter status før restart

1 -DNS : Kontroll

Jeg kjørte nslookup kubendata.local  kommand med powershell.

Jeg fikk Domene navn 

 Derreter kjørte  ipconfig /all og jeg kan se nå Lab switch , IPv-4 ,host name .

<img width="322" height="275" alt="image" src="https://github.com/user-attachments/assets/db3decbe-5f5e-41cc-91e2-429caccd35fd" />

2- Domenepålogging

kontroller at domenebrukerne finnes

jeg brukt denne kommand - Get-ADUuser -Filter * | Select Object Name , SamAccountName

og jeg kan se alle domenebrukere .

<img width="604" height="279" alt="image" src="https://github.com/user-attachments/assets/122dc0d3-0cf2-4394-9b4a-f40a54d34071" />

3 -Filressurs

kontroller delte mappe

Jeg brukte denne kommand  : Get-SmbShare

jeg få File navn , path 

<img width="500" height="161" alt="image" src="https://github.com/user-attachments/assets/2a328a78-5c24-4563-9a87-a0138784f74c" />

4 - GPO- kontroll
jeg brukt  Get-GPO -All  kommand  til å kontrollere at GPO ,det vises Domain navn , owner ,ID ,Creation tid.

<img width="236" height="274" alt="image" src="https://github.com/user-attachments/assets/eb805d06-6962-4240-ab2b-e7312208b682" />

Jeg kontrollerte DNS , domenepålogging, fileressurs og GPO før jeg startet serveren på nytt, og alle kontrollene fungerte før omstart av serveren.

STEG-2  Restart SERVER01 

Jeg restaetet serevren og logg inn på nytt med Administrator.
vi skal først undersøke om alt fungerer etter omstart.

STEG-3   Helsesjekk etter restart

kontroller serveren IP- adresse  med powershell med kommand 
ipconfig 
og jeg få IPv4 address , subnet mask and gateway address 

Etterpå kjørte 

Get-services DNS

Get-Services NTDS 

få resultat : Running 

<img width="277" height="284" alt="image" src="https://github.com/user-attachments/assets/fd261a1c-5bf8-4450-b1f5-d9af37a7aa15" />

Jeg også kontrollere  domenekontrolleren med ;
dcdiag

det ser ut passed test 

<img width="347" height="281" alt="image" src="https://github.com/user-attachments/assets/87088118-e30a-4f67-b003-c59d4a8a897b" />

DNS-oppslag fra CLIENT01 

kontroller at DNS -oppslaget finner domenet og peker til riktig server 

på CLIENT01 kjørte jeg denne kommand:
nslookup kubendata.local

kontroller domenepålogging 
kjørte kommand :  whoami

resultat viser domenet og brukernavnet 

kontroller fileressurs
på SERVEREN kjørte kommand :
Get-SmbShare

kontroller at den delte mappen forsatt finnes 

<img width="505" height="278" alt="image" src="https://github.com/user-attachments/assets/be3f5fa3-503d-43e3-aed4-2fe9120c5b20" />

PÅ CLIENT 01<  tester tilgangen til den delte mappen med :
Test-Path "\\SERVER01\Support"

men fikk ikke resultatet ,den ser False 

<img width="346" height="146" alt="image" src="https://github.com/user-attachments/assets/84a76fb7-b3db-4a71-aa67-356e62686e25" />

kontroller GPO-resultat 

på CLIENT01 : gpupdate force 

<img width="314" height="122" alt="image" src="https://github.com/user-attachments/assets/84a7ea29-50ef-41d7-9a24-f66533ff3a30" />

 gpresult /r
 
<img width="237" height="284" alt="image" src="https://github.com/user-attachments/assets/5b7f0c08-88e0-409c-b7b8-bd785b33c201" />

kontroller at riktig GPO vises under Applied Group Policy Objects

Alt er fungerer etter restart bare fileressursen viser feil . Betyr CLIENT01 ikke finner fileressursen på den angitte nettverksbaanen .

Jeg feilsøker med noen kommander 

PÅ SERVER01 jeg kjørte kommand og sjekket connection mellom to jeg ping fra CLIENT01 til SERVER01 .
det fungerer men fileressures er enå feil

<img width="245" height="284" alt="image" src="https://github.com/user-attachments/assets/ed8de28e-6d6b-4b14-b3cc-2b7a337cfbe4" />

Etterpå jeg brukte noen kommander til å sjekke riktig Maskinnvan ,mappe navn, nettverkstilgangen og prøvde igen men ser feil.

<img width="340" height="278" alt="image" src="https://github.com/user-attachments/assets/e299f6c6-257f-47f7-984f-eb5c808567f0" />

på CLIENT01 - i Windows jeg søkte  \\WIN-52F8SAT5AKP\Felles 
det viser varsel

<img width="376" height="274" alt="image" src="https://github.com/user-attachments/assets/33c6ebe4-2271-44ef-97ad-e4b25e4c3188" />

Etterpå jeg kjørte igen og det spørte brukernavn og passord til å få tilgang , og jeg fikk tilgang på CLIENT01 .

<img width="344" height="282" alt="image" src="https://github.com/user-attachments/assets/e4be0668-51ba-435d-9c29-83873ef598ae" />

Sjekkpunkt 7 – Sluttkontroll

Jeg har gjennomført en sluttkontroll av Active Directory-miljøet.
SERVER01 har fast IP-adresse, og AD DS og DNS fungerer.
CLIENT01 er koblet til domenet og finner domenet via DNS.
Jeg har organisert OU-er, brukere og globale grupper.
Filtilgang administreres gjennom GG/DL-grupper.
Jeg har gjennomført både positiv og negativ tilgangstest for å kontrollere rettighetene.
Jeg har også verifisert en GPO på CLIENT01, kontrollert sikkerhetslogger og gjennomført systematisk feilsøking av minst én feil.
Til slutt startet jeg SERVER01 på nytt og kontrollerte at miljøet fortsatt fungerer.


Konklusjon:
I dette prosjektet planla og bygget jeg et lite domenemiljø med server01 og client01. Serveren fikk fast IP-adresse og leverte AD DS, DNS og en delt filressurs. Klienten brukte domenets DNS, ble meldt inn i domenet . Jeg organiserte brukere og datamaskiner i OU-er og samlet brukere i globale grupper. Filtilgang ble gitt gjennom AGDLP-kjeden, og jeg dokumenterte en positiv og en negativ tilgangstest. Jeg opprettet GPO og verifiserte resultatet fra klienten med kommando. Jeg undersøkte og gjennomførte sikkerhetskontroller av [kontroller]. Da jeg feilsøkte feilen, viste testen at årsaken var årsak. Etter løsning bekreftet ny test at problemet var løst. Etter kontrollert omstart fungerte kontrollerte tjenester og funksjoner. Prosjektet viser hvordan nettverk, DNS, identitet, gruppetilgang, policy og logging henger sammen i et domenemiljø


 Kanban link - https://github.com/users/nekaa012/projects/19











 

























  
  
