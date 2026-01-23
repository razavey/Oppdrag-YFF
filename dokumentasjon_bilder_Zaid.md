# Daglig dokumentasjon – Simulering av IT-avdeling

Denne dokumentasjonen beskriver arbeidet vi gjorde dag for dag (mandag–fredag) i oppdraget *Simulere en IT-avdeling*.

---

## Mandag – Oppsett av ruter og nettverk

Vi startet med å sette opp nettverket for bedriften. Ruteren ble først **resatt ved hjelp av reset-knappen (med penn)** for å fjerne gamle innstillinger.

Deretter logget vi inn på ruteren og **endret nettverksnavnet (SSID) til `ZM`**. Dette nettverket skulle brukes av alle PC-ene i bedriften.

<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/82901ca2-6bc8-41d3-a901-64355d52842d" />

<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/668e7373-2759-4615-b7c8-9952d78e2ec7" />

---

## Tirsdag – Virtuelle maskiner i Hyper-V

På tirsdag satte vi opp **virtuelle maskiner (VM)** på laptopene våre ved hjelp av **Hyper-V Manager**. Disse VM-ene representerer ansattes PC-er.

Vi endret nettverksinnstillingene ved å:
- Bytte **Virtual Switch** til **External**
- Dette gjorde at VM-ene fikk tilgang til det fysiske nettverket (ZM)

<img width="500" height="auto" alt="image" src="https://github.com/user-attachments/assets/c0b605c8-5e13-4c48-86f5-e2eec1498d42" />

![External Switch](../images/tirsdag-external-switch.png)

---

## Onsdag – Nettverk på alle PC-er

Denne dagen sørget vi for at **alle PC-er og VM-er var koblet til ZM-nettverket**.  
Dette gjaldt:
- Laptopene
- Virtuelle maskiner
- IT-avdelingens maskin

Vi testet at alle enheter hadde internett og kunne kommunisere på samme nettverk.

---

## Torsdag – Tanke fysisk IT-PC

På torsdag tanket vi en **fysisk HP boks-PC**, som ble brukt som **IT-avdelingens maskin**.

PC-en ble satt opp med:
- Operativsystem
- Administrator-rettigheter
- Tilkobling til ZM-nettverket

![HP IT-PC](../images/torsdag-hp-it-pc.jpg)

---

## Fredag – RDP og fjernstyring

Siste dag brukte vi **Remote Desktop Protocol (RDP)** for å koble til VM-ene på de ulike laptopene.

Dette gjorde det mulig for IT-avdelingen å:
- Fjernstyre ansattes maskiner
- Feilsøke uten fysisk tilgang
- jeg gjorde også en av ticket oppgaven med å sette opp en statisk ip
  

![RDP tilkobling](../images/fredag-rdp-tilkobling.png)

---

## Oppsummering

Gjennom uken har vi:
- Satt opp lokalt nettverk
- Opprettet virtuelle maskiner
- Tanket en IT-maskin
- Brukt RDP til fjernstyring

Dette simulerer hvordan en ekte IT-avdeling jobber i praksis.
