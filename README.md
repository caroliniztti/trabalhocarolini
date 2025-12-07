# 🏥 SGHSS - Sistema de Gestão Hospitalar e de Serviços de Saúde

## 📋 Sobre o Projeto

O SGHSS é um sistema backend completo desenvolvido para a instituição **VidaPlus**, que administra hospitais, clínicas de bairro, laboratórios e equipes de home care. O sistema centraliza a gestão de pacientes, profissionais de saúde, consultas, prontuários, telemedicina e administração hospitalar.

### 🎯 Objetivos

- **Cadastro e Atendimento de Pacientes**: consultas, exames, prontuários, telemedicina
- **Gestão de Profissionais de Saúde**: médicos, enfermeiros, técnicos, agendas, prescrições
- **Administração Hospitalar**: leitos, relatórios financeiros, suprimentos
- **Telemedicina**: atendimentos e prescrições online
- **Segurança e Compliance**: controle de acesso, LGPD, registros de auditoria

## 🛠️ Tecnologias Utilizadas

### Backend
- **Node.js** - Runtime JavaScript
- **TypeScript** - Superset tipado do JavaScript
- **Express.js** - Framework web minimalista
- **Prisma ORM** - ORM moderno para PostgreSQL
- **PostgreSQL** - Banco de dados relacional

### Segurança
- **JWT (jsonwebtoken)** - Autenticação baseada em tokens
- **bcryptjs** - Criptografia de senhas
- **Helmet** - Proteção de headers HTTP
- **express-rate-limit** - Proteção contra força bruta
- **CORS** - Controle de acesso entre origens

### Validação e Logs
- **Zod** - Validação de schemas
- **Winston** - Sistema de logs
- **Morgan** - Logger HTTP


##  Como Executar o Projeto

### Pré-requisitos

- Node.js >= 18.x
- PostgreSQL >= 14.x
- npm ou yarn

### Instalação

1. **Clone o repositório** (ou extraia o ZIP)
```bash
cd proBACK
```

2. **Instale as dependências**
```bash
npm install
```

3. **Configure as variáveis de ambiente**
```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Edite o arquivo .env com suas configurações
# Importante: Configure o DATABASE_URL com suas credenciais PostgreSQL
```

Exemplo de `.env`:
```env
NODE_ENV=development
PORT=3000
DATABASE_URL="postgresql://seu_usuario:sua_senha@localhost:5432/sghss_db?schema=public"
JWT_SECRET=seu_secret_super_seguro_aqui_mude_em_producao
JWT_EXPIRES_IN=24h
ENCRYPTION_KEY=chave_de_32_caracteres_exatos
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
CORS_ORIGIN=http://localhost:3001
AUDIT_LOG_ENABLED=true
```

4. **Gere o Prisma Client**
```bash
npm run prisma:generate
```

5. **Execute as migrations do banco de dados**
```bash
npm run prisma:migrate
```

6. **Inicie o servidor em modo desenvolvimento**
```bash
npm run dev
```

O servidor estará rodando em `http://localhost:3000`

### Scripts Disponíveis

```bash
npm run dev          # Inicia em modo desenvolvimento
npm run build        # Compila o TypeScript
npm start            # Inicia em modo produção
npm run prisma:generate  # Gera o Prisma Client
npm run prisma:migrate   # Executa migrations
npm run prisma:studio    # Abre interface visual do banco
```

## 📚 Documentação da API

### Base URL
```
http://localhost:3000/api
```

### Endpoints Principais

#### 🔐 Autenticação

**POST /api/auth/signup**
- Descrição: Registra um novo usuário
- Acesso: Público
- Body:
```json
{
  "email": "usuario@example.com",
  "senha": "senha123456",
  "role": "PACIENTE"
}
```
- Roles disponíveis: `PACIENTE`, `MEDICO`, `ENFERMEIRO`, `TECNICO`, `ADMINISTRADOR`, `ATENDENTE`

**POST /api/auth/login**
- Descrição: Autentica um usuário
- Acesso: Público
- Body:
```json
{
  "email": "usuario@example.com",
  "senha": "senha123456"
}
```
- Resposta:
```json
{
  "message": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "usuario@example.com",
    "role": "PACIENTE"
  }
}
```

