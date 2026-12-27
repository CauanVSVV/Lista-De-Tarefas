# Lista de Tarefas

Tarefas com categoria, busca, filtro e ordenação.

**[Abrir o site](https://lista-de-tarefas-eight-puce.vercel.app)**

![Tela da Lista de Tarefas](docs/capa.webp)

## O que faz

- Cria tarefas nas categorias Trabalho, Pessoal e Estudos.
- Marca como completa, desmarca e exclui.
- Busca pelo texto, sem diferenciar maiúsculas de minúsculas.
- Filtra por status e ordena em ordem alfabética.

As tarefas não são salvas: ao recarregar a página, a lista volta aos exemplos.

## Como funciona

O estado fica no `App.jsx`, e a busca, o filtro e a ordenação são aplicados em sequência sobre a mesma lista. O código tem comentários explicando cada etapa, porque foi um projeto de estudo dos fundamentos do React.

## Tecnologias

React 18, JavaScript, Vite e CSS.

## Rodando localmente

```bash
git clone https://github.com/CauanVSVV/Lista-De-Tarefas.git
cd Lista-De-Tarefas
npm install
npm run dev
```

O projeto abre em http://localhost:5173.
