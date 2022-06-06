# Caso de uso: E1 - Adicionar Aluno

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.b |
| **Cenário 4**                                 | Fluxo Principal |                       |

| **Tabela de Decisão baseada no Caso de Uso** |                                            |                                                                                                   |                                                                                                         |                                                                    |
|----------------------------------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Id cenário                                   |                      1                     |                                                 2                                                 |                                                    3                                                    |                                  4                                 |
| Nome                                         | Valido :heavy_check_mark:                  | Válido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| Registro Cbj                                 | Valido :heavy_check_mark:                  | Válido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| CPF                                          | Valido :heavy_check_mark:                  | Inválido :x:                                                                                      | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| E-mail                                       | Valido :heavy_check_mark:                  | Inválido :x:                                                                                      | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| Data de Nascimento                           | Valido :heavy_check_mark:                  | Válido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| RG                                           | Valido :heavy_check_mark:                  | Inválido :x:                                                                                      | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| Órgão Expedidor                              | Valido :heavy_check_mark:                  | Válido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| Fone 1                                       | Valido :heavy_check_mark:                  | Válido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| Fone 2                                       | Valido :heavy_check_mark:                  | Inválido :x:                                                                                      | Inválido :x:                                                                                            | Valido :heavy_check_mark:                                          |
| Botão Cadastrar                              | Pressionado                                | Pressionado                                                                                       | Pressionado                                                                                             | -                                                                  |
| Botão Cancelar                               | -                                          | -                                                                                                 | -                                                                                                       | Pressionado                                                        |
| Pós Condição Esperada                        | O sistema emite a carteira de filiado      | O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos | A aba de cadastro é limpa e em seguida a aba de cadastro é fechada |
| Resultado Observado                          | Mensagem "Aluno cadastrado com<br>sucesso" | Mensagem "Aluno cadastrado com<br>sucesso"                                                        | Mensagem "Aluno cadastrado com<br>sucesso"                                                              | A aba de cadastro é limpa e em seguida a aba de cadastro é fechada |

## Roteiro de teste da coluna 1 

| **Roteiro de Teste da coluna 1** |                                                                             |
|----------------------------------|-----------------------------------------------------------------------------|
|                           **a.** | Assegure-se que está em uso a tela principal do sistema                     |
|                           **b.** | Selecione do menu a opção "Cadastrar Aluno".                                |
|                           **c.** | Após a aba Cadastrar Aluno abrir:                                           |
|                          **c.1** | Digitar Nome = José Prikafin                                                |
|                                  | Digitar Registro CBJ = 5564                                                 |
|                                  | Digitar CPF = 123.456.789-01                                                |
|                                  | Digitar E-mail = prika.jose@gmail.com                                       |
|                                  | Selecionar Data de Nascimento (através do calendário) = 17 de maio de 2007  |
|                                  | Digitar RG = 12.345.678-9                                                   |
|                                  | Digitar Órgão Expedidor = SSP                                               |
|                                  | Digitar Fone 1 = 4022-8922                                                  |
|                                  | Digitar Fone 2 = 4022-8933                                                  |
|                                  | Clicar no botão "Cadastrar"                                                 |
|                                  | **Verificar** se a mensagem "Aluno cadastrado com sucesso" foi apresentada. |
|                                  | **Verificar** se a aba Cadastro Aluno foi fechada                           |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
|                               a. | Assegure-se que está em uso a tela principal do sistema                                                                                          |
|                               b. | Selecione do menu a opção "Cadastrar Aluno".                                                                                                     |
|                               c. | Após a aba Cadastrar Aluno abrir:                                                                                                                |
|                             c.1. | Digitar Nome = Maria Nunes                                                                                                                       |
|                                  | Digitar Registro CBJ = 9987X                                                                                                                     |
|                                  | Digitar CPF incorreto = "TesteCPF"                                                                                                               |
|                                  | **Manter E-mail vazio**, ou então E-mail = ""                                                                                                    |
|                                  | Digitar Data de Nascimento = 11/08/1995                                                                                                          |
|                                  | **Manter o RG vazio**, então RG = ""                                                                                                             |
|                                  | Digitar Órgão Expedidor = SSP                                                                                                                    |
|                                  | Digitar Fone 1 = 5520-6969                                                                                                                       |
|                                  | **Manter Fone 2 vazio**, então Fone 2 = ""                                                                                                       |
|                                  | Clicar no botão "Cadastrar"                                                                                                                      |
|                                  | **Verificar** se a mensagem "Ocorreu um erro ao cadastrar o aluno! Verifique se todos os dados foram preenchidos corretamente." foi apresentada. |
|                                  | **Verificar** se a aba Cadastro Aluno foi manteve-se aberta                                                                                      |

Segue abaixo a imagem do teste:

