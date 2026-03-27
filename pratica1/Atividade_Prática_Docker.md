# Atividade Prática: Aprendendo Docker — Guia Passo a Passo

Date: 25/03/2026

- Fornecer um roteiro didático, progressivo e praticável sobre Docker — do básico ao avançado — com explicações curtas, comandos práticos e exercícios verificáveis que você pode executar dentro desta pasta de trabalho.

Como usar este material
- Execute os comandos dentro do WSL/Ubuntu (terminal), trabalhando na árvore de projeto localizada em `/home/<seu_usuario>/praticando_docker`.
- Leia cada seção e execute os passos sugeridos. Há marcadores "Verificação" em cada exercício para confirmar o resultado.

Seção 1 — Fundamentos e instalação

1.1 O que é Docker (resumo)
- Docker empacota aplicações em containers: processos isolados com filesystem, rede e recursos próprios.

1.2 Instalação (WSL/Ubuntu)
- No WSL, siga a documentação oficial: instale o Docker Engine e Docker CLI ou use Docker Desktop com integração WSL2.

1.3 Exercício 1 — Primeiro container
- Objetivo: confirmar que o ambiente Docker está funcionando.
- Comandos:

```bash
docker run --rm hello-world
```

- O que este comando faz:
	- `docker run` cria e executa um container a partir de uma imagem.
	- `--rm` remove o container assim que ele terminar (boa para testes rápidos).
	- `hello-world` é a imagem de teste que imprime uma mensagem de sucesso.

- Verificação: saída com mensagem de sucesso do `hello-world`.

Seção 2 — Containers básicos e comandos úteis

2.1 Executando comandos simples
- `docker run --rm busybox echo hello` — roda e sai.
- `docker ps -a`, `docker images`, `docker logs <container>`, `docker rm`, `docker rmi`.

2.2 Exercício 2 — Inspecionar um container em execução
- Objetivo: ver logs e entrar num container interativo.
- Comandos:

```bash
docker run -d --name mybusy busybox sleep 300
docker exec -it mybusy sh
docker logs mybusy
docker rm -f mybusy
```

- O que cada comando faz:
	- `docker run -d --name mybusy busybox sleep 300`: inicia um container em segundo plano (`-d`) chamado `mybusy` usando a imagem `busybox` e executa `sleep 300` (manter o container vivo).
	- `docker exec -it mybusy sh`: abre um shell interativo (`-it`) dentro do container em execução.
	- `docker logs mybusy`: mostra o histórico de saída (stdout/stderr) do container.
	- `docker rm -f mybusy`: força a remoção do container (`-f`), encerrando-o se necessário.

- Verificação: você entrou no shell do container e viu os logs (se houver).

Seção 3 — Dockerfile e criação de imagens (projeto estático)

3.1 Conceito
- `Dockerfile` descreve como construir uma imagem. Cada instrução cria uma camada empilhada.

3.2 Exercício 3 — `projeto-static`
- Objetivo: criar uma imagem simples que sirva um `index.html` via `nginx`.
- Estrutura (na pasta `projeto-static`):
	- `index.html` — conteúdo exemplo
	- `Dockerfile` — build da imagem

- Conteúdo sugerido de `index.html`:

```html
<!doctype html>
<html>
	<head>
		<meta charset="utf-8">
		<title>Site estático Docker</title>
	</head>
	<body>
		<h1>Olá Docker!</h1>
		<p>Construído em: 25/03/2026</p>
	</body>
</html>
```

- Conteúdo sugerido de `Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

- Comandos (na pasta pai):

```bash
docker build -t meu-static:1.0 ./projeto-static
docker run -d --name static -p 8080:80 meu-static:1.0
```

- O que cada comando faz:
	- `docker build -t meu-static:1.0 ./projeto-static`: cria uma imagem nomeada `meu-static:1.0` a partir do `Dockerfile` dentro de `./projeto-static`.
	- `docker run -d --name static -p 8080:80 meu-static:1.0`: executa a imagem em segundo plano (`-d`), nomeia o container `static` e mapeia a porta 80 do container para a porta 8080 do host (`-p 8080:80`).

- Verificação: abra `http://localhost:8080` no navegador e veja o conteúdo.

