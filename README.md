# Próximos passos: entrada unificada via Traefik + Cloudflare Tunnel

Objetivo do fluxo:

```text
Internet → Cloudflare (DNS / proxy / TLS na borda) → cloudflared (pod no Kubernetes)
  → Service `traefik` (namespace `traefik`) → Traefik → Service `ClusterIP` da aplicação → Pods
```

Este documento assume que o **Traefik** já está instalado (Helm, namespace `traefik`) e que você usa **`Ingress`** com `ingressClassName: traefik` para rotear por **hostname** (equivalente Gateway API com `HTTPRoute` também é possível; aqui o foco é `Ingress`).

---

## 0. Pré-requisitos

- `kubectl` configurado para o cluster alvo.
- `helm` (opcional, só se for reinstalar/ajustar Traefik).
- Acesso de administrador à **Cloudflare Zero Trust** (ou ao painel do túnel) para criar o túnel e hostnames públicos.
- Domínio gerenciado na Cloudflare (DNS).

Comandos úteis de baseline:

```bash
kubectl get nodes -o wide
kubectl get svc -A | grep -E 'NodePort|LoadBalancer'
kubectl get ingressclass
kubectl get pods -n traefik
kubectl get svc traefik -n traefik
```

Confirme que existe a `IngressClass` **`traefik`** (chart padrão cria e pode marcar como default).

---

## 1. (Opcional, recomendado) Traefik: confiar nos headers da Cloudflare

Quando o tráfego passa pela Cloudflare, o IP do cliente chega em cabeçalhos como `CF-Connecting-IP` / `X-Forwarded-For`. Para o Traefik repassar corretamente (e, se precisar, middlewares de IP), ajuste os **endpoints** no Helm do Traefik.

