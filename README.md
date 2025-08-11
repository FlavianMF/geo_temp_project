# Leitor de Temperatura e Localização em Tempo Real

Projeto desenvolvido para exemplificar o desenvolvimento de uma solução de **monitoramento em tempo real** de temperatura e localização de cargas sensíveis, utilizando ESP32, sensor DHT22 e simulação de GPS.

## 📋 Descrição

Este projeto demonstra como integrar múltiplos módulos de hardware em um sistema embarcado para coletar dados ambientais (temperatura e umidade) e de localização (latitude e longitude), salvando-os em um **cartão SD** e enviando-os via **LoRa**.  
Além disso, a conectividade Wi-Fi é utilizada para manter o dispositivo online para outras funcionalidades de rede.

O código é modular e dividido em **tasks** independentes, cada uma responsável por um subsistema, permitindo fácil manutenção e escalabilidade.

## 🔧 Componentes Utilizados

- **ESP32** – Microcontrolador principal com conectividade Wi-Fi.
- **DHT22** – Sensor digital de temperatura e umidade.
- **Módulo GPS** (simulado no código) – Para obtenção de latitude e longitude.
- **Cartão SD** (simulado no código) – Para armazenamento local dos dados.
- **Módulo LoRa** (simulado no código) – Para transmissão dos dados coletados.
- **Bibliotecas**:
  - `WiFi.h` – Gerenciamento de conexão Wi-Fi.
  - `DHT.h` – Leitura do sensor de temperatura e umidade.

## Ligação Elétrica

A ligação elétrica do projeto de exemplo inicial com o sensor de temperatura pode ser observado abaixo:

![dht22_schematic](docs/images/image.png)

Esse mesmo protótipo pode ser expandido para contemplar os demais sensores conforme a evolução do projeto

## 🚀 Funcionalidades

- Leitura periódica da **temperatura** e **umidade**.
- Leitura periódica da **localização GPS**.
- Salvamento dos dados no **cartão SD**.
- Envio dos dados via **LoRa**.
- Reconexão automática ao **Wi-Fi** em caso de queda.
- Estrutura baseada em **structs** para manter dados organizados.
- Modularização por **funções-tarefa** (task functions) com controle de intervalo por `millis()`.

## ⏱ Intervalos de Leitura

- **Temperatura/Umidade:** `READ_TEMPERATURE_INTERVAL` (2 segundos por padrão).
- **GPS:** `READ_GPS_INTERVAL` (2 segundos por padrão).

## 📂 Estrutura de Dados

- **`temp_infos_t`** – Armazena temperatura, umidade e flag de novo dado.
- **`gps_infos_t`** – Armazena latitude, longitude e flag de novo dado.

## 📜 Fluxo de Execução

1. Inicialização do **DHT22**.
2. Inicialização (simulada) do **GPS** e **cartão SD**.
3. Loop principal:
   - Coleta de dados do sensor DHT22.
   - Coleta de dados do GPS.
   - Salvamento em SD (caso haja novos dados).
   - Envio via LoRa (caso haja novos dados).
   - Verificação e reconexão ao Wi-Fi.

## 🛠 Como Usar

1. Instale a biblioteca **DHT sensor library** no Arduino IDE ou PlatformIO.
2. Conecte o sensor **DHT22** ao pino definido (`DHTPIN`, padrão = 15).
3. Faça o upload do código para o **ESP32**.
4. Abra o monitor serial a **115200 bps** para visualizar as leituras.

## 🛠 Simulação

Este projeto pode ser simulado utilizando a plataforma Wokwi, acessível no link

- [Simulador Wokwi](https://wokwi.com/projects/438943878530777089)

## 📌 Observações

- As funcionalidades de **GPS**, **SD** e **LoRa** estão simuladas no código para fins de exemplo.
- Pode ser adaptado para uso real substituindo as funções simuladas pelas implementações reais.
- Os intervalos de leitura podem ser ajustados nas `#define` do início do código.
- O formato das funções foram desenvolvidas com foco em trabalhar no futuro com injeção de erros
- Esse exemplo pode ser expandido conforme a necessidade do projeto