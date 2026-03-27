# Docker

Data de criação: 25 de novembro de 2024 18:11
Status: Em progresso
Última edição: 25 de março de 2026 16:39

## 1. O que é o Docker

O **Docker** é uma plataforma **open source** que permite **criar, empacotar, distribuir e executar aplicações em ambientes isolados chamados containers**.

A principal proposta do Docker é resolver um problema clássico do desenvolvimento de software:

> *“funciona na minha máquina, mas não funciona em produção”*
> 

Ele faz isso ao garantir que a aplicação seja executada sempre no mesmo ambiente, independentemente de onde esteja rodando.

A Docker Inc. é a responsável por manter o projeto e também oferece soluções comerciais para uso corporativo, como versões enterprise e ferramentas adicionais para gestão em larga escala.

Tudo o que se faz no docker é armazenado dento de `/var/lib/docker/`

## 2. Container

Um **container** é uma unidade leve e isolada que contém:

- a aplicação
- suas bibliotecas
- dependências
- variáveis de ambiente
- arquivos de configuração

Ou seja, **tudo o que a aplicação precisa para rodar já está dentro do container**.

**Características fundamentais:**

Um container não é apenas “um processo rodando”, ele representa um conjunto de propriedades importantes:

- **Isolamento**
    
    Cada container roda de forma independente, sem interferir em outros containers ou no host.
    
- **Empacotamento**
    
    A aplicação e suas dependências são distribuídas juntas como uma única unidade.
    
- **Imutabilidade (na prática via imagem)**
    
    O container é criado a partir de uma imagem imutável. O estado pode mudar em runtime, mas a origem (imagem) não muda.
    
- **Otimização de recursos**
    
    Containers compartilham o kernel do sistema operacional, sendo muito mais leves que máquinas virtuais.
    

Diferente de uma VM, um container **não carrega um sistema operacional completo**, apenas o necessário para executar o processo principal.

## 3. Imagem Docker

Uma **imagem Docker** é um artefato **imutável** **read-only** que serve como modelo para criação de containers.

Ela pode ser entendida como:

> um “snapshot” ou pacote completo da aplicação com tudo que ela precisa para rodar
> 

Você usa uma imagem como a do Node para **não precisar instalar e configurar o ambiente manualmente na sua máquina**.

E mais importante:

Você usa um container dessa imagem para **executar sua aplicação em um ambiente isolado, padronizado e reproduzível**.

### 3.1 Características

- É **read-only (somente leitura)** → pode ser usada como base para outras imagens, mas não pode ser modificada diretamente
- Não é alterada quando um container é executado
- Pode ser versionada e distribuída por meio de registries

### 3.2 Estrutura conceitual

Uma imagem contém:

- código da aplicação
- dependências (libs, frameworks)
- configurações
- variáveis de ambiente
- ajustes de runtime (tuning)

Ou seja, o Docker **padroniza o deploy**, independentemente da linguagem tudo vira uma imagem

### 3.3 Camadas (Layers)

Um dos conceitos mais importantes de imagens Docker é que elas são **construídas em camadas (layers)**.

Cada instrução no **Dockerfile** gera uma nova camada:

- `FROM` → camada base (ex: sistema operacional ou runtime)
- `RUN` → instala pacotes ou executa comandos
- `COPY` / `ADD` → adiciona arquivos da aplicação
- `ENV` → define variáveis de ambiente

As camadas funcionam como um **sistema incremental e empilhado**:

- cada camada representa uma modificação no sistema de arquivos
- camadas são empilhadas umas sobre as outras
- a imagem final é a composição de todas essas camadas

### 3.4 Características das camadas

- **Imutáveis** → uma vez criadas, não podem ser alteradas
- **Reutilizáveis (cache)** → o Docker reutiliza camadas já existentes durante o build
- **Compartilhadas** → múltiplas imagens podem reutilizar camadas em comum
- **Hierárquicas** → cada camada depende da anterior
- **Incrementais** → apenas o que muda é adicionado como nova camada

Imagine duas aplicações Node.js:

- ambas usam `node:18` como base
- ambas instalam dependências similares

As camadas comuns são reaproveitadas, economizando espaço em disco e tempo de build

### 3.5 Armazenamento das camadas

Internamente, o Docker armazena essas camadas no sistema de arquivos do host.

Em ambientes Linux, geralmente ficam em:

```bash
/var/lib/docker/
```

Dependendo do driver de armazenamento (como o `overlay2`), as camadas são organizadas em estruturas como:

```bash
/var/lib/docker/overlay2/
```

Você raramente interage diretamente com esse diretório, pois o Docker abstrai completamente essa complexidade.

### 3.6 Relação imagem × container

- A **imagem é o molde (template imutável)**
- O **container é a instância em execução (estado mutável)**

Quando um container é criado:

- ele utiliza as camadas da imagem (read-only)
- adiciona uma **camada de escrita (read-write)** no topo

Isso permite:

- modificar arquivos em runtime
- sem alterar a imagem original

Importante:

Um container **não modifica a imagem original**. Ele é uma camada separada sobre a imagem.

### 3.7 Portabilidade

Uma vez criada, a imagem pode ser executada em qualquer ambiente que suporte Docker:

- Cloud (AWS EC2, ECS, EKS)
- On-premises
- Google Cloud Platform
- Microsoft Azure

### 3.8 OverlayFS (base do funcionamento das camadas)

O Docker utiliza sistemas de arquivos em camadas para implementar as imagens, sendo o mais comum o **OverlayFS** (via driver `overlay2`).

Como funciona

O OverlayFS combina múltiplas camadas em uma única visão unificada:

- **lower layers** → camadas da imagem (somente leitura)
- **upper layer** → camada de escrita do container
- **merged layer** → visão final do sistema de arquivos

Quando um arquivo é modificado dentro de um container:

- ele não altera a camada original
- o sistema faz um **copy-on-write**
- o arquivo é copiado para a camada de escrita e modificado lá

É possível ver as Layers usando o comando `docker inspect <container_id>` → RootFs → Layers

## 4. Docker vs Máquina Virtual

### 4.1 Máquina Virtual (VM)

Estrutura:

```
Hardware → Hypervisor → OS (guest) → Aplicação
```

- Cada VM possui seu próprio kernel
- Maior consumo de recursos
- Inicialização mais lenta

### 4.2 Container

Estrutura:

```
Hardware → OS (host) → Container Engine → Aplicações
```

- Compartilham o kernel do host
- Muito mais leves
- Inicialização rápida

Containers são mais eficientes porque **não virtualizam hardware**, apenas isolam processos.

## 5. Fundamentos: chroot, namespaces e cgroups

O Docker não “inventa” isolamento — ele utiliza recursos do kernel Linux.

Esses três conceitos são a base do funcionamento dos containers.

### 5.1 chroot (change root)

O `chroot` permite alterar o diretório raiz de um processo, criando um ambiente isolado de filesystem.

Na prática:

- o processo “enxerga” apenas um diretório específico
- isso simula um sistema independente

Foi uma das primeiras formas de isolamento no Linux.

### 5.2 namespaces

Os **namespaces** são responsáveis por isolar diferentes aspectos do sistema.

Principais tipos:

- **PID namespace** → isola processos
- **NET namespace** → isola rede
- **MNT namespace** → isola filesystem
- **USER namespace** → isola usuários

