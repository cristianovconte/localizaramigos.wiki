Solução para armazenar todos os cálculos realizados pela API CloseFriend, a cada cálculo efetuado para determinar as distâncias de amigos é gerado um log.

Database: LogDB
Tabela: CalculoHistoricoLog
Campos: 
* Id (Identificador único da transação)
* DateLog (Data do cálculo)
* SelfPositionX (Posição X (Plano cartesiano) do requisitante)
* SelfPositionY (Posição Y(Plano cartesiano) do requisitante)
* FriendPositionX (Posição X (Plano cartesiano) do amigo)
* FriendPositionY (Posição Y (Plano cartesiano) do amigo)
* CalcResult (Resultado final do cálculo determinado a distância)