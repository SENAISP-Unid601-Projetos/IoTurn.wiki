

# Wiki: Guia Passo a Passo para Iniciar no Kubernetes com MicroK8s

Bem-vindo a este guia completo para implantar sua primeira aplicação em um cluster Kubernetes\! Utilizaremos o **MicroK8s**, uma versão leve, eficiente e certificada do Kubernetes, ideal para desenvolvimento local, prototipagem, e até mesmo para dispositivos de IoT.

Este tutorial irá guiá-lo desde a preparação do sistema até a implantação e verificação de um serviço de exemplo.

## O que é Kubernetes e por que usar o MicroK8s?

  * **Kubernetes (K8s):** É um sistema de orquestração de contêineres de código aberto que automatiza a implantação, o dimensionamento e a gestão de aplicações em contêineres. Ele agrupa contêineres que compõem uma aplicação em unidades lógicas para facilitar o gerenciamento.
  * **MicroK8s:** É uma distribuição do Kubernetes desenvolvida pela Canonical (a empresa por trás do Ubuntu). Ele empacota todos os binários essenciais do K8s em um único pacote (`snap`), tornando a instalação extremamente simples e rápida, sem comprometer a fidelidade com o Kubernetes upstream.

-----

## Passo 1: Preparação do Sistema

Antes de instalar qualquer novo software, é uma boa prática garantir que todos os pacotes do seu sistema estejam atualizados.

### 1.1. Atualize os Pacotes do Sistema

Abra seu terminal e execute o seguinte comando. Ele sincronizará a lista de pacotes dos repositórios e atualizará os pacotes instalados para suas versões mais recentes.

```bash
sudo apt update && sudo apt upgrade -y
```

  * `sudo apt update`: Atualiza a lista de pacotes disponíveis.
  * `sudo apt upgrade -y`: Atualiza os pacotes instalados sem pedir confirmação (`-y`).

### 1.2. Instale o Snapd

O MicroK8s é distribuído como um pacote `snap`. Se o seu sistema ainda não tiver o `snapd` (o daemon que gerencia os snaps), instale-o com o comando abaixo.

```bash
sudo apt install snapd -y
```

-----

## Passo 2: Instalação e Configuração do MicroK8s

Com o sistema preparado, agora vamos instalar e configurar o cluster Kubernetes.

### 2.1. Instalar o MicroK8s

Use o `snap` para instalar o MicroK8s. O argumento `--classic` concede ao snap um acesso mais amplo ao sistema, necessário para que ele funcione corretamente.

```bash
sudo snap install microk8s --classic
```

O snap cuidará do download, instalação e configuração inicial de todos os componentes do Kubernetes.

### 2.2. Adicionar seu Usuário ao Grupo do MicroK8s

Para evitar ter que usar `sudo` para cada comando do MicroK8s, adicione seu usuário atual ao grupo `microk8s`.

```bash
sudo usermod -a -G microk8s $USER
```

  * `usermod -a -G`: Comando para adicionar (`-a`) um usuário a um grupo suplementar (`-G`).
  * `microk8s`: O nome do grupo.
  * `$USER`: Uma variável de ambiente que representa seu nome de usuário atual.

### 2.3. Aplicar as Novas Permissões de Grupo

As alterações de grupo não têm efeito imediato no shell atual. Você pode fazer logout e login novamente, reiniciar o servidor, ou usar o comando `newgrp` para iniciar um novo shell com as permissões atualizadas.

```bash
newgrp microk8s
```

**Importante:** Se você estiver em um script ou em uma sessão SSH e não puder usar `newgrp`, um `reboot` (reiniciar o servidor) é a alternativa mais garantida para que as permissões sejam aplicadas em todo o sistema.

### 2.4. Verificar o Status do Cluster

O MicroK8s iniciará seus serviços em segundo plano. Para garantir que o cluster esteja totalmente operacional antes de prosseguir, use o seguinte comando. Ele aguardará até que todos os serviços essenciais estejam prontos.

```bash
microk8s status --wait-ready
```

Quando estiver pronto, você verá uma saída indicando que o MicroK8s está em execução e quais addons estão habilitados (inicialmente, poucos ou nenhum).

-----

## Passo 3: Implantação de uma Aplicação (Exemplo: Mosquitto MQTT Broker)