**GET /api/auth/me**
- Descrição: Retorna dados do usuário autenticado
- Acesso: Privado (requer token)
- Headers: `Authorization: Bearer {token}`

#### 👥 Pacientes

**GET /api/pacientes**
- Descrição: Lista todos os pacientes (com paginação)
- Acesso: Privado (MEDICO, ENFERMEIRO, ADMINISTRADOR, ATENDENTE)
- Query Params: `?page=1&limit=10`
- Headers: `Authorization: Bearer {token}`

**GET /api/pacientes/:id**
- Descrição: Busca um paciente específico
- Acesso: Privado
- Headers: `Authorization: Bearer {token}`

**POST /api/pacientes**
- Descrição: Cadastra um novo paciente
- Acesso: Privado (ADMINISTRADOR, ATENDENTE)
- Headers: `Authorization: Bearer {token}`
- Body:
```json
{
  "nome": "João Silva",
  "cpf": "12345678900",
  "rg": "123456789",
  "dataNascimento": "1990-01-15T00:00:00.000Z",
  "genero": "M",
  "telefone": "1140001234",
  "celular": "11987654321",
  "email": "joao.silva@email.com",
  "endereco": "Rua das Flores, 123",
  "cidade": "São Paulo",
  "estado": "SP",
  "cep": "01234567",
  "contatoEmergencia": "Maria Silva",
  "telefoneEmergencia": "11987651234",
  "convenio": "Unimed",
  "numeroCarteirinha": "123456789012"
}
```

**PUT /api/pacientes/:id**
- Descrição: Atualiza dados de um paciente
- Acesso: Privado (ADMINISTRADOR, ATENDENTE, PACIENTE)
- Headers: `Authorization: Bearer {token}`

**DELETE /api/pacientes/:id**
- Descrição: Desativa um paciente (soft delete - LGPD)
- Acesso: Privado (ADMINISTRADOR)
- Headers: `Authorization: Bearer {token}`

#### 📅 Consultas

**GET /api/consultas**
- Descrição: Lista todas as consultas
- Acesso: Privado (MEDICO, ENFERMEIRO, ADMINISTRADOR, ATENDENTE)
- Query Params: `?page=1&limit=10`
- Headers: `Authorization: Bearer {token}`

**GET /api/consultas/:id**
- Descrição: Busca uma consulta específica
- Acesso: Privado
- Headers: `Authorization: Bearer {token}`

**POST /api/consultas**
- Descrição: Agenda uma nova consulta
- Acesso: Privado (ADMINISTRADOR, ATENDENTE, PACIENTE)
- Headers: `Authorization: Bearer {token}`
- Body:
```json
{
  "pacienteId": "uuid-do-paciente",
  "profissionalId": "uuid-do-profissional",
  "dataHora": "2024-12-20T14:30:00.000Z",
  "tipo": "PRESENCIAL",
  "motivoConsulta": "Consulta de rotina",
  "observacoes": "Paciente relatou dor nas costas"
}
```
- Tipos disponíveis: `PRESENCIAL`, `TELEMEDICINA`

**PUT /api/consultas/:id**
- Descrição: Atualiza uma consulta
- Acesso: Privado (MEDICO, ADMINISTRADOR, ATENDENTE)
- Headers: `Authorization: Bearer {token}`
- Body:
```json
{
  "status": "CONFIRMADA",
  "observacoes": "Paciente confirmou presença"
}
```
- Status disponíveis: `AGENDADA`, `CONFIRMADA`, `EM_ATENDIMENTO`, `CONCLUIDA`, `CANCELADA`, `FALTOU`

**DELETE /api/consultas/:id**
- Descrição: Cancela uma consulta
- Acesso: Privado
- Headers: `Authorization: Bearer {token}`

#### ❤️ Health Check

**GET /api/health**
- Descrição: Verifica se a API está funcionando
- Acesso: Público
- Resposta:
```json
{
  "status": "OK",
  "message": "SGHSS API está funcionando",
  "timestamp": "2024-11-11T10:30:00.000Z"
}
```

## 🔒 Segurança e Compliance (LGPD)

### Medidas de Segurança Implementadas

