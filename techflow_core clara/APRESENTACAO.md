# APRESENTAÇÃO — TECHFLOW CORE
**Duração aproximada: 5 minutos**

## 1. Introdução

Olá! Hoje vou apresentar o TechFlow Core, um sistema desenvolvido em Python com o objetivo de facilitar o gerenciamento e a organização de demandas.

A proposta do projeto é oferecer uma ferramenta simples, na qual seja possível cadastrar, consultar e acompanhar demandas de maneira organizada.

## 2. Objetivo do sistema

O principal objetivo é permitir que o usuário tenha controle sobre as demandas cadastradas, podendo acompanhar suas informações e atualizar seus status.

O sistema foi desenvolvido utilizando Python e organizado em diferentes arquivos, separando as responsabilidades de cada parte do programa.

## 3. Demonstração das funcionalidades

No menu principal, temos algumas opções.

A primeira é cadastrar uma demanda, informando ID, título, solicitante, prioridade, CEP, cidade e valor estimado.

Também é possível listar todas as demandas cadastradas e buscar uma demanda específica pelo seu ID.

Outra funcionalidade é atualizar o status de uma demanda, permitindo acompanhar seu andamento.

O sistema também permite excluir demandas e filtrar os registros de acordo com a prioridade.

## 4. Validações e integrações

Durante o desenvolvimento, foram implementadas validações para evitar informações incorretas.

Por exemplo, o sistema impede o cadastro sem ID, bloqueia IDs duplicados, verifica o formato do CEP e aceita somente as prioridades Alta, Media e Baixa.

Também foi desenvolvida uma integração com uma API externa para consultar a cotação do dólar.

Caso a API esteja indisponível, o sistema trata o erro e permite que o cadastro continue.

## 5. Organização e testes

O projeto foi dividido em arquivos para facilitar a organização e manutenção do código.

O arquivo `main.py` inicia o sistema, `gerenciador_demandas.py` concentra as funcionalidades principais, `utils.py` reúne funções auxiliares e `integracoes_api.py` contém as integrações externas.

Foram realizados 12 testes funcionais para verificar o comportamento do sistema, incluindo cadastro, busca, atualização, exclusão, filtros e validações.

Os resultados foram registrados no arquivo `TESTES.md`.

## 6. Conclusão

Com o desenvolvimento do TechFlow Core, foi possível aplicar conhecimentos de programação Python, organização de código, validação de informações e integração com APIs.

O projeto representa uma solução funcional para o gerenciamento de demandas e demonstra os conhecimentos adquiridos durante as etapas de desenvolvimento.

Obrigada!