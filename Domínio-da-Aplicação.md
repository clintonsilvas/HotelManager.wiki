# 📌 Domínio da Aplicação

**O domínio consiste em quatro áreas principais:**

1. Cliente

_Representa um hospede._
_A regra de negócio inclui:_

_Nome e Documento obrigatórios_

_Documento não pode ser duplicado_

_Método EhValido() garante integridade dos dados_

2. Quarto

_Características principais:_

_Número e Tipo do quarto_

_Diária_

_Estado: Ocupado / Livre_

_Regras incluem cadastro, ocupação e liberação_

3. Reserva

_(Implementada por Samuel e Baldini)_

_Regras:_

_Não pode reservar quarto ocupado_

_Datas inválidas devem ser rejeitadas_

_Reserva deve associar Cliente + Quarto_

4. Pagamento

_(Implementado por Rafael)_

_Regras:_

_Valor pago deve ser maior ou igual ao valor da reserva_

_Pagamento conclui a hospedagem_

_Estado da reserva muda após pagamento_