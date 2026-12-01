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



  
  
