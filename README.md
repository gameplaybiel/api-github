# API de Consumo do GitHub
Este projeto fornece uma API REST que consome a API do GitHub e retorna informações de repositórios públicos do usuário autenticado.

## Funcionalidades
- Listar todos os repositórios públicos de um usuário do GitHub.
- Retorna id, html_url e se o repositório é privado ou não.

## Tecnologias
- Java 17
- Spring Boot
- Spring Web
- Spring WebClient
- Spring HTTP Interface (@HttpExchange / HttpServiceProxyFactory)
- Jackson para serialização JSON

## Como Usar

1. Clone o repositório:
```bash
  git clone https://github.com/seu-usuario/api-github.git
  cd api-github
```

2. Compile e rode o projeto:
```bash
    ./mvnw spring-boot:run
```
O servidor vai rodar no http://localhost:8083.

3. Consumindo o endpoint /v1/repos:
```bash
  curl -H "token: SEU_GITHUB_TOKEN" http://localhost:8083/v1/repos
```

4. Exemplo de resposta:
```
    [
        {
        "id": "855151022",
        "html_url": "https://github.com/gameplaybiel/algoritmos_java",
        "private": false
        },
        {
        "id": "866147003",
        "html_url": "https://github.com/gameplaybiel/alunos_restAPI",
        "private": false
        }
    ]
```
5. Estrutura do Projeto
- GithubController: expõe o endpoint /v1/repos.
- RepositoryResponse: record para mapear os dados do repositório.
- GithubClient: interface que define os endpoints da API do GitHub.
- GithubClientConfig: configuração do WebClient e HttpServiceProxyFactory para consumo da API.

## Autenticação
- Use um token pessoal do GitHub (ghp_...) no header token.
- O token deve ser enviado em todos os requests para /v1/repos.

## Referências:
Link: https://youtu.be/clYmEGkgSb4?si=0LSvfukYFnmKv8kB