Agora que temos um cluster Kubernetes funcional, vamos implantar uma aplicação. Usaremos um broker MQTT Mosquitto como exemplo. O Kubernetes gerencia aplicações através de arquivos de manifesto, geralmente escritos em formato `YAML`.

### 3.1. Criar o Arquivo de Manifesto

Você precisa de um arquivo `YAML` que descreva os recursos do Kubernetes necessários para a sua aplicação. Para este exemplo, vamos criar um arquivo chamado `mosquitto-k8s.yaml`.

ou pode baixar esse aqui:
[mosquitto-k8s.yaml](https://drive.google.com/file/d/1X3cB3Z-Sbw4BHvduRBkjaUoGjFpvVyc3/view?usp=sharing)

### 3.2. Implantar o Serviço

Agora, use o `kubectl` (a ferramenta de linha de comando do Kubernetes, que já vem embutida no MicroK8s) para aplicar este manifesto ao seu cluster.

```bash
microk8s kubectl apply -f mosquitto-k8s.yaml
```

  * `apply -f`: Este comando instrui o Kubernetes a criar ou atualizar os recursos definidos no arquivo especificado.

A saída esperada confirmará a criação dos recursos:

```
configmap/mosquitto-config created
deployment.apps/mosquitto-deployment created
service/mosquitto-service created
```

-----

## Passo 4: Verificação da Implantação

Sua aplicação foi enviada ao cluster. Agora, vamos verificar se tudo está funcionando como esperado.

### 4.1. Verificar se os Pods Foram Criados

Pods são as menores unidades de implantação no Kubernetes e contêm seus contêineres. Verifique o status deles:

```bash
microk8s kubectl get pods
```

A saída deve mostrar seu pod do Mosquitto com o status `Running`. Pode levar alguns segundos para que a imagem do contêiner seja baixada e o pod seja iniciado.

**Saída de exemplo:**

```
NAME                                    READY   STATUS    RESTARTS   AGE
mosquitto-deployment-5f8fd7f7d9-abcde   1/1     Running   0          30s
```

### 4.2. Verificar o Serviço

O serviço expõe seus pods para a rede. Verifique se o serviço foi criado corretamente:

```bash
microk8s kubectl get service
```

**Atenção:** O comando correto é `get service` (singular) ou `get services` (plural). No exemplo original, havia um erro de digitação (`servisse`).

**Saída de exemplo:**

```
NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
kubernetes          ClusterIP   10.152.183.1    <none>        443/TCP    1h
mosquitto-service   ClusterIP   10.152.183.123  <none>        1883/TCP   1m
```

Isso mostra que o serviço `mosquitto-service` está em execução e acessível internamente no cluster através do IP `10.152.183.123` na porta `1883`.

-----

## E pronto\! Serviço rodando com o Kubernetes\!

Parabéns\! Você instalou com sucesso um cluster Kubernetes local, definiu uma aplicação usando um manifesto YAML e a implantou. O Mosquitto agora está rodando dentro de um pod gerenciado pelo seu cluster MicroK8s.

### Próximos Passos e Comandos Úteis

  * **Acessar o serviço:** Como o serviço é do tipo `ClusterIP`, ele só é acessível de dentro do cluster. Para acessá-lo externamente, você pode usar `port-forward`:

    ```bash
    microk8s kubectl port-forward service/mosquitto-service 1883:1883
    ```

    Agora você pode se conectar ao Mosquitto em `localhost:1883` da sua máquina.

  * **Habilitar addons:** O MicroK8s possui addons para funcionalidades extras, como um dashboard, armazenamento, etc. Para ver os addons e habilitar o dashboard, por exemplo:

    ```bash
    microk8s status
    microk8s enable dashboard
    ```

  * **Ver logs de um pod:** Para depurar sua aplicação, você pode ver os logs do pod:

    ```bash
    microk8s kubectl logs <nome-do-pod>
    ```

  * **Deletar a aplicação:** Para remover todos os recursos que você criou com o arquivo YAML:

    ```bash
    microk8s kubectl delete -f mosquitto-k8s.yaml
    ```

Este guia fornece uma base sólida para começar sua jornada com Kubernetes. A partir daqui, você pode explorar conceitos mais avançados como `Volumes`, `Ingress`, `StatefulSets` e muito mais.