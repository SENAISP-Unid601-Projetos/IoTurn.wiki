Esta seção do wiki detalha as dependências, scripts e comandos necessários para configurar e rodar o ambiente de backend do projeto.

🚦 Pré-requisitos e Configuração Inicial
Antes de iniciar o servidor principal, é crucial garantir que o serviço de inteligência em Python esteja rodando e que o banco de dados esteja populado com as configurações iniciais de hiperparâmetros da IA.

Nosso sistema aplica o modelo de Multi-Armed Bandit, onde cada conjunto de hiperparâmetros da IA é tratado como um "braço" em um jogo de escolhas adaptativas. O algoritmo Thompson Sampling atua como uma inteligência que simula milhares de futuros possíveis, estimando probabilisticamente qual "braço" (configuração da IA) tem a maior chance de oferecer a melhor resposta com base nos feedbacks anteriores.

Isso torna o sistema autoadaptável, aprendendo com acertos e incertezas para otimizar as decisões futuras.

Cadastro Inicial dos "Braços" (Hiperparâmetros)
Execute o seguinte comando SQL no seu banco de dados para cadastrar os "braços" iniciais.

INSERT INTO hyper_parameter_arm ( id, modelName, version, temperature, topP, topK, maxOutputTokens, responseMimeType, successes, failures, createdAt, updatedAt ) VALUES ( '8a438c71-9191-40c7-8bbb-640927fc6607', 'Gemini', '1.0', 0.7, 0.9, 50, 1024, 'text/plain', 3, 0, '2025-06-02 17:45:04', '2025-06-02 17:58:05' ), ( 'a7f9e931-bf38-4a1c-bbe2-533cc8793f2a', 'Gemini', '1.1', 0.5, 0.85, 40, 512, 'application/json', 10, 2, '2025-06-01 15:22:10', '2025-06-02 10:11:35' ), ( 'c9e8f8e4-3f97-4ee9-8d0d-7fa43bc2bb29', 'Gemini', '2.1-beta', 0.65, 0.8, 55, 1024, 'text/plain', 7, 3, '2025-06-02 08:00:00', '2025-06-02 12:00:00' ), ( 'b4d5e53a-2e5a-423d-9271-7c9d0a872f3b', 'Gemini', '2.2', 0.8, 0.9, 45, 1500, 'application/json', 5, 1, '2025-06-01 11:30:00', '2025-06-01 18:45:00' );


Verificação dos Dados
Para verificar se os dados foram inseridos corretamente, use os seguintes comandos:

-- Verifica os "braços" cadastrados e seus contadores de sucesso/falha
SELECT id, successes, failures FROM hyperparameterarm;

-- Verifica a tabela de interações (estará vazia inicialmente)
SELECT * FROM interacaoia;

📦 Dependências do Projeto (NPM)
A seguir estão as bibliotecas npm necessárias. Elas podem ser instaladas com npm install.

Core do Servidor e Framework
fastify: Framework web de alta performance para Node.js.

fastify-websocket: Plugin para adicionar suporte a WebSockets ao Fastify.

Comunicação
mqtt: Biblioteca cliente para comunicação com o broker MQTT.

ws: Biblioteca para implementação de WebSockets, usada pelo fastify-websocket.

Integração com APIs
@google/generative-ai: SDK oficial para integração com a API do Google Gemini.

Suporte a TypeScript e Desenvolvimento
typescript: Adiciona o suporte à linguagem TypeScript.

ts-node: Permite executar arquivos TypeScript diretamente sem a necessidade de compilação prévia.

@types/node: Tipagens de definição para o Node.js.

@types/ws: Tipagens de definição para a biblioteca ws.

nodemon: Ferramenta que reinicia o servidor automaticamente durante o desenvolvimento.

Utilitários
dotenv: Carrega variáveis de ambiente a partir de um arquivo .env.

tsconfig-paths: Permite o uso de aliases nos caminhos de importação definidos no tsconfig.json.

Qualidade de Código (Opcional)
eslint: Linter para identificar e corrigir problemas no código.

prettier: Formatador de código para manter um estilo consistente.

🐳 Comandos Docker
Comandos para gerenciar os containers de serviços externos.

Subir o container do Redis:

docker run -d --name my-redis -p 6379:6379 redis

Futuras implementações: Planejamos adicionar containers para o banco de dados (PostgreSQL/MySQL) e para o broker Mosquitto.

DATABASE Comandos Prisma
Comandos para gerenciar o banco de dados utilizando o ORM Prisma.

Criar e aplicar uma nova migration:

npx prisma migrate dev --name init

Use nomes descritivos para as migrations (ex: add-user-table).

Comando para rodar MicroServico Python: 
No caso de Linux usar a maquina ambiente venv, dentro de /Documentos/IoTurn/BACK-AND/MICROSERVICE: 
source venv/bin/activate

(venv) jonperez@Inspiron-3501:~/Documentos/IoTurn/BACK-AND/MICROSERVICE/app$ uvicorn main:app --reload
