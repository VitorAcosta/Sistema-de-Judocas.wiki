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

# Caso de uso: E2 - Adicionar Aluno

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



andy :x:
andy :heavy_check_mark: 