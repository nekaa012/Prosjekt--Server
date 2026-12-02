# Prosjekt--Server




Bygg katalogen 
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


Oppgave -3 
STEG 1-  Domenelokale  ressursgrupper 
Jeg opprette domenlokale ressursgrupper 
-DL-Felles-Administrasjon-RW
-DL-Felles-Support-RW
Jeg lagde  med denne steg
Kubendata.local- Bedrift -Grupper -new-group - domain local group -ok


Etterpå jeg lagde den GG inn i Domenlokal gruppe. 
jeg går denne stegene 
DL-Felles-Administrasjon-RW- memberes - add -GG-Administrasjon- apply 


STEG 2 - Opprett og del en ressurs.
Lagte en delt mappe i 
This PC- Windows -c - create Felles mappe  
Inn i Felles lagse to maapper -Administrasjon og Support
Etterpå dele den mappe til Domenlokal gruppe med Administrasjon og Support.
Administrasjon mapper - Properties- sharing -Advanced sharing- share this folder- share name - Aministrasjon og Support- permissions- add -DL-felles -Administrasjon -RW og etterpå med Support- ok 


Steg 3 – test både tillatelse og avslag

Fra CLIENT01 tester jeg :

en bruker som skal få tilgang
en bruker som ikke skal få tilgang



STEG -4 : Les rettighetskjeden 
I Domenet Kubendata.local , Adam er medlem av GG-Administrasjon. Denne globale gruppen er medlem av DL-Felles -Administrasjon-RW . Den domenlokale gruppen har modify rettigheter til den delte mappen  Administrasjon på Server01. 
 Sofia er medlem av GG-Support, som er medlem av DL-Felles-Support-RW . Derfor har Sofia tilgang til Support-mappen ,men ikke får tilgang til Administrasjon-mappen.

 Dette viser hvordan AGDLP- prinsippet fungerer: Account - Global group - Domain Local Group - Permission.

OPPGAVE-4 : Group Policy og sentral administrasjon
Steg 1 – lag en tydelig GPO
Jeg opprettet GPO-Support-innstillinger på SERVER01 og koblet den til Support OU i kubendata.local. 
Group Policy and Management -kubendata.local-Brukere- Support-lagde en GPO-Support-Instilling.


Jeg valgte en brukeinnstilling som kan kontrolleres på CLIENT01  . I GPO-Support-Instillinger : user configuration- policies-Administrative Templates- control panel -personalization
og velgte den to -Prevent changing theme 
Prevent changing color and appearance.


Steg 2 – verifiser fra klienten

Loginn på CLIENT01 med en bruker som tilhører Support -gruppen.
Jeg brukte gpupdate/force for å oppdatere gruppepolicy 
gpresult/r for å kontrollere at GPO-en ble brukt.
Jeg kontrollerte at GPO-Support-Instillinger van under Applied group Policy Objects.

Steg 3 – se på kontosikkerhet
Jeg undersøkte passordpolicy og kontolåspolicy i Default Domain Policy på SERVER01. Jeg så på krav til passordlengde,passordkomleksitet og kontolåsing . Jeg kontrollerte også medlemskap i Domain Admin med powershell .Dette viser 
hvordan domenet beskytter brukerkontoer og følger prinsippet om minste privilegum.

Først jeg Kjører powershell på server01 - 
Get-ADGroupMember "Domain Admins"
og jeg fikk Domain Admin name  og account name 

Etterpå jeh kjørte denne kommand -
Get-ADPrincipalGroupMembership "Adam" | Select-Object Name 
og det står not cannot  find an object with identity 'Adam'

Etterpå jeg sjekket member liste med kommand -
Get-ADUser -Filter * | Select-Object Name,SamAccountName
og jeg fant alle brukere med bruker navn 

Etterpå jeg kjørte denne kommand 
Get-ADPrincipalGroupMembership "adam.khan" | Select-Object Name 
og jeg fått svar .

Sjekkpunkt 5 – logging, sikkerhet og systematisk feilsøking
STEG-1 Event viewer
Jeg logget in på CLIENT01 -
i windows logs- eventvwr.msc.

Windows-logger - sikkerhet - 4624 logon 
og få konto navn 




























  
  
