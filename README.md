# SGF – Sistema de Gestão de Funcionários

Projeto de treinamento em Laravel para desenvolvimento em equipe (5 estagiários).

**Objetivo:** vocês vão projetar e construir o sistema do zero — modelagem de dados, arquitetura, regras de negócio e autorização. Este documento traz o **problema a ser resolvido** (requisitos e regras de negócio), não a solução. As decisões técnicas (tabelas, campos, nomes de classes, estrutura de pastas) são do time.

---

## 1. Contexto

A empresa precisa de um sistema interno para gerenciar seus funcionários, organizados por setores/departamentos e cargos. Hoje existe um **super admin** que enxerga a empresa toda, e cada setor tem um **admin responsável** apenas por aquele setor.

---

## 2. Funcionalidades obrigatórias

O sistema deve permitir:

1. Cadastro e gestão de funcionários, com exclusão que preserve o histórico (o funcionário não pode simplesmente sumir do banco).
2. Cadastro de cargos, com algum critério de hierarquia entre eles (para representar quem está acima de quem na empresa).
3. Cadastro de setores/departamentos.
4. Ao criar um setor, o sistema deve provisionar automaticamente um usuário administrador responsável por aquele setor.
5. Solicitação de transferência de um funcionário entre setores, com um fluxo de aprovação/reprovação.
6. Alteração de salário (aumento), com aprovação e histórico de todas as alterações ao longo do tempo.
7. Alteração de cargo (promoção), com aprovação e histórico.
8. Autenticação com dois perfis: **super admin** e **admin de setor**.
9. Um painel/dashboard com uma visão geral (quantidade de funcionários, solicitações pendentes, etc.).

---

## 3. Regras de negócio (o que o sistema precisa garantir)

1. **Exclusão de funcionário**: precisa ser reversível/rastreável — dados e históricos relacionados a ele não podem ser perdidos.
2. **Hierarquia de cargos**: deve existir algum atributo/critério que permita saber se um cargo está acima de outro (para organograma e relatórios).
3. **Admin de setor**: é criado no momento em que o setor é criado, não manualmente depois. Pensem no que acontece se essa criação falhar no meio do processo.
4. **Quem aprova o quê**:
   - Uma transferência de setor deve ser decidida pelo setor que vai **receber** o funcionário (ou pelo super admin).
   - Um aumento de salário ou uma promoção devem ser decididos por alguém responsável pelo setor **atual** do funcionário (ou pelo super admin).
   - Um admin de setor não pode aprovar/ver o que não é do seu setor.
5. **Histórico**: nada relacionado a salário ou cargo pode ser sobrescrito sem deixar rastro de quem decidiu, quando e por quê.
6. **Confiança zero no frontend**: qualquer dado que defina "de quem é isso" ou "quem pode aprovar isso" precisa ser validado no backend, nunca aceito apenas porque veio na requisição.

> Como resolver cada uma dessas regras (estrutura de tabelas, nomes de classes, camadas envolvidas) é decisão do time.

---

## 4. Expectativas de arquitetura

Não vamos prescrever nomes de pastas ou classes. O que esperamos:

- **Separação de responsabilidades**: a camada que recebe a requisição HTTP não deve conter regra de negócio nem acesso direto ao banco.
- **Validação de entrada isolada** da lógica que decide o que fazer com os dados.
- **Regra de negócio centralizada** em um lugar único e reaproveitável (evitar duplicar a mesma regra em vários pontos do código).
- **Autorização explícita**: deve existir um ponto claro no código onde se decide se aquele usuário pode ou não fazer aquela ação — e esse ponto deve ser fácil de encontrar e testar.
- **Operações que envolvem mais de uma escrita no banco** (ex: criar setor + criar admin; aprovar transferência + mover o funcionário) precisam ser atômicas — se uma parte falhar, nada deve ficar salvo pela metade.
- **Sem strings/números soltos** representando estados (pendente, aprovado, reprovado, papéis de usuário, etc.) — usem algum mecanismo da linguagem que deixe isso explícito e seguro.

Discutam entre vocês qual estrutura de camadas (e onde cada responsabilidade mora) faz mais sentido, documentem a decisão e sejam consistentes com ela no projeto inteiro.

---

## 5. Papéis de usuário (o que cada um pode fazer, não como implementar)

| Papel | Pode fazer |
|---|---|
| **Super admin** | Ver e decidir tudo, em qualquer setor |
| **Admin de setor** | Ver e decidir apenas o que é do seu próprio setor |

Pensem em como impedir que um admin de setor acesse ou aprove algo de outro setor, inclusive se ele tentar manipular a requisição diretamente.

---

## 6. Roadmap sugerido (marcos, não tarefas técnicas)

| Sprint | Marco funcional |
|---|---|
| 1 | Autenticação funcionando com os dois perfis; setores e cargos cadastráveis |
| 2 | Criação automática do admin de setor; funcionários cadastráveis com exclusão reversível |
| 3 | Hierarquia de cargos visível/consultável; controle de acesso por setor funcionando de ponta a ponta |
| 4 | Fluxo completo de solicitação e aprovação de transferência de setor |
| 5 | Fluxo completo de aumento salarial e de promoção, com histórico consultável |
| 6 | Dashboard, notificações e revisão geral do projeto |

---

## 7. Critérios de avaliação

- O sistema resolve corretamente as regras de negócio da seção 3?
- Um admin de setor consegue, de alguma forma, acessar ou aprovar algo de outro setor? (não deveria)
- Existe duplicação evidente da mesma regra em lugares diferentes do código?
- As operações compostas (ex: aprovar → mudar setor) deixam o banco em estado inconsistente se algo falhar no meio?
- O código está organizado de um jeito que outra pessoa do time consegue entender sem explicação verbal?

---

## 8. Comandos úteis

```bash
docker compose up -d --build
docker compose exec app php artisan migrate --seed
docker compose exec app php artisan optimize:clear
```