Cada container tem sua própria “visão” do sistema, mesmo compartilhando o mesmo kernel.

### 5.3 cgroups (control groups)

Os **cgroups** controlam e limitam o uso de recursos.

Permitem definir:

- uso de CPU
- uso de memória
- I/O de disco

Sem cgroups, containers poderiam consumir todos os recursos do host.

## 6. Docker Engine

O **Docker Engine** é o núcleo do Docker.

É ele que efetivamente cria e executa containers.

**Arquitetura simplificada:**

O Docker não faz tudo sozinho, ele orquestra várias tecnologias:

- **Docker CLI (client)**
    
    Interface usada pelo desenvolvedor (`docker run`, `docker build`)
    
- **Docker Daemon (dockerd)**
    
    Processo que executa as operações no host
    
- **containerd**
    
    Responsável pelo gerenciamento do ciclo de vida dos containers
    
- **runc**
    
    Runtime que efetivamente cria e executa o container (seguindo padrão OCI)
    

O Docker atua como uma **camada de abstração**, simplificando o uso dessas tecnologias de baixo nível.

## 7. Arquitetura do Docker

A arquitetura do Docker segue um modelo cliente-servidor.

### 7.1 Client

O **Client** é o ponto de entrada, normalmente via CLI (`docker`).

Responsabilidades:

- enviar comandos para o Docker Host
- interagir com APIs do Docker
- pode controlar **múltiplos hosts remotamente**

Exemplo:

- uso da variável `DOCKER_HOST` para apontar para outro servidor

### 7.2 Docker Host

O **Docker Host** é onde tudo acontece de fato.

Ele contém:

- **Docker Daemon (dockerd)** → processa os comandos
- **containers** → aplicações em execução
- **imagens** → templates para criação de containers

O host é quem executa, o client apenas solicita.

### 7.3 Registry

O **Registry** é o repositório de imagens.

Exemplos:

- Docker Hub
- Amazon ECR
- registries privados

Também armazena imagens populares como:

- nginx
- redis
- centos

## 8. Open Container Initiative (OCI)

A **OCI (Open Container Initiative)** define padrões para garantir interoperabilidade no ecossistema de containers.

- **Runtime Specification**
    
    Define como containers devem ser executados
    
    (ex: runc, containerd, CRI-O)
    
- **Image Specification**
    
    Define o formato das imagens
    
    (ex: Docker, Buildah, Kaniko)
    

Evita dependência de um único fornecedor (vendor lock-in) e permite que diferentes ferramentas funcionem juntas.

## 9. Benefícios do Docker

**Portabilidade**:

Containers podem ser executados em qualquer máquina que tenha o Docker instalado, independentemente do sistema operacional subjacente.

**Isolamento**:

Cada container opera de forma independente, sem interferir em outros containers ou no sistema host.

**Eficiência**:

Containers compartilham o kernel do sistema operacional, consumindo menos recursos do que máquinas virtuais, porque ...

**Facilidade no Desenvolvimento e Implantação**:

Garantia de consistência entre os ambientes de desenvolvimento, teste e produção.

## 10. Registry

Um **Registry** é um repositório onde imagens Docker são armazenadas e distribuídas.

Exemplos:

- Docker Hub (público), é padrão quando não se especifica o Registry
- Amazon ECR
- Nexus
- JFrog Artifactory

**Papel na arquitetura:**

O registry é o ponto central de distribuição:

- `docker push` → envia imagem (precisa de login `docker login`)
- `docker pull` → baixa imagem (não precisa de login)

Ele funciona como um “repositório de artefatos” para containers.

## 11. Como empresas usam Docker

O Docker está profundamente integrado ao fluxo moderno de desenvolvimento, principalmente em arquiteturas baseadas em **APIs, microsserviços e cloud**.

Ele não é usado apenas para “rodar containers”, mas como parte de um **pipeline completo de entrega de software**.

### 11.1 Desenvolvimento local

No ambiente de desenvolvimento, o Docker resolve problemas de inconsistência e dependências.

Ele permite:

- criação de **ambientes isolados** por projeto
- execução de **múltiplos serviços simultaneamente** (ex: API + banco + cache)
- simulação de ambientes próximos da produção

Um ponto importante é o uso do **docker-compose**, que permite:

- definir vários serviços em um único arquivo
- subir toda a aplicação com um único comando (`docker-compose up`)
- derrubar tudo facilmente (`docker-compose down`)

Isso melhora muito a produtividade e reduz erros de configuração.

### 11.2 Integração Contínua (CI)

No fluxo de CI, o Docker entra como padrão para empacotamento da aplicação.

Fluxo típico:

```
Dev → Git → CI (Jenkins, GitLab CI, GitHub Actions, Drone)
     → execução de testes
     → build da imagem (docker build)
     → push para registry (docker push)
```

Ferramentas comuns:

- Jenkins
- GitLab CI
- GitHub Actions

O Docker transforma a aplicação em um **artefato versionável (imagem)**, que pode ser promovido entre ambientes (dev → staging → produção).

### 11.3 Deploy (CD — Continuous Delivery / Deployment)

Após o build e armazenamento da imagem no registry, entra a etapa de deploy.

Fluxo conceitual:

- o sistema de orquestração busca a imagem no registry
- cria containers a partir dessa imagem
- gerencia escalabilidade, disponibilidade e rede

Exemplo clássico:

- Kubernetes

Em produção, não se trabalha diretamente com `docker run`, mas com **orquestradores**, que automatizam todo o ciclo de vida dos containers.

### 11.4 Visão integrada do fluxo

```
Código → Git → CI → build da imagem → registry → orquestrador → container em execução
```

## 12. Docker Desktop e Docker CLI

O uso do Docker no dia a dia envolve duas camadas principais:

**A interface de interação (CLI)** e **o ambiente de execução (Docker Engine)**, que pode ser fornecido pelo Docker Desktop ou configurado manualmente.

### 12.1 Docker CLI (Client)

A **Docker CLI (Command Line Interface)** é a forma mais comum de interação com o Docker.

Por meio dela, o desenvolvedor executa comandos como:

- `docker build` → construir imagens
- `docker run` → executar containers
- `docker ps` → listar containers
- `docker stop` → parar containers

A CLI atua como um **cliente**, enviando comandos para o Docker Engine.

Fluxo simplificado:

```
CLI → Docker Daemon → containerd → runc → Container
```

A CLI **não executa containers por conta própria**.

Ela apenas envia instruções para o Docker Engine, que é quem realmente faz o trabalho.

### 12.2 Docker Desktop

O **Docker Desktop** é uma ferramenta que facilita o uso do Docker em ambientes locais, especialmente:

- Windows
- macOS

Ele fornece:

- Docker Engine já configurado
- interface gráfica (GUI)
- integração com redes, volumes e containers
- suporte opcional a Kubernetes local

### 12.3 Docker no Windows sem Docker Desktop

Em alguns cenários corporativos, o uso do Docker Desktop pode ser **bloqueado**, por exemplo:

- restrições de segurança da empresa
- políticas que impedem execução de aplicações `.exe`
- necessidade de evitar licenciamento pago

Nesses casos, é possível utilizar o Docker de outra forma:

Executando o **Docker Engine diretamente dentro do WSL2 (Linux)**

### 12.4 Como funciona conceitualmente

