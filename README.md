# foxbit-charts

Repositório de **Helm charts**. Hoje contém um único chart genérico,
[`microservice`](charts/microservice), usado para fazer deploy de microsserviços
HTTP stateless em Kubernetes.

Os charts são publicados como **artefatos OCI** no GitHub Container Registry
(GHCR) e consumidos por outros repositórios.

## Repositórios relacionados

- [`foxbit-calc`](https://github.com/fernandosoaresjr/foxbit-calc) — a aplicação Go
  (a calculadora) que é empacotada na imagem e implantada por este chart.
- [`foxbit-calc-k8s`](https://github.com/fernandosoaresjr/foxbit-calc-k8s) — os
  `values.yaml`/`version.yaml` de deploy que consomem o chart `microservice`.

## Charts

| Chart | Descrição | Artefato OCI |
| --- | --- | --- |
| [`microservice`](charts/microservice) | Deployment + Service (ClusterIP), cache Redis opcional, ServiceMonitor opcional, securityContext não-root. | `oci://ghcr.io/fernandosoaresjr/foxbit-charts/microservice` |

## Consumindo um chart (OCI)

```bash
helm show chart oci://ghcr.io/fernandosoaresjr/foxbit-charts/microservice --version 0.1.0

helm upgrade --install minha-app \
  oci://ghcr.io/fernandosoaresjr/foxbit-charts/microservice --version 0.1.0 \
  -n minha-app --create-namespace \
  -f meus-values.yaml
```

O subchart `bitnami/redis` já vai **embutido** no pacote publicado, então o
consumidor não precisa resolver dependências.

## Desenvolvimento local

```bash
helm dependency build charts/microservice
helm lint charts/microservice
helm unittest charts/microservice      # requer o plugin helm-unittest
helm template demo charts/microservice
```

## CI/CD

Três workflows (`.github/workflows/`):

- **CI** (`ci.yaml`) — em PR e push na `main` (paths `charts/**`): `helm lint`,
  `helm unittest` e renders de sanity. Em **pull request**, aplica um **gate de
  versão**: se o chart mudou e a `version` do `Chart.yaml` **não** foi
  incrementada, o CI falha.
- **CD** (`cd.yaml`) — em push na `main` (paths `charts/**`): se a `version` do
  `Chart.yaml` mudou, empacota o chart, faz `helm push` do `.tgz` para o OCI no
  GHCR e cria uma **GitHub Release** (`microservice-<version>`) com changelog
  gerado automaticamente.
- **Secret Scan** (`secret-scan.yaml`) — gitleaks em todo push/PR.

### Política de versão

Todo PR que altere `charts/microservice/**` **deve** incrementar
`charts/microservice/Chart.yaml:version` (SemVer). O CI bloqueia o merge se o bump
não for feito; o CD usa essa version como tag do artefato OCI e da release.

### Secrets

Nenhum secret adicional é necessário: o `GITHUB_TOKEN` padrão tem `packages:write`
(push OCI) e `contents:write` (criar a release).
