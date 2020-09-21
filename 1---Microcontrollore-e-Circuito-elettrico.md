## Microcontrollore ESP8266MOD 12-F

Il cuore del progetto è il microcontrollore ESP8266 che integra una CPU _Tensilica L106 32-bit RISC_ a 160MHz e un'antenna WiFi che supporta lo standard _IEEE802.11 b/g/n_ e lo stack TCP/IP. Il firmware è memorizzato su una memoria flash da 4MB. Il dispositivo è saldato su una scheda che funge da interfaccia verso le periferiche e permette il collegamente via microUSB al PC per l'alimentazione e il caricamento del software sviluppato. 
Di seguito il datasheet con le specifiche del microcontrollore: 
[Datasheet ESP8266MOD 12-F](https://www.elecrow.com/download/ESP-12F.pdf)

Vengono usati 5 pin in modalità GPIO (General Purpose input/output) secondo la seguente pedinatura:

![Pedinatura interfaccia ESP8266](https://i.ibb.co/dpVJ9xV/pinsESP.png)

Fonte immagine -> [Fonte](https://www.settorezero.com/wordpress/contents/2016/11/NodeMCU_devkit_pinout.png)

Il dispositivo è programmato usando l'ambiente di sviluppo ![Arduino IDE](https://www.arduino.cc/en/Main/Software), su cui non è installato nativamente ma occorre installarlo aggiungendone le librerie di gestione dall'ambiente stesso.
Viene programmato usando la libreria [ESP8266WiFi.h](https://github.com/esp8266/Arduino/tree/master/libraries/ESP8266WiFi) che è un'estestione della [libreria WiFi](https://www.arduino.cc/en/Reference/WiFi) di Arduino.

I programmi scritti con la logica dell'ide di Arduino sono implementati attraverso 2 routine che contengono il codice "principale".
La routine `void setup() {}` contiene codice di configurazione e inizializzazione delle funzionalità, viene eseguita per prima e solo una volta ad ogni avvio del dispositivo.
La routine `void loop() {}` è di fatto un ciclo perenne (una sorta di `while(1)`) che contiene il codice "in esecuzione" perenne sul dispositivo.
La velocità di esecuzione delle iterazioni del loop dipende dalla velocità di elaborazione del dispositivo e può essere rallentata attraverso dei `delay(numeroMillisecondi)` che di fatto mettono in pausa l'esecuzione per un certo tempo.

Per il debug del codice e informazioni utili sull'esecuzione, nel software è stata usata la porta seriale, interfacciata tramite microUSB, inizializzata a 115200 baud (bit/s) con `Serial.begin(115200)` nel setup.


## Circuito elettrico

Il circuito elettrico del progetto consiste in 4 diodi Led di diversi colori che simulano dispositivi comandabili in output, e un pulsante in grado di dare un segnale in INPUT, il tutto interfacciato col microcontrollore ESP8266.
Di seguito lo schema dei collegamenti:

![Schema elettrico del progetto](https://i.ibb.co/6JtprWt/schema-fritzing.png)

## Diodi Led

![Circuito di collegamento di un diodo Led](https://i.ibb.co/Zmwq46J/led-Circuit.png)

I led sono collegati rispettivamente ai pin GPIO 12,13,14 e 15 dell'ESP (_uscite D6, D7, D8 e D5 della scheda_) attraverso una resistenza di protezione da 220Ω per limitare la corrente. Ai led viene fornita tensione in uscita dal pin configurato su `OUTPUT` dalla riga di codice `pinMode(pin,OUTPUT)` nella routine di setup.
In questo caso il numero dei pin è stato implementato attraverso un array da 4 interi in modo che il codice sia facilmente adattabile a cambi di configurazione del circuito.
`int ledPin[] = {14, 12, 13, 15};` Nell'ordine sono blue, green, yellow e red.
L'output è inizializzato con un ciclo for

```C++
void setup(){
  for (int i = 0; i < 4; i++)
  {
    pinMode(ledPin[i], OUTPUT);
    //Print di debug
    Serial.print("Pin ");
    Serial.print(i);
    Serial.println(" output enabled");
  }
}
```

I led vengono accesi o spenti con le `digitalWrite(pin,HIGH/LOW)`.

## Pulsante

![Circuito di collegamento del pulsante](https://i.ibb.co/8DbNcRB/Button-Circuit.png)

Il circuito di interfaccia del pulsante è alimentato dal pin di uscita a 3.3V dell'ESP, collegato a una resistenza di pull-up. Lo stato del pulsante è acquisito leggendo la tensione ai suoi capi sul pin GPIO 5 dell'ESP (_uscita D1 della scheda_). Il pin a livello software viene perciò configurato su `INPUT` da `pinMode(pin,INPUT)` nella routine di setup.

Lo stato del pulsante viene letto con `digitalRead(pin)` che restituisce 1 `(HIGH)` se la tensione è a livello logico alto sul pin, 0 `(LOW)` se è a livello logico basso.
In questo caso per via della resistenza di pull-up il bottone premuto corrisponde a 0 e rilasciato a 1.

