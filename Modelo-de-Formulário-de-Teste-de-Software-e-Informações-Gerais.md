# Modelo de Formulário de Teste de Software - SCHEDULESTY #

###  1. Caso de Teste: Tela inicial ###


<img width="700" alt="TelaInicial" src="https://github.com/user-attachments/assets/e86dfe0c-022a-4f93-baf2-f05a7f38841d" />


|Campo | Valor |
|--------|----------------|
Código do Teste | CT-001 |
Nome do Teste | Verificar apresentação visual da tela inicial |
Responsável | Ingrid Almeida |
Data do teste | 24/08/2026 |
Versão do Sistema | v1.0 |
Módulo/Tela | Tela Inicial |
Tipo de teste | Visual |
Prioridade | Alta |


## Descrição do Cenário ##

|Campo | Valor |
|--------|----------------|
Objetivo do Teste | Verificar se a tela inicial do sistema é apresentada corretamente ao usuário. 
Explicação da tela | Tela inicial de apresentação do SchedulEsty, contendo a identidade visual do sistema e as principais opções de navegação disponíveis ao usuário. 
Pré-condições | O sistema deve estar disponível para acesso e a página inicial deve estar carregada corretamente. 
Dados de entrada | Não se aplica, pois a tela possui finalidade visual e de apresentação. 
Passos para execução | 1. Acessar o sistema SchedulEsty. / 2. Observar a tela inicial. / 3. Verificar a organização dos elementos visuais. / 4. Verificar textos, imagens, logotipo, cores e botões apresentados na tela. 
Resultado Esperado | A tela deve ser exibida corretamente, apresentando os elementos visuais do sistema de forma organizada, legível e coerente com a identidade visual do SchedulEsty. 
Resultado Obtido | A tela foi apresentada corretamente, com os elementos visuais organizados e funcionando conforme o planejado. 
Status | *Aprovado*
Evidências | Captura de tela da página inicial do SchedulEsty.
Observações | Nenhuma.

### 2. Caso de Teste: Tela Escolha Usuário ### 

https://github.com/user-attachments/assets/a339d349-8c81-4bc2-bc51-a642b06d3683

|Campo | Valor |
|--------|----------------| 
Código do Teste | CT-002
Nome do Teste | Escolha o Usuário 
Responsável | Ingrid Almeida
Data do teste | 24/08/2026  
Versão do Sistema | v1.0
Módulo/Tela | Tela Escolha Usuário 
Tipo de teste | Funcional
Prioridade | Alta

## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do Teste | O sistema deve acessar a tela entrar, que permite a escolha do usuário entre cliente ou profissional. 
Explicação da tela | A tela apresenta as opções de acesso para o usuário, permitindo selecionar se deseja entrar como cliente ou como profissional. 
Pré-condições | O sistema deve estar funcionando e a tela inicial do SchedulEsty deve estar disponível para acesso. 
Dados de entrada | Seleção da opção Cliente ou Profissional.
Passos para execução | 1. Acessar a página inicial do SchedulEsty / 2. Clicar na opção "Entrar". / 3. Verificar a tela de escolha do tipo de usuário. / 4. Selecionar Cliente ou Profissional. / 5. Verificar se o sistema direciona para a tela de login correspondente. 
Resultado Esperado | O sistema deve apresentar corretamente as opções Cliente e Profissional e direcionar o usuário para a tela de login correspondente à opção selecionada. 
Resultado Obtido | A tela foi apresentada corretamente, assim o usuário consegue selecionar o tipo de acesso desejado sendo direcionado para a tela correspondente. 
Status | *Aprovado*
Evidências | Vídeo da tela de escolha entre Cliente e Profissional e da tela de login acessada após a seleção. 
Observações | Nenhuma.
 
### 3. Caso de Teste: Tela de Login do Cliente ###
 

https://github.com/user-attachments/assets/34b4b06c-12ca-4f55-a0d1-9e05bb4b5d82


|Campo | Valor |
|--------|----------------|
Código do Teste | CT-003 
Nome do Teste | Acessar a tela de login do cliente 
Responsável | Ingrid Almeida 
Data do teste | 24/08/2026 
Versão do Sistema | v1.0 
Módulo/Tela | Login do Cliente 
Tipo de teste | Visual e Funcional 
Prioridade | Alta 
 
## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do Teste | Verificar se a tela de login do cliente é apresentada corretamente e disponibiliza os campos necessários para acesso ao sistema. 
Explicação da tela | A tela permite que o cliente acesse sua conta informando seu e-mail e senha. Caso o usuário ainda não possua cadastro, a tela disponibiliza uma opção para realizar um novo cadastro. 
Pré-condições | O usuário deve acessar a tela inicial do SchedulEsty e selecionar a opção Entrar como Cliente.  
Dados de entrada | E-mail e senha do cliente cadastrado. (No caso do vídeo: Email: inalmeida635@gmail.com; Senha: inluv21)
Passos para execução | 1. Acessar a página inicial do SchedulEsty/ 2. Clicar na opção "Entrar". / 3. Selecionar Cliente. / 4. Verificar a apresentação dos campos de e-mail e senha. / 5. Verificar a opção de cadastro para usuários que não possuem uma conta. 
Resultado Esperado | A tela de login deve apresentar corretamente os campos “Digite seu e-mail” e “Digite sua senha”, além da opção para que usuários sem cadastro possam realizar seu cadastro. 
Resultado Obtido | A tela apresentou os campos de e-mail e senha e disponibilizou a opção de cadastro para novos usuários.
Status | *Aprovado*
Evidências | Vídeo da tela de login do cliente. 
Observações | Nenhuma.

### 4. Caso de Teste: Tela de Login do Profissional ###
 

https://github.com/user-attachments/assets/68f9834f-ee55-418d-b527-a44a7688143d



|Campo | Valor |
|--------|----------------|
Código do Teste | CT-004
Nome do Teste | Acessar a tela de login do profissional
Responsável | Ingrid Almeida 
Data do teste | 24/08/2026 
Versão do Sistema | v1.0 
Módulo/Tela | Login do Profissional 
Tipo de teste | Visual e Funcional 
Prioridade | Alta 
 
## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do Teste | Verificar se a tela de login do profissional é apresentada corretamente e disponibiliza os campos necessários para acesso ao sistema. 
Explicação da tela | A tela permite que o profissional acesse sua conta informando seu e-mail e senha. Caso o usuário ainda não possua cadastro, a tela disponibiliza uma opção para realizar um novo cadastro. 
Pré-condições | O usuário deve acessar a tela inicial do SchedulEsty e selecionar a opção Entrar como Profissional.  
Dados de entrada | E-mail e senha do profissional cadastrado. (No caso do vídeo: Email: analiviac53@gmail.com; Senha: analivia53)
Passos para execução | 1. Acessar a página inicial doSchedulEsty / 2. Clicar na opção "Entrar". / 3. Selecionar Profissional. / 4. Verificar a apresentação dos campos de e-mail e senha. / 5. Verificar a opção de cadastro para usuários que não possuem uma conta. 
Resultado Esperado | A tela de login deve apresentar corretamente os campos “Digite seu e-mail” e “Digite sua senha”, além da opção para que usuários sem cadastro possam realizar seu cadastro. 
Resultado Obtido | A tela apresentou os campos de e-mail e senha e disponibilizou a opção de cadastro para novos usuários.
Status | *Aprovado*
Evidências | Vídeo da tela de login do profissional. 
Observações | Nenhuma.


### 5. Caso de Teste: Tela de Serviços Profissional ###
 

https://github.com/user-attachments/assets/b25f3332-e6b9-44b5-8bc5-8f1ca9a6ceae


|Campo | Valor |
|--------|----------------|
Código do Teste | CT-005 
Nome do Teste | Cadastrar serviços do profissional 
Responsável | Ingrid Almeida 
Data do teste | 24/08/2026 
Versão do Sistema | v1.0 
Módulo/Tela | Tela de Serviços do Profissional
Tipo de teste | Funcional 
Prioridade | Alta 
 
## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do teste | Verificar se o profissional consegue acessar sua área de gerenciamento e cadastrar corretamente um novo serviço para disponibilizá-lo aos clientes.
Explicação da tela | A tela permite que o profissional cadastre um procedimento informando seu nome, descrição, preço, duração, categoria e ícone. Após o cadastro, o serviço fica disponível para gerenciamento e utilização no sistema.
Pré-condições | O usuário deve possuir uma conta de profissional cadastrada e acessar o sistema realizando login como profissional.
Dados de entrada | Serviço: Sombrancelha; Descrição: Design de sombrancelha; Preço: R$ 45,00; Duração: 45 minutos; Categoria: Sombrancelhas.
Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a tela inicial da área profissional. / 6. Acessar a opção "Serviços". / 7. Selecionar a opção para cadastrar um novo serviço. / 8. Informar o nome "Sombrancelha". / 9. Inserir a descrição "Design de sombrancelha". / 10. Informar o preço de R$ 45,00. / 11. Informar a duração de 45 minutos. / 12. Selecionar a categoria "Sombrancelhas". / 13. Confirmar o cadastro do serviço.
Resultado Esperado | O sistema deve permitir o preenchimento dos dados do serviço e realizar seu cadastro corretamente, sem apresentar erros, disponibilizando o novo serviço tanto na área de serviços do profissional, quanto para o cliente.
Resultado Obtido | O profissional conseguiu realizar o login, acessar a área inicial profissional, entrar na seção de serviços e cadastrar corretamente o serviço "Sombrancelha", com descrição, preço de R$ 45,00, duração de 45 minutos e categoria "Sombrancelhas".
Status | *Aprovado*
Evidências | Vídeo do acesso à área profissional e do cadastro do serviço, juntamente com a tela de cadastro preenchida.
Observações | Nenhuma.


