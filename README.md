# DevLink

Este projeto foi realizado acompanhando as aulas do módulo **ReactJS - Projeto LinkeTree** do curso **FullStack Pro** do Sujeito programador (Matheus Fraga).

## Tecnologias utilizadas

- React + TypeScript
- Tailwind CSS
- Firebase

## Adicionando o react router dom

- No terminal, digite o comando: ```npm install react-router-dom```.

## Adicionando o Tailwind CSS no projeto

- No terminal, digite o seguinte comando: ```npm install tailwindcss @tailwindcss/vite```.

## Criando um projeto no firebase

- Acesse o site do [Firebase](https://firebase.google.com) e faça login no site se não estiver logado;
- Clique em "Ir para o console";
- Clique em "Criar um novo projeto do Firebase";
- Insira um nome para o seu projeto e clique em continuar;
- Desative a opção "Ativar o Gemini no Firebase" e clique em continuar;
- Desative a opção "Ativar o Google Analytics neste projeto" e clique em criar projeto;
- Seu projeto irá ser carregado, depois que carregar, clique em continuar;
- Do lado esquerdo do site, irá aparecer algumas opções (Criação, Executar, Analytics e AI), clique em Criação em seguida "Authentication";
- Clique no botão "Vamos começar";
- Aparecerá os métodos de login para você selecionar, clique em "E-mail/senha", ative a primeira opção e clique em salvar;
- Ainda na tela de Authentication, clique em "Usuários" e aperte o botão "Adicionar usuário", insira o email e senha (podem ser ambos fictícios) e clique em "Adicionar Usuário";
- No lado esquerdo do site, clique em "Visão geral do projeto" e em seguida, "Adicionar App" e selecione "</>" (web).
- Digite um apelido para o seu app, **não** selecione "Configure também o Firebase Hosting para este app" e clique em registrar app;
- Vai aparecer o "Adicionar o SDK do Firebase", deixe em "Usar o npm", copie e cole no terminal o comando de instalação e após isso, copie também o código que estiver logo abaixo e clique em "Continuar no console";

### Configurando o firebase no projeto

- Na pasta src do projeto, crie uma pasta chamada "services" e crie o arquivo "firebaseConnection.ts" e cole o código que estava abaixo do comando de instalação do firebase.
- Adicione no final do arquivo os seguintes comandos:
```ts
const auth = getAuth(app); // precisa do import {getFirestore} from "firebase/firestore";
const db = getFirestore(app); // precisa do import {getAuth} from "firebase/auth";

export {auth, db};
```
## Executando o projeto

No terminal, execute o comando ```npm run dev```. Se quiser interromper o servidor, digite o atalho no terminal: ```Ctrl+c```.