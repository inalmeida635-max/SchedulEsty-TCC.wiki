# Modelo de Formulário de Teste de Software - SCHEDULESTY #

###  1. Caso de Teste: Tela inicial ###


<img width="700" alt="TelaInicial" src="https://github.com/user-attachments/assets/a34be458-265f-409a-9fe7-88afb8593569" />


|Campo | Valor |
|--------|----------------|
Código do Teste | CT-001 |
Nome do Teste | Verificar apresentação visual da tela inicial |
Responsável | Ingrid Almeida |
Data do teste | 13/11/2026 |
Versão do Sistema | v2.0 (Firebase) |
Módulo/Tela | Tela Inicial |
Tipo de teste | Visual |
Prioridade | Alta |


## Descrição do Cenário ##

|Campo | Valor |
|--------|----------------|
Objetivo do Teste | Verificar se a tela inicial do sistema é apresentada corretamente ao usuário. 
Explicação da tela | Tela inicial de apresentação do SchedulEsty, contendo o logotipo SchedulEsty, o título “Agendamentos de estética, do jeito simples”, os botões “Entrar” e “Criar conta”, três cartões informativos (Agende em poucos cliques, Agenda organizada, Mensagens e fidelidade) e o rodapé do projeto. 
Pré-condições | O sistema deve estar disponível para acesso e a página inicial deve estar carregada corretamente. 
Dados de entrada | Não se aplica, pois a tela possui finalidade visual e de apresentação. 
Passos para execução | 1. Acessar o sistema SchedulEsty. / 2. Observar a tela inicial. / 3. Verificar a organização dos elementos visuais. / 4. Verificar logotipo, título, botões “Entrar” e “Criar conta”, cartões informativos e rodapé. 
Resultado Esperado | A tela deve ser exibida corretamente, apresentando os elementos visuais do sistema de forma organizada, legível e coerente com a identidade visual do SchedulEsty. 
Resultado Obtido | A tela foi apresentada corretamente, com os elementos visuais organizados e funcionando conforme o planejado. 
Status | *Aprovado*
Evidências | Captura de tela da página inicial do SchedulEsty.
Observações | Nenhuma.

### 2. Caso de Teste: Tela Escolha Usuário ### 


https://github.com/user-attachments/assets/d6fc223b-f9bb-420c-a5b9-849b4aa3696f


|Campo | Valor |
|--------|----------------| 
Código do Teste | CT-002
Nome do Teste | Escolha o Usuário 
Responsável | Ingrid Almeida
Data do teste | 13/11/2026  
Versão do Sistema | v2.0 (Firebase)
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
Passos para execução | 1. Acessar a página inicial do SchedulEsty / 2. Clicar na opção "Entrar". / 3. Verificar a tela de escolha do tipo de usuário. / 4. Selecionar Cliente ou Profissional. / 5. Verificar se o sistema direciona para a tela de login correspondente. / 6. Clicar em “← Voltar” e verificar o retorno à tela anterior. 
Resultado Esperado | O sistema deve apresentar corretamente as opções Cliente e Profissional e direcionar o usuário para a tela de login correspondente à opção selecionada. 
Resultado Obtido | A tela foi apresentada corretamente, assim o usuário consegue selecionar o tipo de acesso desejado sendo direcionado para a tela correspondente. 
Status | *Aprovado*
Evidências | Vídeo da tela de escolha entre Cliente e Profissional e da tela de login acessada após a seleção. 
Observações | Nenhuma.
 
### 3. Caso de Teste: Tela de Login do Cliente ###
 


https://github.com/user-attachments/assets/f7653a5d-e027-4b9b-9222-57148c22b508



|Campo | Valor |
|--------|----------------|
Código do Teste | CT-003 
Nome do Teste | Acessar a tela de login do cliente 
Responsável | Ingrid Almeida 
Data do teste | 13/11/2026 
Versão do Sistema | v2.0 (Firebase) 
Módulo/Tela | Login do Cliente 
Tipo de teste | Visual e Funcional 
Prioridade | Alta 
 
## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do Teste | Verificar se a tela de login do cliente é apresentada corretamente e disponibiliza os campos necessários para acesso ao sistema. 
Explicação da tela | A tela permite que o cliente acesse sua conta informando seu e-mail e senha. Caso o usuário ainda não possua cadastro, a tela disponibiliza uma opção para realizar um novo cadastro. 
Pré-condições | O usuário deve acessar a tela inicial do SchedulEsty e selecionar a opção Entrar como Cliente.  
Dados de entrada | E-mail e senha do cliente cadastrado. (conta de teste, com os dados já preenchidos no formulário no momento da gravação).
Passos para execução | 1. Acessar a página inicial do SchedulEsty/ 2. Clicar na opção "Entrar". / 3. Selecionar Cliente. / 4. Verificar a apresentação dos campos de e-mail e senha. / 5. Verificar a opção de cadastro para usuários que não possuem uma conta. 
Resultado Esperado | A tela de login deve apresentar corretamente os campos “E-mail” e “Senha”, além da opção para que usuários sem cadastro possam realizar seu cadastro. 
Resultado Obtido | A tela apresentou os campos de e-mail e senha e disponibilizou a opção de cadastro para novos usuários.
Status | *Aprovado*
Evidências | Vídeo da tela de login do cliente. 
Observações | Nenhuma.