1. **Autenticação JWT**: Tokens seguros com expiração configurável
2. **Criptografia de Senhas**: bcrypt com salt rounds = 10
3. **Rate Limiting**: Proteção contra ataques de força bruta (100 req/15min)
4. **Helmet**: Proteção de headers HTTP
5. **CORS**: Controle de origens permitidas
6. **Validação de Dados**: Zod para validação rigorosa de inputs
7. **Logs de Auditoria**: Registro de todas as operações críticas
8. **Soft Delete**: Desativação ao invés de exclusão física (LGPD)
9. **Mascaramento de Dados Sensíveis**: CPF e emails em logs
10. **RBAC**: Controle de acesso baseado em roles

### Auditoria (LGPD)

Todas as operações críticas (criar, atualizar, deletar) são registradas na tabela `audit_logs`:
- Usuário que executou a ação
- Tipo de ação (CRIAR, ATUALIZAR, DELETAR)
- Entidade afetada
- Dados antes e depois
- IP e User-Agent
- Timestamp

## 🗄️ Modelo de Dados

### Principais Entidades

- **User**: Usuários do sistema (login)
- **Paciente**: Dados dos pacientes
- **ProfissionalSaude**: Médicos, enfermeiros, técnicos
- **Consulta**: Agendamentos e atendimentos
- **Prontuario**: Registros médicos
- **Prescricao**: Receitas digitais
- **Exame**: Solicitações e resultados
- **Internacao**: Controle de internações
- **Leito**: Gestão de leitos hospitalares
- **AgendaProfissional**: Disponibilidade dos profissionais
- **AuditLog**: Logs de auditoria (LGPD)

### Diagrama de Classes (Simplificado)

```
User (1) ----< (1) Paciente
User (1) ----< (1) ProfissionalSaude
Paciente (1) ----< (N) Consulta
ProfissionalSaude (1) ----< (N) Consulta
Consulta (1) ----< (1) Prontuario
Paciente (1) ----< (N) Exame
Paciente (1) ----< (N) Internacao
Leito (1) ----< (N) Internacao
```

## 🧪 Testando a API

### Usando cURL

```bash
# 1. Criar usuário
curl -X POST http://localhost:3000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "teste@vidaplus.com",
    "senha": "senha12345",
    "role": "ADMINISTRADOR"
  }'

# 2. Fazer login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "teste@vidaplus.com",
    "senha": "senha12345"
  }'

# 3. Listar pacientes (use o token recebido)
curl -X GET http://localhost:3000/api/pacientes \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

### Usando Postman

Importe a collection localizada em `/postman/SGHSS_Collection.json`

## 📊 Requisitos Atendidos

### Funcionais ✅
- ✅ Cadastro de pacientes com dados completos
- ✅ Sistema de autenticação e autorização (JWT + RBAC)
- ✅ Agendamento de consultas (presenciais e telemedicina)
- ✅ Gestão de prontuários
- ✅ Prescrições digitais
- ✅ Controle de exames
- ✅ Gestão de internações e leitos
- ✅ Agendas de profissionais

### Não Funcionais ✅
- ✅ **Segurança**: Criptografia, JWT, Rate Limiting, Helmet
- ✅ **LGPD**: Auditoria, soft delete, mascaramento de dados
- ✅ **Escalabilidade**: Arquitetura modular, paginação
- ✅ **Desempenho**: Queries otimizadas, índices no banco
- ✅ **Disponibilidade**: Logs robustos, tratamento de erros
- ✅ **Manutenibilidade**: TypeScript, código limpo, documentação

## 👨‍💻 Desenvolvimento

### Padrões e Boas Práticas

- **Arquitetura MVC**: Separação clara de responsabilidades
- **Clean Code**: Código legível e bem documentado
- **TypeScript**: Tipagem forte para prevenir erros
- **Async/Await**: Código assíncrono limpo
- **Error Handling**: Tratamento centralizado de erros
- **Validação**: Schemas Zod para todas as entradas
- **Logging**: Winston para logs estruturados

### Estrutura de uma Rota Completa

```
Request → Middleware Auth → Middleware Audit → Controller → Prisma → Database
                                                     ↓
Response ← Error Handler ← Service Logic ← Validation
```
