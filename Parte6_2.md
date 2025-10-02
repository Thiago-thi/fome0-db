 6.2 Implementação e Manipulação de Dados

Para implementar o banco de dados da ação de extensão "Fome Zero e Solidariedade Comunitária", foram criadas tabelas para armazenar produtos, pedidos, voluntários e suas distribuições. As tabelas garantem integridade referencial por meio de chaves primárias e estrangeiras. A seguir, apresenta-se a descrição e o código SQL utilizado.

Descrição resumida:
- Produtos: armazena itens produzidos/entregues (nome, tipo, quantidade, validade).
- Pedidos: registra solicitações/entregas, relacionando-se a um produto.
- Voluntários: dados dos voluntários responsáveis pelas distribuições.
- Distribuições: registra qual voluntário realizou determinada entrega de um pedido.

Criação das tabelas e inserção de dados (SQL)

```sql
-- Tabela produtos
CREATE TABLE produtos (
    id_produto INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    tipo VARCHAR(50),
    quantidade INT NOT NULL,
    validade DATE
);

-- Tabela pedidos
CREATE TABLE pedidos (
    id_pedido INT PRIMARY KEY AUTO_INCREMENT,
    id_produto INT NOT NULL,
    quantidade INT NOT NULL,
    data_pedido DATE NOT NULL,
    destinatario VARCHAR(100),
    FOREIGN KEY (id_produto) REFERENCES produtos(id_produto)
);

-- Tabela voluntarios
CREATE TABLE voluntarios (
    id_voluntario INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    contato VARCHAR(50)
);

-- Tabela distribuicoes
CREATE TABLE distribuicoes (
    id_distribuicao INT PRIMARY KEY AUTO_INCREMENT,
    id_pedido INT NOT NULL,
    id_voluntario INT NOT NULL,
    data_distribuicao DATE NOT NULL,
    FOREIGN KEY (id_pedido) REFERENCES pedidos(id_pedido),
    FOREIGN KEY (id_voluntario) REFERENCES voluntarios(id_voluntario)
);

-- Inserção de produtos
INSERT INTO produtos (nome, tipo, quantidade, validade) VALUES
('Quentinha de Arroz e Feijão', 'Alimento', 100, '2025-12-31'),
('Sopa', 'Alimento', 50, '2025-12-31'),
('Água Mineral', 'Bebida', 200, '2026-01-31');

-- Inserção de pedidos
INSERT INTO pedidos (id_produto, quantidade, data_pedido, destinatario) VALUES
(1, 2, '2025-10-02', 'Lar Acolhedor'),
(2, 1, '2025-10-01', 'Comunidade Bairro X'),
(3, 3, '2025-09-30', 'ONG Amigos do Bem');

-- Inserção de voluntários
INSERT INTO voluntarios (nome, contato) VALUES
('Maria Silva', '99999-0001'),
('João Pereira', '99999-0002'),
('Ana Souza', '99999-0003');

-- Inserção de distribuições
INSERT INTO distribuicoes (id_pedido, id_voluntario, data_distribuicao) VALUES
(1, 1, '2025-10-02'),
(2, 2, '2025-10-01'),
(3, 3, '2025-09-30');
