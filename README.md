# tc1-repairshop-lambda-auth

Function serverless de autenticação do **TC1 RepairShop**, o sistema da oficina mecânica do Tech
Challenge (FIAP POSTECH SOAT, Fase 3). Recebe o CPF do cliente, valida, consulta o cliente no banco e
devolve um JWT aceito pelas rotas protegidas da API.

> **Esqueleto.** Este README traz o contrato de integração com os outros repositórios. O código, o
> pipeline e as seções marcadas como *a definir* ficam com o responsável pela Lambda.

O projeto está dividido em 4 repositórios:

| Repositório | Conteúdo |
|---|---|
| [TC-1-auto-repair](https://github.com/Gabrielxtw/TC-1-auto-repair) | API .NET, Dockerfile e manifests Kubernetes |
| [tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s) | Rede (VPC) e cluster EKS |
| [tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db) | Banco de dados gerenciado (Amazon RDS for SQL Server) |
| **tc1-repairshop-lambda-auth** (este) | Function serverless de autenticação por CPF |

## O que a function faz

Requisitos do Tech Challenge:

1. Validar o CPF do cliente (formato e dígitos verificadores).
2. Consultar a existência e o status do cliente na base de dados.
3. Gerar e devolver um JWT válido para consumo das APIs protegidas.

## Arquitetura

```mermaid
sequenceDiagram
    participant C as Cliente
    participant G as API Gateway
    participant L as Lambda (este repo)
    participant DB as RDS SQL Server
    participant API as API no EKS
    C->>G: POST /auth {cpf}
    G->>L: invoca
    L->>DB: busca o usuário pelo CPF
    DB-->>L: Id, Role, Status
    L-->>C: 200 {token} (ou 401)
    C->>G: chamada com Authorization: Bearer token
    G->>API: encaminha
    API-->>C: resposta (a API valida o token)
```

## Contrato com a API (JWT)

A API (`Program.cs` e `Auth/TokenService.cs` no repositório da aplicação) só aceita o token se:

| Item | Valor |
|---|---|
| Algoritmo | HS256 |
| Chave | Bytes UTF-8 do **mesmo segredo** da API (`JWT_SECRET`, com 32 caracteres ou mais) |
| `iss` | `TC1.RepairShop` |
| `aud` | `TC1.RepairShop.Clients` |
| `exp` | Obrigatório: a API valida a expiração. Os tokens da API duram 15 minutos. |
| `role` | `Admin`, `Staff` ou `Customer`, pelo **nome** e com essa grafia exata: as policies da API comparam o texto, diferenciando maiúsculas e minúsculas |
| `sub` | `Users.Id` do usuário (GUID), como nos tokens que a API já emite |
| `jti` | GUID aleatório, como nos tokens que a API já emite |

Exemplo de payload:

```json
{
  "sub": "3f1c2a9e-7b4d-4e8a-9c1f-2d6b8e0a5f13",
  "role": "Customer",
  "jti": "a7e2c4d1-0b9f-4c3e-8d2a-6f5b1e9c7a04",
  "iss": "TC1.RepairShop",
  "aud": "TC1.RepairShop.Clients",
  "exp": 1765400000
}
```

> **Atenção:** hoje nenhuma rota da API aceita a role `Customer`. Todos os controllers exigem
> `StaffOnly` ou `AdminOnly`, e a policy `CustomerOnly` existe mas não é usada. As rotas que o cliente
> autenticado por CPF poderá chamar precisam ser definidas com o time da aplicação.

## Contrato com o banco

O banco é o RDS SQL Server do [tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db),
com um banco por ambiente: `TC1RepairShop_homolog` e `TC1RepairShop_prod`. A connection string de
cada ambiente fica no SSM Parameter Store, como SecureString:

```
/tc1-repairshop/homolog/db/connection-string
/tc1-repairshop/prod/db/connection-string
```

Ela está no formato ADO.NET (`Server=<host>,1433;Database=...;User Id=...;Password=...;TrustServerCertificate=True`);
converta para o driver da linguagem escolhida.

Colunas da tabela `Users` que a Lambda usa (definidas pelas migrations da API):

| Coluna | Tipo | Conteúdo |
|---|---|---|
| `Id` | `uniqueidentifier` | Vai na claim `sub` |
| `Document` | `nvarchar(20)` | CPF ou CNPJ **como foi digitado**: com ou sem pontuação (`123.456.789-09` ou `12345678909`) |
| `Role` | `int` | `0` = Admin, `1` = Staff, `2` = Customer |
| `Status` | `int` | `0` = Active, `1` = Inactive, `2` = Deleted |

Cuidados na consulta:

- Compare só os dígitos dos dois lados, por exemplo
  `WHERE REPLACE(REPLACE(Document, '.', ''), '-', '') = @cpf`.
- `Document` não é único: a consulta pode devolver mais de um usuário. Defina a regra (por exemplo,
  recusar quando houver mais de um ativo).
- Emita token só para `Status = 0` (Active), convertendo `Role` para o nome.
- A API hoje valida só o formato do CPF (regex), não os dígitos verificadores; essa validação fica
  na Lambda.

## Rede e permissões (AWS Academy Learner Lab)

- O RDS é privado. A Lambda precisa rodar dentro da VPC do projeto, nas subnets do output
  `public_subnet_ids` do [tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s),
  com o security group do output `db_client_security_group_id` do infra-db. É esse grupo que o banco
  libera na porta 1433.
- Não há NAT Gateway (custo). Dentro da VPC, a Lambda não acessa a internet nem as APIs da AWS (SSM,
  Datadog). Por isso, leia a connection string do SSM **no deploy** e passe como variável de
  ambiente. Os logs continuam indo para o CloudWatch Logs, que não passa pela VPC.
- O lab não deixa criar IAM roles: use a `LabRole` como role de execução. Antes, confirme que ela
  confia em `lambda.amazonaws.com` e que permite criar interfaces de rede na VPC
  (`ec2:CreateNetworkInterface`), necessário para Lambda em VPC.

## Segredos

- `JWT_SECRET`: o **mesmo valor** do secret de mesmo nome no repositório da aplicação. Se trocar em
  um, troque no outro.
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` e `AWS_SESSION_TOKEN`: credenciais da sessão do lab.

## Observabilidade

- Logs em JSON, uma linha por evento, com `correlation_id`: use o `requestId` do API Gateway e
  devolva no header `X-Correlation-Id`, para relacionar a autenticação às chamadas seguintes na API.
- Não registre o CPF completo nem o token.

## A definir pelo responsável

- Linguagem, runtime, estrutura do código e testes.
- Pipeline CI/CD com deploy automático das branches `homolog` e `main`.
- API Gateway: a rota `POST /auth` vai para a Lambda e as demais vão para a API no EKS. O authorizer
  JWT nativo do API Gateway (HTTP API) valida com as chaves públicas (JWKS) do emissor e não serve
  para HS256 com segredo compartilhado. As opções são deixar a validação na própria API, como já
  acontece hoje, ou usar um Lambda authorizer.
- Passos de execução e deploy, e o link da collection (Postman ou Swagger) da rota de autenticação.
