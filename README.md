<div align="center">
  <img src="logo.jpeg" alt="Logo do Aloogaí" width="150" height="150">

  <h1>Aloogaí</h1>

  <p><b>Aluguel de objetos entre vizinhos.</b><br>
  Ache por perto no mapa, alugue com a caução apenas autorizada no cartão e converse em tempo real.</p>

  [![CI](https://github.com/ruigabriel1/aloogai-app/actions/workflows/ci.yml/badge.svg)](https://github.com/ruigabriel1/aloogai-app/actions/workflows/ci.yml)
  ![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
  ![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django)
  ![React Native](https://img.shields.io/badge/React_Native-Expo_54-20232A?logo=react)
  ![PostGIS](https://img.shields.io/badge/PostGIS-busca_por_raio-336791?logo=postgresql&logoColor=white)
  ![Stripe](https://img.shields.io/badge/Stripe-modo_teste-626CD9?logo=stripe&logoColor=white)
  ![Testes](https://img.shields.io/badge/testes-110-2ea44f)
</div>

---

## Sumário

- [O que é](#o-que-é)
- [O que funciona](#o-que-funciona)
- [Como uma locação acontece](#como-uma-locação-acontece)
- [Arquitetura](#arquitetura)
- [Decisões técnicas](#decisões-técnicas)
- [Como rodar](#como-rodar)
- [API](#api)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Testes e CI](#testes-e-ci)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Stack](#stack)

## O que é

Marketplace de locação por proximidade, para pessoas (P2P) e lojistas (B2B). Quem tem uma furadeira
parada anuncia; quem precisa dela por dois dias encontra no mapa, aluga, combina a entrega pelo chat
e devolve. O aluguel só é cobrado quando a locação termina, e a caução fica apenas **autorizada** no
cartão: se o item volta sem problema, ela nunca é cobrada.

É um projeto de portfólio. O objetivo é um **MVP que funciona de ponta a ponta**, com as partes
difíceis feitas de verdade (busca geoespacial, pagamento com captura tardia, chat em tempo real),
e não um produto publicado nas lojas.

## O que funciona

| Fluxo | Como funciona |
|---|---|
| **Cadastro e login** | JWT por e-mail. O app guarda os tokens no SecureStore e renova o acesso sozinho (refresh rotacionado, com blacklist do token antigo) |
| **Anunciar** | Item com foto (upload multipart), categoria, preço da diária, caução e localização. Itens da camada **PRO** (regulados) só aparecem depois de aprovados no admin |
| **Achar por perto** | Feed e mapa com busca por raio: `ST_DWithin` no PostGIS. No SQLite de desenvolvimento, a distância é calculada em Python (haversine) |
| **Alugar** | O backend cria um PaymentIntent com **captura manual** e o app autoriza o cartão pela **PaymentSheet** do Stripe |
| **Entregar, devolver, concluir** | Máquina de estados com `django-fsm`. Ao concluir, o Stripe cobra **só o devido** e libera a caução na mesma operação |
| **Chat** | WebSocket (Django Channels) autenticado por JWT, mensagens cifradas no banco (Fernet), aviso de "digitando" e envio pela API REST se a conexão cair |
| **Impacto ambiental** | CO₂ evitado por locação, score ESG do usuário e selos de conquista |

## Como uma locação acontece

```mermaid
stateDiagram-v2
    [*] --> SOLICITADO: locatário pede (cria o PaymentIntent)
    SOLICITADO --> CAUCAO_RETIDA: cartão autorizado (PaymentSheet / webhook)
    SOLICITADO --> CANCELADO: desistência ou 24 h sem pagar (Celery)
    CAUCAO_RETIDA --> ATIVO: locador confirma a entrega
    CAUCAO_RETIDA --> CANCELADO: desistência (autorização liberada)
    ATIVO --> DEVOLVIDO: locador confirma a devolução
    DEVOLVIDO --> CONCLUIDO: locador conclui (captura o devido, libera a caução)
    CAUCAO_RETIDA --> CONTESTADO
    ATIVO --> CONTESTADO
    DEVOLVIDO --> CONTESTADO
    CONCLUIDO --> [*]
```

Exemplo com uma diária de R$ 25,00 por 2 dias e caução de R$ 150,00:

| | Valor |
|---|---|
| Diárias (2 × R$ 25,00) | R$ 50,00 |
| Taxa de serviço do locatário (10%) | R$ 5,00 |
| Caução | R$ 150,00 |
| **Autorizado no cartão ao alugar** | **R$ 205,00** |
| **Cobrado ao concluir** | **R$ 55,00** (o restante é liberado) |
| Taxa de sucesso retida do locador (15%, com Stripe Connect) | R$ 7,50 |

## Arquitetura

```mermaid
flowchart LR
    subgraph App["App (Expo / React Native)"]
        UI[Telas] --> RQ[React Query + Zustand]
        UI --> PS[PaymentSheet Stripe]
        UI --> WSC[WebSocket do chat]
    end

    subgraph Backend["Backend (Django 6 + DRF, ASGI)"]
        API["/api/v1/ (REST + JWT)"]
        CH["Channels /ws/chat/"]
        CEL[Celery worker + beat]
    end

    RQ -- HTTPS / JWT --> API
    WSC -- WS / JWT --> CH
    PS -- cartão --> STRIPE[(Stripe)]
    API -- PaymentIntent manual --> STRIPE
    STRIPE -- webhook --> API
    API --> PG[(PostgreSQL + PostGIS)]
    CH --> REDIS[(Redis)]
    CEL --> REDIS
    CEL --> PG
```

## Decisões técnicas

- **Um PaymentIntent, captura parcial.** Autoriza diárias + taxa + caução de uma vez; na conclusão
  captura só diárias + taxa, e o Stripe libera o resto. Não existe "capturar e depois cancelar"
  (era o bug da versão anterior: concluir dava erro depois de já ter cobrado o cliente).
- **Criação atômica.** Locação e PaymentIntent nascem na mesma transação: se o Stripe falha,
  a API devolve 502 e não sobra locação pela metade.
- **Confirmação idempotente.** O webhook `amount_capturable_updated` e o endpoint
  `confirmar-pagamento` (que consulta o Stripe) fazem a mesma transição; a demo funciona sem o Stripe CLI.
- **Valores numa fonte só.** `LocacaoService` calcula diárias e taxas (lidas do settings), grava na
  locação, e o pagamento usa esses valores. Não há uma segunda conta paralela.
- **Mesmas migrações para SQLite e PostGIS.** O `PointField` de `apps/core/geo_compat.py` se
  descreve igual nos dois modos; a CI confere com `makemigrations --check` contra um PostGIS real.
- **Permissões por dono.** Editar ou apagar item de outra pessoa devolve 404 (não revela que existe);
  avaliação só do locatário e só de locação concluída; chat só para os dois participantes.
- **Produção falha cedo.** Sem `CHAT_ENCRYPTION_KEY` ou chaves do Stripe, o `prod.py` não sobe;
  o webhook é recusado se o segredo de assinatura estiver vazio.

## Como rodar

### Backend com Docker (recomendado)

```bash
cp .env.example .env        # coloque as chaves de TESTE do Stripe (sk_test_..., pk_test_...)
docker compose up --build   # PostGIS + Redis + API (ASGI) + Celery em http://localhost:8000
docker compose exec api python manage.py createsuperuser
docker compose exec api python manage.py seed_fake_data   # opcional: usuários e itens de exemplo
```

### Backend sem Docker (SQLite)

```bash
cd backend
python -m venv venv && venv/Scripts/activate        # Linux/Mac: source venv/bin/activate
pip install -r requirements/dev.txt
cp .env.example .env                                 # precisa de DJANGO_SECRET_KEY
python manage.py migrate && python manage.py seed_selos
python manage.py runserver 0.0.0.0:8000
```

### App (Expo Go)

```bash
cd mobile
cp .env.example .env    # EXPO_PUBLIC_API_URL=http://SEU_IP_NA_REDE:8000 e a pk_test do Stripe
npm install
npx expo start          # leia o QR code com o Expo Go
```

No celular físico, a API precisa estar acessível pelo IP do computador na rede (não `localhost`).
No emulador Android, use `http://10.0.2.2:8000`.

Para pagar, use o cartão de teste `4242 4242 4242 4242`, qualquer data futura e qualquer CVC.

### Variáveis de ambiente

| Variável | Onde | Para quê |
|---|---|---|
| `DJANGO_SECRET_KEY` | backend | Assinatura de sessões e JWT (obrigatória) |
| `STRIPE_SECRET_KEY` / `STRIPE_PUBLISHABLE_KEY` | backend | Chaves de **teste** do Stripe |
| `STRIPE_WEBHOOK_SECRET` | backend | Verificação da assinatura do webhook (opcional em dev) |
| `CHAT_ENCRYPTION_KEY` | backend | Chave Fernet das mensagens (obrigatória em produção) |
| `USE_SQLITE` | backend | `True` no dev local; `False` usa PostGIS |
| `EXPO_PUBLIC_API_URL` | app | Endereço do backend |
| `EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY` | app | Chave publicável do Stripe (`pk_test_...`) |

## API

Base: `/api/v1/`. Autenticação: `Authorization: Bearer <access>`.

| Recurso | Endpoints |
|---|---|
| Autenticação | `POST auth/token/` · `POST auth/token/refresh/` |
| Usuários | `POST users/registro/` · `GET/PATCH users/perfil/` · `users/enderecos/` · `users/documentos-kyc/` |
| Catálogo | `GET catalog/categorias/` · `catalog/itens/` (`?meus=true`) · `GET catalog/itens/proximos/?lat&lng&raio_km` · `POST catalog/fotos/` · `catalog/avaliacoes/` |
| Locações | `rentals/locacoes/` · `POST …/{id}/confirmar-pagamento/` · `…/confirmar-entrega/` · `…/confirmar-devolucao/` · `…/concluir/` · `…/cancelar/` · `…/contestar/` |
| Pagamentos | `payments/onboarding/` (Stripe Connect) · `GET payments/transacoes/{locacao_id}/` · `POST payments/webhooks/stripe/` |
| Chat | `GET chat/salas/` · `chat/salas/{id}/mensagens/` · `POST …/mensagens/marcar-lidas/` · WebSocket `ws/chat/{locacao_id}/?token=<access>` |
| ESG | `GET esg/dashboard/` · `GET esg/selos/` · `GET esg/historico/` |
| Notificações | `GET notifications/` · `GET notifications/nao-lidas/` · `POST notifications/marcar-todas-lidas/` |

Protocolo do WebSocket: o cliente envia `{"acao": "mensagem" | "digitando" | "marcar_lida", ...}` e o
servidor responde `{"evento": "mensagem" | "digitando" | "lidas_atualizadas" | "erro", ...}`, com a
mensagem no mesmo formato da API REST.

## Estrutura do repositório

```
aloogai-app/
├── backend/                 Django + DRF + Channels
│   ├── apps/
│   │   ├── users/           cadastro, perfil, endereços, KYC
│   │   ├── catalog/         itens, fotos, categorias, avaliações, busca por raio
│   │   ├── rentals/         locações, máquina de estados, cálculo de valores, expiração (Celery)
│   │   ├── payments/        Stripe: pré-autorização, captura, cancelamento, webhook, Connect
│   │   ├── chat/            salas, mensagens cifradas, WebSocket (consumer + middleware JWT)
│   │   ├── esg/             CO₂ evitado, score e selos
│   │   ├── notifications/   notificações no banco
│   │   └── core/            compatibilidade geoespacial e permissões compartilhadas
│   ├── config/              settings (base, dev, prod), ASGI, rotas, Celery
│   ├── requirements/        base, dev e prod com versões fixas
│   └── Dockerfile
├── mobile/                  Expo + React Native + TypeScript
│   └── src/
│       ├── api/             clientes tipados a partir dos serializers do backend
│       ├── screens/         auth, catálogo, mapa, aluguéis, chat, perfil
│       ├── hooks/           localização, tema, WebSocket do chat
│       ├── store/           sessão (Zustand + SecureStore)
│       └── components/      UI, mapa e chat
├── docker-compose.yml       PostGIS + Redis + API + Celery
└── .github/workflows/ci.yml testes, migrações no PostGIS e TypeScript
```

## Testes e CI

```bash
cd backend && python -m pytest      # 110 testes
cd mobile && npx tsc --noEmit       # TypeScript estrito
```

| Área | O que é testado |
|---|---|
| Catálogo | Permissões por dono (IDOR), regra PRO, publicação, busca por raio, avaliações |
| Usuários | Cadastro com e-mail como login, e-mail e CPF únicos, perfil sem troca de e-mail/tipo |
| Locações | Transições da máquina de estados, cálculo de diárias e taxas, disponibilidade |
| Pagamentos | Pré-autorização, falha do Stripe sem locação órfã, confirmação, conclusão e cancelamento (Stripe mockado) |
| Chat | Acesso às salas e WebSocket real: login por JWT, entrega da mensagem, "digitando" |
| ESG | Fórmula de CO₂, score e selos |

A CI (GitHub Actions) roda a cada push: testes do backend, `makemigrations --check` e `migrate`
contra um **PostGIS de verdade**, e o TypeScript do app.

## Limitações e próximos passos

- **Contestação sem mediação:** a locação contestada não tem fluxo de resolução nem captura da caução.
- **KYC manual:** documentos são enviados, mas a aprovação é pelo admin e não bloqueia ações.
- **Notificações push:** ficam no banco; ainda não há envio por FCM.
- **Checkout com datas digitadas** (AAAA-MM-DD), sem calendário.
- **App sem testes automatizados nem lint:** a garantia hoje é o TypeScript estrito e o build.
- **Busca geoespacial real** só é exercitada no PostGIS; os testes rodam no SQLite.

## Stack

**Backend:** Python 3.12 · Django 6 · Django REST Framework · SimpleJWT · Django Channels · Celery ·
PostgreSQL/PostGIS · Redis · Stripe · django-fsm · pytest

**App:** React Native (Expo SDK 54) · TypeScript · React Navigation · TanStack Query · Zustand ·
react-native-maps · @stripe/stripe-react-native

**Infra:** Docker Compose · GitHub Actions
