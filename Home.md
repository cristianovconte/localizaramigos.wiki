O projeto utiliza as seguintes tecnologias: .NET Core 2.0 + Docker + DI + DDD + Dapper + JWT

Projeto serve para localizar amigos mais próximos, pré cadastrados em uma base com posição (x,y), como autenticação foi utilizado JWT(Json Web Tokens). O Docker foi incorporado para facilitar o deploy do microserviço e posteriormente utilizar o AKS (Azure Kubernetes Service) para orquestrar e escalar horizontalmente o mesmo, também pode ser utilizado o deployment Blue Green como prática.

[Configuração do projeto](https://github.com/cristianovconte/localizaramigos/wiki/Configura%C3%A7%C3%A3o-do-projeto)
