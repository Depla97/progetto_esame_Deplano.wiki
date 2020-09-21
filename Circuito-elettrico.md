Il circuito elettrico del progetto consiste in 4 diodi Led di diversi colori che simulano dispositivi comandabili in output, e un pulsante in grado di dare un segnale in INPUT, il tutto interfacciato col microcontrollore ESP8266.
Di seguito lo schema dei collegamenti:

//IMMAGINE FRITZING

## Diodi Led

I led sono collegati rispettivamente ai pin GPIO 12,13,14 e 15 dell'ESP (_uscite D6, D7, D8 e D5 della scheda_) attraverso una resistenza di protezione da 220Ω per limitare la corrente. Ai led viene fornita tensione in uscita dal pin configurato su `OUTPUT` dalla riga di codice `pinMode(pin,OUTPUT)` nella routine di setup.
I led vengono accesi o spenti con le `digitalWrite(pin,HIGH/LOW)`.

## Pulsante

Il circuito di interfaccia del pulsante è alimentato dal pin di uscita a 3.3V dell'ESP, collegato a una resistenza di pull-up. Lo stato del pulsante è acquisito leggendo la tensione ai suoi capi sul pin GPIO 5 dell'ESP (_uscita D1 della scheda_). Il pin a livello software viene perciò configurato su `INPUT` da `pinMode(pin,INPUT)` nella routine di setup.

Lo stato del pulsante viene letto con `digitalRead(pin)` che restituisce 1 `(HIGH)` se la tensione è a livello logico alto sul pin, 0 `(LOW)` se è a livello logico basso.
In questo caso per via della resistenza di pull-up il bottone premuto corrisponde a 0 e rilasciato a 1.