- O WSL2 fornece um ambiente Linux real
- Dentro dele, você instala o Docker Engine manualmente
- A CLI roda nesse ambiente Linux
- O Docker funciona sem depender do Docker Desktop

## 13. Docker no WSL sem Docker Desktop

Usar o **WSL (Windows Subsystem for Linux)** no Windows é basicamente ter um Linux rodando dentro do seu Windows.

É muito útil para desenvolvimento, especialmente em máquinas corporativas que não permitem instalar o Docker Desktop.

### 13.1 O que é o WSL (visão rápida)

O **WSL** permite rodar um ambiente Linux (como Ubuntu) diretamente no Windows, sem precisar de máquina virtual.

Ou seja: você utiliza comandos Linux dentro do Windows de forma integrada.

### 13.2 Instalar o WSL

No PowerShell (como administrador):

```bash
wsl --install
```

Depois, reinicie o computador.

Esse comando:

- Instala o WSL
- Instala o Ubuntu
- Configura tudo automaticamente

Caso o Ubuntu não seja instalado:

```bash
wsl.exe --install -d Ubuntu
```

### 13.3 Abrir o WSL

Você pode abrir de várias formas:

- Menu iniciar → digite **Ubuntu**
- Ou no terminal:

```bash
wsl
```

### 13.4 Primeiro acesso

Na primeira execução, será solicitado:

- Nome de usuário (ex: cauany)
- Senha

Essas credenciais são do Linux (independentes do Windows).

### 13.5 Acessar arquivos do Windows

O sistema de arquivos do Windows fica disponível dentro do WSL em:

```bash
/mnt/c
```

Exemplo:

```bash
cd /mnt/c/Users/seu-usuario/Desktop
```

Você pode manipular arquivos do Windows diretamente pelo Linux.

### 13.6 Instalar pacotes no WSL

Como o ambiente é Ubuntu, utilize o `apt`:

```bash
sudo apt update && sudo apt upgrade -y
```

Exemplo de instalação:

```bash
sudo apt install git
sudo apt install nodejs npm
```

### 13.7 Instalando Docker no WSL

1. **Atualizar pacotes e instalar dependências**
    
    ```bash
    sudo apt update && sudo apt upgrade -y
    sudo apt install -y ca-certificates curl gnupg
    ```
    
2. **Adicionar chave oficial do Docker**
    
    ```bash
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo tee /etc/apt/keyrings/docker.asc > /dev/null
    sudo chmod a+r /etc/apt/keyrings/docker.asc
    ```
    
    Essa chave garante que os pacotes do Docker são autênticos e seguros.
    
