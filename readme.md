Gustavo Mendes RM 563753
Enrico de Almeida RM 563265





📘 Explicação do Código

O código faz com que o ESP32 se conecte ao Wi-Fi e a um servidor MQTT para enviar dados de sensores e receber comandos.
	•	Usa o DHT11 para medir temperatura e umidade.
	•	Usa um LDR para medir luminosidade.
	•	Envia os dados em formato JSON para o tópico enrico563265/attrs.
	•	Recebe comandos no tópico enrico563265/cmd:
	•	“ON” → acende o LED (pino 2).
	•	“OFF” → apaga o LED.

O ESP32 lê os sensores, publica as informações e verifica se há novos comandos a cada 4 segundos.
Se a conexão com o Wi-Fi ou MQTT cair, ele tenta reconectar automaticamente.







#include <WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>

// --- CONFIGURAÇÕES DHT22 ---
#define DHTPIN 4 
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// --- CONFIGURAÇÕES MQTT ---
const char* SSID = "FIAP-IOT";
const char* PASSWORD = "F!@p25.IOT";
const char* BROKER_MQTT = "54.227.182.115";
const int BROKER_PORT = 1883;

const char* TOPICO_SUBSCRIBE = "enrico563265/cmd";
const char* TOPICO_PUBLISH = "enrico563265/attrs";
const char* ID_MQTT = "ESP32_enrico563265";

// --- PINOS ---
const int LED_PIN = 2;
const int LDR_PIN = 34;  // sensor de luminosidade

// --- OBJETOS ---
WiFiClient espClient;
PubSubClient MQTT(espClient);

// --- VARIÁVEIS ---
char EstadoSaida = '0';

// --- FUNÇÕES ---
void initSerial() {
  Serial.begin(115200);
}

void initWiFi() {
  Serial.println("Conectando-se à rede Wi-Fi...");
  WiFi.begin(SSID, PASSWORD);
  
  // Timeout de conexão Wi-Fi
  unsigned long startMillis = millis();
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    

    if (millis() - startMillis >= 10000) {
      Serial.println("\nFalha na conexão Wi-Fi.");
      return;
    }
  }
  
  Serial.println("\nWi-Fi conectado!");
  Serial.print("IP: ");
  Serial.println(WiFi.localIP());
}

void initMQTT() {
  MQTT.setServer(BROKER_MQTT, BROKER_PORT);
  MQTT.setCallback(mqtt_callback);
}

void mqtt_callback(char* topic, byte* payload, unsigned int length) {
  String msg;
  for (int i = 0; i < length; i++) msg += (char)payload[i];
  Serial.print("Mensagem recebida: ");
  Serial.println(msg);

  if (msg.equalsIgnoreCase("ON")) {
    digitalWrite(LED_PIN, HIGH);
    EstadoSaida = '1';
  } else if (msg.equalsIgnoreCase("OFF")) {
    digitalWrite(LED_PIN, LOW);
    EstadoSaida = '0';
  }
}

void reconnectMQTT() {
  while (!MQTT.connected()) {
    Serial.print("Conectando ao Broker MQTT...");
    if (MQTT.connect(ID_MQTT)) {
      Serial.println(" Conectado!");
      MQTT.subscribe(TOPICO_SUBSCRIBE);
    } else {
      Serial.print("Falhou, rc=");
      Serial.print(MQTT.state());
      Serial.println(" Tentando novamente em 2s");
      delay(2000);
    }
  }
}

void sendSensorData() {
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();
  int sensorValue = analogRead(LDR_PIN);
  int luminosity = map(sensorValue, 0, 4095, 0, 100);


  String payload = String("{\"temp\":") + temperature +
                   ",\"umid\":" + humidity +
                   ",\"lum\":" + luminosity + "}";
  Serial.print("Publicando: ");
  Serial.println(payload);
  MQTT.publish(TOPICO_PUBLISH, payload.c_str());
}

void setup() {
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  initSerial();
  initWiFi();
  initMQTT();
  dht.begin();

  Serial.println("Sistema iniciado com sucesso!");
}

void loop() {
  if (!MQTT.connected()) reconnectMQTT();
  MQTT.loop();
  sendSensorData();
  delay(4000);  // intervalo entre leituras
}