3.3 Bind-mount vs COPY
- Desenvolvimento: use bind-mount para hot-reload:

```bash
docker run -it --rm -v $(pwd)/projeto-static:/usr/share/nginx/html -p 8080:80 nginx:alpine
```

- O que este comando faz:
	- `-v $(pwd)/projeto-static:/usr/share/nginx/html` monta o diretório local `projeto-static` dentro do container, permitindo editar arquivos no host e vê-los refletidos imediatamente.
	- `--rm` remove o container ao sair; `-it` mantém um terminal interativo.

- Produção: use `COPY` no `Dockerfile` (arquivos imutáveis na imagem).

Seção 4 — Camadas, cache e `.dockerignore`

4.1 Como o cache funciona
- O Docker cacheia camadas; mudanças em instruções anteriores invalidam camadas seguintes.

4.2 Exercício 4 — `.dockerignore`
- Objetivo: reduzir contexto de build e acelerar builds.
- Crie `.dockerignore` em `projeto-static` com:

```
.git
node_modules
*.log
```

- O que isto faz:
	- Arquivos listados em `.dockerignore` não são enviados para o daemon Docker durante o build, reduzindo tempo e tamanho do contexto.

- Depois disso, rode o build novamente para verificar a diferença:

```bash
docker build -t meu-static:1.0 ./projeto-static
```

- O comando `docker build` envia o contexto (arquivos não ignorados) para o daemon e executa as instruções do `Dockerfile`.

Seção 5 — Volumes e persistência

5.1 Tipos
- Bind-mounts (diretórios do host montados no container).
- Volumes gerenciados pelo Docker (recomendados para dados persistentes).

5.2 Exercício 5 — Volume com Postgres (simples)
- Subir um Postgres com volume:

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=senha -v pgdata:/var/lib/postgresql/data -p 5432:5432 postgres:15
```

- O que este comando faz:
	- `-e POSTGRES_PASSWORD=senha` define a senha do usuário `postgres` (apenas para teste local).
	- `-v pgdata:/var/lib/postgresql/data` usa um volume gerenciado (`pgdata`) para persistir os dados do banco.
	- `-p 5432:5432` publica a porta do Postgres no host para acesso local.

- Para testar persistência, pare/remova e levante de novo:

```bash
docker rm -f pg
docker run -d --name pg -e POSTGRES_PASSWORD=senha -v pgdata:/var/lib/postgresql/data -p 5432:5432 postgres:15
```

- Verificação: os dados persistem no volume `pgdata`.

Seção 6 — Redes Docker

6.1 Conceitos
- Containers no mesmo `docker network` se comunicam por nome de serviço.

6.2 Exercício 6 — testar comunicação

```bash
docker network create minha-net
docker run -d --name s1 --network minha-net nginx:alpine
docker run --rm --network minha-net curlimages/curl http://s1
```

- O que cada passo faz:
	- `docker network create minha-net`: cria uma rede de usuário, permitindo resolução de nomes entre containers.
	- `docker run -d --name s1 --network minha-net nginx:alpine`: inicia `s1` ligado à rede `minha-net`.
	- `docker run --rm --network minha-net curlimages/curl http://s1`: executa temporariamente um container que faz uma requisição HTTP para `s1` usando o nome do container como hostname.

- Verificação: você receberá o HTML do `s1` usando o nome de container.

Seção 7 — Docker Compose (API Flask + Postgres)

7.1 Objetivo
- Orquestrar múltiplos serviços (API + banco) com `docker-compose`.

7.2 Arquivos necessários
- `projeto-flask/` com `app.py` e `requirements.txt`.
- `docker-compose.yml` na raiz ou em `compose/`.

7.3 Exemplo mínimo de `app.py` (em `projeto-flask`):

