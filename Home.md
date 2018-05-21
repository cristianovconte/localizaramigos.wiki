LocalizarAmigos V1

O projeto utiliza as seguintes tecnologias: .NET Core 2.0 + Docker + DI + DDD + Dapper + JWT

Projeto serve para localizar amigos mais próximos, pré cadastrados em uma base com posição (x,y), como autenticação foi utilizado JWT(Json Web Tokens). O Docker foi incorporado para facilitar o deploy do microserviço e posteriormente utilizar o AKS (Azure Kubernetes Service) para orquestrar e escalar horizontalmente o mesmo, como prática de deployment será utilizado o Blue Green.

1. [Configuração do projeto](https://github.com/cristianovconte/localizaramigos/wiki/Configura%C3%A7%C3%A3o-do-projeto)
2. [Documentação API Authentication](https://github.com/cristianovconte/localizaramigos/wiki/Documenta%C3%A7%C3%A3o-API-Authentication)
3. [Documentação API CloseFriends](https://github.com/cristianovconte/localizaramigos/wiki/Documenta%C3%A7%C3%A3o-API-CloseFriends)
4. [Log dos cálculos](https://github.com/cristianovconte/localizaramigos/wiki/Log-dos-calculos)