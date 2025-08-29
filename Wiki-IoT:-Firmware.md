Esta seção do wiki detalha as bibliotecas e configurações essenciais para o desenvolvimento do firmware que roda no nó sensor (ESP32).

---

## Bibliotecas Essenciais para o Firmware

A seguir estão as bibliotecas necessárias para compilar e rodar o código do nosso dispositivo.

### 1. Suporte às Placas Heltec

* **[Heltec WiFi Kit Series](https://github.com/Heltec-Aaron-Lee/WiFi_Kit_series)**
    * **Descrição:** Biblioteca oficial da Heltec para suas placas da série "WiFi Kit" (como a WiFi Kit 32). Fornece as definições de pinos e funções para controle do display OLED integrado.
    * **Instalação:** Via Gerenciador de Bibliotecas da Arduino IDE ou PlatformIO.

* **[Heltec ESP32 Automation](https://github.com/HelTecAutomation/Heltec_ESP32)**
    * **Descrição:** Biblioteca de automação da Heltec, que inclui drivers e exemplos para os módulos LoRa integrados em suas placas. Essencial para a comunicação de longo alcance.
    * **Instalação:** Via Gerenciador de Bibliotecas da Arduino IDE ou PlatformIO.

### 2. Manipulação de Dados

* **[ArduinoJson](https://arduinojson.org/?utm_source=meta&utm_medium=library.properties)**
    * **Descrição:** Uma biblioteca poderosa e eficiente para serializar e desserializar documentos JSON em microcontroladores com memória limitada. Usaremos para criar os pacotes de dados a serem enviados via LoRa e MQTT.
    * **Instalação:** Via Gerenciador de Bibliotecas da Arduino IDE ou PlatformIO.

### 3. Comunicação com Sensores

* **[OneWire](https://www.pjrc.com/teensy/td_libs_OneWire.html)**
    * **Descrição:** Biblioteca para comunicação com dispositivos que usam o protocolo 1-Wire, como o nosso sensor de temperatura DS18B20.
    * **Autores:** Jim Studt, Tom Pollard.
    * **⚠️ AVISO IMPORTANTE - MODIFICAÇÃO NECESSÁRIA ⚠️**
        * Para que esta biblioteca funcione corretamente com o ESP32, é **obrigatório** fazer uma alteração manual em um arquivo do core do ESP32.
        * **Arquivo a ser modificado:** `esp32-hal-gpio.h`
        * **Localização (exemplo):** `C:\Users\<SeuUsuario>\AppData\Local\Arduino15\packages\esp32\hardware\esp32\<versao>\cores\esp32\esp32-hal-gpio.h`
        * **Alteração:** Substitua a linha 67 (ou a linha contendo `#define digitalPinIsValid(pin)`) por:
            ```c
            #define digitalPinIsValid(pin)    ((pin) < 40)
            ```

* **[Dallas Temperature Control Library](https://github.com/milesburton/Arduino-Temperature-Control-Library)**
    * **Descrição:** Biblioteca de alto nível que trabalha em conjunto com a `OneWire` para facilitar a leitura de temperatura dos sensores DS18B20.
    * **Instalação:** Via Gerenciador de Bibliotecas da Arduino IDE ou PlatformIO.

### 4. Comunicação MQTT

* **[PubSubClient](http://pubsubclient.knolleary.net/)**
    * **Descrição:** Uma biblioteca cliente leve e funcional para MQTT, ideal para microcontroladores. Será usada para o modo "Deep Dive", enviando dados de alta frequência via Wi-Fi.
    * **Instalação:** Via Gerenciador de Bibliotecas da Arduino IDE ou PlatformIO.
