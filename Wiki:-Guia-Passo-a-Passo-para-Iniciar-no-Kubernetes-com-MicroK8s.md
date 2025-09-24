
````markdown
# Passo a Passo para Subir o Kubernetes com MicroK8s

## 1. Atualize os pacotes do sistema
Primeiro, é importante garantir que todos os pacotes do sistema estejam atualizados:

sudo apt update && sudo apt upgrade -y
````

## 2. Instale o `snapd`, caso não esteja instalado

O MicroK8s usa o Snap para instalação. Se o `snapd` não estiver presente, instale-o:

```bash
sudo apt install snapd -y
```

## 3. Instalar o MicroK8s

Agora, vamos instalar o MicroK8s usando o Snap:

```bash
sudo snap install microk8s --classic
```

## 4. Adicione seu usuário ao grupo do MicroK8s

Isso garante que você tenha permissões adequadas para executar comandos do Kubernetes:

```bash
sudo usermod -a -G microk8s $USER
```

## 5. Reinicie o servidor para aplicar as configurações

Use o comando `newgrp` para reiniciar a sessão e aplicar as alterações de grupo:

```bash
newgrp microk8s
```

## 6. Aguardar o MicroK8s iniciar os serviços

O MicroK8s irá iniciar seus serviços automaticamente após a instalação. Para verificar se todos os serviços estão prontos, execute:

```bash
microk8s status --wait-ready
```

## 7. Baixar ou Criar o Arquivo do Serviço

Baixe ou crie o arquivo YAML necessário para a implantação do serviço. No exemplo, estamos usando o arquivo `mosquitto-k8s.yaml`:

```bash
# Exemplo para baixar
wget https://example.com/mosquitto-k8s.yaml
```

**Nota**: Substitua o link acima pelo link real para o arquivo YAML ou crie seu próprio arquivo conforme necessário.

## 8. Implantar o Serviço

Agora, aplique o arquivo YAML do serviço usando o `kubectl`:

```bash
microk8s kubectl apply -f mosquitto-k8s.yaml
```

### Saída Esperada

Se a implantação for bem-sucedida, você verá as seguintes mensagens:

```bash
configmap/mosquitto-config created
deployment.apps/mosquitto-deployment created
service/mosquitto-service created
```

## 9. Verificar se os Pods Foram Criados

Para verificar se os pods do Kubernetes estão sendo executados, use o comando:

```bash
microk8s kubectl get pods
```

## 10. Verificar o Serviço

Para verificar o serviço em execução:

```bash
microk8s kubectl get services
```

## 11. Conclusão

Pronto! Agora o seu serviço está rodando no Kubernetes usando o MicroK8s. Você pode acessar o serviço conforme necessário, usando os endpoints ou configurando mais parâmetros no arquivo YAML.

---

