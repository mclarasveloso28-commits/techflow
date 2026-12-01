# TECHFLOW CORE — MATRIZ DE TESTES

**Projeto:** TechFlow Core  
**Versão:** Beta  
**Linguagem:** Python  
**Responsável:** Clara

## 1. Objetivo

Registrar os testes funcionais do sistema TechFlow Core, verificando o funcionamento do cadastro, listagem, busca, atualização, exclusão, filtros e integração com API externa.

## 2. Casos de teste

| Nº | Funcionalidade | Entrada / Ação | Resultado esperado | Resultado obtido |
|---|---|---|---|---|
| 1 | Cadastro | Informar todos os dados corretamente | Cadastrar a demanda | Aprovado — cadastro realizado; cotação indisponível |
| 2 | ID vazio | Deixar o ID em branco | Exibir mensagem de erro | Aprovado — bloqueou ID vazio |
| 3 | ID duplicado | Informar um ID já cadastrado | Bloquear cadastro duplicado | Aprovado — bloqueou ID duplicado |
| 4 | CEP inválido | Informar CEP com letras | Exibir mensagem de erro | Aprovado — bloqueou CEP inválido |
| 5 | Prioridade inválida | Informar prioridade diferente das opções permitidas | Bloquear cadastro | Aprovado — bloqueou prioridade inválida |
| 6 | Listagem | Escolher a opção 2 | Exibir demandas cadastradas | Aprovado — listagem exibida corretamente |
| 7 | Busca | Informar ID existente | Exibir demanda encontrada | Aprovado — demanda encontrada |
| 8 | Atualização | Informar ID existente e novo status | Atualizar o status | Aprovado — status atualizado |
| 9 | Exclusão | Informar ID existente | Excluir a demanda | Aprovado — demanda excluída |
| 10 | Filtro | Escolher uma prioridade cadastrada | Exibir demandas daquela prioridade | Aprovado — filtro funcionou |
| 11 | Valor estimado | Informar R$ 100,00 | Registrar o valor corretamente | Aprovado — valor registrado corretamente |
| 12 | Cotação do dólar | Consultar a API externa | Converter o valor ou informar indisponibilidade sem interromper o cadastro | Aprovado com ressalva — API indisponível por erro de conexão; cadastro continuou normalmente |

## 3. Resultado dos testes

Foram executados 12 casos de teste funcionais. Todos apresentaram o comportamento esperado durante a execução.

A integração com a API de cotação do dólar apresentou indisponibilidade de conexão. O sistema, entretanto, tratou o erro e permitiu a continuidade do cadastro.

## 4. Correções e observações

Não foram identificadas falhas críticas nos testes funcionais executados.

A disponibilidade da API de cotação deverá ser verificada novamente em ambiente com conexão funcionando.

## 5. Conclusão

Os testes funcionais foram executados e os resultados foram registrados nesta matriz. O sistema apresentou funcionamento adequado nas operações testadas, com ressalva para a indisponibilidade temporária da API externa.

**Status:** Testes funcionais concluídos.  
**Próxima ação:** Verificação final e congelamento do código (Code Freeze).

## 6. Congelamento do código — Code Freeze

A versão Beta do TechFlow Core foi finalizada após a execução dos testes funcionais.

O código foi congelado em 01/12/2026, não sendo previstas novas alterações nesta versão.

A integração com a API de cotação do dólar permanece com uma ressalva devido à indisponibilidade de conexão durante os testes.

**Status:** Versão Beta finalizada e código congelado.