### 4. Caso de Teste: Tela de Login do Profissional ###
 


https://github.com/user-attachments/assets/3e19c569-27ed-4251-9d2a-ed168715088c




|Campo | Valor |
|--------|----------------|
Código do Teste | CT-004
Nome do Teste | Acessar a tela de login do profissional
Responsável | Ingrid Almeida 
Data do teste | 13/11/2026 
Versão do Sistema | v2.0 (Firebase) 
Módulo/Tela | Login do Profissional 
Tipo de teste | Visual e Funcional 
Prioridade | Alta 
 
## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do Teste | Verificar se a tela de login do profissional é apresentada corretamente e disponibiliza os campos necessários para acesso ao sistema. 
Explicação da tela | A tela permite que o profissional acesse sua conta informando seu e-mail e senha. Caso o usuário ainda não possua cadastro, a tela disponibiliza uma opção para realizar um novo cadastro. 
Pré-condições | O usuário deve acessar a tela inicial do SchedulEsty e selecionar a opção Entrar como Profissional.  
Dados de entrada | E-mail e senha do profissional cadastrado. (conta de teste, com os dados já preenchidos no formulário no momento da gravação).
Passos para execução | 1. Acessar a página inicial doSchedulEsty / 2. Clicar na opção "Entrar". / 3. Selecionar Profissional. / 4. Verificar a apresentação dos campos de e-mail e senha. / 5. Verificar a opção de cadastro para usuários que não possuem uma conta. 
Resultado Esperado | A tela de login deve apresentar corretamente os campos “E-mail” e “Senha”, além da opção para que usuários sem cadastro possam realizar seu cadastro. 
Resultado Obtido | A tela apresentou os campos de e-mail e senha e disponibilizou a opção de cadastro para novos usuários.
Status | *Aprovado*
Evidências | Vídeo da tela de login do profissional. 
Observações | Nenhuma.


### 5. Caso de Teste: Tela de Serviços Profissional ###
 


https://github.com/user-attachments/assets/67cf16e9-18df-4ac8-b95a-728650dd837f



|Campo | Valor |
|--------|----------------|
Código do Teste | CT-005 
Nome do Teste | Cadastrar serviços do profissional 
Responsável | Ingrid Almeida 
Data do teste | 13/11/2026 
Versão do Sistema | v2.0 (Firebase) 
Módulo/Tela | Tela de Serviços do Profissional
Tipo de teste | Funcional 
Prioridade | Alta 
 
## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do teste | Verificar se o profissional consegue acessar sua área de gerenciamento e cadastrar corretamente um novo serviço para disponibilizá-lo aos clientes.
Explicação da tela | A tela permite que o profissional cadastre um procedimento informando seu nome, descrição, preço, duração, categoria e ícone. Após o cadastro, o serviço fica disponível para gerenciamento e utilização no sistema.
Pré-condições | O usuário deve possuir uma conta de profissional cadastrada e acessar o sistema realizando login como profissional.
Dados de entrada | Serviço: Sobrancelha; Preço: R$ 45,00; Duração: 45 minutos; Categoria: Sobrancelhas.
Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a tela inicial da área profissional. / 6. Acessar a opção "Serviços". / 7. Clicar em “+ Novo serviço”. / 8. Informar o nome "Sobrancelha". / 9. Informar o preço de R$ 45,00. / 10. Informar a duração de 45 minutos. / 11. Selecionar a categoria "Sobrancelhas". / 12. Clicar em “Salvar” e verificar o serviço na lista.
Resultado Esperado | O sistema deve permitir o preenchimento dos dados do serviço e realizar seu cadastro corretamente, sem apresentar erros, disponibilizando o novo serviço tanto na área de serviços do profissional, quanto para o cliente.
Resultado Obtido | O profissional conseguiu realizar o login, acessar a área inicial profissional, entrar na seção de serviços e cadastrar corretamente o serviço "Sobrancelha", com preço de R$ 45,00, duração de 45 minutos e categoria "Sobrancelhas".
Status | *Aprovado*
Evidências | Vídeo do acesso à área profissional e do cadastro do serviço, juntamente com a tela de cadastro preenchida.
Observações | Nenhuma.


