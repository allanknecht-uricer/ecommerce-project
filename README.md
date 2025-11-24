# E-commerce - Projeto Final

Sistema de e-commerce completo com frontend e duas APIs independentes (Catálogo e Sacola).

## 🚀 Tecnologias

### Frontend
- HTML5, CSS3, JavaScript (Vanilla)
- LocalStorage para dados locais (CEP, endereço)

### API de Catálogo
- Node.js + Express
- PostgreSQL
- JWT Authentication
- Docker + Docker Compose

### API de Sacola
- Ruby on Rails (API only)
- SQLite
- JWT Authentication
- Docker + Docker Compose

## 📦 Como Rodar

### 1. API de Catálogo
```bash
cd 09-backend-catalogo-bd-allanknecht-uricer
docker-compose up -d
```
- Porta: `5732`
- Health: `http://localhost:5732/health`
- Swagger UI: `http://localhost:5732/api-docs`

### 2. API de Sacola
```bash
cd 11-backend-sacola-rails
docker-compose up -d
docker-compose exec rails-api bundle exec rails server -b 0.0.0.0 -p 3002
```
- Porta: `3002`
- Health: `http://localhost:3002/health`
- Swagger UI: `http://localhost:3002/api-docs`

### 3. Frontend
Abra `10-int-front-back-allanknecht-uricer/index.html` no navegador.

## 🔐 Autenticação

- **Email**: `admin@admin.com`
- **Senha**: `admin123`
- Token JWT válido por 1 hora

## 📡 Endpoints Principais

### API de Catálogo (`http://localhost:5732/api/v1`)
- `GET /produtos` - Listar produtos (público)
- `GET /produtos/:id` - Detalhe do produto (público)
- `POST /auth/login` - Login
- `POST /produtos` - Criar produto (autenticado)
- `PUT /produtos/:id` - Atualizar produto (autenticado)
- `DELETE /produtos/:id` - Excluir produto (autenticado)

### API de Sacola (`http://localhost:3002`)
- `GET /sacola` - Obter sacola (autenticado)
- `POST /sacola/items` - Adicionar item (autenticado)
- `PUT /sacola/items/:productId` - Atualizar quantidade (autenticado)
- `DELETE /sacola/items/:productId` - Remover item (autenticado)
- `POST /sacola/cupom` - Aplicar cupom (autenticado)
- `DELETE /sacola` - Limpar sacola / Finalizar compra (autenticado)

## 📄 Documentação

- **API Catálogo**: Swagger UI em `http://localhost:5732/api-docs` (usa `openapi.json`)
- **API Sacola**: Swagger UI em `http://localhost:3002/api-docs` (usa `openapi.json`)

## 🗄️ Banco de Dados

- **Catálogo**: PostgreSQL (porta 5433)
- **Sacola**: SQLite (arquivo local)

## 📝 Estrutura do Projeto

```
projeto-final-web/
├── 09-backend-catalogo-bd-allanknecht-uricer/  # API Node.js
├── 10-int-front-back-allanknecht-uricer/      # Frontend
└── 11-backend-sacola-rails/                    # API Rails
```

## ✅ Funcionalidades

- ✅ Listagem de produtos com filtros e ordenação
- ✅ Detalhe do produto
- ✅ Adicionar/remover/atualizar itens na sacola
- ✅ Cálculo de frete (subtotal >= 200 ? 0 : 25)
- ✅ Cupons de desconto (URI10, URI20, URI30, URI50)
- ✅ Finalizar compra (limpa sacola na API)
- ✅ Autenticação JWT
- ✅ Persistência em banco de dados

## 🔧 Configuração

### JWT_SECRET
Ambas as APIs usam `JWT_SECRET=abacate` (configurado nos docker-compose).

### CORS
APIs configuradas para aceitar requisições de qualquer origem (desenvolvimento).

## 📚 Exemplos de Requisição

### Login
```bash
curl -X POST http://localhost:5732/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@admin.com","password":"admin123"}'
```

### Adicionar Item à Sacola
```bash
curl -X POST http://localhost:3002/sacola/items \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{"productId":"123","name":"Produto","price":99.90,"qty":2}'
```

## 🐛 Troubleshooting

- **Token inválido**: Faça login novamente para obter novo token
- **APIs não respondem**: Verifique se os containers estão rodando (`docker ps`)
- **Erro de conexão**: Verifique se as portas 5732 e 3002 estão livres

