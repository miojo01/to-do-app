# 📝 To-Do List App

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JSON Server](https://img.shields.io/badge/json%20server-%23323330.svg?style=for-the-badge&logo=json&logoColor=%23F7DF1E)

Uma aplicação de **Lista de Tarefas** desenvolvida em React para gerenciamento de atividades diárias. O projeto implementa todas as operações de **CRUD** (Criar, Ler, Atualizar e Deletar), persistindo os dados através de uma API simulada com JSON Server.

## 📸 Demonstração

![Preview do Projeto](./public/screenshot.png)

## 🛠️ Funcionalidades

-   **Adicionar Tarefas:** Campo de entrada para criar novas atividades.
-   **Editar Tarefas:** Permite alterar o texto de uma tarefa já criada.
-   **Marcar como Concluída:** Checkbox visual e estilo riscado para    tarefas finalizadas.
-   **Excluir Tarefas:** Remoção definitiva de itens da lista.
-   **Contador de Progresso:** Mostra quantas tarefas foram concluídas em relação ao total.
-   **Persistência de Dados:** As tarefas não somem ao recarregar a página (salvas no `db.json`).

## 🚀 Tecnologias Utilizadas

-   **React:** (Hooks: `useState`, `useEffect`, `useRef`) para lógica e estado.
-   **Boxicons:** Biblioteca de ícones para botões de ação (editar, deletar, adicionar).
-   **JSON Server:** Simulação de uma API RESTful para backend.
-   **CSS Puro:** Estilização responsiva e customizada.

## 🧠 Aprendizados
O desenvolvimento deste projeto focou em:

- Consumo de APIs com fetch (GET, POST, PATCH, DELETE).
- Manipulação de arrays no estado do React (map, filter).
- Uso de useRef para controle de foco em inputs.
- Composição de componentes (ToDo gerenciando Task).

## 📦 Como rodar o projeto

Este projeto precisa de dois terminais rodando simultaneamente: um para o **Front-end (React)** e outro para o **Back-end (JSON Server)**.

### Pré-requisitos
Tenha o [Node.js](https://nodejs.org/) instalado.

### Passo 1: Instalação
Clone o repositório e instale as dependências:

```bash
git clone [https://github.com/miojo01/to-do-app.git](https://github.com/miojo01/to-do-app.git)
cd nome da pasta
npm install



