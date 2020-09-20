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

In questo progetto vengono gestite richieste, indipendentemente dal metodo, che hanno url nel formato /led/colore/stato