![Roteiro2CasoE1](https://user-images.githubusercontent.com/49701501/172069455-0651d8ed-7e5b-47a0-b9de-5b69195c58e7.png)

## Roteiro de teste da coluna 3

| **Roteiro de Teste da coluna 3** |                                                                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que está em uso a tela principal do sistema                                                                                          |
|                           **b.** | Selecione do menu a opção "Cadastrar Aluno".                                                                                                     |
|                           **c.** | Após a aba Cadastrar Aluno abrir:                                                                                                                |
|                         **c.1.** | **Manter Nome Vazio**, então Nome = ""                                                                                                           |
|                                  | **Manter Registro CBJ vazio**, então Registro CBJ incorreto = ""                                                                                 |
|                                  | **Manter CPF vazio**, então CPF = ""                                                                                                             |
|                                  | **Manter E-mail vazio**, ou então E-mail = ""                                                                                                    |
|                                  | **Manter Data de Nascimento vazia**, ou Data de Nascimento = ""                                                                                  |
|                                  | **Manter o RG vazio**, então RG = ""                                                                                                             |
|                                  | **Manter Órgão Expedidor vazio**, então Órgão Expedidor = ""                                                                                     |
|                                  | **Manter Fone 1 vazio**, então Fone 1 = ""                                                                                                       |
|                                  | **Manter Fone 2 vazio**, então Fone 2 = ""                                                                                                       |
|                                  | Clicar no botão "Cadastrar"                                                                                                                      |
|                                  | **Verificar** se a mensagem "Ocorreu um erro ao cadastrar o aluno! Verifique se todos os dados foram preenchidos corretamente." foi apresentada. |
|                                  | **Verificar** se a aba Cadastro Aluno foi manteve-se aberta                                                                                      |

Segue abaixo a imagem do teste:

![Roteiro3CasoE1](https://user-images.githubusercontent.com/49701501/172069944-c3b4203c-2987-41e8-b698-f10d87142aaf.png)

## Roteiro de teste da coluna 4

| **Roteiro de Teste da coluna 4** |                                                                            |
|----------------------------------|----------------------------------------------------------------------------|
|                           **a.** | Assegure-se que está em uso a tela principal do sistema                    |
|                           **b.** | Selecione do menu a opção "Cadastrar Aluno".                               |
|                           **c.** | Após a aba Cadastrar Aluno abrir:                                          |
|                         **c.1.** | Digitar Nome = José Prikafin                                               |
|                                  | Digitar Registro CBJ = 5564                                                |
|                                  | Digitar CPF = 123.456.789-01                                               |
|                                  | Digitar E-mail = prika.jose@gmail.com                                      |
|                                  | Selecionar Data de Nascimento (através do calendário) = 17 de maio de 2007 |
|                                  | Digitar RG = 12.345.678-9                                                  |
|                                  | Digitar Órgão Expedidor = SSP                                              |
|                                  | Digitar Fone 1 = 4022-8922                                                 |
|                                  | Digitar Fone 2 = 4022-8933                                                 |
|                                  | Clicar no botão "Cancelar"                                                 |
|                                  | **Verificar** se a aba de cadastro é limpa                                 |
|                                  | **Verificar** se a aba Cadastro Aluno foi fechada                          |
|                                  | **Verificar** se a janela principal continiou aberta.                      |

# Caso de uso: E2 - Buscar Aluno

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 4.a |

| **Tabela de Decisão baseada no Caso de Uso** |                                                                                    |                                                                           |
|----------------------------------------------|------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Id cenário                                   |                                          1                                         |                                     2                                     |
| Registro FPIJ                                | Inválido :x:                                                                       | Inválido :x:                                                              |
| Nome                                         | Valido :heavy_check_mark:                                                          | Valido :heavy_check_mark:                                                 |
| Botão Buscar                                 | Pressionado                                                                        | Pressionado                                                               |
| Pós Condição Esperada                        | O Sistema retorna uma lista de possíveis alunos que o Secretário estava procurando | O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos |
| Resultado Observado                          | Registro do aluno procurado encontrado                                             | Não houve nenhum retorno                                                  |

Para prosseguir com os teste, será necessário ter um aluno cadastrado como **Pré-Condições do roteiro**.

**Aluno cadastrado**:

* Nome: José Prikafin
* RegistroCbj: 5564
* CPF: 123.456.789-01
* E-mail: prika.jose@gmail.com
* DataNasc: 17 de maio de 2007
* RG: 56.324.222-7
* Órgão Expedidor: SSP
* Fone 1: 4002-8922
* Fone 2: 4002-8933

## Roteiro de teste da coluna 1 

| **Roteiro de Teste da coluna 1** |                                                                                   |
|----------------------------------|-----------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                  |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                           |
|                           **c.** | Selecione do menu a opção "Buscar Aluno".                                         |
|                           **d.** | Após a aba Buscar Aluno abrir:                                                    |
|                          **d.1** | **Manter o Registro FPIJ vazio**, então Registro FPIJ = ""                        |
|                                  | Digitar Nome = José Prikafin                                                      |
|                                  | Clicar no botão "Buscar"                                                          |
|                                  | **Verificar** se a listagem retornou os possíveis alunos com o nome José Prikafin |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                             |
|----------------------------------|---------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                            |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                                     |
|                           **c.** | Selecione do menu a opção "Buscar Aluno".                                                   |
|                           **d.** | Após a aba Buscar Aluno abrir:                                                              |
|                          **d.1** | **Manter o Registro FPIJ vazio**, então Registro FPIJ = ""                                  |
|                                  | Digitar Nome = Manoel Jooj                                                                  |
|                                  | Clicar no botão "Buscar"                                                                    |
|                                  | **Verificar** se o sistema informou que nenhum aluno foi encontrado com os dados fornecidos |

Segue abaixo a imagem do teste:

![Roteiro2CasoE2](https://user-images.githubusercontent.com/49701501/172070624-7e276882-93d3-4fce-896b-88169bb26de0.png)

# Caso de uso: E3 - Atualizar Aluno

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 3.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 4**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

| **Tabela de Decisão baseada no Caso de Uso** |                                                                                            |                                                                                            |                                                                                                         |                                                                    |
|----------------------------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Id cenário                                   |                                              1                                             |                                              2                                             |                                                    3                                                    |                                  4                                 |
| Nome                                         | Inválido :x:                                                                               | Válido :heavy_check_mark:                                                                  | Inválido :x:                                                                                            | Inválido :x:                                                       |
| Registro FPIJ                                | Valido :heavy_check_mark:                                                                  | Inválido :x:                                                                               | Valido :heavy_check_mark:                                                                               | Valido :heavy_check_mark:                                          |
| Botão Buscar                                 | Pressionado                                                                                | Pressionado                                                                                | Pressionado                                                                                             | Pressionado                                                        |
| Pós Condição Esperada                        | Confirmação da atualização dos dados do aluno.<br>Mensagem "Aluno alterado com<br>sucesso" | Confirmação da atualização dos dados do aluno.<br>Mensagem "Aluno alterado com<br>sucesso" | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos | A aba de cadastro é limpa e em seguida a aba de cadastro é fechada |
| Resultado Observado                          | Confirmação da atualização dos dados do aluno.<br>Mensagem "Aluno alterado com<br>sucesso" | Confirmação da atualização dos dados do aluno.<br>Mensagem "Aluno alterado com<br>sucesso" | Mensagem "Aluno cadastrado com<br>sucesso"                                                              | A aba de cadastro é limpa e em seguida a aba de cadastro é fechada |

Para prosseguir com os teste, será necessário ter um aluno cadastrado como **Pré-Condições do roteiro**.

**Aluno cadastrado**:

* Nome: José Prikafin
* RegistroCbj: 5564
* CPF: 123.456.789-01
* E-mail: prika.jose@gmail.com
* DataNasc: 17 de maio de 2007
* RG: 56.324.222-7
* Órgão Expedidor: SSP
* Fone 1: 4002-8922
* Fone 2: 4002-8933

## Roteiro de teste da coluna 1 

| **Roteiro de Teste da coluna 1** |                                                                             |
|----------------------------------|-----------------------------------------------------------------------------|
|                               **a.** | Assegure-se que as pré-condições foram atendidas                            |
|                               **b.** | Assegure-se que está em uso a tela principal                                |
|                               **c.** | Selecione do menu a opção "Atualizar Aluno".                                |
|                               **d.** | Após aberta a tela Atualizar aluno                                          |
|                             **d.1.** | Digitar Registro FPIJ = 1                                                   |
|                                  | **Manter Nome Vazio**, então = ""                                           |
|                                  | Clicar no botão "Buscar"                                                    |
|                                  | **Verificar** se a listagem de alunos retornou o aluno José Prikafin        |
|                                  | Clique no nome do aluno José Prikafin                                       |
|                                  | **Verificar** se a aba Atualizar Aluno foi aberta                           |
|                                  | Alterar Rua = "Rua Des. Berilo Mota"                                        |
|                                  | Alterar Núme... = 88                                                        |
|                                  | Alterar Bairro = "Dirceu"                                                   |
|                               **e.** | Clicar no botão "Atualizar"                                                 |
|                               **f.** | **Verificar** se a mensagem "Aluno atualizado com sucesso!" foi apresentada |
|                               **g.** | **Verificar** se a aba de Atualizar Aluno foi fechada                       |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                             |
|----------------------------------|-----------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                            |
|                           **b.** | Assegure-se que está em uso a tela principal                                |
|                           **c.** | Selecione do menu a opção "Atualizar Aluno".                                |
|                           **d.** | Após aberta a tela Atualizar aluno                                          |
|                         **d.1.** | **Manter Registro FPIJ vazio**, então Registro FPIJ = ""                    |
|                                  | Digitar Nome = José Prikafin                                                |
|                                  | Clicar no botão "Buscar"                                                    |
|                                  | **Verificar** se a listagem de alunos retornou o aluno José Prikafin        |
|                                  | Clique no nome do aluno José Prikafin                                       |
|                                  | **Verificar** se a aba Atualizar Aluno foi aberta                           |
|                                  | Alterar  Fone 2 = "8933-4002"                                               |
|                                  | Clicar no botão "Atualizar"                                                 |
|                           **e.** | **Verificar** se a mensagem "Aluno atualizado com sucesso!" foi apresentada |
|                           **f.** | **Verificar** se a aba de Atualizar Aluno foi fechada                       |

## Roteiro de teste da coluna 3

| **Roteiro de Teste da coluna 3** |                                                                                                                                                        |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                                                       |
|                           **b.** | Assegure-se que está em uso a tela principal                                                                                                           |
|                           **c.** | Selecione do menu a opção "Atualizar Aluno".                                                                                                           |
|                           **d.** | Após aberta a tela Atualizar aluno                                                                                                                     |
|                         **d.1.** | Digitar Registro FPIJ = 1                                                                                                                              |
|                                  | **Manter Nome Vazio**, então = ""                                                                                                                      |
|                                  | Clicar no botão "Buscar"                                                                                                                               |
|                                  | **Verificar** se a listagem de alunos retornou o aluno José Prikafin                                                                                   |
|                                  | Clique no nome do aluno José Prikafin                                                                                                                  |
|                                  | **Verificar** se a aba Atualizar Aluno foi aberta                                                                                                      |
|                                  | **Digitar Rua Incorreta** = "!!!!!@@@@@@@@"                                                                                                            |
|                                  | **Digitar Núme... Incorreto** = "NNN"                                                                                                                  |
|                                  | **Digitar Data de Nascim... Incorreta** = 17 de jun de 2100                                                                                            |
|                           **e.** | Clicar no botão "Atualizar"                                                                                                                            |
|                           **f.** | **Verificar** se a mensagem "Ocorreu um erro ao salvar os dados do aluno. Verifique se todos os dados foram preenchidos corretamente!" foi apresentada |

Segue abaixo a imagem do teste:

![Roteiro3CasoE3](https://user-images.githubusercontent.com/49701501/172075600-236386d1-9fb5-438d-b0b9-bb46b9e93044.png)


## Roteiro de teste da coluna 4

| **Roteiro de Teste da coluna 4** |                                                                                                                           |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                          |
|                           **b.** | Assegure-se que está em uso a tela principal                                                                              |
|                           **c.** | Selecione do menu a opção "Atualizar Aluno".                                                                              |
|                           **d.** | Após aberta a tela Atualizar aluno                                                                                        |
|                         **d.1.** | Digitar Registro FPIJ = 1                                                                                                 |
|                                  | **Manter Nome Vazio**, então = ""                                                                                         |
|                                  | Clicar no botão "Buscar"                                                                                                  |
|                                  | **Verificar** se a listagem de alunos retornou o aluno José Prikafin                                                      |
|                                  | Clique no nome do aluno José Prikafin                                                                                     |
|                                  | **Verificar** se a aba Atualizar Aluno foi aberta                                                                         |
|                                  | **Definir  RegistroCBJ = CPF = RG = Fone 1 = Fone 2 = ""**.<br>Ou seja, defina todos os campos como vazios.               |
|                           **e.** | Clicar no botão "Atualizar"                                                                                               |
|                           **f.** | **Verificar** se o Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; |

# Caso de uso: E4 - Adicionar Professor

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 3.a |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

| **Tabela de Decisão baseada no Caso de Uso** |                                                |                                  |                                                                                                   |                                                                                                         |
|----------------------------------------------|------------------------------------------------|----------------------------------|---------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Id cenário                                   |                        1                       |                 2                |                                                 3                                                 |                                                    4                                                    |
| Nome                                         | Valido :heavy_check_mark:                      | Valido :heavy_check_mark:        | Valido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            |
| Registro Cbj                                 | Valido :heavy_check_mark:                      | Valido :heavy_check_mark:        | Valido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            |
| CPF                                          | Valido :heavy_check_mark:                      | -                                | Inválido :x:                                                                                      | Inválido :x:                                                                                            |
| E-mail                                       | Valido :heavy_check_mark:                      | -                                | Inválido :x:                                                                                      | Inválido :x:                                                                                            |
| Data de Nascimento                           | Valido :heavy_check_mark:                      | -                                | Valido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            |
| RG                                           | Valido :heavy_check_mark:                      | -                                | Inválido :x:                                                                                      | Inválido :x:                                                                                            |
| Órgão Expedidor                              | Valido :heavy_check_mark:                      | -                                | Valido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            |
| Fone 1                                       | Valido :heavy_check_mark:                      | -                                | Valido :heavy_check_mark:                                                                         | Inválido :x:                                                                                            |
| Fone 2                                       | Valido :heavy_check_mark:                      | -                                | Inválido :x:                                                                                      | Inválido :x:                                                                                            |
| Entidades                                    | Valido :heavy_check_mark:                      | -                                | -                                                                                                 | -                                                                                                       |
| Botão Cadastrar                              | Pressionado                                    | -                                | Pressionado                                                                                       | Pressionado                                                                                             |
| Botão Cancelar                               | -                                              | -                                | -                                                                                                 | -                                                                                                       |
| Pós Condição Esperada                        | O sistema emite a carteira de filiado          | O sistema mostra os professores  | O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |
| Resultado Observado                          | Mensagem "Professor cadastrado com<br>sucesso" | O sistema mostra os professores  | Mensagem "Professor cadastrado com<br>sucesso"                                                    | Mensagem "Professor cadastrado com<br>sucesso"                                                          |

Para prosseguir com os teste, será necessário ter uma entidade cadastrado como **Pré-Condições do roteiro**.

**Entidade cadastrado**:

* Nome: Academia 1
* CNPJ: 12.456.789/0001-99
* Fone 1: 4023-8922
* Fone 2: 4023-8933

## Roteiro de teste da coluna 1 

| **Roteiro de Teste da coluna 1** |                                                                                 |
|----------------------------------|---------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                         |
|                           **c.** | Selecione do menu a opção "Cadastrar Professor".                                |
|                           **d.** | Após o pop-up de confirmação abrir, escolha a opção "Não"                       |
|                           **e.** | Após a aba Cadastrar Professor abrir:                                           |
|                          **e.1** | Digitar Nome = Mia Regraz                                                       |
|                                  | Digitar Registro CBJ = 9999X                                                    |
|                                  | Digitar CPF = 981.654.321-00                                                    |
|                                  | Digitar E-mail = reg.mia@outlook.com                                            |
|                                  | Selecionar Data de Nascimento (através do calendário) = 11 de setembro de 1997  |
|                                  | Digitar RG = 98.765.432-1                                                       |
|                                  | Digitar Órgão Expedidor = SSP                                                   |
|                                  | Digitar Fone 1 = 9874-6251                                                      |
|                                  | Digitar Fone 2 = 2323-2323                                                      |
|                                  | Selecionar Entidade no dropdown de Entidades = Academia 1                       |
|                                  | Clicar no botão "Cadastrar"                                                     |
|                                  | **Verificar** se a mensagem "Professor cadastrado com sucesso" foi apresentada. |
|                                  | **Verificar** se a aba Cadastro Aluno foi fechada                               |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                     |
|----------------------------------|-------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                    |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                             |
|                           **c.** | Selecione do menu a opção "Cadastrar Professor".                                    |
|                           **d.** | Após o pop-up de confirmação abrir, escolha a opção "Sim"                           |
|                           **e.** | Verificar se a tela de Buscar Professor foi aberta                                  |
|                           **f.** | Após aberta a tela de Buscar Professor:                                             |
|                         **f.1.** | **Manter o Registro FPIJ vazio**, então Registro FPIJ = ""                          |
|                                  | Digitar Nome = Mia Regraz                                                           |
|                                  | Clicar no botão "Buscar"                                                            |
|                                  | **Verificar** se a listagem retornou os possíveis professores com o nome Mia Regraz |

Segue abaixo a imagem do teste:

![Roteiro2CasoE4](https://user-images.githubusercontent.com/49701501/172075626-9c7dd4fd-1bd9-4975-9a3c-78549046ed7b.png)

## Roteiro de teste da coluna 3

| **Roteiro de Teste da coluna 3** |                                                                                                                   |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                  |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                                                           |
|                           **c.** | Selecione do menu a opção "Cadastrar Professor".                                                                  |
|                           **d.** | Após o pop-up de confirmação abrir, escolha a opção "Não"                                                         |
|                           **e.** | Após a aba Cadastrar Professor abrir:                                                                             |
|                          **e.1** | Digitar Nome = Mia Regraz                                                                                         |
|                                  | Digitar Registro CBJ = 9999X                                                                                      |
|                                  | Digitar CPF incorreto = reg.mia@outlook.com                                                                       |
|                                  | Digitar E-mail incorreto  = 981.654.321-00                                                                        |
|                                  | Selecionar Data de Nascimento (através do calendário) = 11 de setembro de 1997                                    |
|                                  | Digitar RG incorreto = documento rg                                                                               |
|                                  | Digitar Órgão Expedidor = SSP                                                                                     |
|                                  | Digitar Fone 1 = 9874-6251                                                                                        |
|                                  | Digitar Fone 2 incorreto = @                                                                                      |
|                                  | Selecionar Entidade no dropdown de Entidades = Academia 1                                                         |
|                                  | Clicar no botão "Cadastrar"                                                                                       |
|                                  | **Verificar** se o Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos |
|                                  | **Verificar** se o pop-up de confirmação é aberto                                                                 |

Segue abaixo a imagem do teste:

![Roteiro3CasoE4](https://user-images.githubusercontent.com/49701501/172075641-685a2de6-6ca5-4c98-ad9d-7c79a7c3c6a6.png)


## Roteiro de teste da coluna 4

| **Roteiro de Teste da coluna 4** |                                                                                                                          |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                         |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                                                                  |
|                           **c.** | Selecione do menu a opção "Cadastrar Professor".                                                                         |
|                           **d.** | Após o pop-up de confirmação abrir, escolha a opção "Não"                                                                |
|                           **e.** | Após a aba Cadastrar Professor abrir:                                                                                    |
|                         **e.1.** | **Manter Nome Vazio**, então Nome = ""                                                                                   |
|                                  | **Manter Registro CBJ Vazio**, então Registro CBJ = ""                                                                   |
|                                  | **Manter CPF Vazio**, então CPF = ""                                                                                     |
|                                  | **Manter E-mail Vazio**, então E-mail = ""                                                                               |
|                                  | **Manter Data de Nascimento Vazia**, então Data de Nascimento = ""                                                       |
|                                  | **Manter RG Vazio**, Então RG = ""                                                                                       |
|                                  | **Manter Órgão Expedidor Vazio**, Então Órgão Expedidor = ""                                                             |
|                                  | **Manter Fone 1 Vazio**, Então Fone 1 = ""                                                                               |
|                                  | **Manter Fone 2 Vazio**, Então Fone 2 = ""                                                                               |
|                                  | Não selecionar Entidade no dropdown de Entidades                                                                         |
|                                  | Clicar no botão "Cadastrar"                                                                                              |
|                                  | **Verificar** se o Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |
|                                  | **Verificar** se o pop-up de confirmação é aberto                                                                        |

Segue abaixo a imagem do teste:

![Roteiro4CasoE4](https://user-images.githubusercontent.com/49701501/172075659-ed769ec4-9f2a-424f-9854-0a344e97622b.png)

# Caso de uso: E5 - Buscar Professor

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 4.a |

| **Tabela de Decisão baseada no Caso de Uso** |                                                     |                                                                                |
|----------------------------------------------|-----------------------------------------------------|--------------------------------------------------------------------------------|
| Id cenário                                   |                          1                          |                                        2                                       |
| Nome                                         | Valido :heavy_check_mark:                           | Valido :heavy_check_mark:                                                      |
| Registro FPIJ                                | Inválido :x:                                        | Inválido :x:                                                                   |
| Botão Buscar                                 | Pressionado                                         | Pressionado                                                                    |
| Pós Condição Esperada                        | Sistema retorna uma lista de possíveis professores. | O Sistema informa que nenhum professor foi encontrado com os dados fornecidos; |
| Resultado Observado                          | Sistema retorna uma lista de possíveis professores. | Sistema retorna uma lista vazia.                                               |

Para prosseguir com os teste, será necessário ter um professor cadastrado como **Pré-Condições do roteiro**.

**Professor cadastrado**:

* Nome: Mia Regraz
* RegistroCbj: 9999X
* CPF: 981.654.321-00
* E-mail: reg.mia@outlook.com
* DataNasc: 11 de setembro de 1997
* RG: 98.765.432-1
* Órgão Expedidor: SSP
* Fone 1: 9874-6251
* Fone 2: 2323-2323
* Entidade: Academia 1

## Roteiro de teste da coluna 1

| **Roteiro de Teste da coluna 1** |                                                                                     |
|----------------------------------|-------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                    |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                             |
|                           **c.** | Selecione do menu a opção "Buscar Professor".                                       |
|                           **d.** | Após a aba Buscar Professor abrir:                                                  |
|                         **d.1.** | **Manter o Registro FPIJ vazio**, então Registro FPIJ = ""                          |
|                                  | Digitar Nome = Mia Regraz                                                           |
|                                  | Clicar no botão "Buscar"                                                            |
|                                  | **Verificar** se a listagem retornou os possíveis professores com o nome Mia Regraz |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                                |
|----------------------------------|------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                               |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                                        |
|                           **c.** | Selecione do menu a opção "Buscar Professor".                                                  |
|                           **d.** | Após a aba Buscar Professor abrir:                                                             |
|                         **d.1.** | **Manter o Registro FPIJ vazio**, então Registro FPIJ = ""                                     |
|                                  | Digitar Nome = Fernando Ando                                                                   |
|                                  | Clicar no botão "Buscar"                                                                       |
|                                  | **Verificar** se o Sistema informa que nenhum professor foi encontrado com os dados fornecidos |

Segue abaixo a imagem do teste:

![Roteiro2CasoE5](https://user-images.githubusercontent.com/49701501/172075678-3b5bb7c8-947f-4cd9-a415-149ce8917193.png)

# Caso de uso: E6 - Atualizar Professor

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 3.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 4**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

| **Tabela de Decisão baseada no Caso de Uso** |                                                                                              |                                                                                                    |                                                                                                         |                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Id cenário                                   |                                               1                                              |                                                  2                                                 |                                                    3                                                    |                                           4                                           |
| Nome                                         | Inválido :x:                                                                                 | Válido :heavy_check_mark:                                                                          | Inválido :x:                                                                                            | Inválido :x:                                                                          |
| Registro FPIJ                                | Válido :heavy_check_mark:                                                                    | Inválido :x:                                                                                       | Válido :heavy_check_mark:                                                                               | Válido :heavy_check_mark:                                                             |
| Botão Buscar                                 | Pressionado                                                                                  | Pressionado                                                                                        | Pressionado                                                                                             | Pressionado                                                                           |
| Pós Condição Esperada                        | Confirmação da atualização dos dados do Professor. Mensagem "Professor alterado com sucesso" | Confirmação da atualização dos dados do Professor.<br>Mensagem "Professor alterado com<br>sucesso" | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos | A aba de cadastro é limpa e em seguida a aba de cadastro é fechada                    |
| Resultado Observado                          | A partir do passo **d.1** o sistema falha, não sendo possível executar todo o roteiro        | Confirmação da atualização dos dados do Professor.<br>Mensagem "Professor alterado com<br>sucesso" | A partir do passo **d.1** o sistema falha, não sendo possível executar todo o roteiro                   | A partir do passo **d.1** o sistema falha, não sendo possível executar todo o roteiro |

Para prosseguir com os teste, será necessário ter um professor cadastrado como **Pré-Condições do roteiro**.

**Professor cadastrado**:

* Nome: Mia Regraz
* RegistroCbj: 9999X
* CPF: 981.654.321-00
* E-mail: reg.mia@outlook.com
* DataNasc: 11 de setembro de 1997
* RG: 98.765.432-1
* Órgão Expedidor: SSP
* Fone 1: 9874-6251
* Fone 2: 2323-2323
* Entidade: Academia 1

## Roteiro de teste da coluna 1

| **Roteiro de Teste da coluna 1** |                                                                                 |
|----------------------------------|---------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                |
|                           **b.** | Assegure-se que está em uso a tela principal                                    |
|                           **c.** | Selecione do menu a opção "Atualizar Professor".                                |
|                           **d.** | Após aberta a tela Atualizar professor                                          |
|                         **d.1.** | Digitar Registro FPIJ = 8                                                       |
|                                  | **Manter Nome Vazio**, então Nome = ""                                          |
|                                  | Clicar no botão "Buscar"                                                        |
|                                  | **Verificar** se a listagem de alunos retornou o professor Mia Regraz           |
|                                  | Clique no nome do aluno Mia Regraz                                              |
|                                  | **Verificar** se a aba Atualizar Professor foi aberta                           |
|                                  | Alterar Rua = "Rua Bergam. Lalei"                                               |
|                                  | Alterar Núme... = 90                                                            |
|                                  | Alterar Bairro = "Praieiro"                                                     |
|                           **e.** | Clicar no botão "Atualizar"                                                     |
|                           **f.** | **Verificar** se a mensagem "Professor atualizado com sucesso!" foi apresentada |
|                           **g.** | **Verificar** se a aba de Atualizar Aluno foi fechada                           |

Segue abaixo a imagem do teste:

![Roteiro1CasoE6](https://user-images.githubusercontent.com/49701501/172075703-5f5a1303-a775-4ea3-9046-71b405b93efd.png)


## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                 |
|----------------------------------|---------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                |
|                           **b.** | Assegure-se que está em uso a tela principal                                    |
|                           **c.** | Selecione do menu a opção "Atualizar Professor".                                |
|                           **d.** | Após aberta a tela Atualizar professor                                          |
|                         **d.1.** | **Manter Registro FPIJ vazio**, então Registro FPIJ = ""                        |
|                                  | Digitar Nome = Mia Regraz                                                       |
|                                  | Clicar no botão "Buscar"                                                        |
|                                  | **Verificar** se a listagem de professores retornou o professor Mia Regraz      |
|                                  | Clique no nome Mia Regraz                                                       |
|                                  | **Verificar** se a aba Atualizar Professor foi aberta                           |
|                                  | Alterar  Fone 2 = "8933-4002"                                                   |
|                                  | Clicar no botão "Atualizar"                                                     |
|                           **e.** | **Verificar** se a mensagem "Professor atualizado com sucesso!" foi apresentada |
|                           **f.** | **Verificar** se a aba de Atualizar Professor foi fechada                       |

## Roteiro de teste da coluna 3

| **Roteiro de Teste da coluna 3** |                                                                                                                                                            |
|----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                                                           |
|                           **b.** | Assegure-se que está em uso a tela principal                                                                                                               |
|                           **c.** | Selecione do menu a opção "Atualizar Professor".                                                                                                           |
|                           **d.** | Após aberta a tela Atualizar professor                                                                                                                     |
|                         **d.1.** | Digitar Registro FPIJ = 8                                                                                                                                  |
|                                  | **Manter Nome Vazio**, então = ""                                                                                                                          |
|                                  | Clicar no botão "Buscar"                                                                                                                                   |
|                                  | **Verificar** se a listagem de professores retornou o professor Mia Regraz                                                                                 |
|                                  | Clique no nome Mia Regraz                                                                                                                                  |
|                                  | **Verificar** se a aba Atualizar Aluno foi aberta                                                                                                          |
|                                  | **Digitar Rua incorreta** = "2345meia78"                                                                                                                   |
|                                  | **Digitar Núme... Incorreto** = "@@@"                                                                                                                      |
|                                  | **Digitar Data de Nascim... Incorreta** = 17 de jun de 2100                                                                                                |
|                           **e.** | Clicar no botão "Atualizar"                                                                                                                                |
|                           **f.** | **Verificar** se a mensagem "Ocorreu um erro ao salvar os dados do professor. Verifique se todos os dados foram preenchidos corretamente!" foi apresentada |

Segue abaixo a imagem do teste:

![Roteiro3CasoE6](https://user-images.githubusercontent.com/49701501/172075740-02295516-f1ec-4096-acd7-b7811071755d.png)


## Roteiro de teste da coluna 4

| **Roteiro de Teste da coluna 4** |                                                                                                                           |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                          |
|                           **b.** | Assegure-se que está em uso a tela principal                                                                              |
|                           **c.** | Selecione do menu a opção "Atualizar Professor".                                                                          |
|                           **d.** | Após aberta a tela Atualizar aluno                                                                                        |
|                         **d.1.** | Digitar Registro FPIJ = 8                                                                                                 |
|                                  | **Manter Nome Vazio**, então = ""                                                                                         |
|                                  | Clicar no botão "Buscar"                                                                                                  |
|                                  | **Verificar** se a listagem de professores retornou o professor Mia Regraz                                                |
|                                  | Clique no nome Mia Regraz                                                                                                 |
|                                  | Verificar se a aba Atualizar Aluno foi aberta                                                                             |
|                                  | **Definir  RegistroCBJ = CPF = RG = Fone 1 = Fone 2 = ""**.<br>Ou seja, defina todos os campos como vazios.               |
|                           **e.** | Clicar no botão "Atualizar"                                                                                               |
|                           **f.** | **Verificar** se o Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; |

Segue abaixo a imagem do teste:

![Roteiro4CasoE6](https://user-images.githubusercontent.com/49701501/172075748-2cc6f3e6-d9e4-4e7e-8415-f0b4bb788b94.png)

# Caso de uso: E7 - Adicionar Entidade

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 5.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 5.b |

| **Tabela de Decisão baseada no Caso de Uso** |                                         |                                                                                                 |                                                                                                         |
|----------------------------------------------|-----------------------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Id cenário                                   |                    1                    |                                                2                                                |                                                    3                                                    |
| Entidade                                     | Válido :heavy_check_mark:               | Inválido :x:                                                                                    | Inválido :x:                                                                                            |
| CNPJ                                         | Válido :heavy_check_mark:               | Inválido :x:                                                                                    | Inválido :x:                                                                                            |
| Telefone 1                                   | Válido :heavy_check_mark:               | Válido :heavy_check_mark:                                                                       | Inválido :x:                                                                                            |
| Telefone 2                                   | Válido :heavy_check_mark:               | Válido :heavy_check_mark:                                                                       | Inválido :x:                                                                                            |
| Botão Cadastrar                              | Pressionado                             | Pressionado                                                                                     | Pressionado                                                                                             |
| Pós Condição Esperada                        | Sistema confirma o cadastro da Entidade | O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmo sejam corrigidos | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |
| Resultado Observado                          | Sistema confirma o cadastro da Entidade | Sistema confirma o cadastro da Entidade                                                         | Sistema confirma o cadastro da Entidade                                                                 |

## Roteiro de teste da coluna 1

| **Roteiro de Teste da coluna 1** |                                                                                |
|----------------------------------|--------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que está em uso a tela principal do sistema                        |
|                           **b.** | Selecione do menu a opção "Cadastrar Entidade".                                |
|                           **c.** | Após a aba Cadastrar Entidade abrir:                                           |
|                          **c.1** | Digitar Nome = Academia 1                                                      |
|                                  | Digitar CNPJ: 12.456.789/0001-99                                               |
|                                  | Digitar Fone 1 = 4023-8922                                                     |
|                                  | Digitar Fone 2 = 4022-8933                                                     |
|                                  | Clicar no botão "Cadastrar"                                                    |
|                                  | **Verificar** se a mensagem "Entidade cadastrada com sucesso" foi apresentada. |
|                                  | **Verificar** se a aba Cadastro Entidade foi fechada                           |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                                                  |
|----------------------------------|------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que está em uso a tela principal do sistema                                                          |
|                           **b.** | Selecione do menu a opção "Cadastrar Entidade".                                                                  |
|                           **c.** | Após a aba Cadastrar Entidade abrir:                                                                             |
|                          **c.1** | Digitar Nome = 12.456.789/0001-99                                                                                |
|                                  | Digitar CNPJ: Academia 1                                                                                         |
|                                  | Digitar Fone 1 = 4023-8922                                                                                       |
|                                  | Digitar Fone 2 = 4022-8933                                                                                       |
|                                  | Clicar no botão "Cadastrar"                                                                                      |
|                                  | **Verificar** se o sistema informa que dados inválidos foram fornecidos e solicita que os mesmo sejam corrigidos |
|                                  | **Verificar** se a aba Cadastro Entidade manteve-se aberta                                                       |

Segue abaixo a imagem do teste:

![Roteiro2CasoE7](https://user-images.githubusercontent.com/49701501/172075766-9327c12b-0011-4402-b9fc-d14f858893de.png)

## Roteiro de teste da coluna 3

| **Roteiro de Teste da coluna 3** |                                                                                                                          |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que está em uso a tela principal do sistema                                                                  |
|                           **b.** | Selecione do menu a opção "Cadastrar Entidade".                                                                          |
|                           **c.** | Após a aba Cadastrar Entidade abrir:                                                                                     |
|                          **c.1** | **Manter Nome vazio**, então Nome = ""                                                                                   |
|                                  | **Manter CNPJ vazio**, então CNPJ = ""                                                                                   |
|                                  | **Manter Fone 1 vazio**, então Fone 1 = ""                                                                               |
|                                  | **Manter Fone 2 vazio**, então Fone 1 = ""                                                                               |
|                                  | Clicar no botão "Cadastrar"                                                                                              |
|                                  | **Verificar** se o Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |
|                                  | **Verificar** se a aba Cadastro Entidade manteve-se aberta                                                               |

Segue abaixo a imagem do teste:

![Roteiro3CasoE7](https://user-images.githubusercontent.com/49701501/172075778-755722f0-3d94-4cc5-afb3-a08ba2faffd9.png)

# Caso de uso: E8 - Buscar Entidade

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 4.a |

| **Tabela de Decisão baseada no Caso de Uso** |                                                   |                                                                               |
|----------------------------------------------|---------------------------------------------------|-------------------------------------------------------------------------------|
| Id cenário                                   |                         1                         |                                       2                                       |
| Nome                                         | Válido :heavy_check_mark:                         | Inválido :x:                                                                  |
| Botão Buscar                                 | Pressionado                                       | Pressionado                                                                   |
| Pós Condição Esperada                        | Sistema retorna uma lista de possíveis Endidades. | O Sistema informa que nenhum Entidade foi encontrado com os dados fornecidos; |
| Resultado Observado                          | Sistema retorna uma lista de possíveis Endidades. | Sistema retorna uma lista vazia.                                              |

Para prosseguir com os teste, será necessário ter uma entidade cadastrado como **Pré-Condições do roteiro**.

**Entidade cadastrado**:

* Nome: Academia 1
* CNPJ: 12.456.789/0001-99
* Fone 1: 4023-8922
* Fone 2: 4023-8933


## Roteiro de teste da coluna 1

| **Roteiro de Teste da coluna 1** |                                                                                   |
|----------------------------------|-----------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                  |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                           |
|                           **c.** | Selecione do menu a opção "Buscar Entidade".                                      |
|                           **d.** | Após a aba Buscar Entidade abrir:                                                 |
|                         **d.1.** | Digitar Nome = Academia 1                                                         |
|                                  | Clicar no botão "Buscar"                                                          |
|                                  | **Verificar** se a listagem retornou as possíveis entidades com o nome Academia 1 |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                                |
|----------------------------------|------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                               |
|                           **b.** | Assegure-se que está em uso a tela principal do sistema                                        |
|                           **c.** | Selecione do menu a opção "Buscar Entidade".                                                   |
|                           **d.** | Após a aba Buscar Entidade abrir:                                                              |
|                         **d.1.** | Digitar Nome = Academia 2                                                                      |
|                                  | Clicar no botão "Buscar"                                                                       |
|                                  | **Verificar** se o Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos |

Segue abaixo a imagem do teste:

![Roteiro2CasoE8](https://user-images.githubusercontent.com/49701501/172075795-7d205636-0b35-4320-867f-44766ba8c571.png)

# Caso de uso: E9 - Atualizar Entidade

## Cenário e Tabela de Decisão

| **Tabela de cenários baseada no Caso de Uso** |                 |                       |
|-----------------------------------------------|-----------------|-----------------------|
| **Cenário 1**                                 | Fluxo Principal |                       |
| **Cenário 2**                                 | Fluxo Principal | Fluxo Alternativo 6.a |
| **Cenário 3**                                 | Fluxo Principal | Fluxo Alternativo 6.b |

| **Tabela de Decisão baseada no Caso de Uso** |                                                                                            |                                                                                                  |                                                                                                         |
|----------------------------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Id cenário                                   |                                              1                                             |                                                 2                                                |                                                    3                                                    |
| Nome                                         | Válido :heavy_check_mark:                                                                  | Válido :heavy_check_mark:                                                                        | Válido :heavy_check_mark:                                                                               |
| Botão Buscar                                 | Pressionado                                                                                | Pressionado                                                                                      | Pressionado                                                                                             |
| Pós Condição Esperada                        | Confirmação da atualização dos dados do Entidade. Mensagem "Entidade alterado com sucesso" | Confirmação da atualização dos dados do Entidade.<br>Mensagem "Entidade alterado com<br>sucesso" | O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |
| Resultado Observado                          | Confirmação da atualização dos dados do Entidade. Mensagem "Entidade alterado com sucesso" | Confirmação da atualização dos dados do Entidade.<br>Mensagem "Entidade alterado com<br>sucesso" | Mensagem "Entidade cadastrado com<br>sucesso"                                                           |

Para prosseguir com os teste, será necessário ter uma entidade cadastrado como **Pré-Condições do roteiro**.

**Entidade cadastrado**:

* Nome: Academia 1
* CNPJ: 12.456.789/0001-99
* Fone 1: 4023-8922
* Fone 2: 4023-8933

## Roteiro de teste da coluna 1

| **Roteiro de Teste da coluna 1** |                                                                                |
|----------------------------------|--------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                               |
|                           **b.** | Assegure-se que está em uso a tela principal                                   |
|                           **c.** | Selecione do menu a opção "Atualizar Entidade".                                |
|                           **d.** | Após aberta a tela Atualizar Entidade                                          |
|                         **d.1.** | Digitar Nome = "Academia 1"                                                    |
|                                  | Clicar no botão "Buscar"                                                       |
|                                  | **Verificar** se a listagem de entidades retornou a entidade Academia 1        |
|                                  | Clique no nome da entidade Academia 1                                          |
|                                  | **Verificar** se a aba Atualizar Professor foi aberta                          |
|                                  | **Atualizar** o Telefone 1 = 4000-5000                                         |
| e.                               | Clicar no botão "Atualizar"                                                    |
| f.                               | **Verificar** se a mensagem "Entidade atualizada com sucesso!" foi apresentada |
| g.                               | **Verificar** se a aba de Atualizar Entidade foi fechada                       |

## Roteiro de teste da coluna 2

| **Roteiro de Teste da coluna 2** |                                                                                                                   |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                  |
|                           **b.** | Assegure-se que está em uso a tela principal                                                                      |
|                           **c.** | Selecione do menu a opção "Atualizar Entidade".                                                                   |
|                           **d.** | Após aberta a tela Atualizar Entidade                                                                             |
|                         **d.1.** | Digitar Nome = "Academia 1"                                                                                       |
|                                  | Clicar no botão "Buscar"                                                                                          |
|                                  | **Verificar** se a listagem de entidades retornou a entidade Academia 1                                           |
|                                  | Clique no nome da entidade Academia 1                                                                             |
|                                  | **Verificar** se a aba Atualizar Professor foi aberta                                                             |
|                                  | **Atualizar** o CNPJ = Academia 1                                                                                     |
|                           **e.** | Clicar no botão "Atualizar"                                                                                       |
|                           **f.** | **Verificar** se o Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos |

Segue abaixo a imagem do teste:

![Roteiro2CasoE9](https://user-images.githubusercontent.com/49701501/172075811-90d20fca-3faa-4141-966d-2c8d64290acb.png)

## Roteiro de teste da coluna 3

| **Roteiro de Teste da coluna 3** |                                                                                                                          |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------|
|                           **a.** | Assegure-se que as pré-condições foram atendidas                                                                         |
|                           **b.** | Assegure-se que está em uso a tela principal                                                                             |
|                           **c.** | Selecione do menu a opção "Atualizar Entidade".                                                                          |
|                           **d.** | Após aberta a tela Atualizar Entidade                                                                                    |
|                         **d.1.** | Digitar Nome = "Academia 1"                                                                                              |
|                                  | Clicar no botão "Buscar"                                                                                                 |
|                                  | **Verificar** se a listagem de entidades retornou a entidade Academia 1                                                  |
|                                  | Clique no nome da entidade Academia 1                                                                                    |
|                                  | **Verificar** se a aba Atualizar Professor foi aberta                                                                    |
|                                  | **Atualizar** o Entidade = CNPJ = Telefone 1 = Telefone 2 = ""                                                               |
|                           **e.** | Clicar no botão "Atualizar"                                                                                              |
|                           **f.** | **Verificar** se o sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos |

Segue abaixo a imagem do teste:

![Roteiro3CasoE9](https://user-images.githubusercontent.com/49701501/172075828-9a26f15c-afc0-4bfa-b6ee-c1718b70ddf3.png)