3. **Adicionar repositório do Docker**
    
    ```bash
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
    
4. **Instalar Docker**
    
    ```bash
    sudo apt update
    sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```
    
5. **Ativar systemd no WSL**
    
    O `systemd` é responsável por gerenciar serviços (como o Docker).
    
    No WSL, ele pode precisar ser ativado manualmente.
    
    Edite o arquivo:
    
    ```bash
    sudo nano /etc/wsl.conf
    ```
    
    Adicione:
    
    ```
    [boot]
    systemd=true
    ```
    
    Salvar:
    
    - `CTRL + O` → salvar
    - `Enter` → confirmar
    - `CTRL + X` → sair
    
    Reiniciar o WSL no PowerShell:
    
    ```powershell
    wsl --shutdown
    ```
    
    Validar se o systemd está ativo:
    
    ```bash
    ps -p 1 -o comm=
    ```
    
    Se aparecer `systemd`, está funcionando corretamente.
    
6. **Configurar usuário para usar Docker**
    
    Por padrão, o Docker roda como root.
    
    Para evitar usar `sudo` sempre:
    
    ```bash
    sudo usermod -aG docker $USER
    ```
    
    Para confirmar o valor do `$USER` roda:
    
    ```
    echo$USER
    ```
    
    Reinicie novamente o WSL:
    
    ```powershell
    wsl --shutdown
    ```
    

### 13.8 **Iniciar o Docker**

```bash
sudo service docker start
```

Verificar status:

```bash
systemctl status docker
```

### 13.9 **Teste final**

```bash
docker run hello-world
```

Se aparecer a mensagem de sucesso, o Docker está funcionando corretamente.

### 13.10 Testando com um container interativo

```bash
docker run -it ubuntu bash
```

Isso abre um ambiente Linux isolado dentro de um container.

### 13.11 Boas práticas

Prefira trabalhar dentro do sistema de arquivos do Linux:

```bash
/home/seu-usuario
```

Em vez de:

```bash
/mnt/c
```

Motivos:

- Melhor desempenho
- Menos problemas com permissões
- Menos bugs (principalmente com Node.js e Docker)

## 14. CLI - Gerenciamento de Imagens

1. **Lista todas as imagens baixadas no sistema**
    
    ```bash
    docker images
    ```
    
2. **Baixa a imagem no sistema**
    
    Se não especificar a tag, ele vai puxar a lastet. É recomendável especificar uma tag e para isso usa-se `docker pull <image_id>:tag`
    
    ```bash
    docker pull <image_id>
    ```
    
3. **Remove uma imagem específica**
    
    ```bash
    docker rmi <image_id>
    ```
    
4. **Informações da imagem**
    
    Útil para debugar
    
    ```bash
    docker image inspect <image_id>:tag
    ```
    
5. **Remove containers, imagens e volumes não utilizados**
    
    ```bash
    docker system prune
    ```
    
6. **Analisa o espaço utilizado por imagens, containers e volumes:**
    
    ```bash
    docker system df
    ```
    

## 15. CLI - Gerenciamento de Containers

1. **Criar e executar um container baseado em uma imagem**
    
    ```bash
    docker run <imagem>
    ```
    
    Esses comando vão “travar” o terminal porque a imagem vai ficar rodando ali. Então depois de rodar se precisa dar outros comandos, abra outro terminal.
    
    O container pode parar imediatamente se o aplicativo interno terminar sua execução. 
    
    Nesse caso, rode um container em modo contínuo (destacado):
    
    ```bash
    docker run -d <imagem>
    ```
    
    Por baixo dos panos:
    
    1. Baixa a imagem do Docker Hub (se não existir localmente).
    2. Cria um container baseado nessa imagem.
    3. Inicia o container.
2. **Nomear o container**
    
    ```bash
    docker run -d --name meu_nginx
    ```
    
3. **Lista os containers em execução**
    
    ```bash
    docker ps
    ```
    
    ou
    
    ```bash
    docker container ls
    ```
    
4. **Lista todos os containers, incluindo os que já pararam**
    
    ```bash
    docker ps -a
    ```
    
5. **Parar a execução de um container**
    
    ```bash
    docker stop <container id ou nome>
    ```
    
6. **Remove um container parado**
    
    Use `f` para forçar a remoção de containers em execução.
    
    ```bash
    docker rm <container id ou nome>
    docker rm -f <container id ou nome>
    ```
    
7. **Remove todos os containers parados**
    
    ```bash
    docker container prune
    ```
    
8. **Mais informações de um container**
    
    ```bash
    docker inspect <container_id>
    ```
    
9. **Pausar um container**
    
    ```bash
    docker pause <container_id>
    ```
    
10. **Tirar a pausa do  container**
    
    ```bash
    docker unpause <container_id>
    ```
    

## **Como Funciona o Mapeamento de Portas**

## **16. CLI - Terminal dentro de um Container**

1. **Executar comandos dentro de um container**
    
    ```bash
    docker exec <id-do-container> <comando>
    ```
    
2. **Modo interativo**
    
    ```bash
    docker exec -it <id-do-container> </bin/bash ou /bin/sh>
    ```
    
    O `-it` é a combinação de duas flags:
    
    - `i` (**interactive**) → Mantém o STDIN aberto
    - `t` (**tty**) → Aloca um terminal pseudo-TTY. (simula um shell real)
3. **Navegar entre Diretórios**
    
    ```bash
    cd /usr/share/nginx/html
    ```
    
4. **Lista o conteúdo do diretório atual**
    
    ```bash
    ls
    ```
    
5. **Remove um arquivo específico com o parâmetro `-f` (forçar)**
    
    ```bash
    rm -f index.html
    ```
    
6. **Atualizar os Pacotes**
    
    Antes de instalar qualquer software no container, atualize os pacotes:
    
    ```bash
    apt update
    ```
    
7. **Instalar o Editor Vim**
    
    Caso precise editar arquivos diretamente no container, instale o **vim**:
    
    ```bash
    apt install vim -y
    ```
    
    - **`y`**: Responde "sim" automaticamente a prompts durante a instalação.

## 17. Storage

Containers não devem ser tratados como máquinas virtuais, pois **não armazenam estado por padrão (stateless)**.

Isso significa que:

- se um container for removido, **todos os dados dentro dele são perdidos**
- o sistema de arquivos interno do container é **efêmero (volátil)**

Esse comportamento é intencional:

Containers são feitos para **serem descartáveis (ephemeral)** — podem ser criados, destruídos e recriados rapidamente.

Para lidar com persistência de dados, o Docker fornece mecanismos externos ao container **Volumes e Bind Mounts**

### 17.1 Volumes

**Volumes** são a forma recomendada de persistência no Docker.

Eles são áreas de armazenamento **gerenciadas pelo próprio Docker**, independentes do ciclo de vida dos containers.

Características:

- persistem mesmo após remoção do container
- são gerenciados pelo Docker
- ficam armazenados no host (ex: `/var/lib/docker/volumes/`)
- podem ser compartilhados entre múltiplos containers

Uso típico:

- bancos de dados (MySQL, PostgreSQL)
- armazenamento de arquivos persistentes
- dados de aplicações em produção

Comandos:

- Criar um volume:
    
    ```bash
    docker volume create <nome-volume>
    ```
    
- Listar volumes:
    
    ```bash
    docker volume ls
    ```
    
- Inspecionar volume:
    
    ```bash
    docker volume inspect <nome-volume>
    ```
    
- Remover volume:
    
    ```bash
    docker volume rm <nome-volume>
    ```
    
- Remover volumes não utilizados:
    
    ```bash
    docker volume prune
    ```
    
- Usar volume em um container:
    
    ```bash
    docker run -v <nome-volume>:/caminho/no/container <imagem>
    ```
    
    Exemplo:
    
    ```bash
    docker run -v dados-db:/var/lib/mysql mysql
    ```
    

### 17.2 **Bind Mount**

**Bind Mounts** permitem mapear um diretório do host diretamente para dentro do container.

Bind mount é pegar uma pasta do seu computador e “encaixar” dentro do container.

Diferente de volumes:

- depende do caminho do sistema operacional
- não é gerenciado pelo Docker

Pensando em um cenário real:

- Você tem isso no seu computador:
    
    ```bash
    /meu-projeto
     ├── index.js
     ├── package.json
    ```
    
- Agora você roda:
    
    ```bash
    docker run -v $(pwd):/app node
    ```
    
    O que acontece?
    
    - `$(pwd)` → sua pasta atual (`/meu-projeto`)
    - `/app` → pasta dentro do container
- Dentro do container:
    
    ```bash
    /app
     ├── index.js
     ├── package.json
    ```
    
    **É a MESMA pasta**, não é uma cópia.
    

Se você alterar algo no seu computador, isso aparece **instantaneamente dentro do container**.

Características:

- acesso direto ao filesystem do host
- alterações refletem imediatamente
- depende da estrutura do host

Uso típico:

- desenvolvimento local
- edição de código em tempo real
- hot reload

Comandos

- Usar bind mount:
    
    ```bash
    docker run -v /caminho/no/host:/caminho/no/container <imagem>
    ```
    
    Exemplo:
    
    ```bash
    docker run -v $(pwd):/app node
    ```
    
- Forma moderna (mais explícita):
    
    ```bash
    docker run --mount type=bind,source=/caminho/host,target=/caminho/container <imagem>
    ```
    
- Usar bind mount definindo working directory
    
    O `-w` define o diretório de trabalho inicial dentro do container.
    
    Sem o `-w` o container inicia no diretório padrão (definido pela imagem, geralmente `/`)
    
    ```bash
    docker run -it -v $(pwd):/app -w /app node
    ```
    
    - `v $(pwd):/app`
        - pega sua pasta atual
        - conecta dentro do container em `/app`
    - `-w /app`
        - entra direto na pasta `/app`
        - como se tivesse feito um `cd /app`
    - `-it`
        - abre terminal interativo
    - Resultado:
        
        Você está dentro do container **vendo e usando os arquivos do seu PC**.
        

### 17.3 Distributed Storage

Em ambientes distribuídos (clusters), o armazenamento precisa ser acessível por múltiplos containers em diferentes máquinas.

Isso leva ao uso de **storage distribuído**, como:

- sistemas de arquivos em rede (NFS)
- volumes provisionados em cloud
- soluções integradas com orquestradores

Exemplo em produção; containers em diferentes nós acessando o mesmo volume

Integração com ambientes de orquestração como Kubernetes:

- o storage é abstraído
- utiliza conceitos como **Persistent Volumes (PV)** e **Persistent Volume Claims (PVC)**
- desacopla completamente o armazenamento da infraestrutura física

## 18. Como devem funcionar logs em containers

O gerenciamento de logs em aplicações containerizadas segue um princípio fundamental definido pelo The Twelve-Factor App, especificamente no fator **XI — Logs**.

### 18.1 Princípio do Twelve-Factor (Logs)

A recomendação central é:

> A aplicação não deve gerenciar seus próprios logs como arquivos.
> 

Em vez disso:

- a aplicação deve escrever logs diretamente na saída padrão
- o ambiente (infraestrutura) é responsável por coletar e processar esses logs

### 18.2 Fluxo de logs em containers

Em um container, os logs são emitidos através dos streams padrão do sistema operacional:

- **stdin (0)** → entrada padrão
- **stdout (1)** → saída padrão (logs normais)
- **stderr (2)** → saída de erro

Como isso funciona na prática:

A aplicação roda como **processo principal do container (PID 1)** e:

- tudo que ela imprime no `stdout` vira log
- erros vão para `stderr`
- o Docker captura esses fluxos automaticamente

### 18.3 Separação de responsabilidades

Esse modelo separa claramente dois papéis:

- Aplicação
    
    Responsável por:
    
    - gerar logs
    - escrever em `stdout` / `stderr`
    - não se preocupar com armazenamento ou rotação
- Infraestrutura (Log Aggregation)
    
    Responsável por:
    
    - coletar logs dos containers
    - armazenar logs
    - indexar e permitir busca
    - criar dashboards e alertas

### 18.4 Log Aggregation (Centralização de logs)

Em ambientes reais (principalmente com múltiplos containers), os logs são enviados para ferramentas de agregação.

Exemplos comuns:

- Fluentd → coleta e envia logs
- Grafana → visualização
- Loki → armazenamento de logs
- Elasticsearch → indexação
- Kibana → dashboards

### 18.5 Arquitetura típica de logs

Um fluxo comum em produção:

```
Container → 
stdout/stderr → 
Docker → 
Log driver → 
Collector (Fluentd) → 
Storage (Loki / Elasticsearch) → 
Visualização (Grafana / Kibana)
```

### 18.6 Por que não usar arquivos dentro do container?

Gravar logs em arquivos dentro do container é uma prática **não recomendada**, porque:

- containers são **efêmeros** (podem ser destruídos a qualquer momento)
- logs podem ser perdidos
- dificulta centralização e análise
- não escala em ambientes distribuídos

Em arquitetura moderna, logs são tratados como **stream contínuo de eventos**, não como arquivos locais.

## 19. Docker Networking

O **Docker Networking** é o mecanismo responsável por permitir a comunicação entre:

- containers
- host (máquina local)
- serviços externos

Ele abstrai a complexidade de rede e fornece diferentes modelos para atender cenários como:

- aplicações simples locais
- microsserviços
- ambientes distribuídos

### 19.1 Conceito fundamental

Por padrão, cada container:

- possui sua própria **interface de rede isolada**
- recebe um **endereço IP interno**
- pode se comunicar com outros containers dependendo da rede configurada

Ou seja, containers não se comunicam automaticamente — isso depende da rede.

O Docker fornece diferentes drivers de rede, cada um com um propósito específico.

### 19.2 Tipos de redes no Docker

- **Rede Bridge (padrão e preferível sempre que possível)**
    
    É a rede padrão do Docker em ambientes locais.
    
    - containers na mesma rede bridge conseguem se comunicar
    - comunicação via IP interno ou nome do container (DNS interno)
    - isolamento em relação ao host (com exceções via port mapping)
    
    ```
    Container A → Container B (mesma bridge)
    ```
    
    Por padrão, ao instalar o docker, vai ter uma interface de rede no host chamado `docker0` que é uma Bridge padrão para todos os containers que rodam sem uma Bridge especificada. Por padrão ela não resolve nomes mas em Bridges personalizadas é possível se comunicar por nomes.
    
    Uso comum
    
    - desenvolvimento local
    - aplicações simples
- **Rede Host (não recomendado)**
    
    Nesse modo, o container compartilha a rede do host.
    
    - não há isolamento de rede
    - o container usa diretamente a porta do host
    
    Características
    
    - melhor performance (sem NAT)
    - menor isolamento
    
    Quando usar
    
    - aplicações que precisam de alta performance de rede
    - casos específicos (monitoramento, proxies, etc.)
- **Rede None**
    
    O container não possui rede.
    
    - sem acesso externo
    - sem comunicação com outros containers
    
    Uso
    
    - testes
    - cenários altamente isolados
- **Rede Overlay**
    
    Usada em ambientes distribuídos (clusters).
    
    - permite comunicação entre containers em diferentes hosts
    - base para orquestradores como:
    - Kubernetes
    
    Uso
    
    - microsserviços
    - aplicações em cluster

### 19.3 Port Mapping (Exposição de portas)

Por padrão, containers não expõem portas para fora.

Para acessar um serviço, é necessário mapear portas:

```bash
docker run -p 8080:80 nginx
```

Isso significa:

- porta **8080 (host)** → porta **80 (container)**

O container continua isolado — apenas uma porta específica é exposta.

É possível acessar no navegador: `http://localhost:8080`.

