Base de dados para armazenar todos os cálculos realizados pela API CloseFried, como base é utilizado a fórmula matemática de cálculo de proximidade de pontos cartesianos.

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