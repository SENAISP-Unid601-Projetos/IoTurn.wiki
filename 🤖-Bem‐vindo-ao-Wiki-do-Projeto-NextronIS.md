**Um sistema inteligente de monitoramento e otimização de IA em tempo real.**

---

## 🎯 Visão Geral do Projeto

O **NextronIS** é uma plataforma completa que integra Internet das Coisas (IoT) para coleta de dados, um backend robusto para processamento em tempo real e um sistema de Inteligência Artificial autoadaptável.

Nosso objetivo é criar uma solução que não apenas monitora, mas também aprende e otimiza suas próprias configurações de IA através de um modelo de *Multi-Armed Bandit*, garantindo a melhor performance possível de forma contínua.

## 🚀 Navegação Rápida

Acesse as seções principais do nosso wiki para encontrar informações detalhadas sobre cada parte do projeto.

* ### 🔧 **[Firmware IoT](./Wiki-IoT-Firmware)**
    * Detalhes sobre o hardware, as bibliotecas necessárias para o ESP32 e a lógica embarcada nos nossos nós sensores.

* ### 🖥️ **[Backend e Infraestrutura](./Wiki-Backend)**
    * Guia completo com as dependências, comandos e a arquitetura do nosso servidor, incluindo a configuração de containers Docker, banco de dados e o serviço de IA.

* ### 🔗 **[Links e Recursos Essenciais](./Documentação-e-Tutoriais-do-Projeto)**
    * Um repositório central com links para tutoriais, documentações de componentes e recursos externos importantes.

## 🛠️ Tecnologias Utilizadas

| Categoria | Tecnologia | Propósito |
| :--- | :--- | :--- |
| **Hardware (IoT)** | `ESP32` `LoRa` `Sensores Diversos` | Coleta de dados em campo com baixo consumo de energia. |
| **Backend** | `Node.js` `Fastify` `TypeScript` | Servidor de alta performance para processar e distribuir dados. |
| **Comunicação** | `MQTT` `WebSockets` | Protocolos para comunicação em tempo real entre IoT, servidor e cliente. |
| **Banco de Dados** | `Prisma` `PostgreSQL/MySQL` `Redis`| Persistência de dados e cache para respostas rápidas. |
| **Inteligência Artificial** | `Python` `Multi-Armed Bandit` | Otimização automática dos hiperparâmetros da IA (Gemini). |

---

> ✨ *Este wiki é um documento vivo. Sinta-se à vontade para contribuir e mantê-lo sempre atualizado!*
