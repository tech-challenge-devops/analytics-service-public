# analytics-service (Python)

Este é o serviço de análise (analytics) do projeto ToggleMaster. Ele é um *worker* de backend e não possui uma API pública (exceto `/health`).

Sua única função é:
1.  Ouvir constantemente a fila do **AWS SQS** (que o `evaluation-service` preenche).
2.  Consumir as mensagens de evento da fila.
3.  Gravar os dados de análise em uma tabela do **AWS DynamoDB**.

## 📦 Pré-requisitos (Local)

* [Python](https://www.python.org/) (versão 3.9 ou superior)
* **Credenciais da AWS:** Este serviço **DEVE** ter credenciais da AWS para acessar SQS e DynamoDB. Configure-as em seu terminal (via `aws configure`) ou defina as variáveis de ambiente:
    * `AWS_ACCESS_KEY_ID`
    * `AWS_SECRET_ACCESS_KEY`
    * `AWS_SESSION_TOKEN` (se estiver usando o AWS Academy)
* **Recursos da AWS:** Você precisa ter criado a Fila SQS e a Tabela DynamoDB no console.

## 🚀 Preparando o DynamoDB

Este serviço espera que uma tabela específica exista no DynamoDB.

**Nome da Tabela:** `ToggleMasterAnalytics`
**Chave Primária (Partition Key):** `event_id` (do tipo String)

Você pode criar esta tabela usando o console da AWS ou com o seguinte comando da AWS CLI:

```bash
aws dynamodb create-table \
    --table-name ToggleMasterAnalytics \
    --attribute-definitions \
        AttributeName=event_id,AttributeType=S \
    --key-schema \
        AttributeName=event_id,KeyType=HASH \
    --provisioned-throughput \
        ReadCapacityUnits=1,WriteCapacityUnits=1
```
(Nota: O throughput provisionado acima é o mínimo possível, ideal para o free tier/testes).

## 🚀 Rodando Localmente
**1. Clone o repositório** e entre na pasta `analytics-service`.

**2. Configure as Variáveis de Ambiente:** Crie um arquivo chamado `.env` na raiz desta pasta (`analytics-service/`) com o seguinte conteúdo. **Garanta que suas credenciais da AWS também estejam configuradas no seu ambiente.**
```.env
# Porta que este serviço (health check) irá rodar
PORT="8005"

# --- Configuração da AWS ---
# Cole a URL da fila SQS que você criou
AWS_SQS_URL="httpsiso://[sqs.us-east-1.amazonaws.com/123456789012/sua-fila](https://sqs.us-east-1.amazonaws.com/123456789012/sua-fila)"

# Nome da tabela DynamoDB que você criou
AWS_DYNAMODB_TABLE="ToggleMasterAnalytics"

# Região dos seus serviços SQS e DynamoDB
AWS_REGION="us-east-1"
```

**3. Instale as Dependências:**
```bash
pip install -r requirements.txt
```

**4. Inicie o Serviço:**
```bash
gunicorn --bind 0.0.0.0:8005 app:app
```
O servidor estará rodando em `http://localhost:8005`. Você verá logs no terminal assim que o worker SQS iniciar e (eventualmente) processar mensagens.

## 🧪 Testando o Serviço

Testar este serviço é diferente. Você não vai chamar uma API dele.

**1. Verifique a Saúde:**
```bash
curl http://localhost:8005/health
```
Saída esperada: `{"status":"ok"}``

**2. Gere Eventos:**

- Vá para o `evaluation-service` (que deve estar rodando) e faça algumas requisições de avaliação:
```bash
curl "http://localhost:8004/evaluate?user_id=test-user-1&flag_name=enable-new-dashboard"
curl "http://localhost:8004/evaluate?user_id=test-user-2&flag_name=enable-new-dashboard"
```
- **Alternativa:** Envie uma mensagem manualmente pelo Console da AWS SQS.

**3. Observe os Logs:**

No terminal do `analytics-service`, você deverá ver os logs aparecendo, indicando que as mensagens foram recebidas e salvas no DynamoDB:
```bash
INFO:Iniciando o worker SQS...
INFO:Recebidas 2 mensagens.
INFO:Processando mensagem ID: ...
INFO:Evento ... (Flag: enable-new-dashboard) salvo no DynamoDB.
INFO:Processando mensagem ID: ...
INFO:Evento ... (Flag: enable-new-dashboard) salvo no DynamoDB.
```

**4. Verifique o DynamoDB:**

Vá até o console da AWS, abra o **DynamoDB**, selecione a tabela `ToggleMasterAnalytics` e clique em "Explore table items".

Você verá os itens que o worker acabou de inserir.

## Kubernetes (`k8s/`)

Manifestos para implantar o `analytics-service` no EKS:

| Arquivo | Conteúdo |
|---|---|
| `namespace.yaml` | Namespace `analytics` |
| `serviceaccount.yaml` | ServiceAccount do pod com anotação IRSA para acessar SQS/DynamoDB |
| `configmap.yaml` | Variáveis não sensíveis (`PORT`, `AWS_REGION`, `AWS_SQS_URL`, `AWS_DYNAMODB_TABLE`) |
| `deployment.yaml` | Deployment com imagem do ECR, requests/limits e probes em `/health` |
| `service.yaml` | Service `ClusterIP` na porta 8005 |
| `ingress.yaml` | Rota `/analytics` no Nginx Ingress |
| `kustomization.yaml` | Aplica tudo de uma vez |

Antes de aplicar:

1. Troque `123456789012` pelo ID da sua conta AWS na imagem (`deployment.yaml`) e na anotação `eks.amazonaws.com/role-arn` do `serviceaccount.yaml` (output do `terraform-eks-iam`).
2. Não há Secret: o serviço usa a role IRSA do pod (sem chaves de acesso).

```bash
kubectl apply -k k8s/overlays/dev
kubectl -n analytics get pods,svc,ingress
```

## 🐳 Docker

Imagem multi-stage (compilação separada da execução), rodando como usuário sem
privilégios (UID 10001) e com `HEALTHCHECK` em `/health`.

```bash
docker build -t analytics-service .
docker run --rm -p 8005:8005 --env-file .env analytics-service
```

Para subir o ecossistema inteiro (5 serviços + bancos), use o `docker-compose.yml`
do repositório raiz do projeto.

## ☸️ Kubernetes

Os manifestos usam Kustomize com **base + overlays por ambiente** (namespace `analytics`):

```
k8s/
  base/                  manifestos comuns a todos os ambientes
  overlays/dev|hml|prd/  o que muda por ambiente: role IRSA, filas/hosts e tag da imagem
```

```bash
# troque a tag da imagem no overlay (newTag) e aplique o ambiente desejado
kubectl apply -k k8s/overlays/dev   # ou hml / prd
```

Para ver o resultado sem aplicar: `kubectl kustomize k8s/overlays/hml`. Nos
overlays `hml` e `prd`, confira os hosts do banco/Redis (o sufixo gerado pela
AWS vem do `terraform output` de cada ambiente). Não faça commit de segredos reais.

**Escalabilidade**, duas opções:

- **HPA por CPU** (padrão, `hpa.yaml`, funciona no AWS Academy): de 1 a 5 pods
  com CPU média acima de 70%. Quando a fila enche, o worker processa mais
  mensagens, a CPU sobe e o HPA cria pods.
- **KEDA pela fila** (`k8s/components/keda`, Opção B): escala de 0 a 10 pods conforme o
  número de mensagens no SQS (5 por pod). Troca o HPA pelo ScaledObject:

  ```bash
  kubectl apply -k k8s/overlays/dev-keda   # ou hml-keda / prd-keda
  ```

**Desenvolvimento local:** `AWS_SQS_ENDPOINT_URL` e `AWS_DYNAMODB_ENDPOINT_URL`
(opcionais) apontam o boto3 para o LocalStack e o DynamoDB Local do docker compose.

## Deploy e destroy pelo GitHub Actions

`.github/workflows/k8s-deploy.yml` roda manualmente (Actions → *Kubernetes
(deploy / destroy)*), escolhendo o ambiente (`dev`, `hml`, `prd`) e a ação:

- **deploy**: aplica o overlay `k8s/overlays/<ambiente>`, ajustando a imagem para a do ECR da conta (tag
  escolhida, `latest` por padrão) e a role IRSA pela do ambiente e roda
  `kubectl apply -k`, esperando o rollout.
- **destroy**: exige a confirmação `destroy-<ambiente>` e roda
  `kubectl delete -k`, apagando também o namespace `analytics`.

A opção **keda** aplica o overlay `k8s/overlays/<ambiente>-keda` (ScaledObject pela fila SQS) no lugar do HPA.
Cadastre no repositório `AWS_ACCESS_KEY_ID` e `AWS_SECRET_ACCESS_KEY` (e
`AWS_SESSION_TOKEN` no AWS Academy) e, em *Settings → Environments* de cada
ambiente, opcionalmente a variável `K8S_CONFIG_ENV` (substitui o ConfigMap) e
`EKS_CLUSTER_NAME` (padrão `tech-challenge-eks-<ambiente>`). Não é preciso
`K8S_SECRET_ENV`: o serviço não usa Secret.

Com o domínio do `terraform-eks-infra`, o serviço responde em
`https://api.<ambiente>.techchallenge.cloud` (em prd,
`https://api.techchallenge.cloud`), no mesmo caminho do Ingress.

Pela linha de comando:

```bash
kubectl delete -k k8s/overlays/dev
```
