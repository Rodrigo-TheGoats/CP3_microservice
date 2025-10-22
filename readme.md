# CP3 - Docker Intermediário

Este projeto demonstra o uso de Docker para containerização de aplicações.

## Imagens Docker Utilizadas

### 1.1.1 Liste todos as mensagens
![Imagens Docker vazias](prints/Captura%20de%20tela%202025-10-21%20192221.png)

### 1.1.2 Baixe a imagem oficial do Python
![Pull Python 3.11-slim](prints/Captura%20de%20tela%202025-10-21%20192422.png)

### 1.1.3 Inpecione a imagem
![Docker Inspect Python](prints/Captura%20de%20tela%202025-10-21%20192519.png)

### 1.1.4 Verifique o históriocode camadas
![Docker History Python](prints/Captura%20de%20tela%202025-10-21%20192534.png)

### 1.2.1 Baixe diferentes versões do Node.js
![Pull Node 18-alpha](prints/Captura%20de%20tela%202025-10-21%20192607.png)

![Pull Node 20-alpha](prints/Captura%20de%20tela%202025-10-21%20192643.png)

### 1.2.2 Compare os tamanhos das imagens
![Docker Images Node](prints/Captura%20de%20tela%202025-10-21%20192835.png)

### 1.2.3 Crie uma tag personalizada
![Docker Tag Node](prints/Captura%20de%20tela%202025-10-21%20192920.png)

### 1.2.4 Remova imagens não utilzadas
![Docker Image Prune](prints/Captura%20de%20tela%202025-10-21%20192950.png)

### Desafio
se encontra a comparação [aqui.](analise-imagens.txt)

#### Download Ngnix
![Pull Nginx](prints/Captura%20de%20tela%202025-10-21%20193144.png)

#### Download PostgreSQL
![Pull PostgreSQL](prints/Captura%20de%20tela%202025-10-21%20193233.png)

### 2.3.1 Contrua a imagem
![Docker Build App](prints/Captura%20de%20tela%202025-10-21%20195728.png)

### 2.3.2 Verifique a imagem criada
![Docker Images App](prints/Captura%20de%20tela%202025-10-21%20195800.png)

### 2.3.3 Execute o container
![Docker Run App](prints/Captura%20de%20tela%202025-10-21%20195824.png)

### 2.3.4 Teste no navegador
![App Running](prints/Captura%20de%20tela%202025-10-21%20195855.png)

### 2.3.5 Verifique os logs
![Docker Logs](prints/Captura%20de%20tela%202025-10-21%20195958.png)

### 17. Criação de volume
![Docker Volume Create](prints/Captura%20de%20tela%202025-10-21%20202652.png)

### Desafio
Se encontra comparação [aqui](comparação_versões.txt)

### 3.1.1 Crie um volume
![Docker Volume LS](prints/Captura%20de%20tela%202025-10-21%20202717.png)

### 3.1.2 Liste volumes
![Docker Volume Inspect](prints/Captura%20de%20tela%202025-10-21%20202736.png)

### 3.1.3 Inspecione o volume
![Docker Run PostgreSQL](prints/Captura%20de%20tela%202025-10-21%20203133.png)

### 3.1.4 Execute PostgreSQL com volume
![Create Table PostgreSQL](prints/Captura%20de%20tela%202025-10-21%20203519.png)

### 3.1.5 Conecte e crie uma tabela de teste
![Create Database and Table](prints/Captura%20de%20tela%202025-10-21%20203650.png)

### 3.2.1 Acesse o container
![Stop and Remove Container](prints/Captura%20de%20tela%202025-10-21%20203708.png)

### 3.2.4 Crie um novo container com o mesmo volume
![New PostgreSQL Run](prints/Captura%20de%20tela%202025-10-21%20203749.png)

### 3.2.5 Verifique se os dados persistiram
![Query Alunos Table](prints/Captura%20de%20tela%202025-10-21%20203804.png)

### 3.3.3 Execute nginx com bind mount3. Execute nginx com bind mount
![Nginx Run](prints/Captura%20de%20tela%202025-10-21%20204249.png)

### 3.3.4 Acesse no navegador
![Nginx Welcome](prints/Captura%20de%20tela%202025-10-21%20204308.png)

### 4.3.1 Execute com variáveis inline
![App Config Build and Run](prints/Captura%20de%20tela%202025-10-21%20211046.png)

### 4.3.4 Verifique as variáveis
![Environment Variables](prints/Captura%20de%20tela%202025-10-21%20211246.png)