- **Porta do Container:**
    
    A aplicação dentro do container (NGINX, neste caso) está configurada para usar a porta **80** por padrão.
    
- **Porta do Host:**
    
    O computador precisa saber para onde encaminhar os pedidos feitos à porta **8080**.
    
- **Mapeamento:**
    
    O Docker faz o roteamento de dados entre a porta 8080 do host e a porta 80 do container. Isso permite que você acesse o servidor do container externamente.
    

### 19.4 DNS interno do Docker

O Docker possui um sistema de **resolução de nomes interno**.

Dentro da mesma rede:

- containers podem se comunicar pelo **nome do container**
- não é necessário usar IP diretamente

Exemplo

```
api → chama → banco
```

`api` pode acessar `banco:5432`

Isso é essencial para:

- microsserviços
- docker-compose
- desacoplamento entre serviços

### 19.5 Redes customizadas

Criar redes próprias melhora organização e comunicação:

```bash
docker network create minha-rede
```

Vantagens:

- isolamento entre grupos de containers
- comunicação via nome (DNS interno mais eficiente)
- melhor controle de arquitetura

### 19.6 Comunicação entre containers

Para que containers se comuniquem:

- devem estar na **mesma rede**
- ou ter regras específicas configuradas

Cenário típico (backend + banco)

```
[API] → [Database]
```

- ambos na mesma rede
- API acessa banco pelo nome: `db:5432`

### 19.7 Conexão com Docker Compose

O **docker-compose** cria automaticamente uma rede para os serviços.

Exemplo:

```yaml
services:
  api:
  db:
```

automaticamente:

- ambos ficam na mesma rede
- podem se comunicar pelo nome (`db`, `api`)

## 20. CLI - Comandos de gerenciamento de redes

O Docker fornece comandos para **criar, visualizar, inspecionar e conectar containers a redes**, permitindo controlar a comunicação entre serviços.

1. Lista todas as redes disponíveis no Docker.
    
    ```bash
    docker network ls
    ```
    
    - inclui redes padrão (`bridge`, `host`, `none`)
    - inclui redes criadas pelo usuário
    - mostra informações básicas como ID, driver e nome
2. Cria uma nova rede.
    
    ```bash
    docker network create <rede>
    ```
    
    Por padrão:
    
    - utiliza o driver `bridge`
    - cria uma rede isolada com DNS interno
    
    Ideal para conectar múltiplos containers que precisam se comunicar.
    
3. Cria uma rede especificando o driver.
    
    ```bash
    docker network create -d <driver> <rede>
    ```
    
    Exemplos de drivers:
    
    - `bridge` → redes locais
    - `overlay` → comunicação entre múltiplos hosts
    - `host` → usa rede do host
    - `none` → sem rede
    
    Permite adaptar a rede ao tipo de arquitetura.
    
4. Cria uma rede com configuração de IP personalizada.
    
    ```bash
    docker network create --subnet <subnet> <rede>
    ```
    
    Exemplo:
    
    ```bash
    docker network create --subnet 172.18.0.0/16 minha-rede
    ```
    
    - define faixa de IP da rede
    - útil em ambientes corporativos ou integrações específicas
5. Conecta um container já existente a uma rede.
    
    ```bash
    docker network connect <rede> <container-id>
    ```
    
    - permite que um container participe de **múltiplas redes**
    - útil para cenários como API conectando em redes diferentes (ex: frontend + banco)
6. Remove um container de uma rede.
    
    ```bash
    docker network disconnect <rede> <container-id>
    ```
    
    - o container perde comunicação com os serviços daquela rede
7. Conecta um container a uma rede com um **alias (nome alternativo)**.
    
    ```bash
    docker network connect --alias=<nome> <rede> <container-id>
    ```
    
    - o alias funciona como um **nome DNS adicional dentro da rede**
    - outros containers da mesma rede podem acessar usando esse nome
    - funciona em **redes definidas pelo usuário (user-defined networks)**
