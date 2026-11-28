# SENTINELA HMV — Sistema Hospitalar

Protótipo funcional e editável de um sistema hospitalar desenvolvido para o conceito do **HMV — Hospital Municipal de Valparaíso de Goiás**.

O projeto reúne módulos administrativos e operacionais para organizar o cadastro de pacientes, profissionais, atendimentos, consultas, triagem, exames, cirurgias, doação de sangue e controle de materiais.

> **Aviso:** este é um projeto demonstrativo. Os profissionais, registros, CRM/RQE e dados cadastrados são fictícios. Não utilize em ambiente hospitalar real sem validação técnica, clínica, jurídica, de segurança e de proteção de dados.

## Funcionalidades

### Acesso e usuários
- Login exclusivo para profissionais.
- Perfis de Médico, Atendimento, Triagem, Almoxarifado e Administrador.
- Cadastro, edição, exclusão e reativação de profissionais pelo Admin.
- Permissões diferentes conforme o perfil.
- Senhas armazenadas com hash usando `bcryptjs`.
- Sessões de acesso gerenciadas pelo servidor.

### Pacientes e atendimento
- Cadastro e edição de pacientes por Atendimento e Admin.
- Registro de CPF, gênero, telefone e endereço.
- Busca de endereço pelo CEP usando a API ViaCEP.
- Histórico e listagem de pacientes para profissionais autorizados.
- Registro de atendimentos como **Convênio ou Particular**.
- Para convênios, registro demonstrativo de plano, carteirinha e autorização.
- Para atendimento particular, registro demonstrativo de valor e situação do pagamento.
- Fila de atendimento e chamada de pacientes.

### Áreas assistenciais
- Área de triagem com organização dos pacientes.
- Área médica com agenda, pacientes e registros de atendimento.
- Cadastro de consultas por médico, data e horário.
- Solicitação de exames.
- Solicitação de avaliação cirúrgica.
- Agendamento de doação de sangue.
- Registros de prescrições e informações clínicas demonstrativas.

### Almoxarifado
- Controle de estoque de materiais.
- Registro de entradas e saídas.
- Cadastro de fornecedores, lotes e validade.
- Histórico de movimentações.
- Solicitações de materiais feitas pelos setores.
- Fluxo de análise, aprovação, entrega ou recusa de solicitações.
- Bloqueio de operações que deixariam o estoque negativo.

### Administração e painel de TV
- Painel administrativo com indicadores e registros de auditoria.
- Histórico de ações realizadas no sistema.
- Página `/tv` para exibir chamadas de pacientes.
- Atualização automática do painel de chamadas.
- Tema claro e escuro.
- Interface responsiva com identidade visual baseada nas cores azul, verde, amarelo e branco do HMV.

## Tecnologias

- **JavaScript:** lógica do frontend e backend.
- **HTML5:** estrutura das páginas.
- **CSS3:** identidade visual, responsividade e temas.
- **Node.js:** ambiente de execução do backend.
- **Express 5:** servidor e rotas da aplicação.
- **express-session:** gerenciamento de sessões.
- **bcryptjs:** hash de senhas.
- **JSON:** persistência local dos dados em `data/db.json`.
- **ViaCEP:** consulta de endereço pelo CEP.
- **Node.js Test Runner:** testes automatizados.

## Como executar

Requisitos: Node.js 18 ou superior e npm.

1. Clone o repositório e abra a pasta no VS Code.
2. Abra o terminal na raiz do projeto.
3. Instale as dependências:

```bash
npm install
```

4. Inicie o sistema:

```bash
npm start
```

5. Acesse:

```text
http://localhost:3000
```

Para executar os testes automatizados:

```bash
npm test
```

A página de chamada para TV fica disponível em:

```text
http://localhost:3000/tv
```

## Contas de demonstração

| Perfil | Usuário | Senha |
|---|---|---|
| Médico | `MEDICO` | `123456` |
| Atendimento | `ATENDIMENTO` | `123456` |
| Triagem | `TRIAGEM` | `123456` |
| Almoxarifado | `ALMOXARIFADO` | `123456` |
| Administrador | `ADMIN` | `123456` |

Essas contas são exclusivas para demonstração e desenvolvimento.

## Estrutura principal

```text
Sentinella/
├── data/
│   └── db.json
├── public/
│   ├── assets/
│   ├── app.js
│   ├── index.html
│   ├── style.css
│   ├── tv.html
│   ├── tv.css
│   └── tv.js
├── tests/
├── demo.js
├── server.js
├── package.json
└── README.md
```

- `server.js`: servidor, autenticação, APIs e persistência.
- `public/app.js`: lógica das telas e comunicação com o backend.
- `public/index.html`: interface principal.
- `public/style.css`: estilos e responsividade.
- `public/tv.html`, `tv.css` e `tv.js`: painel de chamadas.
- `data/db.json`: armazenamento local dos dados.
- `tests/`: testes automatizados.

## Segurança e limitações

O sistema possui controles básicos de acesso por perfil, hash de senhas, sessões e registros de auditoria. Mesmo assim, é um protótipo e não está pronto para uso com dados reais de pacientes.

O projeto não realiza diagnóstico, não recomenda medicamentos e não calcula doses clínicas seguras. Qualquer utilização real exige validação profissional, banco de dados adequado, HTTPS, backups, gestão segura de segredos, controles de acesso mais completos e adequação à LGPD.
