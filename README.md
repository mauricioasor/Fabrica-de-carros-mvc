# Fábrica de Carros - MVC

Projeto acadêmico em PHP que simula uma fábrica de carros, aplicando o padrão de arquitetura MVC (Model-View-Controller).

## Funcionalidades

- Fabricar carro (modelo e cor)
- Vender o próximo carro do estoque
- Listar carros em estoque

## Estrutura do projeto

```
├── index.php                     # Roteador principal
├── controllers/
│   └── FabricaController.php     # Controla as ações de fabricar, vender e listar
├── models/
│   ├── Carro.php                 # Entidade Carro
│   └── Fabrica.php                # Regras de negócio e estoque (sessão)
├── views/
│   ├── home.php
│   ├── fabricar.php
│   ├── vender.php
│   └── listar.php
└── public/
    └── style.css
```

## Como executar

1. Certifique-se de ter o PHP instalado (versão 7.4 ou superior).
2. No diretório do projeto, rode o servidor embutido do PHP:

```bash
php -S localhost:8000
```

3. Acesse `http://localhost:8000` no navegador.

## Tecnologias

- PHP
- HTML / CSS

## Observações

O estoque de carros é mantido em memória via sessão PHP (`$_SESSION`), portanto os dados são reiniciados ao encerrar a sessão do navegador.
