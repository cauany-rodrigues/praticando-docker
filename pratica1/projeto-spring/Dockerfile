FROM maven:3.8.7-eclipse-temurin-17 AS build
WORKDIR /app
# copiar apenas arquivos essenciais para aproveitar cache de camadas
COPY pom.xml mvnw ./
RUN if [ -f mvnw ]; then chmod +x mvnw; fi
COPY src ./src
# build não interativo (-B) e sem testes para acelerar
# usar o Maven que já está presente na imagem base para evitar problemas com mvnw
RUN mvn -B -DskipTests package

FROM eclipse-temurin:17-jre-jammy
# instalar curl e criar usuário em uma única camada (limpa cache do apt)
RUN apt-get update \
	&& apt-get install -y --no-install-recommends curl \
	&& rm -rf /var/lib/apt/lists/* \
	&& adduser --system --group appuser
WORKDIR /app
# copiar qualquer JAR gerado do estágio de build e normalizar o nome
COPY --from=build /app/target/*.jar /app/
# mover JAR (se presente) e garantir permissões em uma única camada
RUN if ls /app/*.jar 1> /dev/null 2>&1; then mv /app/*.jar /app/app.jar; fi \
	&& chown -R appuser:appuser /app
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java","-jar","/app/app.jar"]