Il controllo tramite protocollo MQTT fa uso della modalità "_STA_" del ESP8266, con la quale il dispositivo si connette ad un access point WiFi e diventa un client nella rete locale. Gli viene quindi assegnato un indirizzo IP locale e diventa visibile dai dispositivi della rete a cui si collega.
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
## Mosquitto

Il broker per lo "smistamento" dei messaggi e l'invio/ricezione degli stessi usato in questo progetto è Mosquitto, che può essere installato in ambiente Windows come programma eseguibile o come servizio, sempre attivo, sulla porta 1883.
E' eseguibile da prompt dei comandi, in caso non sia già avviato come servizio, navigando nella cartella di installazione e inviando il comando `mosquitto -v`. _E' possibile avviare una sola istanza alla volta del broker perciò in caso di servizio attivo questo comando restituirà errore._
Di seguito un esempio del traffico dati sul broker, osservabile real time in chiaro avviandolo sul terminale o eseguito in background dal servizio.

![](https://i.ibb.co/7RNhT33/mosquitto-debug.png)


## Subscribe e messaggi in arrivo

Il protocollo MQTT prevede un paradigma di scambio di messaggi di tipo publish/subscribe, ovvero il client che desidera comunicare si iscrive ad un _topic_ e pubblica il messaggio su quel topic. Solo i client iscritti a quel topic possono leggere il messaggio.
In questo caso l'ESP si collega all'indirizzo dell'host, dove ha sede il broker, genera un _clientID_ random per essere univocamente riconoscibile e si iscrive a tutti i topic su cui intende rimanere "in ascolto". Sarà poi compito del broker "smistare" i messaggi che arrivano su quei topic su cui il dispositivo è in ascolto. Per iscriversi a un topic si usa la funzione `client.subscribe("topic")`. 

```C++

void reconnect() {
  // Loop until we're reconnected
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    // Create a random client ID
    String clientId = "ESP8266Client-";
    clientId += String(random(0xffff), HEX);
    // Attempt to connect
    if (client.connect(clientId.c_str())) {
      Serial.println("connected");
      //subscribes to topics for led control
      client.subscribe("led/yellow");
      client.subscribe("led/blue");
      client.subscribe("led/red");
      client.subscribe("led/green");
    }
    else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      // Wait 5 seconds before retrying
      delay(5000);
    }
  }
}
```

Ogni messaggio in arrivo su uno dei topic a cui si è iscritto il dispositivo, richiama la funzione `callback`, usata poi per accedere ai contenuti del messaggio ed eventualmente processarlo. All'interno della callback viene quindi richiamata `messageParser` che attiverà i led opportunamente in base al topic e al messaggio.
Per far continuare il dispositivo a rimanere in ascolto si usa la funzione `client.loop` nella routine di loop.


```C++
void callback(char* topic, byte* payload, unsigned int length) {

  String stopic = topic;
  String smessage;

  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
    smessage += (char)payload[i];
  }
  Serial.println();

  messageParser(stopic, smessage);

}

void loop()
{
  //Connette il dispositivo al primo avvio o se la connessione viene persa
  if (!client.connected()) {
    reconnect();
  }
  //mantiene il client in ascolto
  client.loop();
  //legge lo stato del bottone
  button();
}

```

Per inviare i messaggi dal PC bisogna pubblicarli con mosquitto sul topic gestito con il comando da terminale `mosquitto_pub -h indirizzoHost -t topic -m messaggio`

![](https://i.ibb.co/WnWrr4X/mosquitto-pub.png)


## Publish e messaggi in uscita

Per simulare la lettura di un sensore è stato inserito un pulsante che invia un ping `"premuto"` ogni volta che viene rilasciato dopo essere stato premuto sul topic `button`. Per fare ciò si usa la funzione `client.publish("topic","message")` inserita nella funzione `button()` che legge continuamente lo stato del bottone e pubblica quando lo stato della tensione sul pin passa da basso (premuto) a alto (rilasciato).

```C++

int lettura=1;
int letturaOld=1;

void button()
{
  //se letturaOld è 0 il bottone è stato premuto e se lettura è 1 il bottone attualemente è rilasciato
  if (lettura == 1 && letturaOld == 0)
  {
    client.publish("button", "premuto");//pubblica il messaggio
    letturaOld = 1;//resetta lo stato
  }

  lettura = digitalRead(buttonPin);//legge lo stato della tensione sul bottone

  if (lettura == 0)//riconosce la pressione del bottone
  {
    letturaOld = 0;
  }

}

```
Per ricevere il messaggio sull'altro client è necessario iscriversi al topic button con Mosquitto e rimanere in ascolto col comando `mosquitto_sub -h indirizzoHost -t topic`

![](https://i.ibb.co/0qkvgTV/mosquitto-sub.png)

## Gestione dei messaggi e sviluppi futuri

I messaggi sono gestiti dalla routine `messageParser` visibile di seguito.
Sono stati previsti 4 topic, uno per ogni led, e messaggi del tipo `ON` e `OFF`. La gestione di ulteriori comandi e dispositivi è facilmente implementabile iscrivendosi opportunamente a più topic e gestendo più stringhe analogamente a come è stato fatto in questo caso. La semplicità di realizzazione è propria del protocollo MQTT che permette di gestire semplicemente più canali indipendenti di comunicazione (ad esempio uno per ogni dispositivo).

```C++

void messageParser(String topic, String message)
{
  if (topic == "led/blue")
  {
    if (message == "ON")
      digitalWrite(ledPin[0], HIGH);
    if (message == "OFF")
      digitalWrite(ledPin[0], LOW);
  }

  if (topic == "led/green")
  {
    if (message == "ON")
      digitalWrite(ledPin[1], HIGH);
    if (message == "OFF")
      digitalWrite(ledPin[1], LOW);
  }

  if (topic == "led/yellow")
  {
    if (message == "ON")
      digitalWrite(ledPin[2], HIGH);
    if (message == "OFF")
      digitalWrite(ledPin[2], LOW);
  }

  if (topic == "led/red")
  {
    if (message == "ON")
      digitalWrite(ledPin[3], HIGH);
    if (message == "OFF")
      digitalWrite(ledPin[3], LOW);
  }

}

```

