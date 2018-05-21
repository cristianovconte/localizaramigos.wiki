Solução para armazenar todos os cálculos realizados pela API CloseFriend, a cada cálculo efetuado para determinar as distâncias de amigos é gerado um log.

Database: LogDB
Tabela: CalculoHistoricoLog
Campos: 
* Id (int - Identificador único da transação)
* DateLog (datetime - Data do cálculo)
* SelfPositionX (int - Posição X (Plano cartesiano) do requisitante)
* SelfPositionY (int - Posição Y(Plano cartesiano) do requisitante)
* FriendPositionX (int - Posição X (Plano cartesiano) do amigo)
* FriendPositionY (int - Posição Y (Plano cartesiano) do amigo)
* CalcResult (double - Resultado final do cálculo determinado a distância)