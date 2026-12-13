# k8s-platform

Lab de plataforma para Minikube, gerenciado pelo Argo CD.

## Estrutura

- `bootstrap/root-app.yaml`: Application raiz, criada uma vez no cluster.
- `clusters/minikube/apps/`: Applications filhas, que instalam os charts Helm
  do Crossplane e do LocalStack.

A Application raiz acompanha a branch `main` deste repositório e reconcilia
as Applications filhas. Cada filha sincroniza automaticamente seu chart.
O manifesto da raiz fica versionado aqui, mas **não é gerenciado por ela**:
alterações nele exigem reaplicar o manifesto ou atualizar a Application no
Argo CD.

## Pré-requisitos

- Minikube, `kubectl` e Argo CD instalados no cluster.
- Um token válido do LocalStack e acesso aos repositórios dos charts.
- O repositório Git acessível ao Argo CD. Se for privado, configure as
  credenciais do repositório no Argo CD separadamente.

Confira o contexto antes de executar os comandos:

```bash
kubectl config current-context
```

## Secret do LocalStack

O Secret precisa existir antes da sincronização do LocalStack. Não coloque o
token no Git, em values do Helm ou no histórico do shell. Execute no seu
terminal; o token será solicitado sem aparecer na tela:

```bash
kubectl create namespace localstack --dry-run=client -o yaml | kubectl apply -f -

(
  set -eu
  printf 'Token do LocalStack: '
  IFS= read -rs token
  printf '\n'
  if [ -z "$token" ]; then
    echo 'Token vazio; Secret não criado.' >&2
    exit 1
  fi
  printf '%s' "$token" | kubectl -n localstack create secret generic localstack-auth \
    --from-file=LOCALSTACK_AUTH_TOKEN=/dev/stdin
)
```

Esse comando cria o Secret uma única vez. Confira sua existência sem exibir
o conteúdo:

```bash
kubectl -n localstack get secret localstack-auth
```

Secrets do Kubernetes não são cofres: limite o acesso ao cluster e ao Secret.

## Bootstrap do Argo CD

Primeiro, faça commit e push dos manifests para a branch `main`. O Argo CD
lê o repositório remoto, não os arquivos locais ainda não publicados.
Depois, crie a Application raiz uma única vez:

```bash
kubectl apply -f bootstrap/root-app.yaml
kubectl -n argocd get applications
```

Alternativamente, crie a Application raiz pela interface do Argo CD com o
repositório `https://github.com/guigsgbm/k8s-platform.git`, revisão `main`,
caminho `clusters/minikube/apps`, projeto `default`, cluster
`https://kubernetes.default.svc` e namespace `argocd`. Habilite sincronização
automática e self-heal para equivaler ao manifesto.

Depois, acompanhe os componentes:

```bash
kubectl -n argocd get applications
kubectl -n crossplane-system get pods
kubectl -n localstack get pods
```

O LocalStack usa armazenamento efêmero: seus dados emulados podem ser
perdidos quando o pod for recriado. O acesso é interno ao cluster, pelo
Service `localstack.localstack.svc.cluster.local:4566`.

## Crossplane e LocalStack

O lab instala o provider AWS S3 e uma `ClusterProviderConfig` chamada
`localstack`. Ela aponta para o Service interno do LocalStack e é referenciada
explicitamente pelo bucket de exemplo. A configuração se aplica aos serviços
listados nela; para usar outro serviço, instale seu provider e configure
seu endpoint antes de criar recursos.

O provider precisa de um Secret com credenciais **fictícias** para o
LocalStack. Não use credenciais reais da AWS neste lab:

```bash
printf '[default]\naws_access_key_id = test\naws_secret_access_key = test\n' |
  kubectl -n crossplane-system create secret generic localstack-aws-credentials \
    --from-file=credentials=/dev/stdin
```

Após o Secret existir e os manifests serem sincronizados, confira:

```bash
kubectl get providers.pkg.crossplane.io
kubectl -n crossplane-system get buckets.s3.aws.m.upbound.io
kubectl -n localstack exec deploy/localstack -- awslocal s3 ls
```

O `awslocal` incluído nesta imagem está depreciado, mas permite conferir o
bucket neste lab. Como os dados do LocalStack são efêmeros, recursos simulados
podem ser perdidos na recriação do pod e reconciliados pelo Crossplane.

O Argo CD foi configurado no Helm para rastrear recursos por annotation,
conforme o [guia oficial](https://docs.crossplane.io/latest/guides/crossplane-with-argo-cd/).
Para reproduzir essa configuração no Argo CD instalado separadamente:

```bash
helm upgrade argocd argo/argo-cd --namespace argocd --version 10.20.9 \
  --reuse-values \
  --set-string 'configs.cm.application\.resourceTrackingMethod=annotation'
```

O sync automático não faz prune neste lab: remover um manifesto do Git não
apaga automaticamente o recurso existente. Proteja o acesso de escrita a este
repositório: quem altera Applications pode obter privilégios administrativos
no cluster.
