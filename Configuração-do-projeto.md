O projeto utiliza as seguintes tecnologias:
.NET Core 2.0 + Docker + DI + DDD + Dapper + JWT

Projeto serve para localizar amigos mais próximos, pré cadastrados em uma base com posição (x,y), como autenticação foi utilizado JWT(Json Web Tokens). O Docker foi incorporado para facilitar o deploy do microserviço e posteriormente utilizar o AKS (Azure Kubernetes Service) para orquestrar e escalar horizontalmente o mesmo, também pode ser utilizado o deployment Blue Green como prática.


Etapas para configuração da API.

1. Gerar os databases e rodar os scripts que estão no projeto Scripts;
2. Build em todos os projetos;
3. Executar a APICloseFriends;
4. Com isso teremos dois endereços um para a autenticação http://localhost/api/authentication e outro para obter os amigos mais próximos http://localhost/api/closefriends/getfriends/{x}/{y};
5. Na solution existe um console application que testa a API, ConsoleAppCloseFriends.
