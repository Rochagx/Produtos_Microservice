# Produtos Microservice

API REST em **Java 11 com Spring Boot 2.7** para gerenciar produtos, categorias, estoque, vendas e pedidos. Tem autenticação, documentação com Swagger, banco H2 em memória, testes com JUnit e relatório de cobertura com JaCoCo.

## Endpoints

| Recurso | Rota base | Operações |
| --- | --- | --- |
| Produtos | `/api/produtos` | criar, listar, buscar por id, atualizar, excluir |
| Categorias | `/api/categorias` | criar, listar, buscar por id, atualizar, excluir |
| Estoque | `/api/estoques` | listar, consultar e atualizar o estoque de um produto (`/{produtoId}`) |
| Vendas | `/api/vendas` | registrar, listar, buscar por id |
| Pedidos | `/api/pedidos` | listar, buscar por id |

A documentação interativa fica em **`/swagger-ui/index.html`** e o console do banco em **`/h2-console`** (JDBC URL `jdbc:h2:mem:produtosdb`, usuário `sa`, sem senha).

## Autenticação

As rotas da API usam **HTTP Basic**. Para desenvolvimento existe um usuário em memória (`usuario` / `senha`), definido em `SecurityConfig`. O Swagger e o console H2 são liberados. Nos testes (perfil `test`) a segurança é desligada.

```bash
curl -u usuario:senha http://localhost:8080/api/produtos
```

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Spring Boot 2.7 (Web, Data JPA, Validation, Security, Actuator) | API, persistência, validação e segurança |
| H2 | Banco em memória, com `schema.sql` e `data.sql` para criar e popular as tabelas |
| springdoc-openapi | Swagger UI |
| JUnit e Spring Boot Test | Testes do serviço e de integração do controller |
| JaCoCo | Relatório de cobertura de testes |
| Docker | Imagem da aplicação (build em duas etapas) |

## Como rodar

Com Java 11 instalado:

```bash
git clone https://github.com/Rochagx/Produtos_Microservice.git
cd Produtos_Microservice
./mvnw spring-boot:run
```

A API sobe em http://localhost:8080.

**Com Docker** (não precisa de Java na máquina):

```bash
docker build -t produtos-microservice .
docker run -p 8080:8080 produtos-microservice
```

## Testes e cobertura

```bash
./mvnw test      # roda os testes
./mvnw package   # roda os testes e gera o relatório de cobertura
```

O relatório do JaCoCo fica em `target/site/jacoco/index.html`.

## Estrutura

```text
src/main/java/com/example/produtos/
├── config/       # Segurança, Swagger e CORS
├── controller/   # Endpoints REST
├── dto/          # Objetos de entrada e saída
├── exception/    # Tratamento global de erros
├── model/        # Entidades JPA
├── repository/   # Repositórios Spring Data
└── service/      # Regras de negócio
```

## Autor

Guilherme Rocha — [GitHub](https://github.com/Rochagx) · [LinkedIn](https://www.linkedin.com/in/guilherme-rocha-tech)