8. Executa um container já conectado a uma rede específica.
    
    ```bash
    docker run --network <rede> -it <container> sh
    ```
    
    - permite testar comunicação entre containers
    - muito usado para debug (ex: ping, curl, conexão com banco)
9. Executa um container expondo portas para acesso externo.
    
    ```bash
    docker run -p <porta-host>:<porta-container> <imagem>
    ```
    
    Exemplo:
    
    ```bash
    docker run -p 8080:80 nginx
    ```
    
    - conecta o container com o mundo externo
    - permite acesso via navegador ou API
10. Inspeciona detalhes de uma rede.
    
    ```bash
    docker network inspect <rede>
    ```
    
    - mostra containers conectados
    - exibe IPs internos
    - mostra configuração da rede e driver
    
    Muito usado para **debug de comunicação**.
    
11. Remove uma rede.
    
    ```bash
    docker network rm <rede>
    ```
    
    - remove a rede especificada
    - falha se houver containers conectados
12. Remove redes não utilizadas.
    
    ```bash
    docker network prune
    ```
    
    - remove todas as redes que não estão em uso
    - útil para limpeza do ambiente

## 21. Build de imagens - Dockerfile

O processo de build de imagens é um dos **pontos centrais do DevOps**, pois acontece diretamente nas **pipelines de CI/CD**.

É nesse momento que sua aplicação é empacotada junto com:

- dependências
- configurações
- ambiente de execução

O resultado é uma **imagem versionada e pronta para ser executada em qualquer ambiente**.

Essa padronização elimina o problema clássico: *“na minha máquina funciona”*.

### 21.1 Importância da otimização

A forma como você escreve o Dockerfile **impacta diretamente o tamanho e eficiência da imagem**.

- em desenvolvimento → imagens maiores são aceitáveis
- em produção → devem ser **otimizadas ao máximo**

Isso influencia diretamente:

- tempo de build
- tempo de deploy
- consumo de CPU/memória
- tempo de download (pull)
- superfície de ataque (segurança)

### 21.2 Dockerfile

O **Dockerfile** é um arquivo de texto que define **como uma imagem será construída** que, posteriormente, será usada para criar um container.

Ele funciona como uma **receita declarativa**, onde cada instrução cria uma camada (layer) na imagem.

O Dockerfile não é apenas um script de build, ele é a **definição da infraestrutura da aplicação como código**.

**Principais instruções:**

- `FROM` → define a imagem base
    - imagens base maiores geram imagens finais maiores
- `RUN` → executa comandos durante o build
- `COPY` / `ADD` → copia arquivos para a imagem
- `WORKDIR` → define diretório de trabalho
- `ENV` → define variáveis de ambiente
- `EXPOSE` → documenta a porta utilizada
- `CMD` → define o comando padrão (pode ser sobrescrito no `docker run`). Padrão, mas flexível (pode ser substituído)
- `ENTRYPOINT` → define o comando principal (não é sobrescrito facilmente). Mais rígido, usado quando o container deve sempre executar algo específico
- `LABEL` → adiciona metadados à imagem
- `ARG` → define variáveis disponíveis apenas no momento do build

Exemplo:

```docker
FROM node:18-alpine

LABEL maintainer="cauany"

WORKDIR /app

COPY app.js .

EXPOSE 3000

CMD ["node", "app.js"]
```

A **ordem das instruções importa**, pois impacta diretamente o cache, o tamanho final da imagem. Além de que é lido de cima para baixo, então a ordem deve ser a que mais faz sentido.

O Dockerfile é essencial porque:

- garante **reprodutibilidade do ambiente**
- documenta como a aplicação roda
- automatiza o processo de build
- permite versionamento da infraestrutura

### 21.3 Cache de build do Docker

O Docker utiliza cache para acelerar builds.

Cada instrução do Dockerfile gera uma camada.

Se nada mudou naquela camada:

- o Docker reutiliza o cache
- o build fica mais rápido

A ordem das instruções define a eficiência do cache.

Boas práticas:

- coloque instruções que mudam menos no início, assim eles não serão executados tantas vezes como os comandos que sempre mudam
- coloque código da aplicação (que muda mais) no final, assim evita executar os códigos que vem antes e normalmente não mudam
- evite copiar tudo (`COPY . .`) muito cedo

Exemplo de otimização

```docker
COPY package.json .
RUN npm install

COPY . .
```

Assim, o `npm install` só roda novamente se o `package.json` mudar.

### 21.4 CLI - Build e execução

- **Construir uma imagem:**
    
    ```bash
    docker build -t nodeapp:0.1 .
    ```
    
    - `t` → nomeia a imagem (`nome:versão`)
    - `.` → contexto do build (diretório atual)
    - se a imagem base não existir → o Docker faz `pull` automaticamente
    - o build segue as instruções do Dockerfile
- **Executar a imagem:**
    
    ```bash
    docker run nodeapp:0.1
    ```
    

### 21.5 Variáveis de ambiente

Baseado no princípio III do **Twelve-Factor App (Config)**: Configurações devem ser externas ao código.

Sua aplicação deve rodar em múltiplos ambientes:

- desenvolvimento
- homologação
- produção

sem alterar o código

Isso é feito usando variáveis de ambiente.

Exemplo:

```bash
docker run -e PORT=5000 nodeapp:0.1
```

Permite mudar comportamento da aplicação apenas alterando configuração.

### 21.6 Build arguments (ARG)

Os **ARGs** são variáveis utilizadas apenas durante o build da imagem.

Exemplo no Dockerfile

```docker
ARG VERSION
ENV VERSION=${VERSION:-1.0.0}
```

Passando argumento no build

```bash
docker build --build-arg VERSION=1.1.0 -t nodeapp:0.1 .
```

Se não for informado:

```bash
docker build -t nodeapp:0.1 .
```

Usa o valor padrão (`1.0.0`)

Diferença importante:

- `ARG` → só existe no build
- `ENV` → existe no runtime (container)

### 21.7 Non-privileged users

Por padrão, containers rodam como **root**, o que é um risco de segurança.

Boa prática é criar e usar um usuário não privilegiado:

```docker
RUN adduser -D appuser
USER appuser
```

Benefício:

- reduz riscos de segurança
- segue boas práticas de produção

### 21.8 Volume no Dockerfile

É possível declarar volumes no Dockerfile:

```docker
VOLUME /data
```

Observação importante:

- define um ponto de persistência
- mas geralmente é mais controlado via `docker run` ou `docker-compose`

### 21.9 Healthcheck

Permite verificar se o container está saudável.

```docker
HEALTHCHECK CMD curl --fail http://localhost:3000 || exit 1
```

Benefício:

- monitoramento automático
- integração com orquestradores

### 21.10 .dockerignore

Arquivo que define o que **não deve ser enviado para o build**.

Exemplo:

```
node_modules
.git
.env
```

Benefício:

- reduz tamanho da imagem
- melhora performance do build
- evita vazamento de dados sensíveis

### 21.10 Boas práticas

