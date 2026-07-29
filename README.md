# SGF – Sistema de Gestão de Funcionários

Projeto de treinamento em Laravel para desenvolvimento em equipe (5 estagiários).
Objetivo: praticar arquitetura em camadas, SOLID, autorização, regras de negócio e trabalho colaborativo com Git.

---

## 1. Stack

- PHP 8.2+ / Laravel 11
- MySQL 8
- Blade + Livewire (ou Inertia, se o time preferir SPA)
- Docker + Docker Compose + Nginx

---

## 2. Visão geral do domínio

Sistema interno para gestão de funcionários de uma empresa, contemplando:

1. Cadastro de funcionários (com soft delete)
2. Cargos com hierarquia (nível hierárquico)
3. Setores/departamentos
4. Solicitação de transferência de setor (workflow de aprovação)
5. Gestão salarial (histórico de reajustes/aumentos)
6. Histórico de promoções (mudança de cargo)
7. Autenticação com dois perfis: **super admin** (geral) e **admin de setor** (aprova solicitações do próprio setor)
8. Dashboard com indicadores básicos
9. Auditoria simples (log de ações relevantes)
10. Notificações (in-app ou e-mail) para aprovações/reprovações e criação de conta do admin de setor

> **Observação:** ao criar um setor/departamento, o sistema cria automaticamente um usuário **admin daquele setor**, responsável por aprovar/reprovar promoções, aumentos e transferências relacionados aos funcionários do seu setor. Existe também um **super admin**, que enxerga e aprova tudo, independente de setor.

---

## 3. Arquitetura em camadas

Fluxo de uma requisição, do mais externo ao mais interno:

```
Rota (routes/web.php | api.php)
   -> Middleware (auth, verificação de role: super_admin | sector_admin)
      -> Controller (fino, sem regra de negócio)
         -> Form Request (validação de entrada)
            -> Service (regra de negócio, transações)
               -> Model / Eloquent (persistência, relacionamentos, scopes)
                  -> MySQL
         <- Resource / View (formatação da resposta)
```

Regras:

- **Controller**: só orquestra. Chama Form Request, chama Service, retorna view/response.
- **Form Request**: valida os dados de entrada (`rules()`).
- **Service**: contém a regra de negócio (ex: criar setor + admin, aprovar transferência, aplicar aumento). Sempre que houver mais de uma escrita no banco relacionada, usar `DB::transaction()`.
- **Policy**: decide **quem pode aprovar o quê** (ex: `sector_admin` só aprova solicitações do próprio setor; `super_admin` aprova qualquer uma).
- **Model**: relacionamentos, scopes (`ativos()`, `porSetor()`), casts, soft delete.
- **Enum**: status de solicitações, papéis de usuário, tipos de movimentação (evitar strings soltas / números mágicos).

Estrutura de pastas sugerida:

```
app/
  Enums/
    RequestStatus.php
    UserRole.php
  Http/
    Controllers/
    Requests/
    Middleware/
  Models/
  Policies/
  Services/
  Notifications/
database/
  migrations/
  seeders/
  factories/
```

---

## 4. Modelagem de dados

### 4.1 `users`
| Campo | Tipo |
|---|---|
| id | bigint |
| name | string |
| email | string, unique |
| password | string |
| role | enum: `super_admin`, `sector_admin` |
| sector_id | FK -> sectors, nullable (obrigatório quando `role = sector_admin`; nulo para `super_admin`) |
| timestamps | |

- `super_admin`: cadastrado manualmente (seeder), enxerga e aprova tudo.
- `sector_admin`: **criado automaticamente** quando um setor é cadastrado (ver regra de negócio 8). Só aprova/reprova solicitações de funcionários do seu próprio `sector_id`.

### 4.2 `sectors` (setores/departamentos)
| Campo | Tipo |
|---|---|
| id | bigint |
| name | string |
| description | string nullable |
| timestamps | |

- Relacionamento: `Sector` tem um `admin` (`hasOne(User::class)`, onde `users.sector_id = sectors.id` e `role = sector_admin`).

### 4.3 `positions` (cargos)
| Campo | Tipo |
|---|---|
| id | bigint |
| name | string |
| hierarchy_level | integer (quanto maior, mais alto o cargo) |
| base_salary | decimal(10,2) nullable |
| timestamps | |

### 4.4 `employees` (funcionários)
| Campo | Tipo |
|---|---|
| id | bigint |
| user_id | FK -> users, nullable |
| name | string |
| document (CPF) | string, unique |
| position_id | FK -> positions |
| sector_id | FK -> sectors |
| manager_id | FK -> employees, nullable (self-relationship) |
| salary | decimal(10,2) |
| hired_at | date |
| status | enum/string (ativo, afastado, desligado) |
| deleted_at | **soft delete** |
| timestamps | |

### 4.5 `sector_transfer_requests`
| Campo | Tipo |
|---|---|
| id | bigint |
| employee_id | FK -> employees |
| current_sector_id | FK -> sectors |
| requested_sector_id | FK -> sectors |
| requested_by | FK -> users |
| approved_by | FK -> users, nullable |
| status | enum: pending, approved, rejected |
| reason | text nullable |
| decided_at | datetime nullable |
| timestamps | |

