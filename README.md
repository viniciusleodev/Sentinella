# Sentinela — Sistema Hospitalar HMV

Protótipo de sistema web para apoiar fluxos de atendimento do Hospital Municipal de Valparaíso de Goiás (HMV).

## O que o sistema faz
- Apresenta uma tela de acesso para profissionais.
- Registra pacientes no atendimento.
- Registra informações de triagem, como sintomas, temperatura, alergias e observações.
- Organiza triagens e pacientes aguardando atendimento médico.
- Registra consultas, diagnósticos, medicações e observações.
- Disponibiliza uma lista de medicações cadastradas.
- Exibe páginas específicas para atendimento, triagem, médico e painel de TV.

## Tecnologias identificadas
- HTML, CSS e JavaScript no frontend.
- Node.js e Express no backend.
- Arquivo JSON para persistência local dos dados.
- CORS para comunicação entre frontend e backend.

## Como executar
1. Instale o Node.js.
2. No terminal, entre na pasta do projeto.
3. Execute `npm install`.
4. Execute `node backend/server.js`.
5. Acesse no navegador o endereço local informado pelo servidor (normalmente `http://localhost:3000`).

> Este repositório contém um protótipo. Não utilize dados reais de pacientes nem em atendimento hospitalar real sem validações técnicas, clínicas, jurídicas e de segurança.
