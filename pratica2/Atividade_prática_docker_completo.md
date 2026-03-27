Perfeito — vou **integrar tudo** no seu roteiro original, **sem remover nada**, só adicionando a continuação (MySQL + docker-compose) mantendo o mesmo estilo 👇

---

Perfeito — vamos fazer isso do jeito **certo para aprender de verdade**: você vai construir tudo, e eu vou te guiar **em micro-passos**, como um roteiro de laboratório.

👉 Importante: **não avance para o próximo passo sem terminar o atual**. Se travar, me chama.

---

# 🧪 Atividade prática: Dockerizando seu projeto (frontend + backend + bd)

## 🎯 Objetivo final (pra você ter visão)

Você vai ter:

* 3 Dockerfiles (um pra cada parte)
* 1 `docker-compose.yml` (pra rodar tudo junto)
* Containers se comunicando

---

# 🔹 ETAPA 0 — Estrutura do projeto

Antes de qualquer coisa, garanta que sua estrutura está assim:

```
meu-projeto/
│
├── frontend/
│   └── (seu HTML, CSS, JS)
│
├── backend/
│   └── (Spring Boot)
│
├── bd/
│   └── (script.sql ou configuração)
│
└── docker-compose.yml (ainda vamos criar)
```

👉 Se não estiver assim, ajusta agora.

---

# 🔹 ETAPA 1 — Dockerfile do FRONTEND (HTML simples)

## 🧠 Ideia

Seu frontend é estático → vamos usar **Nginx**.

---

## ✅ PASSO 1.1 — Criar Dockerfile

Dentro da pasta `frontend/`, crie um arquivo chamado:

```
Dockerfile
```

---

## ✅ PASSO 1.2 — Conteúdo do Dockerfile

Agora você vai escrever (entenda cada linha 👇):

```dockerfile
# 1. Imagem base
FROM nginx:alpine

# 2. Remove config padrão (opcional mas recomendado)
RUN rm -rf /usr/share/nginx/html/*

# 3. Copia seus arquivos HTML
COPY . /usr/share/nginx/html

# 4. Expõe a porta
EXPOSE 80
```

---

## ✅ PASSO 1.3 — Criar .dockerignore

Ainda dentro de `frontend/`, crie:

```
.dockerignore
```

E coloque exatamente isso:

```
node_modules
.git
.gitignore
Dockerfile
.dockerignore
```

👉 Mesmo que não tenha node_modules, isso é boa prática.

---

## ✅ PASSO 1.4 — Build da imagem

Na raiz do projeto, rode:

```bash
docker build -t frontend-app ./frontend
```

---

## ✅ PASSO 1.5 — Testar container

```bash
docker run -d -p 8080:80 frontend-app
```

Agora abre:

```
http://localhost:8080
```

---

👉 Se isso funcionou, me diga: **"frontend ok"**
Aí seguimos pro backend.

---

# 🔹 ETAPA 2 — Dockerfile do BACKEND (Spring Boot)

## 🧠 Ideia

Spring Boot → precisa de Java → vamos usar OpenJDK

---

## ❗ Antes de começar

Você precisa ter o `.jar` gerado.

Se ainda não gerou:

```bash
./mvnw clean package
```

ou

```bash
mvn clean package
```

👉 O `.jar` vai aparecer em:

```
backend/target/seu-app.jar
```

---

## ✅ PASSO 2.1 — Criar Dockerfile

Dentro de `backend/`, crie:

```
Dockerfile
```

---

## ✅ PASSO 2.2 — Conteúdo do Dockerfile

