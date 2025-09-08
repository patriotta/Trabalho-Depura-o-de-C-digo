# Trabalho de Depuração de Código

## Introdução
Este projeto é um **gerenciador de tarefas estilo Kanban**, desenvolvido em **Java**.  

Ele permite criar, visualizar, atualizar e excluir tarefas, que ficam organizadas em três colunas:  
- **To-Do** (a fazer)  
- **Doing** (fazendo)  
- **Done** (feito)  

---

## Principais Funcionalidades
- Criar novas tarefas com título e descrição (**apenas título obrigatório**).  
- Listar tarefas em colunas.  
- Atualizar status das tarefas.  
- Excluir tarefas.  

---

## Execusão do Projeto
1. Abra o código no **IntelliJ** (ou qualquer outra IDE que compile **Java**).  
2. Clique em **rodar**.  
3. O "site" abrirá automaticamente.  

---

## Avaliação do Projeto:

### Pontos Positivos
- O sistema funciona como um **Kanban**.  
- É útil para gerenciar tarefas.  

### Pontos Negativos
- Todo o código está no **mesmo arquivo**.  
- Utiliza **CSV** como banco de dados (pode corromper com muitos acessos).  

---

## Proposta de Sistema Substituto
- Separar **Back-end** do **Front-end**.  
- Utilizar um **banco de dados mais robusto** para evitar perda de arquivos.  
- Modernizar o código, aplicando mecânicas e boas práticas de código.  
