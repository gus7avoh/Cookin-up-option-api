# Cookin' Up: Options API

Aplicação que sugere receitas a partir dos ingredientes que você já tem em casa. Você monta sua lista e o app mostra as receitas que dá para fazer com ela.

Este projeto de estudo usa a **Options API** do Vue 3. A mesma aplicação também foi feita com a **Composition API**: [Cookin-up-composition-api](https://github.com/gus7avoh/Cookin-up-composition-api).

## Funcionalidades

- Seleção de ingredientes agrupados por categoria
- Lista de ingredientes atualizada em tempo real
- Busca das receitas em que **todos** os ingredientes estão na sua lista
- Volta para editar a lista sem perder a seleção, com `KeepAlive`
- Mensagem própria quando nenhuma receita é encontrada

## Tecnologias

- Vue 3 (Options API)
- TypeScript
- Vite

## Como executar

Pré-requisito: Node.js 18 ou superior.

```bash
git clone https://github.com/gus7avoh/Cookin-up-option-api.git
cd Cookin-up-option-api
npm install
npm run dev
```

Abra o endereço exibido no terminal. É preciso ter internet, porque categorias e receitas são carregadas de arquivos JSON públicos.

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento |
| `npm run type-check` | Verifica os tipos |
| `npm run build` | Verifica os tipos e gera a versão final em `dist/` |
| `npm run preview` | Serve localmente a versão gerada |

## Estrutura

```text
src/
├── components/   # telas e componentes visuais
├── http/         # busca de categorias e receitas
├── interfaces/   # tipos ICategoria e IReceita
├── operacoes/    # comparação entre listas de ingredientes
└── assets/       # estilos globais e imagens
```

## O que pratiquei

- Options API com `data`, `methods` e o hook `created`
- Comunicação entre componentes com `props` e eventos (`emit`)
- Tipagem de props e de respostas HTTP com TypeScript
- Troca de telas com renderização condicional e `KeepAlive`

## Créditos

Os dados de categorias e receitas vêm de um [gist público de antonio-evaldo](https://gist.github.com/antonio-evaldo/002ad55e1cf01ef3fc6ee4feb9152964).

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
