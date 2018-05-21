A API CloseFriends precisa receber a chave de autenticação gerada na API Authentication, após o recebimento retornará um JSON com os 3 amigos mais próximos da sua localização.

* Nome: CloseFriendsController
* Caminho: http://localhost/api/closefriends/getfriends/{x}/{y}
* Arquivo configuração: appsettings.json
* Database: CloseFriendDB
* Tabela: Friend - Tabela com uma carga de amigos com sua localização armazenada (x,y)
* Campos: Id (int - Identificador único), Name (varchar - Nome do amigo), X (int - Posição plano cartesiano), Y (int - Posição plano cartesiano)

Tipo: GET
Authorization: Bearer Token
Token: Gerado API Authentication

Request:
api/closefriends/getfriends/{X}/{Y}/

Response OK:
`
[
    {
        "position": {
            "x": 4,
            "y": 8
        },
        "distance": 2.8284271247461903,
        "id": 3,
        "name": "Amigo"
    }
]
`

Response Exceção:

`{ message = "Ocorreu alguma excessão",
                    exception = ex.Message }`