# 🧱 Arquitetura e Tecnologias


## ✔ Linguagem

C# 12

.NET 8

## ✔ Frameworks

xUnit → Testes unitários

MSTest ou NUnit também poderiam ser usados, mas xUnit foi escolhido por ser o mais comum em .NET Core

## ✔ Estrutura do Projeto
HotelManager/
_│_
_├── Models/         # Classes Cliente, Quarto, Reserva_
_├── Services/       # Regras de negócio_
_└── HotelManager.Tests/_
    _├── ClienteServiceTests.cs_
    _├── QuartoServiceTests.cs_
    _├── ReservaServiceTests.cs_
    _└── PagamentoServiceTests.cs_
