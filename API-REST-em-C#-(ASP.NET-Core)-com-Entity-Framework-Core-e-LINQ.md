
## Passo a passo para entender e fazer

Este manual descreve uma arquitetura padrão para construção de APIs REST
em C# utilizando **ASP.NET Core**, **Entity Framework Core** e **LINQ**,
com separação clara de responsabilidades e uso de DTOs para controle da
exposição de dados.

<br>

▶️ [Um vídeo sobre isso](https://drive.google.com/file/d/1P2cTjedqEpUVRtAxaNo7gx380gO9mRZn/view?usp=sharing)

<br>

## Características da API REST

Uma API REST em ASP.NET Core é caracterizada por:

-   Controllers para receber requisições HTTP
-   Definição de rotas (`[HttpGet]`, `[HttpPost]`, etc.)
-   Comunicação via HTTP
-   Retorno de dados por meio de DTOs (Data Transfer Objects)

➡️ Esses elementos caracterizam uma **API REST**.

<br>

## Uso do Entity Framework Core

-   Existe um `DbContext`, responsável pela comunicação com o banco
-   Existem Models gerados via Scaffold, representando o schema do banco
-   Todo acesso a dados passa pelo EF Core

➡️ O EF Core atua como ORM.

<br>

## Uso de LINQ

LINQ é utilizado para:

-   Consultas assíncronas (`GetAllAsync`)
-   Projeções (`Select`)
-   Inclusão de relacionamentos (`Include`)
-   Transformação de dados para DTOs

<br>

## Fluxo da Requisição

```
   Cliente 
      ⇅
  Controller
      ⇅
   Service
      ⇅
  Repository
      ⇅
  Models (EF)
      ⇅
    Banco
```

<br>

# Fluxo da Requisição e Arquitetura da API
## Camadas da Aplicação

<br>

### 1️⃣ Cliente

Realiza requisições HTTP e conhece apenas o contrato da API (DTO), é ofront-end ou consumidor da API:

-   Realiza uma requisição HTTP
-   Não conhece banco de dados, entidades internas ou Entity Framework
-   Conhece apenas o contrato da API (DTO)

> 📌 O cliente fala com a **API**, não com o sistema interno.

<br>

### 2️⃣ Controller

O Controller define rotas, recebe requisições e encaminha para o Service. Não contém regra de negócio nem acesso ao banco:

-   Define a rota (`[HttpGet]`, `[HttpPost]`, etc.)
-   Atua apenas como orquestrador de entrada
-   Não contém regra de negócio
-   Não acessa o banco de dados
-   Encaminha a chamada para o Service

> 📌 O Controller é uma **porta de entrada**, não um cérebro.

<br>

### 3️⃣ Service

Orquestra casos de uso, aplica regras e transforma dados em DTO. O Service concentra a lógica da aplicação:

-   Recebe o Repository via injeção de dependência
-   Orquestra a execução do caso de uso
-   Decide o que pode ou não ser exposto
-   Converte dados internos para DTOs
-   Centraliza regras e transformações

> 📌 O Service é o **coração da aplicação**.

<br>

### 4️⃣ Repository

O Repository encapsula o acesso ao EF Core e define consultas ao banco, abstrai o acesso aos dados:

-   Encapsula o acesso ao Entity Framework Core
-   Utiliza o `DbContext`
-   Define `Include`s e consultas necessárias
-   Não conhece DTOs
-   Não conhece HTTP
-   Retorna dados estruturados para o Service

> 📌 O Repository fala com o banco **para o sistema**, não para o cliente.

<br>

### 5️⃣ Models

Os Models representam o schema do banco e não são expostos ao cliente:

-   Gerados via EF Core (Scaffold)
-   Representam fielmente o schema do banco
-   Contêm chaves, relacionamentos e configurações
-   Não são expostos diretamente ao front-end

> 📌 Models existem para **persistência**, não para contrato de API.

<br>

### 6️⃣ Banco de Dados

Armazena os dados e não dita regras de negócio. O banco de dados:

-   Armazena os dados
-   Não dita regras de negócio
-   Não define como os dados são expostos
-   Pode mudar sem impactar o cliente

> 📌 O banco é um **detalhe de infraestrutura**.

<br>

### 🧩 Domain.Entities

A camada `Domain.Entities` é criada para proteger o sistema do
acoplamento direto com o banco.

✳️ **Motivação de uso**

> Criar entidades de domínio evita que o modelo do banco dite\
> as regras de exposição e o formato dos dados do sistema.

**Benefícios práticos**

-   O banco não define o formato da API
-   O Entity Framework não contamina o domínio
-   Liberdade para:
    -   Renomear propriedades
    -   Omitir campos sensíveis
    -   Evoluir regras de negócio

Mesmo que inicialmente simples, o domínio **protege a arquitetura**.

<br>

## 🔍 Princípios Arquiteturais Aplicados

-   Separação de responsabilidades
-   Encapsulamento
-   Inversão de dependência (Service → Interface)
-   DTOs como contrato externo
-   Isolamento entre banco e camada de exposição

📌 Tudo isso sem **overengineering**.

<br>
<br>

## Conclusão

Este manual serve como base reutilizável para APIs REST em C# com
ASP.NET Core, EF Core e LINQ.
