## Comunicazione con MQTT

Il controllo tramite protocollo MQTT fa uso della modalità "_sta_" del ESP8266, con la quale il dispositivo si connette ad un access point WiFi e diventa un client nella rete locale. Gli viene quindi assegnato un indirizzo IP locale e diventa visibile dai dispositivi della rete a cui si collega.
In questo caso il dispositivo comunica con un PC, connesso sulla stessa rete WiFi, su cui sarà installato il broker MQTT e che sarà anche quindi l'host dei canali di comunicazione, oltre ad essere il secondo client.
Per gestire la comunicazione è necessario utilizzare le primitive messe a disposizione dalla libreria `PubSubClient.h`. Di seguito il link al download e alla documentazione della libreria: 

[PubSubClient library](https://github.com/knolleary/pubsubclient)

## Connessione all'access point WiFi
Per far collegare l'ESP alla rete WiFi occorre inizializzare la connessione attraverso `WiFi.begin(ssid,password)`.
In questo caso la WiFi begin è stata inserita in una routine a parte, `setup_wifi` che contiene anche delle print di controllo sulla porta seriale per verificare che la connessione sia avvenuta con successo. Questa routine viene poi richiamata nel setup.

```C++
const char* ssid = "reteWiFi";
const char* password = "passwordWiFi";
WiFiClient espClient;

void setup_wifi() {
 
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  //Stampa un punto finchè la connessione non viene stabilita
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
 
  //Stampa l'IP assegnato al dispositivo
  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
 }

```

## Client MQTT

Per far diventare l'ESP un client nella comunicazione MQTT occorre innanzitutto istanziare un `WiFiClient nomeClient` e con questo istanziare un `PubSubClient client(nomeClient)`, in modo che si possano utilizzare i metodi `publish` e `subscribe` propri di un client che comunica con MQTT.
Successivamente nel setup si dichiarano il _server MQTT_, ovvero l'indirizzo IP nella rete del terminale su cui è stato installato e avviato il broker, in questo caso un PC, e la funzione di _callback_, richiamata ogniqualvolta vengano pubblicati dei messaggi su uno dei "Topic" a cui si è "subscribed" (iscritto) il dispositivo.
Per fare ciò si utilizza `client.setServer(indirizzo, porta)`, nel nostro caso la porta su cui comunica Mosquitto è la 1883, e `client.setCallback(nomeFunzione);` dove è necessario indicare la funzione da richiamare per gestire i messaggi in arrivo.
Di seguito il codice completo:

```C++

const char* mqtt_server = "192.168.1.5";//Indirizzo IP del PC con Mosquitto

void setup()
{
 client.setServer(mqtt_server, 1883);
 client.setCallback(callback);

}

```
##Callback