1. Mantenha os containers *ephemerals,* isto é, que você possa parar, reiniciar e ele continue funcionando sem maiores problemas.
2. Seguir o princípio 6 do 12 factor app. O processo deve ser stateless, e qualquer persistência precisa ser feito em alguma aplicação que mantém o estado, mais comumente uma database.
3. Não inclua arquivos desnecessários no seu Dockerfile, isso pode resultar em falhas de segurança e aumento no tamanho da imagem.
4. Use .dockerignore para evitar "lixo" no Dockerfile.
5. Use multi-staging para otimizar o tamanho da imagem.
6. Não instale pacotes desnecessários.
7. Desacople as aplicações. Nunca usar um container para mais de um objetivo. Por exemplo, o Wordpress deve rodar em um container, enquanto a database roda em outro, nunca ambos em um container.
8. Minimize o número de camadas, isso geralmente otimiza o tamanho da imagem.
9. Use e abuse da camada de cache do Docker.

### 21.11 Multi-staging

**Multi-stage build** é uma estratégia para **reduzir o tamanho da imagem final**, separando o processo de **build** do ambiente de **runtime**.

Em muitas linguagens (principalmente compiladas), o processo segue:

```
código fonte → build → binário final
```

Exemplo:

```
app.go → go build → main (binário)
```

O problema:

- o build precisa de várias ferramentas (compilador, libs, etc.)
- mas o runtime **não precisa disso**

Solução com multi-stage:

Você divide o Dockerfile em **múltiplas etapas (stages)**:

1. **Stage de build (builder)**
    - contém compiladores e ferramentas
2. **Stage final (runtime)**
    - contém apenas o necessário para rodar a aplicação

Exemplo:

```docker
FROM golang:1.18-bullseye AS builder

WORKDIR /app

COPY app.go .

RUN go mod init main && \
    go build -o main

# Imagem final mínima
FROM scratch

EXPOSE 80

COPY --from=builder /app/main /main

CMD ["/main"]
```

Stage 1 build: usa imagem completa (`golang`), compila o código  egera o binário (`main`)

Stage 2 runtime: usa imagem mínima (`scratch`), não tem compilador, nem libs extras e copia apenas o binário final

O Resultado é imagem muito menor, mais segura (menos dependências) e mais rápida para deploy

`scratch` é uma imagem vazia, funciona melhor com binários estáticos (como Go). Para outras linguagens, pode-se usar:

- `alpine`
- `distroless`

## **22. CLI - Criando uma Imagem Personalizada**

1. **Criar um arquivo `Dockerfile`**
    
    ```
    FROM ubuntu
    RUN apt-get update && apt-get install -y curl
    CMD ["bash"]
    ```
    
2. **Construir a imagem**
    
    ```bash
    docker build -t minha-imagem .
    ```
    
3. **Rodar o container**
    
    ```bash
    docker run -it minha-imagem
    ```
    

## 23. Tags

As **tags** são usadas para **versionar e identificar imagens Docker**.

Formato:

```
<nome-da-imagem>:<tag>
```

Exemplos:

```bash
node:18
node:18-alpine
nginx:1.25.3
minha-api:v1.0.0
```

### 23.1 Ideia principal

A **tag funciona como a versão da imagem**.

Sem ela, o Docker assume automaticamente:

```bash
latest
```

Exemplo:

```bash
docker run node
```

é equivalente a:

```bash
docker run node:latest
```

### 23.2 Problema do `latest`

`latest` **não significa a versão mais recente estável**, apenas a última enviada com essa tag.

Isso pode causar:

- inconsistência entre ambientes
- quebra de aplicação
- dificuldade de reprodução

**Boa prática:** evitar `latest` em produção

### 23.3 Versionamento (SemVer)

É comum usar **Semantic Versioning (SemVer)**:

```
MAJOR.MINOR.PATCH
```

- MAJOR
    
    Mudanças incompatíveis (breaking changes)
    
    ```
    v2.0.0
    ```
    
- MINOR
    
    Novas funcionalidades compatíveis
    
    ```
    v1.3.0
    ```
    
- PATCH
    
    Correções de bugs
    
    ```
    v1.3.1
    ```
    

### 23.4 Tags compostas (muito usadas)

Você pode enriquecer a tag com mais contexto:

```bash
minha-api:v1.3.0
minha-api:v1.3.0-alpine
minha-api:v1.3.0-prod
minha-api:v1.3.0-20260323
```

### 23.5 Tags com commit (rastreabilidade)

Muito comum em CI/CD:

```bash
minha-api:v1.3.0-abc123
```

onde `abc123` é o hash do commit

Fluxo:

```
commit → build → tag → push
```

Isso permite:

- rastrear exatamente qual código está rodando
- facilitar rollback
- auditar deploys

### 23.6 CLI - Tags

- Como criar uma imagem com tag
    
    Durante o build:
    
    ```bash
    docker build -t minha-api:v1.0.0 .
    ```
    
- Como rodar uma imagem com tag
    
    ```bash
    docker run minha-api:v1.0.0
    ```
    
- Criar múltiplas tags para a mesma imagem
    
    ```bash
    docker tag minha-api:v1.0.0 minha-api:latest
    ```
    
    - `minha-api:v1.0.0` → **imagem original (já existe)**
    - `minha-api:latest` → **nova tag que você está criando**
    
    Resultado:
    
    A mesma imagem agora pode ser acessada de duas formas:
    
    ```
    minha-api:v1.0.0
    minha-api:latest
    ```
    

## 24. Exportando e importando uma imagem (como .tar)

Em algumas situações, você pode precisar **transferir uma imagem Docker entre máquinas** sem usar um registry. Para isso, você pode **exportar a imagem para um arquivo `.tar`** e depois importá-la em outro host.

### 24.1 Exportando a imagem

Para salvar uma imagem Docker em um arquivo `.tar`:

```bash
docker image save -o nettools.tar nettools:latest
```

- `o nettools.tar` → arquivo de saída
- `nettools:latest` → imagem que será exportada
- O arquivo `.tar` contém **todas as camadas e metadados da imagem**

Você também pode usar `tar` para inspeção rápida:

```bash
tar tvf nettools.tar
```

- Lista o conteúdo do arquivo `.tar`
- Útil para verificar se o arquivo foi gerado corretamente

### 24.2 Transferindo a imagem para outro host

Depois de criar o `.tar`, você pode copiar para outro computador via `scp`, `rsync`, pendrive, etc.

Exemplo usando `scp`:

```bash
scp nettools.tar usuario@ip_remoto:/caminho/destino/
```

- Substitua `usuario` e `ip_remoto` pelo host de destino
- `/caminho/destino/` é onde o arquivo será armazenado

### 24.3 Importando a imagem em outro host

Para carregar a imagem exportada em outro Docker host:

```bash
docker image load -i nettools.tar
```

- `i nettools.tar` → arquivo `.tar` que contém a imagem
- Após o load, a imagem estará disponível localmente:

```bash
docker images
```

- Você pode rodar o container normalmente:

```bash
docker run -it nettools:latest
```

### 24.4 Observações importantes

1. **`docker save` vs `docker export`**:
    - `docker save` → exporta **a imagem inteira** (camadas e histórico)
    - `docker export` → exporta apenas **o filesystem de um container em execução** (sem histórico nem camadas)
2. O arquivo `.tar` pode ser grande, dependendo do tamanho da imagem.
3. Ideal para ambientes sem acesso a registries ou para backup de imagens específicas.

## 25. Push de imagens para o Docker Hub

