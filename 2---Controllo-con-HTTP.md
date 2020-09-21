## Connessione al Server - ESP in modalità soft-AP
Per gestire richieste HTTP è necessario utilizzare l'ESP8266 in modalità soft-AccessPoint (soft-AP). Questa modalità fa si che il dispositivo diventi un access point WiFi a cui potersi collegare con un qualsiasi terminale, per essere poi in grado di gestire le richieste che avvengono in rete locale.

Per renderlo un access point è necessario eseguire nella routine di setup la funzione `WiFi.softAP` indicando l'ssid e la password della rete WiFi che si andrà a creare. La funzione ammette con parametri opzionali anche di creare la rete come "nascosta" e di specificare il numero massimo di terminali che vi si possono collegare (di default sono 4).
Successivamente è possibile abilitare un server creando un'istanza di `WiFiServer` su una certa porta. Per gestire richieste HTTP è necessario aprirlo sulla porta 80. Per avviare il server occorre invocare, sempre nel setup, `server.begin()`.
Di default l'indirizzo IP che l'ESP mette a disposizione nella rete locale è `192.168.4.1`, modificabile attraverso `WiFi.config`. In questo caso è stato mantenuto l'IP di default.

```C++
WiFiServer server(80);
void setup() 
{
boolean conn = WiFi.softAP(AP_Name, WiFiPassword);
//WiFi.softAP(ssid, password, channel, hidden, max_connection) 
server.begin();
}
```
Successivamente nel loop occorre istanziare un `WiFiClient` assegnandolo tra quelli collegati al server tramite `server.available()`.
Le richieste saranno gestibili come stringhe prelevate dallo stream di input del client con `client.readStringUntil('\r')` che legge la stringa fino al carattere di carriage return `\r`. 
In questo modo è possibile ottenere come stringa l'URL digitato, ad esempio, su un web browser e gestire l'output in base all'URL e al metodo della richiesta.

```C++
  String request;

  WiFiClient client = server.available();
    if (!client) {
      return;
    }
 
  request = client.readStringUntil('\r'); 
```
## Gestione delle richieste

In questo progetto si è scelto di gestire richieste, indipendentemente dal metodo, che hanno url nel formato /led/colore/stato, in particolare inviando la richiesta da un web browser con un url del tipo `http://192.168.4.1/led/colore/stato`, il dispositivo acquisisce una stringa del tipo `GET /led/colore/stato HTTP/1.1`.


Si gestisce il suddetto formato di richieste con la routine `void requestParser(String request, char delimiter, int iter, String* parsed)` che permette di separare i campi digitati nell'url inserendole in variabili a sè stanti più facilmente gestibili dal software.

```C++
String comandi[4];

void loop()
{
  requestParser(request, '/', 0, comandi);//chiamata dal loop

//output sul browser delle stringhe presenti nell'URL
  client.print(comandi[1]);
  client.print(" ");
  client.print(comandi[2]);
  client.print(" ");
  client.println(comandi[3]);

  ledController(comandi[2], comandi[3]);
}

void requestParser(String request, char delimiter, int iter, String* parsed)
{
  //Request format "GET /led/color/status HTTP/1.1"
  int index = 0;
  int lunghezza = request.length();

  if (iter != 3)//prime iterazioni
  {
    index = delimiterFinder(request, delimiter);
    if (index != 0)
    {
      parsed[iter] = request.substring(0, index);
      Serial.println(parsed[iter]);//print di debug
      request = request.substring(index + 1, lunghezza - 1);
      Serial.println(iter);//print di debug
      requestParser(request, delimiter, ++iter, parsed);
    }
  }
  if (iter == 3)//terza e ultima iterazione
  {
    index = delimiterFinder(request, ' ');
    parsed[iter] = request.substring(0, index);
    Serial.println(parsed[iter]);
    return;
  }

}
```

