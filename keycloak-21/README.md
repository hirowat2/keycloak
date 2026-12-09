# Temas de login — Keycloak 21.1

Temas da tela de login do Keycloak para os produtos da Estatcamp. Funcionam **somente no Keycloak 21.x** (tema pai `keycloak`, PatternFly 3/4). Não funcionam no Keycloak 24 ou mais novo.

| Tema | Produto | Selecionável no realm? |
|---|---|---|
| `estat-base` | Layout e CSS compartilhados por todos os temas | **Não**: é só a base |
| `demandaction` | Demand Action | Sim |
| `actionstat` | Action Stat (*provisório*: logo e cores ainda não são os oficiais) | Sim |
| `estatpharma` | Estat Pharma / Action Stat Validação | Sim |

Há duas formas de instalar:

- **[A. Container](#a-container-imagem-docker):** os temas vão dentro de uma imagem Docker. Use para Kubernetes ou qualquer ambiente que usa imagem.
- **[B. VM com docker-compose](#b-vm-com-docker-compose):** os temas ficam numa pasta da VM, montada no container. É o caso de `keycloak.estatcamp.online`.

Nos dois casos, o último passo é [ativar o tema no realm](#ativar-o-tema-no-realm).

---

## Estrutura

```
keycloak-21/
├── Dockerfile            imagem = Keycloak 21.1 + pasta themes/
├── .dockerignore         só a pasta themes/ entra no build
└── themes/
    ├── estat-base/login/
    │   ├── theme.properties          parent=keycloak
    │   ├── template.ftl              layout de duas colunas (painel + formulário)
    │   └── resources/css/base.css    todo o CSS, usando variáveis de cor
    └── <tema>/login/
        ├── theme.properties          parent=estat-base + textos do painel
        └── resources/
            ├── css/brand.css         cores (variáveis) e logo do cabeçalho mobile
            └── img/                  logos e imagem de fundo
```

Ajustes de layout se fazem **uma vez** em `estat-base`. Cada tema de produto define só cores, logos e textos.

---

## Testar localmente

Requer Docker. Sobe um Keycloak 21.1 descartável com os temas montados e o cache de temas desligado, então basta recarregar a página para ver as mudanças:

```bash
cd keycloak-21
docker run --rm -p 18080:8080 \
  -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin \
  -v "$PWD/themes:/opt/keycloak/themes:ro" \
  quay.io/keycloak/keycloak:21.1 start-dev
```

Acesse http://localhost:18080/admin (usuário `admin`, senha `admin`) e crie um realm de teste. Em **Realm settings → Themes**, escolha o tema e salve. Depois veja a tela de login em `http://localhost:18080/realms/<realm>/account`.

---

## A. Container (imagem Docker)

### A.1 Gerar e publicar a imagem

```bash
cd keycloak-21
TAG=$(date +%d-%m-%Y-%H%M%S)
docker build -t hirowat2/keycloak21:latest -t hirowat2/keycloak21:$TAG .
docker login -u hirowat2          # senha = Access Token do Docker Hub (Read & Write)
docker push hirowat2/keycloak21:latest
docker push hirowat2/keycloak21:$TAG
```

- Para usar outro patch do 21.x, passe `--build-arg KEYCLOAK_VERSION=21.1.2` no build.
- **Use sempre a tag com data no deploy**, não `latest`. Assim é possível voltar para a versão anterior.
- A imagem tem cerca de 700 MB, quase tudo da base do Keycloak. Se o upload local estiver lento, faça o build e o push a partir de uma máquina com boa conexão, como a VM. Basta copiar a pasta `keycloak-21/` para lá.

### A.2 Usar a imagem

Troque a imagem oficial do Keycloak pela nossa. Nada mais muda: variáveis de ambiente, banco e comandos continuam os mesmos.

**Kubernetes (Deployment/StatefulSet):**

```yaml
containers:
  - name: keycloak
    image: hirowat2/keycloak21:09-12-2026-101500   # tag com data
```

**Helm:** em `values.yaml`, defina `image.repository: hirowat2/keycloak21` e `image.tag: <tag com data>`.

**docker-compose:** `image: hirowat2/keycloak21:<tag com data>`. Nesse caso, não monte a pasta `themes`.

> **Keycloak Operator:** com imagem customizada, o Operator inicia o Keycloak com `--optimized`, o que exige uma imagem já "buildada". Se for usar o Operator, acrescente no final do Dockerfile:
> ```dockerfile
> ENV KC_DB=postgres
> RUN /opt/keycloak/bin/kc.sh build
> ```
> Depois aponte `spec.image` para a imagem.

### A.3 Atualizar os temas

Altere os arquivos em `themes/`, gere uma nova tag (passo A.1) e atualize a tag no deploy. Em modo produção (`start`), o Keycloak guarda os temas em cache, por isso a troca de imagem e o restart dos pods são necessários.

---

## B. VM com docker-compose

Corresponde à VM `keycloak.estatcamp.online` (Linode, `170.187.168.183`): Keycloak 21.1 + Postgres + Traefik, com o `docker-compose.yml` em `/root`.

### B.1 Copiar os temas para a VM

No seu computador:

```bash
cd keycloak-21
scp -r themes/* root@170.187.168.183:/root/themes/
```

Na primeira vez, a pasta `/root/themes` não existe; crie-a antes com `ssh root@170.187.168.183 mkdir -p /root/themes`.

### B.2 Montar a pasta no container (só na primeira vez)

Na VM, faça um backup do compose:

```bash
cd /root && cp docker-compose.yml docker-compose.yml.bak
```

No serviço `keycloak` do `docker-compose.yml`, acrescente o volume:

```yaml
  keycloak:
    image: quay.io/keycloak/keycloak:21.1
    restart: unless-stopped
    volumes:
      - ./themes:/opt/keycloak/themes:ro
    # ... resto igual
```

> **`restart: unless-stopped`** em **todos** os serviços (`db`, `keycloak`, `traefik`) faz os containers voltarem sozinhos depois de um reboot da VM. Com `on-failure` ou sem `restart`, isso **não** acontece e o site fica fora do ar até alguém rodar `docker compose up -d`.

Aplique a mudança. Isso recria só o Keycloak; o login fica fora do ar por 20 a 40 segundos. Usuários e realms ficam no Postgres e não são afetados.

```bash
docker compose up -d keycloak
docker compose logs -f keycloak        # espere "Listening on", depois Ctrl+C
docker compose exec keycloak ls /opt/keycloak/themes
# deve listar: actionstat  demandaction  estat-base  estatpharma
```

### B.3 Atualizar os temas depois

Repita só o **B.1**. A VM roda em `start-dev`, com o cache de temas desligado, então basta recarregar a página. Um tema **novo** pode precisar de `docker compose restart keycloak` para aparecer na lista do Admin Console.

---

## Ativar o tema no realm

1. No Admin Console, escolha o realm (seletor no canto superior esquerdo).
2. Abra **Realm settings → Themes → Login theme** e escolha o tema do produto (nunca `estat-base`).
3. Clique em **Save** e teste numa aba anônima.

Cada realm tem o seu tema, então realms de produtos diferentes podem usar temas diferentes no mesmo Keycloak.

**Rollback:** volte o Login theme para `keycloak`. Isso vale na hora, sem restart.

---

## Criar um tema para outro produto

1. Copie um tema existente: `cp -r themes/estatpharma themes/novoproduto`. O nome da pasta é o nome do tema.
2. Em `img/`, troque os logos. O logo do painel fica sobre fundo escuro; o do cabeçalho mobile fica sobre fundo branco.
3. Em `css/brand.css`, troque as cores. As variáveis estão documentadas no topo de `estat-base/login/resources/css/base.css`:
   - `--brand`, `--brand-dark`, `--brand-light`: botões e links;
   - `--stage-from`, `--stage-to`, `--stage-accent`: opcionais, para o painel lateral ter cores diferentes dos botões.
4. Em `theme.properties`, defina os textos do painel: `brandName`, `brandEyebrow` (opcional), `brandTitle`, `brandSubtitle`, `brandLogo`, `brandSymbol` (opcional).
5. Teste localmente e acrescente o tema na lista no topo do `Dockerfile`.

---

## Problemas conhecidos

| Sintoma | Causa / solução |
|---|---|
| Acentos aparecem como `Ã¡`, `Ã£` no painel | O Keycloak 21 lê o `theme.properties` como ISO-8859-1. Escreva os acentos como entidades HTML: `&atilde;`, `&aacute;`, `&eacute;`, `&ccedil;`, `&oacute;`, `&iacute;`, `&middot;`. |
| Mudança no tema não aparece | Em modo produção (`start`), os temas ficam em cache: reinicie o Keycloak. Em `start-dev`, recarregue com Ctrl+Shift+R. |
| Tema não aparece na lista do realm | Confira se a pasta está em `/opt/keycloak/themes/<tema>/login/` dentro do container e reinicie o Keycloak. |
| Página do Keycloak em branco depois de escolher o tema | Erro no template. Veja `docker compose logs keycloak \| grep -i freemarker`. Volte o tema para `keycloak` enquanto corrige. |
| Admin Console preso em "Loading the Admin UI" | Normalmente é rede, não o Keycloak nem os temas. Meça a perda de pacotes com `ping 170.187.168.183`. Em 08/12/2026 houve cerca de 35% de perda na rota Vivo → Telxius → Linode (Fremont). |
| Site fora do ar depois de reboot da VM | Containers sem `restart: unless-stopped`; veja o B.2. Para subir na hora: `cd /root && docker compose up -d`. |
