# React Tutorial 2026

### Aprenda React. Construa projetos reais. Torne-se um desenvolvedor melhor.

Um projeto de aprendizado open source criado para ajudar desenvolvedores a compreender o React, fortalecer suas habilidades em frontend e construir aplicações práticas por meio de explicações claras e exemplos.

O **React Tutorial 2026** tem como objetivo evoluir para uma plataforma de aprendizado colaborativa, abrangendo desde os fundamentos do React até conceitos avançados de engenharia frontend.

[![GitHub stars](https://img.shields.io/github/stars/DaveSimoes/React-Tutorial-2026?style=for-the-badge)](https://github.com/DaveSimoes/React-Tutorial-2026/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/DaveSimoes/React-Tutorial-2026?style=for-the-badge)](https://github.com/DaveSimoes/React-Tutorial-2026/forks)
[![GitHub license](https://img.shields.io/github/license/DaveSimoes/React-Tutorial-2026?style=for-the-badge)](LICENSE)

---

## Sobre o projeto

Aprender React vai muito além de entender componentes e hooks. É aprender a estruturar aplicações, gerenciar estados, trabalhar com dados, testar soluções e resolver problemas encontrados no desenvolvimento frontend do mundo real.

Este projeto reúne explicações práticas e exemplos para tornar essa jornada de aprendizado mais acessível.

Nossa visão de longo prazo é construir a **React Mastery Academy**: um ambiente de aprendizado gratuito e open source onde desenvolvedores possam estudar React, praticar suas habilidades e se preparar para desafios reais de engenharia de software.

## Funcionalidades atuais

Atualmente, o projeto oferece:

- Website estático de documentação.
- Conteúdo de aprendizado React organizado em capítulos.
- Layout responsivo.
- Suporte a temas claro e escuro.
- Navegação entre os tópicos de aprendizado.
- Script de build do site utilizando Node.js.

## Conteúdo disponível

A documentação atual aborda 14 áreas de aprendizado:

| # | Conteúdo |
|---|---|
| 01 | Introdução ao React |
| 02 | JSX e Componentes |
| 03 | Props e State |
| 04 | React Hooks |
| 05 | Formulários e Validação |
| 06 | Roteamento |
| 07 | Busca e Consumo de Dados |
| 08 | Gerenciamento de Estado |
| 09 | Otimização de Performance |
| 10 | Testes |
| 11 | Padrões Avançados |
| 12 | Recursos do React 2026 |
| 13 | Deploy com Netlify |
| 14 | Jornada de Aprendizado e Comunidade |

## Como começar

Você pode executar a documentação localmente seguindo alguns passos simples.

### Pré-requisitos

- [Node.js](https://nodejs.org/) para gerar o build da documentação.
- Python 3 para executar o servidor de visualização local.

### 1. Clone o repositório

```bash
git clone https://github.com/DaveSimoes/React-Tutorial-2026.git

cd React-Tutorial-2026
```

### 2. Gere o build da documentação

```bash
npm run build
```

Esse comando gera o website estático dentro do diretório `dist/`.

### 3. Visualize o projeto localmente

```bash
npm run preview
```

Abra o navegador no endereço:

```text
http://localhost:4173
```

### Comandos adicionais

Para limpar os arquivos gerados:

```bash
npm run clean
```

## Deploy

A documentação pode ser publicada em qualquer serviço de hospedagem de sites estáticos.

Para utilizar o **Netlify**, configure:

| Configuração | Valor |
|---|---|
| Build command | `npm run build` |
| Publish directory | `dist` |

Também é possível realizar o deploy utilizando o Netlify CLI:

```bash
npm install -g netlify-cli

npm run build

netlify deploy --prod --dir=dist
```

## Roadmap do projeto

Estamos trabalhando para oferecer uma experiência de aprendizado cada vez mais completa.

Entre as melhorias planejadas estão:

- Trilhas de aprendizado para níveis iniciante, intermediário e avançado.
- Mais exercícios práticos com soluções comentadas.
- Projetos React inspirados em aplicações reais.
- Conteúdo direcionado ao TypeScript.
- Preparação para entrevistas técnicas de frontend.
- Integração com playground interativo de código.
- Conteúdo em inglês e português brasileiro.
- Testes automatizados e verificações de qualidade.

Essas melhorias fazem parte do planejamento e ainda não estão todas disponíveis na versão atual.

Consulte o [ROADMAP.md](ROADMAP.md) para acompanhar a direção de desenvolvimento.

## Como contribuir

Toda contribuição é bem-vinda!

Você pode ajudar corrigindo um erro de documentação, melhorando uma explicação, adicionando exemplos ou sugerindo novos tópicos de aprendizado.

Antes de enviar um pull request, consulte nosso [Guia de Contribuição](CONTRIBUTING.md).

Você também pode abrir uma issue para sugerir melhorias ou relatar problemas.

## Recursos de aprendizado

Acreditamos que o aprendizado deve ser baseado em fontes confiáveis e atualizadas.

Por isso, a documentação oficial do React é nossa principal referência:

- [Documentação Oficial do React](https://react.dev/)
- [Aprenda React](https://react.dev/learn)
- [Referência da API do React](https://react.dev/reference/react)

## Comunidade e apoio

Se você considera este projeto útil:

- Deixe uma ⭐ no repositório do GitHub.
- Compartilhe com outros desenvolvedores.
- Abra uma issue com sugestões ou correções.
- Contribua com exemplos e melhorias.

Cada contribuição ajuda o projeto a crescer.

## Licença

Este projeto é distribuído sob a [Licença MIT](LICENSE).

Você pode utilizar, modificar e distribuir o projeto de acordo com os termos dessa licença.

---

**Criado para desenvolvedores que desejam ir além de aprender React e começar a construir com ele.**

🌎 **Idiomas:** [English](README.md) | [Português (Brasil)](README.pt-BR.md)
