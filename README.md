<div align="center">

<img src="assets/header.png" width="100%" alt="AI Engineering, João Vitor Carvalho de Sousa" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1200&color=D3AA62&center=true&vCenter=true&width=560&lines=Agentes+de+IA%2C+Python+e+Java;Requisitos%2C+regras+de+neg%C3%B3cio+e+IA+no+processo;Aprendendo+na+pr%C3%A1tica" alt="Agentes de IA, Python e Java" />

[![Site](https://img.shields.io/badge/jcarvasousa.dev-d3aa62?style=for-the-badge&logo=vercel&logoColor=black)](https://jcarvasousa.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=d3aa62)](https://www.linkedin.com/in/jo%C3%A3o-vitor-carvalho-de-sousa-1b24223b0)
[![E-mail](https://img.shields.io/badge/E--mail-000000?style=for-the-badge&logo=gmail&logoColor=d3aa62)](mailto:jvc.carvalho14@gmail.com)

</div>

## Sobre

Sou estudante de Análise e Desenvolvimento de Sistemas na FIAP e venho de uma formação técnica em Eletroeletrônica, onde aprendi a ler esquemas, montar e testar, com contexto industrial.

Aprendo na prática: levanto requisitos e regras de negócio com quem usa o sistema, transformo em funcionalidades e desenvolvo com apoio de IA (Claude e Claude Code), revisando cada alteração antes de aceitar.

## Formação

| | |
|---|---|
| **Análise e Desenvolvimento de Sistemas** | FIAP · Graduação tecnológica, EAD · cursando |
| **Técnico em Eletroeletrônica** | COTUCA · UNICAMP · 2023 – 2025 |

## Stack

<div align="center">

<img src="https://img.shields.io/badge/Java-000000?style=for-the-badge&logo=openjdk&logoColor=ED8B00" alt="Java" /> <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=3776AB" alt="Python" /> <img src="https://img.shields.io/badge/SQL-000000?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPGVsbGlwc2UgY3g9IjEyIiBjeT0iNSIgcng9IjgiIHJ5PSIzIiBmaWxsPSJub25lIiBzdHJva2U9IiNkM2FhNjIiIHN0cm9rZS13aWR0aD0iMiIvPjxwYXRoIGQ9Ik00IDV2MTRjMCAxLjcgMy42IDMgOCAzczgtMS4zIDgtM1Y1TTQgMTJjMCAxLjcgMy42IDMgOCAzczgtMS4zIDgtMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZDNhYTYyIiBzdHJva2Utd2lkdGg9IjIiLz48L3N2Zz4%3D" alt="SQL" /> <img src="https://img.shields.io/badge/PostgreSQL-000000?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Git-000000?style=for-the-badge&logo=git&logoColor=F05032" alt="Git" /> <img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub" />

</div>

## Projetos

### Agenda com Agente

Organizador pessoal (PWA para celular) com um agente de IA que avisa sem ser chamado. Você agenda por texto, voz ou Telegram, e o agente também sugere compromissos que encontra no seu e-mail. Ele só age com a sua aprovação.

- Agenda por conversa (app e Telegram), com chamada de ferramentas (*tool calling*)
- Avisos às 06:00 (dia), 06:30 (manhã), 13:00 (tarde) e 18:00 (noite), e lembrete 1h30 antes de compromissos com horário
- Lê o Gmail em modo somente leitura e propõe só o que exige comparecer ou entregar; o e-mail é tratado como dado não confiável
- O código decide e o modelo sugere: valida datas, recusa passado e não cria evento em conflito sem confirmação
- Troca para um modelo reserva quando o principal falha; 66 testes automatizados

**Stack:** Python, FastAPI, SQLAlchemy, PostgreSQL, APScheduler, Gemini, Telegram Bot API e IMAP, rodando 24 h no Railway.

[![Portfólio](https://img.shields.io/badge/Ver%20no%20portf%C3%B3lio-d3aa62?style=for-the-badge&logo=vercel&logoColor=black)](https://jcarvasousa.dev)
[![Código](https://img.shields.io/badge/C%C3%B3digo-GitHub-000000?style=for-the-badge&logo=github&logoColor=d3aa62)](https://github.com/Jcarvasousa/agenda-agente)

### GestãoManutenção

Sistema de registro e gestão de manutenção industrial, com controle de estoque de peças. Nasceu de um problema real: sem rastreabilidade, manutenções e estoque viram compras desnecessárias e máquina parada.

- Registro de manutenções corretivas e preventivas
- Relatórios de custo por máquina e tempo médio de reparo
- Controle orçamentário mensal: planejado vs. realizado
- Entrada por compra e saída por consumo, com trava que bloqueia a Solicitação de Compra quando já há peças suficientes em estoque
- Proteção contra saídas simultâneas, para evitar saldo negativo

**Stack:** Java, Spring Boot, Spring Data JPA, PostgreSQL e Maven, com CI/CD no GitHub Actions, back-end no Railway e front-end no Vercel.

[![Demo](https://img.shields.io/badge/Abrir%20a%20demo-d3aa62?style=for-the-badge&logoColor=black)](https://frontend-gestao-manutencao.vercel.app)
[![Back-end](https://img.shields.io/badge/Back--end-GitHub-000000?style=for-the-badge&logo=github&logoColor=d3aa62)](https://github.com/Jcarvasousa/gestao-manutencao-api)
[![Front-end](https://img.shields.io/badge/Front--end-GitHub-000000?style=for-the-badge&logo=github&logoColor=d3aa62)](https://github.com/Jcarvasousa/frontend-gestao-manutencao)

**Demo:** usuário `demo`, senha `demo123`. Dados fictícios. O primeiro acesso pode levar até 1 min.

## Contato

[jvc.carvalho14@gmail.com](mailto:jvc.carvalho14@gmail.com) · [github.com/Jcarvasousa](https://github.com/Jcarvasousa) · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-vitor-carvalho-de-sousa-1b24223b0)

