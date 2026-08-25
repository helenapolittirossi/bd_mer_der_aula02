# Projeto: Gestão de Pedidos Livraria

![MER DER Conceitual](./MER DER Conceitual.png)
![MER DER Lógico](./MER DER Lógico.drawio.png)

## Dicionário de Dados

| Entidade   | Atributo        | Tipo    | Tamanho | PK  | FK  | Descrição                              |
|------------|-----------------|---------|---------|-----|-----|----------------------------------------|
| livro      | id_livro        | INT     | -       | Sim | -   | Identificador único do livro           |
| livro      | id_autor        | INT     | -       | -   | Sim | Referência ao ator do livro            |
| livro      | título          | VARCHAR | 150     | -   | -   | Título do livro                        |
| livro      | isbn            | VARCHAR | 15      | -   | -   | Código ISBN do livro                   |
| livro      | ano_publicação  | INT     | 4       | -   | -   | Ano de publicação                      |
| livro      | preco           | DECIMAL | 10.2    | -   | -   | Preço de venda                         |
| livro      | estoque         | INT     | -       | -   | -   | Quantidade em estoque                  |
| autor      | id_autor        | INT     | -       | Sim | -   | Identificador único do autor           |
| autor      | nome            | VARCHAR | 100     | -   | -   | Nome do autor                          |
| autor      | nacionalidade   | VARCHAR | 50      | -   | -   | Nacionalidade do autor                 |
| autor      | data_nascimento | DATE    | -       | -   | -   | Data de nascimento do autor            |
| cliente    | id_cliente      | INT     | -       | Sim | -   | Identificador único do cliente         |
| cliente    | nome            | VARCHAR | 100     | -   | -   | Nome do cliente                        |
| cliente    | cpf             | VARCHAR | 14      | -   | -   | CPF do cliente                         |
| cliente    | email           | VARCHAR | 100     | -   | -   | Email do cliente                       |
| cliente    | telefone        | VARCHAR | 15      | -   | -   | Telefone do cliente                    |
| cliente    | endereco        | VARCHAR | 150     | -   | -   | Endereço do cliente                    |
| venda      | id_venda        | INT     | -       | Sim | -   | Identificador único da venda           |
| venda      | id_cliente      | INT     | -       | -   | Sim | Referência ao cliente da venda         |
| venda      | data_venda      | DATE    | -       | -   | -   | Data da venda                          |
| venda      | forma_pagamento | VARCHAR | 30      | -   | -   | Forma de pagamento utilizada           |
| venda      | valor_total     | DECIMAL | 10.2    | -   | -   | Valor total da venda                   |
| item_venda | id_item_venda   | INT     | -       | Sim | -   | Identificador único do item da venda   |
| item_venda | id_venda        | INT     | -       | -   | Sim | Referência à venda                     |
| item_venda | id_livro        | INT     | -       | -   | Sim | Referência ao livro vendido            |
| item_venda | quantidade      | INT     | -       | -   | -   | Quantidade do livro vendido            |
| item_venda | preco_unitario  | DECIMAL | 10.2    | -   | -   | Preço unitário no momento da venda     |
| item_venda | subtotal        | DECIMAL | 10.2    | -   | -   | Subtotal (quantidade x preço_unitário) |

## Dados de teste em CSV
- [clientes.csv](./clientes.csv)
- [autores.csv](./autores.csv)
- [livros.csv](./livros.csv)
- [item_vendas.csv](./item_vendas.csv)
- [vendas.csv](./vendas.csv)