```python
from flask import Flask, jsonify
app = Flask(__name__)

@app.route('/')
def index():
		return jsonify({"msg":"ok"})

if __name__ == '__main__':
		app.run(host='0.0.0.0', port=5000)
```

- `requirements.txt`:

```
flask
psycopg2-binary
```

- `docker-compose.yml` (exemplo):

```yaml
version: '3.8'
services:
	api:
		build: ./projeto-flask
		ports:
			- "5000:5000"
		depends_on:
			- db
	db:
		image: postgres:15
		environment:
			POSTGRES_PASSWORD: senha
		volumes:
			- pgdata:/var/lib/postgresql/data
volumes:
	pgdata:
```

- O que fazer e por quê:
	- `build: ./projeto-flask` instrui o compose a construir a imagem da API usando o `Dockerfile` localizado em `projeto-flask`.
	- `ports: - "5000:5000"` publica a porta 5000 da API no host para testes locais.
	- `depends_on: - db` garante que o serviço `db` seja iniciado antes da API (não garante que o banco já esteja pronto para conexões).

- Comando para subir os serviços:

```bash
docker compose up --build
```

- O que este comando faz:
	- `docker compose up` cria e inicia todos os serviços definidos no `docker-compose.yml`.
	- `--build` força a reconstrução das imagens antes de iniciar.

- Verificação: `curl http://localhost:5000` retorna JSON `{ "msg":"ok" }`.

Seção 8 — Multi-stage builds e otimização

8.1 Conceito
- Use multi-stage para separar etapa de build (toolchain) da imagem final reduzida.

8.2 Exercício 8 — projeto Spring Boot (esboço)
- Dockerfile multi-stage (resumo):

```dockerfile
FROM maven:3.8.7-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml mvnw .
COPY src ./src
RUN mvn -DskipTests package

FROM eclipse-temurin:17-jre-jammy
RUN adduser --system --group appuser
COPY --from=build /app/target/app.jar /app/app.jar
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

- O que acontece aqui:
	- A primeira etapa (`AS build`) usa uma imagem com Maven para compilar o projeto e gerar o `app.jar`.
	- A segunda etapa copia apenas o JAR resultante para uma imagem menor de execução, reduzindo o tamanho final.

- Build:

```bash
docker build -t minha-spring:1.0 ./projeto-spring
```

- O que este build faz:
	- Envia o contexto de `./projeto-spring` para o daemon, executa as etapas do Dockerfile (compilação no estágio `build`), e monta a imagem final apenas com o artefato necessário.

- Verificação: compare tamanhos com `docker image ls`.

Seção 9 — Boas práticas e segurança

- Use usuário não-root nas imagens de produção.
- Minimize camadas e evite segredos em `Dockerfile`.
- Adicione `HEALTHCHECK` e monitore logs.
- Scan de imagens: `docker scan <imagem>` (Docker Desktop) ou ferramentas como Trivy.

Seção 10 — Distribuição e CI/CD básico

- Tag: `docker tag imagem usuario/repo:1.0`
- Push: `docker push usuario/repo:1.0`
- Em CI: build → testes → push para registro.

Seção 11 — Exercícios finais e checklist

- Execute os exercícios anteriores e marque:
- [ ] `hello-world` e `busybox`
- [ ] `projeto-static` build/run
- [ ] Volume com Postgres
- [ ] Compose com API Flask
- [ ] Multi-stage build
- [ ] Healthchecks e usuário não-root

Recursos adicionais
- Documentação oficial Docker: https://docs.docker.com
- Trivy (scanner): https://aquasecurity.github.io/trivy

Próximo passo
- Se quiser, eu posso gerar os arquivos esboço (`projeto-static/index.html`, `projeto-static/Dockerfile`, `projeto-flask/app.py`, `projeto-flask/requirements.txt`, `docker-compose.yml`) dentro desta pasta para você começar a praticar. Quer que eu crie esses arquivos agora?