Consulte a documentação oficial do Traefik para a sua versão: [Trusted IPs / forwardedHeaders](https://doc.traefik.io/traefik/routing/entrypoints/#forwarded-headers).

Exemplo de ideia (valores a conferir na doc e na lista de IPs da Cloudflare):

```yaml
# trecho conceitual — ajustar chaves exatas ao chart/versão em uso
ports:
  web:
    forwardedHeaders:
      trustedIPs:
        - "173.245.48.0/20"
        # ... demais ranges IPv4/IPv6 da Cloudflare conforme doc Traefik + Cloudflare
```

Aplique com:

```bash
helm upgrade traefik traefik/traefik -n traefik -f custom-values.yaml --wait
```

---

## 2. (Opcional) Reduzir exposição do Traefik no nó

Com **cloudflared dentro do cluster**, o túnel pode falar com o Traefik pelo **DNS interno do Kubernetes**, sem precisar de NodePort externo para o Traefik.

- **Opção A — manter `Service` como está:** continua funcionando; NodePort ainda existe no nó, mas você deixa de usar para as *apps*.
- **Opção B — `ClusterIP` só no Traefik:** o Traefik deixa de publicar NodePort; só pods na rede do cluster (incluindo `cloudflared`) alcançam.

Para Opção B, no `values` do Helm do Traefik, defina o serviço como `ClusterIP` (nome da chave varia por versão do chart; use `helm show values traefik/traefik` e procure `service:` / `type:`).

```bash
helm show values traefik/traefik | less   # localizar service.type
```

Depois:

```bash
helm upgrade traefik traefik/traefik -n traefik -f custom-values.yaml --wait
kubectl get svc traefik -n traefik
```

---

## 3. Criar o túnel na Cloudflare (Zero Trust)

1. Acesse **Zero Trust** → **Networks** → **Tunnels**.
2. **Create a tunnel** (tipo **Cloudflared**).
3. Anote o **Tunnel Token** mostrado na instalação (ou recupere nas configurações do túnel).

**Importante:** com token, boa parte do roteamento público é configurada no painel (Public Hostname), não só no `cloudflared`.

---

## 4. Instalar `cloudflared` no Kubernetes

### 4.1 Namespace e Secret

O manifest versionado em `manifests/cloudflared-deployment.yaml` já cria o namespace `cloudflare-tunnel`. Se preferir criar só o namespace manualmente:

```bash
kubectl create namespace cloudflare-tunnel
```

Crie o **Secret** com o token **antes** de aplicar o Deployment (substitua pelo valor real):

```bash
kubectl create secret generic cloudflared-token \
  --namespace cloudflare-tunnel \
  --from-literal=token='COLE_AQUI_O_TUNNEL_TOKEN'
```

### 4.2 Deployment versionado (repositório)

Arquivo: **`manifests/cloudflared-deployment.yaml`** — inclui `Namespace` + `Deployment` com imagem fixa **`cloudflare/cloudflared:2025.11.1`** e `podAntiAffinity` preferencial entre nós (sem probe de liveness, para evitar reinícios indevidos; você pode acrescentar métricas/`httpGet` depois, se quiser).

Aplicar (a partir da raiz do repositório `traefik-ops`):

```bash
kubectl apply -f manifests/cloudflared-deployment.yaml
kubectl get pods -n cloudflare-tunnel -w
```

Para **só um nó** no cluster, você pode editar o manifest e definir `spec.replicas: 1` para evitar dois pods no mesmo host.

Se não quiser usar o arquivo do repositório, mantenha um YAML equivalente localmente; evite `image: ...:latest` em produção.

**Nota:** `cloudflared` usa o token para associar ao túnel; as rotas **Public Hostname** você configura no painel Zero Trust (próxima seção).

Ver logs se não conectar:

```bash
kubectl logs -n cloudflare-tunnel deploy/cloudflared --tail=100
```

---

## 5. Configurar hostnames públicos no Zero Trust (origem = Traefik)

Para **cada hostname** que deve chegar às suas aplicações (ex.: `app.exemplo.com`, `argocd.exemplo.com`):

1. No túnel → **Public Hostname** → **Add**.
2. **Subdomain / Domain:** o FQDN desejado (já na zona Cloudflare).
3. **Service type:** HTTP (ou HTTPS se no futuro você terminar TLS até o Traefik).
4. **URL (origem):** aponte para o Traefik **na rede interna do cluster**:

   ```text
   http://traefik.traefik.svc.cluster.local:80
   ```

   - Nome do Service e namespace vêm do Helm (`traefik` / `traefik` é o padrão deste repositório).
   - Porta **80** é a porta do **Service** que mapeia para o entrypoint HTTP do Traefik (`web`).

5. Salve. O DNS do hostname costuma ser criado/associado automaticamente ao túnel (CNAME para `xxxx.cfargotunnel.com` conforme o assistente).

**Comportamento:** a Cloudflare encaminha o pedido para `cloudflared`; o **Host** HTTP que o navegador usou (`app.exemplo.com`) costuma ser preservado até a origem. O Traefik usa esse **Host** para escolher o `Ingress` correto.

Repita para todos os hostnames. **Não** é necessário um NodePort diferente por app: a distinção é pelo **hostname** no Traefik.

---

## 6. Migrar cada aplicação (padrão)

Para cada workload exposto hoje com `NodePort` ou `LoadBalancer` “falso” (bare metal):

### 6.1 Ajustar o `Service` da aplicação

- Tipo: **`ClusterIP`**.
- Portas internas: mantenha a porta que os pods já expõem (ex.: 80, 3000, 8080).

Se a app foi instalada com Helm, procure em `values`:

- `service.type: ClusterIP`
- remova `nodePort` fixo, se existir.

Aplicar upgrade do release correspondente (exemplo genérico):

```bash
helm upgrade NOME_DO_RELEASE CAMINHO_OU_REPO/CHART -n NAMESPACE_DO_APP -f values.yaml --wait
```

### 6.2 Criar (ou gerar) um `Ingress`

Requisitos:

- `spec.ingressClassName: traefik`
- `rules[].host` **igual** ao hostname configurado no passo 5 (e ao DNS na Cloudflare).
- `backend.service` apontando para o **nome** e **porta** do `Service` `ClusterIP`.

Modelo (substitua namespace, nomes e host):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: NOME-DA-APP
  namespace: NAMESPACE-DA-APP
spec:
  ingressClassName: traefik
  rules:
    - host: app.exemplo.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: NOME-DO-SERVICE
                port:
                  number: 80
```

Aplicar:

```bash
kubectl apply -f ingress-NOME-DA-APP.yaml
kubectl describe ingress NOME-DA-APP -n NAMESPACE-DA-APP
```

### 6.3 Ajustar a aplicação (URLs / redirects)

Muitas UIs (Argo CD, Harbor, Grafana, etc.) precisam de **`externalURL` / `root_url` / URL base** coerente com o **hostname público** e esquema (`https://` se o browser fala HTTPS com a Cloudflare). Ajuste nos `values` do Helm ou envs da app **antes** de desligar o acesso antigo.

### 6.4 TLS na borda (Cloudflare)

- **Flexible:** HTTPS cliente → Cloudflare; Cloudflare → origem em HTTP. Simples; origem vê HTTP (porta 80 no Traefik).
- **Full / Full (strict):** origem deve falar HTTPS com certificado válido (ou origem da Cloudflare). Exige certificado no Traefik ou na app — planeje antes de ativar.

---

## 7. Ordem sugerida de cutover

1. Subir **cloudflared** estável e validar túnel **Connected** no painel Zero Trust.
2. Criar **um** hostname de teste (ex.: `whoami.exemplo.com`) apontando para `http://traefik.traefik.svc.cluster.local:80` e um `Ingress` de teste (pode reutilizar o namespace `traefik-demo` do repositório com outro host).
3. Testar do browser: `https://whoami.exemplo.com` (ou HTTP, conforme configuração SSL da zona).
4. Para cada app: **Ingress + ClusterIP + URL interna da app** → testar → remover NodePort/LB antigo.
5. (Opcional) Restringir firewall dos nós para não depender de exposição direta de portas de apps.

---

## 8. Verificação e diagnóstico

```bash
# Traefik
kubectl get pods,svc -n traefik
kubectl logs -n traefik deploy/traefik --tail=200

# cloudflared
kubectl get pods -n cloudflare-tunnel
kubectl logs -n cloudflare-tunnel deploy/cloudflared --tail=200

# Rotas Kubernetes
kubectl get ingress -A
kubectl describe ingress -n NAMESPACE NOME

# Teste interno ao Traefik (de um pod temporário)
kubectl run curl-test --rm -it --restart=Never --image=curlimages/curl -- \
  curl -sS -o /dev/null -w '%{http_code}\n' -H 'Host: app.exemplo.com' \
  http://traefik.traefik.svc.cluster.local/
```

Se o teste interno com `-H 'Host: ...'` retornar **200** mas o browser falhar, o problema tende a ser **DNS Cloudflare**, **SSL mode**, ou **hostname** divergente entre o `Ingress` e o Public Hostname.

---

## 9. Dashboard do Traefik atrás do túnel

Hoje o `IngressRoute` do chart usa `Host(\`dashboard.localhost\`)`. Para acesso via Cloudflare, alinhe um hostname real (ex.: `traefik.exemplo.com`):

1. Adicione **Public Hostname** no túnel → `http://traefik.traefik.svc.cluster.local:80`.
2. No Helm, altere `ingressRoute.dashboard.matchRule` para esse host (ou crie um `Ingress` dedicado, se preferir o provider `kubernetesIngress` apenas).

Depois:

```bash
helm upgrade traefik traefik/traefik -n traefik -f custom-values.yaml --wait
```

---

## 10. Checklist resumido

| Etapa | Ação |
|--------|------|
| 1 | Traefik rodando; `IngressClass` `traefik` disponível |
| 2 | (Opcional) `trustedIPs` / forwarded headers para Cloudflare |
| 3 | Namespace + Secret + Deployment `cloudflared` |
| 4 | Túnel **Connected** no Zero Trust |
| 5 | Cada hostname → `http://traefik.traefik.svc.cluster.local:80` |
| 6 | Cada app: `Service` `ClusterIP` + `Ingress` com host correto |
| 7 | Ajustar URLs nas apps (Argo CD, Harbor, Grafana, etc.) |
| 8 | Remover `NodePort`/`LoadBalancer` antigos das apps |
| 9 | Validar TLS (Flexible vs Full) e políticas de acesso Cloudflare |

Com isso, o fluxo fica alinhado a **uma origem interna** (Traefik), com roteamento por **hostname** e sem multiplicar portas nos nós para cada aplicação.
