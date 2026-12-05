# Tendas RPG

Site para mestres e jogadores de RPG de mesa simularem um mercado/feira de itens: o mestre monta mercados com tendas e itens, e os jogadores exploram o mapa, consultam catálogos e (em versões futuras) compram itens para a bolsa.

**Status:** em desenvolvimento (planejamento)

---

## Sobre o projeto

Em mesas de RPG, a cena clássica do mercado costuma depender de listas soltas de itens e de improviso do mestre. Este projeto organiza isso: o mestre cria **mercados**, cada mercado tem **tendas** e cada tenda tem **itens**. Os jogadores podem navegar pelo catálogo e perguntar em quais tendas um item está disponível.

---

## Funcionalidades

**MVP**
- [ ] Cadastro e login de usuários (mestre e jogador)
- [ ] Mestre cria, edita e remove mercados
- [ ] Mestre cria, edita e remove tendas dentro de um mercado
- [ ] Mestre cria itens e os coloca nas tendas
- [ ] Jogador navega pelos mercados e vê o catálogo de cada tenda
- [ ] Jogador busca um item e vê em quais tendas do mercado ele está

**Versão 2**
- [ ] Bolsa (inventário) do jogador
- [ ] Sistema de compra de itens

**Versão 3**
- [ ] Mapa visual: tendas como quadrados coloridos, montado pelo mestre
- [ ] Câmera livre (mover e dar zoom) para mestre e jogadores

---

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Front-end | React, TypeScript, Vite |
| Mapa | react-konva (Canvas) |
| Back-end | Node.js, TypeScript, Fastify |
| Banco de dados | PostgreSQL, Prisma |
| Deploy | *(a definir)* |

---

## Como rodar localmente

### Pré-requisitos

> Liste o que precisa estar instalado, com a versão (ex.: Node 20+, PostgreSQL 16+, Git).

- Node.js *(versão)*
- PostgreSQL *(versão)*
- Git

### Instalação

> Passos do clone até a primeira execução. Um comando por linha.

```bash
git clone <url-do-repositorio>
cd <nome-da-pasta>

# back-end
cd backend
npm install

# front-end
cd ../frontend
npm install
```

### Variáveis de ambiente

> Liste cada variável do `.env` com uma explicação curta. **Nunca coloque valores reais/segredos aqui**: mantenha um arquivo `.env.example` no repositório e aponte para ele.

Copie o arquivo `.env.example` para `.env` e preencha:

| Variável | Para que serve |
|---|---|
| `DATABASE_URL` | Endereço de conexão com o PostgreSQL |
| `JWT_SECRET` | Chave usada para assinar os tokens de login |

### Executando

> Comandos para subir cada parte (e para rodar migrations, se houver).

```bash
# back-end
npm run dev

# front-end
npm run dev
```

---

## Estrutura de pastas

```
.
├── backend/      # API e regras de negócio
├── frontend/     # Interface (React)
├── docs/         # Planejamento, diagramas e decisões
└── README.md
```

---

## Documentação

- [Modelo de dados](docs/modelo-de-dados.md)
- [Rotas da API](docs/api.md)
- [Decisões de arquitetura](docs/decisoes.md)

---

## Licença

Copyright (C) 2026 **Artur Peres dos Santos**

Este projeto é distribuído sob a licença **GNU AGPL v3.0**. Isso significa que você pode usar, estudar e modificar o código, desde que mantenha os créditos e que versões modificadas colocadas no ar (inclusive como site) também tenham o código-fonte disponibilizado sob a mesma licença. Veja o arquivo [LICENSE](LICENSE) para o texto completo.

---

## Autor

Feito por **Artur Peres dos Santos** como projeto de estudo de desenvolvimento web (front-end e back-end).

- GitHub: [@Artur-Peres](https://github.com/Artur-Peres)