```dockerfile
# 1. Imagem com Java
FROM openjdk:17-jdk-slim

# 2. Define diretório dentro do container
WORKDIR /app

# 3. Copia o JAR
COPY target/*.jar app.jar

# 4. Porta do Spring
EXPOSE 8080

# 5. Comando para rodar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## ✅ PASSO 2.3 — Criar .dockerignore

Dentro de `backend/`:

```
.dockerignore
```

Conteúdo:

```
target/*.jar
.git
.gitignore
Dockerfile
.dockerignore
node_modules
```

❗ IMPORTANTE:
Aqui tem um detalhe de aprendizado:

👉 Se você ignorar o `.jar`, o build quebra
👉 Então você tem duas opções:

✔ Opção 1 (mais simples agora):
REMOVA essa linha:

```
target/*.jar
```

✔ Opção 2 (mais avançado depois):
Build multi-stage (vamos ver depois)

---

## ✅ PASSO 2.4 — Build

```bash
docker build -t backend-app ./backend
```

---

## ✅ PASSO 2.5 — Rodar

```bash
docker run -d -p 8081:8080 backend-app
```

Testa:

```
http://localhost:8081
```

---

👉 Quando funcionar, me diga: **"backend ok"**

---

# 🔹 ETAPA 3 — Banco de Dados (bd/) ✅ (MySQL)

## 🧠 Ideia

👉 Aqui você **NÃO cria Dockerfile**
👉 Você usa a imagem oficial do MySQL

---

## ✅ PASSO 3.1 — Criar script inicial

Dentro de `bd/`, crie:

```
init.sql
```

---

## ✅ PASSO 3.2 — Conteúdo do init.sql

```sql
CREATE DATABASE IF NOT EXISTS meu_banco;

USE meu_banco;

CREATE TABLE usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100)
);

INSERT INTO usuario (nome) VALUES ('Teste Docker');
```

---

## 🧠 O que isso faz?

Quando o container subir:

* cria banco
* cria tabela
* insere dados

---

# 🔹 ETAPA 4 — docker-compose.yml (começando simples)

Na raiz do projeto, crie:

```
docker-compose.yml
```

---

## ✅ PASSO 4.1 — Estrutura inicial

```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
```

👉 ainda NÃO roda

---

## ✅ PASSO 4.2 — Configurar MySQL

Agora complete:

```yaml
  db:
    image: mysql:8.0
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: meu_banco
    ports:
      - "3306:3306"
    volumes:
      - ./bd/init.sql:/docker-entrypoint-initdb.d/init.sql
```

---

## 🧠 Conceito MUITO importante

* `environment` → configura banco
* `volumes` → executa SQL automaticamente
* `ports` → expõe porta

---

# 🔹 ETAPA 5 — Backend no compose

## ✅ PASSO 5.1 — Adicionar backend

```yaml
  backend:
    build: ./backend
    container_name: backend-container
    ports:
      - "8081:8080"
    depends_on:
      - db
```

---

## 🧠 Conceito chave

`depends_on`:

* garante ordem
* NÃO garante que o banco está pronto

---

# 🔹 ETAPA 6 — Conectar Spring Boot ao banco

## ✅ PASSO 6.1 — application.properties

```properties
spring.datasource.url=jdbc:mysql://db:3306/meu_banco
spring.datasource.username=root
spring.datasource.password=root
```

---

## 🧠 ESSENCIAL

👉 `db` = nome do serviço no docker-compose
👉 containers se comunicam pelo nome

---

# 🔹 ETAPA 7 — Frontend no compose

## ✅ PASSO 7.1 — Adicionar frontend

```yaml
  frontend:
    build: ./frontend
    container_name: frontend-container
    ports:
      - "8080:80"
    depends_on:
      - backend
```

---

# 🔹 ETAPA 8 — Rodar tudo 🚀

```bash
docker-compose up --build
```

---

# 🔹 ETAPA 9 — Testar

* Frontend → [http://localhost:8080](http://localhost:8080)
* Backend → [http://localhost:8081](http://localhost:8081)

---

# ❗ POSSÍVEIS ERROS (aprendizado real)

### ❌ Backend não conecta no banco

✔ espere alguns segundos (MySQL demora subir)

---

### ❌ Porta ocupada

✔ mude portas no compose

---

# 💡 Dica de aprendizado (IMPORTANTE)

Enquanto faz, sempre se pergunte:

* O que essa linha faz?
* Isso roda no meu PC ou dentro do container?
* O que está sendo copiado?

---

# 🚀 AGORA SUA MISSÃO FINAL

1. Criar `init.sql`
2. Criar `docker-compose.yml`
3. Rodar:

```bash
docker-compose up --build
```

---

👉 Me diga:

* **"subiu tudo"**
  ou
* manda o erro

---

🚀 Depois disso, próximo nível:

* multi-stage build (nível estágio)
* otimização de imagem
* boas práticas reais de mercado
