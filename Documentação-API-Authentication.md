A API Authentication utiliza como tecnologia JWT (Json Web Tokens) para autenticação. Está configurado como tempo de expiração do token 2 minutos.

* Nome: AuthenticationController
* Caminho: http://localhost/api/authentication
* Arquivo configuração: appsettings.json
* Chave configuração: TokenConfigurations
* Database: AuthenticationDB
* Tabela: Users
* Campos:
UserID (string) - Campo com o a descrição de usuário, AccessKey (string) - Campo com a senha do usuário


Tipo: POST

Request:
`{"userid":"usuario123","accesskey":"senha123"}`

Response OK:

`{
    "authenticated": true,
    "created": "2018-05-20 22:02:37",
    "expiration": "2018-05-20 22:04:37",
    "accessToken": "",
    "message": "OK"
}
`

Response NOK:

`{
authenticated = false,
message = "Falha ao autenticar"
};`

Response Exceção:

`{
 authenticated = false,
 message = "Ocorreu alguma excessão",
 exception = ""
};`
