# Mandag:
Mandag startet vi med planlegging og klargjøring av utstyr. Vi opprettet et GitHub-repo og et prosjektboard for å få oversikt over arbeidsoppgaver og fremdrift. Deretter sjekket vi at den fysiske PC-en var koblet til nettverket og fungerte som den skulle. Vi kontrollerte nettverksinformasjon med ipconfig og noterte IPv4-adresse og standard gateway. Vi gikk også gjennom kravene i oppgaven: installere Windows 10 på både virtuell maskin og fysisk maskin, og sørge for at maskinene kunne kommunisere over nettverket ved hjelp av ping. På slutten av dagen startet vi oppsett av virtuell maskin i Hyper-V, og vi forberedte Windows-installasjon fra minnepinne/ISO.

# Tirsdag:
Tirsdag jobbet vi videre med å få VM-en i Hyper-V helt klar. Vi opprettet VM-en med passende ressurser (minne, prosessor og lagring) og koblet den til riktig nettverk slik at den kunne få en IP-adresse på samme nett som den fysiske PC-en. Underveis oppstod en feil ved oppstart av VM-en der Hyper-V forsøkte å lage checkpoint og feilet (“Checkpoint operation failed. Cannot create the checkpoint.”). For å løse dette deaktiverte vi automatiske checkpoints ved hjelp av PowerShell:
Get-VM -Name "RJ" | Set-VM -AutomaticCheckpointsEnabled $false
Etter dette kunne VM-en startes normalt. Vi fullførte installasjonen av Windows 10 i VM-en og opprettet en lokal brukerkonto (f.eks. itadmin). Vi dokumenterte også hvilken nettverksløsning som var brukt, og hvorfor (samme nett for å kunne teste kommunikasjon).

# Onsdag:
Onsdag fokuserte vi på kommunikasjon mellom maskinene. Først fant vi IP-adressene på både fysisk PC og VM med ipconfig. Deretter testet vi nettverksforbindelsen ved å bruke ping fra VM til fysisk PC og motsatt vei. Dersom ping i starten ikke fungerte, sjekket vi at brannmurregler for ICMP (Echo Request) var tillatt i Windows, siden Windows ofte blokkerer ping som standard. Etter nødvendige justeringer fikk vi stabil respons på ping, som bekreftet at den virtuelle og den fysiske maskinen kunne kommunisere over nettverket. Vi tok også skjermbilder av ipconfig og ping som bevis og la dem i dokumentasjonsmappen.

# Torsdag:
Torsdag jobbet vi med drift og “IT-avdeling”-delen av oppgaven. Vi sørget for at maskinene var oppdatert og installerte nødvendige programmer som trengtes for testing og vanlig bruk (for eksempel nettleser og eventuelle hjelpeverktøy). Videre testet vi fjernstyring ved å aktivere Fjernskrivebord (RDP) på riktig maskin der det var mulig, og kontrollerte at vi kunne koble til fra en annen maskin ved å bruke PC-navn eller IP-adresse. I tillegg etablerte vi en enkel rutine for “tickets”/henvendelser i gruppa (Ny → Pågår → Løst → Lukket), slik at vi kunne vise strukturert supportarbeid. Vi dokumenterte kort hvilke problemer som ble “meldt inn” og hva som ble gjort for å løse dem.

# Fredag:
Fredag brukte vi på kvalitetssikring, rydding og ferdigstillelse av innlevering. Vi gjennomførte en siste test av hele oppsettet: fysisk PC fungerte, VM startet uten feil, VM hadde riktig IP-adresse, og ping fungerte begge veier. Vi samlet dokumentasjon i én fil og sørget for at alle viktige punkter var med: beskrivelse av oppsett, nettverksinformasjon, testresultater, og hva vi gjorde da vi fikk feil med checkpoints. Til slutt skrev vi en kort refleksjon over hva vi lærte, og leverte inn med vedlegg (screenshots av ipconfig, ping-test og eventuelle innstillinger).

# Kort refleksjon (kan stå nederst)

Gjennom oppgaven lærte vi hvordan man setter opp en virtuell maskin i Hyper-V, installerer Windows 10, og får en VM til å kommunisere med en fysisk maskin over nettverket. Vi erfarte at brannmurinnstillinger kan stoppe ping, og at Hyper-V kan feile ved oppstart hvis automatiske checkpoints ikke kan opprettes. Det som overrasket oss mest var hvor viktig korrekt nettverksoppsett og rettigheter/innstillinger er for at alt skal fungere stabilt.
 