### 4.6 `salary_histories`
| Campo | Tipo |
|---|---|
| id | bigint |
| employee_id | FK -> employees |
| previous_salary | decimal(10,2) |
| new_salary | decimal(10,2) |
| reason | string nullable |
| approved_by | FK -> users |
| effective_date | date |
| timestamps | |

### 4.7 `position_histories` (promoções)
| Campo | Tipo |
|---|---|
| id | bigint |
| employee_id | FK -> employees |
| previous_position_id | FK -> positions |
| new_position_id | FK -> positions |
| approved_by | FK -> users |
| effective_date | date |
| timestamps | |

**Relacionamentos-chave:**
- `Employee` pertence a `Position`, `Sector` e opcionalmente a um `manager` (outro `Employee`).
- `Employee` tem muitos `SalaryHistory`, `PositionHistory`, `SectorTransferRequest`.
- `Position` tem muitos `Employee`.

---

## 5. Regras de negócio

1. **Soft delete**: ao "excluir" um funcionário, ele não some do banco (`deleted_at` preenchido). Use `SoftDeletes` no model. Dados de histórico (salário, cargo, transferências) devem ser preservados mesmo após o soft delete.
2. **Hierarquia por cargo**: cada `Position` tem `hierarchy_level`, usado para representar o organograma da empresa (quem está acima de quem) e para exibir relatórios/dashboard. Ela é informativa/organizacional; **quem aprova é definido pelo setor** (ver regras 3, 4 e 5), não pelo cargo.
3. **Solicitação de transferência de setor**:
   - A solicitação é registrada com status `pending`.
   - Deve ser aprovada pelo **admin do setor de destino** (o setor que vai receber o funcionário) ou pelo `super_admin`.
   - Ao aprovar, atualizar `employees.sector_id` dentro de uma transação e registrar `decided_at`.
4. **Gestão de salário (aumento)**:
   - Toda alteração de salário passa por `SalaryHistory` (nunca alterar `employees.salary` direto sem registrar histórico).
   - Aprovação feita pelo **admin do setor atual do funcionário** ou pelo `super_admin`.
5. **Promoção de cargo**: mesma lógica do salário (aprovação pelo admin do setor atual do funcionário ou `super_admin`), gravando em `PositionHistory`.
6. **Validação de entrada**: nunca confiar em `employee_id`/`sector_id`/valores sensíveis vindos do frontend sem revalidar no backend (Form Request + Service + Policy).
7. **Auditoria mínima**: toda aprovação/rejeição grava `approved_by` (usuário logado) e `decided_at`/`effective_date`.
8. **Criação automática do admin de setor**: ao criar um `Sector`, o `SectorService` deve, na mesma transação:
   - Criar o registro em `sectors`;
   - Criar um `User` com `role = sector_admin` e `sector_id` apontando para o setor recém-criado;
   - Gerar uma senha temporária (ou link de definição de senha) e disparar uma `Notification` (e-mail) com as credenciais/instruções de primeiro acesso.
   - Se qualquer etapa falhar, nada deve ser persistido (rollback).

---

## 6. Roadmap sugerido (sprints)

| Sprint | Entrega |
|---|---|
| 1 | Setup do projeto, Docker, autenticação (super admin + admin de setor), migrations base (users, positions, sectors, employees) |
| 2 | CRUD de Cargos e Setores (com criação automática do admin de setor) + CRUD de Funcionários (com soft delete) |
| 3 | Hierarquia (manager_id), organograma e Policies (super_admin / sector_admin) |
| 4 | Solicitação de transferência de setor (workflow com aprovação do admin do setor de destino) |
| 5 | Gestão salarial (histórico de aumentos) + histórico de promoções (aprovação pelo admin do setor atual) |
| 6 | Dashboard, relatórios simples e notificações (incluindo e-mail de criação de admin de setor) |

---

## 7. Boas práticas obrigatórias

- Form Requests para toda validação de entrada.
- Policies para toda autorização de aprovação (`sector_admin` só mexe no próprio setor; nunca `if ($user->role == 'admin')` espalhado pelos controllers).
- Enums (`RequestStatus::Pending`, `UserRole::SectorAdmin`, etc.) em vez de strings soltas.
- `DB::transaction()` em qualquer fluxo que grave em mais de uma tabela (ex: criar setor + admin; aprovar transferência).
- `with()` para evitar N+1 (ex: `Employee::with('position', 'sector')`).
- Seeders com dados fake (via Factories) para popular o ambiente de dev, incluindo um `super_admin` padrão.

---

## 8. Comandos úteis

```bash
docker compose up -d --build
docker compose exec app php artisan migrate --seed
docker compose exec app php artisan optimize:clear
```

---

## 9. Definition of Done (por funcionalidade)

- [ ] Migration criada e revisada
- [ ] Model com relacionamentos e (quando aplicável) `SoftDeletes`
- [ ] Form Request validando entrada
- [ ] Policy cobrindo autorização (super_admin / sector_admin)
- [ ] Service com a regra de negócio (transação quando necessário)
- [ ] Testado manualmente conforme o fluxo descrito neste README