La funzione è ricorsiva, ad ogni iterazione estrapola la sottostringa che precede il carattere `'/'` memorizzandola ordinatamente in un vettore. Occorre prevedere il numero di iterazioni in base al numero di stringhe che si vogliono gestire, in quanto l'ultima iterazione deve estrarre fino al carattere "spazio" `' '`, e non più `'/'`.
Così implementata gestisce fino a 4 stringhe, a cui corrispondono 3 iterazioni, ma è facilmente estensibile al caso di N stringhe.

In caso venga ricevuta una stringa con formato diverso la funzione compie semplicemente meno iterazioni, oppure neanche una in caso non sia presente il giusto carattere atteso, lasciando di fatto vuoto il vettore di comandi e non svolgendo successivamente nessuna azione "pratica" in quanto la richiesta non è gestita.

Una volta inviata la richiesta dal browser, se essa va a buon fine, vengono stampate a schermo le stringhe ottenute in output dal "parsing".

Per trovare la posizione del carattere cosiddetto "separatore" con cui estrarre le sottostringhe, si usa la funzione `delimiterFinder` implementata come segue:

```C++
int delimiterFinder(String line, char delimiter)
{
  int lunghezza = line.length();

  for (int i = 0; i < lunghezza; i++)
  {
    if (line.charAt(i) == delimiter)
      return i;
  }
  return 0;
}
```

Si tratta di una ricerca lineare all'interno della stringa passatagli come parametro, trattata come vettore di caratteri. Restituisce 0 in caso non trovi il carattere cercato, o l'indice di posizione del carattere in caso di ricerca avvenuta con successo.

## Controllo dei dispositivi

Una volta ottenute le stringhe con i "comandi" dalla richiesta HTTP, si passa all'effettivo controllo dei dispositivi elettronici, nel nostro caso led.
Sono stati gestiti 4 led in base al colore `blue`,`yellow`,`green`,`red` e i due stati `ON` o `OFF` scritti anche in minuscolo.

```C++

void ledController(String color, String command)
{
  if (color == "blue")
  {
    if (command == "ON" || command == "on")
      digitalWrite(ledPin[0], HIGH);
    if (command == "OFF" || command == "off")
      digitalWrite(ledPin[0], LOW);
  }

  if (color == "green")
  {
    if (command == "ON" || command == "on")
      digitalWrite(ledPin[1], HIGH);
    if (command == "OFF" || command == "off")
      digitalWrite(ledPin[1], LOW);
  }

  if (color == "yellow")
  {
    if (command == "ON" || command == "on")
      digitalWrite(ledPin[2], HIGH);
    if (command == "OFF" || command == "off")
      digitalWrite(ledPin[2], LOW);
  }

  if (color == "red")
  {
    if (command == "ON" || command == "on")
      digitalWrite(ledPin[3], HIGH);
    if (command == "OFF" || command == "off")
      digitalWrite(ledPin[3], LOW);
  }
}
```
## Debug

Nello sketch caricato nella parte di codice sono presenti alcune print di Debug sulla porta seriale che permettono di controllare come effettivamente vengano ricevute le richieste, che sono state utili per progettare il sistema di parsing, di seguito un esempio:

![Print di debug sulla porta seriale](https://i.ibb.co/6b3Lbcb/debug-HTTP.png)

## Possibili sviluppi futuri

La funzione di "parsing" della richiesta memorizza anche informazioni qui non utilizzate, ad esempio una richiesta `http://192.168.4.1/led/blue/on` dà luogo ad un vettore "comandi" popolato come segue:

`comandi[4]= {"GET ","led","blue","on"}`

Avendo la possibilità di ottenere 4 stringhe diverse dall'url è possibile estendere il controllo dei led a quello di più categorie di dispositivi, utilizzando la stringa in posizione 1 del vettore, e diversi metodi oltre alla `GET` utilizzando la stringa in posizione 0 del vettore, aprendo di fatto a utilizzi molto più ampi modificando soltanto la routine utilizzata come "controller".
