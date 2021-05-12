![Arduino med Visual Studio Code](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/VSCode%20Arduino.png)
 
Det finnes en egen [app som er utviklet for å programmere Arduino](https://www.arduino.cc/en/software) mikrokontrollere. Men det kan likevel være gode grunner til å bruke Visual Studio Code i stedet:

- Bedre tilpasningsmuligheter for elever med nedsatt syn.
- Bedre støtte for skjermlesere.
- Kan brukes til nesten alt (matematikk, micro:bit, Lego og mye annet).

Denne veilederen forklarer hvordan du kommer i gang med å programmere Arduino mikrokontrollere med Visual Studio Code. Den forklarer hvordan du installerer og konfigurerer Visual Studio Code, og hvordan du oppretter en ny sketch (Arduino-program). Visual Studio Code er i dag den mest utbredte kildekodeeditoren i verden.

## Installasjon

Selv om du skal bruke Visual Studio Code, må du likevel installere Arduino IDE. Du trenger ikke forholde deg til den etter at den er installert, men disse to appene virker sammen. Når begge er installert, trenger du en extension i Visual Studio Code for Arduino. Den vil gi deg mye Arduino-funksjonalitet. Når den blir installert, får du samtidig en extension for C/C++ som også er nødvendig. Arduino programmeres som kjent i C++. Til slutt må du konfigurere Visual Studio Code for at alt skal fungere riktig.

### Arduino

Installer den nyeste versjonen av Arduino IDE 1.x fra [arduino.cc](https://www.arduino.cc/en/software). Du kan ikke bruke versjonen som ligger på Microsoft Store. Du kan pr. dags dato heller ikke bruke Arduino IDE 2 som er en helt ny versjon.

### Visual Studio Code

#### Grunnleggende

1. Installer først selve appen. [Installasjonen av Visual Studio Code er beskrevet her](https://github.com/oivron/coding-without-seeing/wiki/Visual-Studio-Code#installasjon-windows).

#### Legg til extension
![Legg til Arduino extension](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Extension.png)

2. Åpne Extensions (**Ctrl+Shift+X**) i Visual Studio Code. Dette gir deg et nytt felt til venstre i programvinduet.
3. Søk etter «arduino» fra søkefeltet øverst i Extensions-feltet. Installer den som kalles **Arduino** og som er utviklet av **Microsoft** ved å velge den blå Install-knappen.
4. Samtidig med Arduino blir også en extension for C/C++ installert. Du trenger begge for å programmere Arduino. 
5. Koble til den Arduino mikrokontrolleren du skal bruke ved hjelp av USB-kabelen som følger med.
6. Start Visual Studio Code på nytt.

## Konfigurering

### Legg til mappe

Det er en fordel hvis du bruker en egen mappe til Arduino-prosjektene. Mappen bør hete Arduino.

1.	Velg Open Folder (**Ctrl+K, Ctrl+O**).

![Dialogboksen Åpne mappe](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Ny%20mappe%20dialog.png)

2.	Du får fram en dialogboks. Opprett en ny mappe under Dokumenter på maskinen din og kall den **Arduino**. Gå inn i den nye mappen i dialogen og velg deretter knappen **Velg mappe**.

![Visual Studio Code med mappen Arduino åpen](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/VSCode%20i%20ny%20mappe.png)

3.	Mappen du valgte åpnes nå i Explorer-feltet til venstre i Visual Studio Code. Alle filer du oppretter nå blir lagret i denne mappen.

### Opprett en sketch

Sketch er betegnelsen på Arduino-programmene du lager.

1.	Opprett en ny fil (sketch) med **Ctrl+N**.
2.	Lagre fila med **Ctrl+S**. Lagre med et passende navn i en undermappe til mappen Arduino. Alle sketch du lager må altså ligge i hver sin mappe under Arduino-mappa. Alle sketch må ha filtypen .ino.

![Lite eksempel på en sketch](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Ny%20sketch.png)

3.	Skriv litt kode, for eksempel kodeeksempelet under, og lagre på nytt (**Ctrl+S**). Det kan hende du får mange feil (røde streker) i programmet ditt, men det spiller ingen rolle nå.

```
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(5000);
}
```

### Initialiser
![Velg Arduino: Initialize fra Command Palette](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Initialize.png)

1.	Åpne Command Palette (**Ctrl+Shift+P**). Søk etter og velg **Arduino: Initialize**.

![Velg riktig Arduino mikrokontroller](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Select%20board.png) 

2.	Velg den Arduino mikrokontrolleren du bruker fra lista som kommer fram.

![Intellisens aktiv](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Etter%20initialize.png)

3.	Visual Studio Code blir nå initialisert for Arduino. Du får også et par mapper i Arduino-mappa du opprettet tidligere (.vscode og libraries). Samtidig kjøres en analyse av fila du nettopp opprettet. Legg merke til at det er først nå Intellisense fungerer. Intellisense er en tjeneste i Visual Studio Code som viser deg forslag når du programmerer og som hjelper deg med å finne feil i programkoden din. Du vil se at de røde strekene i programmet ditt er borte, forutsatt at du har skrevet korrekt kode.

### Velg Programmer og Serial Port

![Select Programmer fra statuslinja i Visual Studio Code](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Status%20bar%20Programmer.png)
![Velg Programmer fra lista](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Select%20Programmer.png)

1.	Velg **Select Programmer** nederst til høyre på statuslinja og velg **AVR ISP** fra lista som kommer fram.

![Finn COM-port i Enhetsbehandling](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Enhetsbehandling.png)
![Select Serial Port fra statuslinja i Visual Studio Code](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Status%20bar%20Serial.png)

2.	Velg **Select Serial Port** på tilsvarende måte. Her må du velge den COM-porten som Arduino er koblet til. Du finner ut hva som er riktig COM-port ved å gå inn i Enhetsbehandling på datamaskinen (**Win+X > Enhetsbehandling**). Se under kategorien **Porter (COM og LPT)**. Hvis det ikke skjer noe når du velger Select Serial Port fra statuslinja, må du gjøre dette manuelt. Se neste punkt.

![Angi COM-port manuelt i arduino.json](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Select%20Port%20manuelt.png)

3.	Du kan alternativt velge riktig COM-port ved å redigere fila arduino.json som du finner i mappa Arduino\.vscode. Åpne fila i Visual Studio Code og skriv tilsvarende eksempelet under. Pass på så du får med et komma på slutten av linja over:

```
{
    "sketch": "led.ino",
    "board": "arduino:avr:uno",
    "programmer": "arduino:avrisp",
    "port": "COM6"
}
```

### Last opp sketch til Arduino

1.	Når du har skrevet ferdig en sketch, kan du kontrolere den med kommandoen **Verify** (**Ctrl+Alt+R**).
2.	Hvis alt er riktig, er du klar til å overføre til Arduino. Velg kommandoen **Upload** (**Ctrl+Alt+U**) som laster opp fila til Arduino. Programmer kjøres automatisk når det er ferdig opplastet.

![Velg sketch](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Select%20Sketch.png)
![Velg sketch](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Select%20Sketch%202.png)

3.	Husk at hver gang du oppretter en ny sketch, må den ligge i en separat mappe i Arduino-mappa. Du kan ikke ha flere sketch i samme mappe uten videre. Åpne Command Pallette (**Ctrl+Shift+P**). Søk etter og velg **Arduino: Select Sketch**  når du skal jobbe med en annen sketch.

## Arduino Examples

Da du installerte Arduino IDE, fikk du samtidig en god del sketch-eksempler. Eksemplene kan du åpne i Visual Studio Code.

![Velg Arduino Examples](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Examples.png)
1.	Åpne Command Palette (**Ctrl+Shift+P**) og søk etter og velg **Arduino: Examples**.

![Filutforsker med oversikt over Arduino sketch-eksempler](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Examples%20filutforsker%202.png)

2.	Du får fram en filutforsker som viser alle sketch-eksemplene.
3.	Åpne for eksempel **Built-in Examples > 01. Basics > Blink**.

![Blink-eksemplet åpnet i nytt vindu i Visual Studio Code](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Examples%20nytt%20vindu.png)

4.	Du får et nytt vindu av Visual Studio Code med Blink-eksempelet.
5.	Åpne selve sketch-fila Blink.ino i det nye vinduet.
6.	Legg merke til at Visual Studio Code automatisk kjører en analyse av Blink.ino.
7.	Last opp fila til Arduino (**Ctrl+Alt+U**). Fila kjøres automatisk når den er ferdig opplastet.
8.	Lukk vinduet og gå tilbake til det opprinnelige vinduet med Visual Studio Code.

![Mappa generated_examples](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20generated%20examples.png)

9.	Alle eksempelfilene du åpner blir lagret i en ny mappe som kalles **generated_examples** i mappen Arduino.

![Velg sketch](https://github.com/oivron/komme-i-gang-arduino/blob/main/img/Arduino%20Select%20Sketch.png) 

10.	Hvis du nå ønsker å gå tilbake til en annen sketch, må du bruke kommandoen **Arduino: Select Sketch** fra Command Palette (**Ctrl+Shift+P**).
