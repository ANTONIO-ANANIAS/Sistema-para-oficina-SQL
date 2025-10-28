-- Criar o banco de dados
CREATE DATABASE oficina_mecanica;
USE oficina_mecanica;

-- Tabela CLIENTE
CREATE TABLE CLIENTE (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20),
    email VARCHAR(100),
    endereco VARCHAR(200),
    cpf VARCHAR(14) UNIQUE NOT NULL
);

-- Tabela VEICULO
CREATE TABLE VEICULO (
    id_veiculo INT AUTO_INCREMENT PRIMARY KEY,
    id_cliente INT NOT NULL,
    marca VARCHAR(50) NOT NULL,
    modelo VARCHAR(50) NOT NULL,
    ano INT,
    placa VARCHAR(10) UNIQUE NOT NULL,
    cor VARCHAR(30),
    FOREIGN KEY (id_cliente) REFERENCES CLIENTE(id_cliente)
);

-- Tabela MECANICO
CREATE TABLE MECANICO (
    id_mecanico INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    especialidade VARCHAR(100),
    telefone VARCHAR(20),
    email VARCHAR(100)
);

-- Tabela EQUIPE
CREATE TABLE EQUIPE (
    id_equipe INT AUTO_INCREMENT PRIMARY KEY,
    nome_equipe VARCHAR(100) NOT NULL
);

-- Tabela de relacionamento EQUIPE_MECANICO
CREATE TABLE EQUIPE_MECANICO (
    id_equipe_mecanico INT AUTO_INCREMENT PRIMARY KEY,
    id_equipe INT NOT NULL,
    id_mecanico INT NOT NULL,
    FOREIGN KEY (id_equipe) REFERENCES EQUIPE(id_equipe),
    FOREIGN KEY (id_mecanico) REFERENCES MECANICO(id_mecanico),
    UNIQUE KEY unique_equipe_mecanico (id_equipe, id_mecanico)
);

-- Tabela ORDEM_SERVICO
CREATE TABLE ORDEM_SERVICO (
    id_ordem INT AUTO_INCREMENT PRIMARY KEY,
    id_veiculo INT NOT NULL,
    id_equipe INT NOT NULL,
    data_abertura DATE NOT NULL,
    data_conclusao DATE,
    status ENUM('aberta', 'em_andamento', 'concluida', 'cancelada') DEFAULT 'aberta',
    valor_total DECIMAL(10,2) DEFAULT 0.00,
    descricao_problema TEXT,
    FOREIGN KEY (id_veiculo) REFERENCES VEICULO(id_veiculo),
    FOREIGN KEY (id_equipe) REFERENCES EQUIPE(id_equipe)
);

-- Tabela SERVICO
CREATE TABLE SERVICO (
    id_servico INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    tempo_medio INT, -- em minutos
    preco_base DECIMAL(10,2)
);

-- Tabela PECA
CREATE TABLE PECA (
    id_peca INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    preco DECIMAL(10,2),
    quantidade_estoque INT DEFAULT 0
);

-- Tabela de relacionamento ORDEM_SERVICO_SERVICO
CREATE TABLE ORDEM_SERVICO_SERVICO (
    id_ordem_servico_servico INT AUTO_INCREMENT PRIMARY KEY,
    id_ordem INT NOT NULL,
    id_servico INT NOT NULL,
    quantidade INT DEFAULT 1,
    preco_unitario DECIMAL(10,2),
    FOREIGN KEY (id_ordem) REFERENCES ORDEM_SERVICO(id_ordem),
    FOREIGN KEY (id_servico) REFERENCES SERVICO(id_servico)
);

-- Tabela de relacionamento ORDEM_SERVICO_PECA
CREATE TABLE ORDEM_SERVICO_PECA (
    id_ordem_servico_peca INT AUTO_INCREMENT PRIMARY KEY,
    id_ordem INT NOT NULL,
    id_peca INT NOT NULL,
    quantidade INT DEFAULT 1,
    preco_unitario DECIMAL(10,2),
    FOREIGN KEY (id_ordem) REFERENCES ORDEM_SERVICO(id_ordem),
    FOREIGN KEY (id_peca) REFERENCES PECA(id_peca)
);

-- Índices para melhor performance
CREATE INDEX idx_veiculo_cliente ON VEICULO(id_cliente);
CREATE INDEX idx_ordem_veiculo ON ORDEM_SERVICO(id_veiculo);
CREATE INDEX idx_ordem_equipe ON ORDEM_SERVICO(id_equipe);
CREATE INDEX idx_ordem_status ON ORDEM_SERVICO(status);
CREATE INDEX idx_peca_estoque ON PECA(quantidade_estoque);