O **push** é o processo de enviar uma imagem Docker do seu computador local para um **registry remoto**, permitindo que ela seja compartilhada e utilizada em outros ambientes, como produção ou CI/CD.

O **Docker Hub** é o **registry público padrão** do Docker, mas você também pode usar registries privados (AWS ECR, GCP Artifact Registry, Azure Container Registry, etc.).

### 25.1 Passo 1: Autenticar no Docker Hub

Antes de enviar a imagem, é necessário autenticar:

```bash
docker login
```

- Você será solicitado a informar:
    - **usuário**
    - **senha** ou **token de acesso**
- Após autenticação bem-sucedida, o Docker salva suas credenciais localmente.

### 25.2 Passo 2: Taggear a imagem

O Docker Hub exige que a imagem tenha o **nome do usuário/organização** como prefixo:

```bash
docker tag minha-api:v1.0.0 meu-usuario/minha-api:v1.0.0
docker tag minha-api:v1.0.0 meu-usuario/minha-api:latest
```

> Explicação:
> 
> - `meu-usuario/minha-api:v1.0.0` → versão específica
> - `meu-usuario/minha-api:latest` → “apelido” para a versão mais recente
> - Ambos apontam para a **mesma imagem local**

### 25.3 Passo 3: Enviar a imagem (push)

Para enviar a imagem para o Docker Hub:

```bash
docker push meu-usuario/minha-api:v1.0.0
docker push meu-usuario/minha-api:latest
```

- Cada push envia a imagem (ou apenas as **camadas novas**) para o registry
- Se a imagem já existe no registry, o Docker só envia o que mudou
- Agora qualquer máquina com Docker pode fazer:

```bash
docker pull meu-usuario/minha-api:latest
```

### 25.4 Boas práticas

1. Sempre **use tags específicas** (`v1.0.0`, `v1.1.0`) para deploys, garantindo rastreabilidade.
2. `latest` é útil para desenvolvimento e testes, **não confie em `latest` para produção**.
3. Mantenha imagens **otimizadas** antes de enviar (reduz tempo de push e consumo de banda).
4. Configure `.dockerignore` para **não enviar arquivos desnecessários** (node_modules, logs, build temporário).
5. Em ambientes corporativos, considere **registries privados** para controlar acesso e segurança.

## 26. Docker Compose

O **Docker Compose** é uma ferramenta para **definir e executar aplicações multi-container** de forma **declarativa**.

Em vez de vários comandos `docker run`, você descreve tudo em um único arquivo: `docker-compose.yml`

O Docker Compose permite definir:

- containers (services)
- imagens
- volumes
- redes
- variáveis de ambiente
- dependências entre serviços

Ou seja, **tudo necessário para subir a aplicação**

o docker-compose.yml É UM arquivo declarativo que substitui vários comandos `docker run`.

YAML é sensível à identação **use 2 espaços ou configure o TAB para ser 2 espaços.**

Docker Compose = transformar vários `docker run` em um **arquivo declarativo versionável**

**Dockerfile** → define **como construir uma imagem**

**Docker Compose** → define **como rodar vários containers juntos**

**Quando usar:**

- aplicações com múltiplos serviços (frontend + backend + banco)
- ambiente de desenvolvimento local
- testes integrados
- simular produção localmente

### 26.1 Exemplo básico

```yaml
version: '3.8'

services:
  frontend:
    container_name: frontend
    image: nginx
    ports:
      - "8080:80"

  backend:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - VERSION=v1.2.0
    environment:
      - NODE_ENV=production
    ports:
      - "3000:3000"

  database:
    image: mysql:8
    environment:
      - MYSQL_ROOT_PASSWORD=root
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

- `version`: Define a versão do schema do Compose
- `services`: Onde você define cada container da aplicação
    
    Ex:
    
    - frontend
    - backend
    - database
- `image`: Imagem que será utilizada
    
    ```yaml
    image: nginx
    ```
    
- `build`: Permite construir a imagem via Dockerfile
    
    ```yaml
    build:
      context: .
      dockerfile: Dockerfile
    ```
    
- `ports`: Mapeamento de portas
    
    ```yaml
    "HOST:CONTAINER"
    ```
    
- `environment`: Variáveis de ambiente
    
    ```yaml
    environment:
      - NODE_ENV=production
    ```
    
- `volumes`: Persistência de dados
- `depends_on`: Define dependência entre serviços
    
    ```yaml
    depends_on:
      - database
    ```
    

## 27. CLI - Docker Compose

 Hoje o padrão moderno é:

```bash
docker compose
```

(não precisa do hífen `docker-compose`)

- Subir os serviços
    
    ```bash
    docker compose up
    ```
    
    Modo background:
    
    ```bash
    docker compose up -d
    ```
    
- Parar serviços
    
    ```bash
    docker compose stop
    ```
    
- Iniciar novamente
    
    ```bash
    docker compose start
    ```
    
- Derrubar tudo (containers + rede)
    
    ```bash
    docker compose down
    ```
    
- Build das imagens
    
    ```bash
    docker compose build
    ```
    
- Ver logs
    
    ```bash
    docker compose logs
    ```
    
- Executar comando em container
    
    ```bash
    docker compose exec backend bash
    ```
    

## 28. Docker Events

O Docker fornece um mecanismo para **monitorar eventos em tempo real** que acontecem no daemon, como a criação, início, parada ou remoção de containers, imagens, volumes e redes.

Isso é útil para:

- **Auditoria e monitoramento**
- **Integração com sistemas de logging**
- **Automação e triggers em pipelines**
- **Debug em tempo real**

### 28.1 Comando básico

Para observar eventos do Docker em tempo real:

```bash
docker events
```

- Mostra eventos de **containers, imagens, volumes e redes**
- Atualiza à medida que acontecem

### 28.2 Filtrando eventos

É possível filtrar eventos para focar apenas no que interessa:

```bash
docker events --filter 'event=start'
```

- `event=start` → mostra apenas quando containers são iniciados

Outros exemplos de filtros:

- `event=stop` → quando containers param
- `event=destroy` → quando containers são removidos
- `type=container` → apenas eventos de containers
- `type=image` → apenas eventos de imagens

Você pode combinar filtros:

```bash
docker events --filter 'event=stop' --filter 'type=container'
```

### 28.3 Saída de exemplo

Um evento típico exibido pelo comando:

```
2026-03-24T11:02:15.123456789Z container start 8a1c3d5f9b7e (image=nginx:latest, name=webserver)
```

Significado:

- `2026-03-24T11:02:15.123456789Z` → timestamp do evento
- `container start` → tipo de evento
- `8a1c3d5f9b7e` → ID do container
- `(image=nginx:latest, name=webserver)` → detalhes adicionais

### 28.4 Uso avançado

Você pode **redirecionar eventos para scripts** para automação:

```bash
docker events | while read event; do
  echo "Novo evento: $event"
done
```

- Útil para **integrar com alertas**, pipelines ou sistemas de auditoria
- Pode ser usado em conjunto com **loggers** como `Fluentd`, `ELK` ou `Grafana Loki`

### 28.5 Observações

- `docker events` se conecta ao **daemon do Docker**, então precisa de permissões adequadas
- Em ambientes **orquestrados**, como Kubernetes, os eventos do Docker podem ser complementados pelos eventos do orchestrator
- Permite ter **visibilidade completa do ciclo de vida dos containers** sem acessar cada container individualmente