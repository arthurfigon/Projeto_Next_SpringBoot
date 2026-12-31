# Projeto Next Spring Boot

A aplicação inicia em `src/main/java/com/sysorkole/Springleaf/Application.java`. A configuração de `src/main/resources/application-sysor.properties` usa H2 em memória. No JDK 11, `sh mvnw test` exercita o contexto.

Para conferir a consulta em `GET /contas/{id}`, compare um identificador existente com outro ausente. Observe o status e o corpo recebidos pelo cliente. O resultado de uma consulta ao repositório e o status HTTP são verificações separadas.

**Alcance e reversão** — mudanças no serviço de contas atingem consumidores da consulta. Repita os dois casos na versão anterior com os mesmos dados de inicialização para isolar uma alteração no contrato.
