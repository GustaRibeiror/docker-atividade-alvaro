# Trabalho Prático - Ciclo 02: Conteinerização de Aplicação
**Disciplina:** Sistemas Distribuídos  
**Professor:** Álvaro Lopes Bastos  
**Instituição:** UniEVANGÉLICA - Engenharia de Software  

---

## 👥 Integrantes do Grupo
* **Gustavo Flores Ribeiro** - RA: 2420220
* **Thiago dos Reis Martins** - RA: 2420430
* **Otavio Baccin Molossi** - RA: 2420246
* **Julio Cezar Monteiro de Santana** - RA: 2420003
* **Caio Vitor Oliveira Gomides** - RA: 2320483

---

## 🚀 Objetivo do Projeto
Este projeto demonstra a aplicação de conceitos de sistemas distribuídos através da conteinerização. A aplicação "Lista de Tarefas" foi dividida em três camadas isoladas (Frontend, Backend e Banco de Dados) utilizando Docker, garantindo persistência de dados e comunicação via rede customizada.

---

## 🛠️ Instruções de Execução (Comandos Docker)

1. Conforme os requisitos técnicos, a execução pode ser feita manualmente através dos seguintes comandos no terminal dentro da pasta raíz do projeto:

2. `docker-compose up --build -d` 

3. Após o comando acima, aguarde (confira se os containers foram ligados através do comando `docker ps`)

4. Com todos os containers rodando, acesse o http://localhost:5173




## 📝 Informações Adicionais + Possíveis erros:
- Acesso ao Frontend: http://localhost:5173
- Acesso à API: http://localhost:3001

Persistência: Os dados do banco são armazenados no volume pgdata, garantindo que as tarefas não sejam perdidas ao reiniciar os containers.

**OBS: Caso o banco não conecte, rodar o comando:**
- docker restart backend

Verifique a porta se já não está sendo usada pelo seu sistema, caso tenha incompatibilidade de portas, mude a linha `5433:5432` no docker-compose.yml

- Nomes dos Containers: Foram respeitados os nomes obrigatórios frontend, backend e postgres.