### 6. Caso de Teste: Cadastro de Horário de Atendimento pelo Profissional ###



https://github.com/user-attachments/assets/6cc7c5c7-f5ae-4d1c-939c-e5f4d6d40e2d



|Campo | Valor |
|--------|----------------|
Código do Teste | CT-006
Nome do Teste | Cadastrar horário de atendimento do profissional
Responsável | Ingrid Almeida 
Data do teste | 13/11/2026 
Versão do Sistema | v2.0 (Firebase) 
Módulo/Tela | Tela Disponibilidade do Profissional
Tipo de teste | Funcional 
Prioridade | Alta 

## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do teste | Verificar se o profissional consegue cadastrar corretamente seus dias e horários de disponibilidade para atendimento aos clientes.
Explicação da tela | A tela "Disponibilidade" permite que o profissional configure, para cada dia da semana, os horários em que estará disponível para realizar atendimentos. Os horários cadastrados aparecem listados dentro do cartão do respectivo dia.
Pré-condições | O usuário deve possuir uma conta de profissional cadastrada e realizar o login como profissional para acessar a área profissional do sistema.
Dados de entrada | Dia da semana: Segunda-feira; Horário inicial: 13:00; Horário final: 17:00.
Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área inicial do profissional. / 6. Selecionar a opção "Disponibilidade" no menu. / 7. No cartão "Segunda-feira", clicar em "+ Horário". / 8. Informar o horário inicial "13:00" (campo Início). / 9. Informar o horário final "17:00" (campo Fim). / 10. Clicar em "Salvar". / 11. Verificar se o horário "13:00 às 17:00" aparece no cartão de segunda-feira.
Resultado Esperado | O sistema deve permitir que o profissional informe o dia e os horários de atendimento e, após a confirmação, deve cadastrar a disponibilidade e apresentá-la no cartão do dia correspondente.
Resultado Obtido | O profissional conseguiu acessar a tela "Disponibilidade", cadastrar a disponibilidade de segunda-feira das 13:00 às 17:00 e visualizar o horário corretamente no cartão de segunda-feira.
Status | *Aprovado*
Evidências | Vídeo da área profissional e da tela "Disponibilidade", demonstrando o cadastro e a apresentação do horário cadastrado.
Observações: | Nenhuma.

### 7. Caso de Teste: Consulta de agendamentos do Profissional ###
 


https://github.com/user-attachments/assets/936d4736-45fd-4fb7-ad58-d9448576db66



|Campo | Valor |
|--------|----------------|
Código do Teste | CT-007
Nome do Teste | Consultar agendamentos do profissional
Responsável | Ingrid Almeida 
Data do teste | 13/11/2026 
Versão do Sistema | v2.0 (Firebase) 
Módulo/Tela | Tela Agendamentos do Profissional
Tipo de teste | Funcional 
Prioridade | Alta 

## Descrição do Cenário ##
|Campo | Valor |
|--------|----------------|
Objetivo do teste | Verificar se o profissional consegue acessar a tela de agendamentos e se o sistema consulta corretamente os agendamentos realizados pelos clientes.
Explicação da tela | A tela "Agendamentos" permite que o profissional gerencie as solicitações feitas por seus clientes, separadas nas abas Pendentes, Confirmados e Todas. Cada solicitação pendente pode ser confirmada ou cancelada, e os agendamentos confirmados passam a aparecer na Agenda e na tela inicial do profissional.
Pré-condições | O usuário deve possuir uma conta de profissional cadastrada, realizar o login como profissional e acessar a área profissional do sistema.
Dados de entrada | Agendamento de teste já solicitado por um cliente (serviço "Sobrancelha"), com status "Pendente".
Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área inicial do profissional e verificar o agendamento pendente. / 6. Selecionar a opção "Agendamentos" no menu. / 7. Verificar a solicitação do cliente com status "Pendente". / 8. Clicar em "Confirmar". / 9. Verificar a mensagem "Agendamento confirmado". / 10. Acessar a "Agenda" e a tela inicial e verificar o agendamento com status "Confirmado".
Resultado Esperado | O sistema deve listar a solicitação do cliente, permitir sua confirmação e refletir o novo status "Confirmado" na Agenda e na tela inicial do profissional.
Resultado Obtido | A solicitação do cliente foi apresentada com status "Pendente". Após clicar em "Confirmar", o sistema exibiu a mensagem "Agendamento confirmado" e o agendamento passou a aparecer com status "Confirmado" na Agenda e na tela inicial.
Status | *Aprovado*
Evidências | Vídeo da área profissional, da tela "Agendamentos" e da confirmação do agendamento.
Observações | Nenhuma.