### 6. Caso de Teste: Cadastro de Horário de Atendimento pelo Profissional ###


https://github.com/user-attachments/assets/2f3ffc0b-5d0b-43f2-924f-59141c99d37a


|Campo | Valor |
|--------|----------------|
Código do Teste | CT-006
Nome do Teste | Cadastrar horário de atendimento do profissional
Responsável | Ingrid Almeida 
Data do teste | 24/08/2026 
Versão do Sistema | v1.0 
Módulo/Tela | Tela Horários do Profissional
Tipo de teste | Funcional 
Prioridade | Alta 

## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do teste | Verificar se o profissional consegue cadastrar corretamente seus dias e horários de disponibilidade para atendimento aos clientes.
Explicação da tela | A tela "Meus horários" permite que o profissional configure os dias da semana e os respectivos horários em que estará disponível para realizar atendimentos. Os horários cadastrados são apresentados na seção "Horários cadastrados".
Pré-condições | O usuário deve possuir uma conta de profissional cadastrada e realizar o login como profissional para acessar a área profissional do sistema.
Dados de entrada | Dia da semana: Segunda-feira; Horário inicial: 13:00; Horário final: 17:00.
Passos para execução |1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área inicial do profissional. / 6. Selecionar a opção "Horários". / 7. Selecionar o dia da semana "Segunda-feira". / 8. Informar o horário inicial "13:00". / 9. Informar o horário final "17:00". / 10. Selecionar a opção "Adicionar horário". / 11. Verificar se o horário aparece na seção "Horários cadastrados".
Resultado Esperado | O sistema deve permitir que o profissional informe o dia e os horários de atendimento e, após a confirmação, deve cadastrar a disponibilidade e apresentá-la na seção "Horários cadastrados".
Resultado Obtido | O profissional conseguiu acessar a tela "Meus horários", cadastrar a disponibilidade de segunda-feira das 13:00 às 17:00 e visualizar o horário corretamente na seção "Horários cadastrados".
Status | *Aprovado*
Evidências | Vídeo da área profissional e da tela "Meus horários", demonstrando o cadastro e a apresentação do horário cadastrado.
Observações: | Nenhuma.

### 7. Caso de Teste: Consulta de agendamentos do Profissional ###
 

https://github.com/user-attachments/assets/61a3c27a-79c8-46a9-b880-8e9886aa8faa


|Campo | Valor |
|--------|----------------|
Código do Teste | CT-007
Nome do Teste | Consultar agendamentos do profissional
Responsável | Ingrid Almeida 
Data do teste | 24/08/2026 
Versão do Sistema | v1.0 
Módulo/Tela | Tela Agendamentos do Profissional
Tipo de teste | Funcional 
Prioridade | Alta 

## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do teste | Verificar se o profissional consegue acessar a tela de agendamentos e se o sistema consulta corretamente os agendamentos realizados pelos clientes.
Explicação da tela | A tela "Meus agendamentos" permite que o profissional consulte os atendimentos marcados por seus clientes. As informações são obtidas a partir dos dados de agendamento registrados no banco de dados do sistema. Quando não existem agendamentos realizados, a tela apresenta uma mensagem informando que nenhum agendamento foi registrado.
Pré-condições | O usuário deve possuir uma conta de profissional cadastrada, realizar o login como profissional e acessar a área profissional do sistema.
Dados de entrada | Dados de agendamento registrados no banco de dados do cliente. No momento da execução do teste, não havia nenhum agendamento realizado por um cliente.
Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área inicial do profissional. / 6. Selecionar a opção "Agendamentos". / 7. Verificar a apresentação dos agendamentos realizados pelos clientes. / 8. Verificar a mensagem apresentada quando não existem agendamentos registrados.
Resultado Esperado | O sistema deve acessar corretamente a tela de agendamentos e consultar os registros relacionados ao profissional no banco de dados. Caso não existam agendamentos realizados, deve apresentar uma mensagem informando que nenhum agendamento foi registrado.
Resultado Obtido | A tela de agendamentos foi acessada corretamente e realizou a consulta dos dados relacionados aos agendamentos. Como não havia nenhum agendamento realizado por um cliente no momento do teste, o sistema apresentou corretamente a mensagem "Nenhum agendamento ainda".
Status | *Aprovado*
Evidências | Vídeo da área profissional e da tela "Meus agendamentos".
Observações: | A ausência de agendamentos na tela não caracteriza uma falha, pois não havia nenhum registro realizado por clientes no momento do teste. A funcionalidade está integrada ao banco de dados e preparada para apresentar os agendamentos quando forem realizados.