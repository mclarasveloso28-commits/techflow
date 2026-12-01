# TECHFLOW CORE

## Sistema de Gerenciamento de Demandas

### 1. Apresentação do projeto

O TechFlow Core é um sistema desenvolvido em Python para gerenciar demandas de forma simples e organizada.

O sistema permite cadastrar, consultar, listar, atualizar, excluir e filtrar demandas, facilitando o acompanhamento das atividades.

### 2. Objetivo

Desenvolver uma aplicação que ajude na organização e no gerenciamento de demandas, utilizando conceitos de programação Python, validação de dados, modularização e integração com APIs externas.

### 3. Funcionalidades

- Cadastro de demandas.
- Validação de campos obrigatórios.
- Verificação de IDs duplicados.
- Validação de CEP.
- Validação de prioridades: Alta, Media e Baixa.
- Listagem de demandas cadastradas.
- Busca de demandas pelo ID.
- Atualização de status.
- Exclusão de demandas.
- Filtro de demandas por prioridade.
- Registro de valor estimado em reais.
- Consulta de cotação do dólar por API externa, com tratamento de falhas de conexão.

### 4. Tecnologias utilizadas

- Python 3.
- Visual Studio Code.
- Biblioteca urllib para requisições HTTP.
- Biblioteca json para manipulação de dados JSON.
- API ViaCEP.
- API de cotação de moedas AwesomeAPI.

### 5. Organização dos arquivos

O projeto está organizado nos seguintes arquivos:

- `main.py`: inicia a aplicação.
- `gerenciador_demandas.py`: contém as funções de gerenciamento das demandas.
- `utils.py`: contém funções auxiliares e validações.
- `integracoes_api.py`: contém as funções de integração com APIs externas.
- `TESTES.md`: apresenta a matriz de testes funcionais realizados.

### 6. Como executar

1. Instale o Python 3.
2. Abra a pasta do projeto no Visual Studio Code.
3. Abra o terminal integrado.
4. Execute o comando:

```bash
python main.py
```

5. Utilize as opções apresentadas no menu para acessar as funcionalidades.

### 7. Testes realizados

Foram executados 12 casos de teste funcionais, incluindo cadastro, validação de dados, listagem, busca, atualização, exclusão, filtros, valor estimado e integração com API externa.

Os resultados estão documentados no arquivo `TESTES.md`.

### 8. Limitações conhecidas

A cotação do dólar depende de conexão com a internet e da disponibilidade da API externa. Quando a consulta não é realizada, o sistema informa a indisponibilidade e permite a continuidade do cadastro.

As demandas são armazenadas em memória durante a execução do programa. Portanto, os registros não são mantidos após o encerramento da aplicação.

### 9. Conclusão

O TechFlow Core foi desenvolvido para demonstrar a aplicação prática dos conhecimentos de Python na criação de um sistema de gerenciamento de demandas.

O projeto utiliza funções, estruturas de decisão, listas, dicionários, validações, modularização e integração com serviços externos.

**Projeto:** TechFlow Core  
**Versão:** Beta  
**Data:** 01/12/2026