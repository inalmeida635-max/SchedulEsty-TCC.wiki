# Caso de Testes SchedulEsty 

# 1. Caso de Teste: Tela Inicial – Seleção de Tipo de Acesso

<img src="https://github.com/user-attachments/assets/2674fafc-dffb-43d3-ad3e-ed374185a15a" width="700">


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-001 |
| Nome do Teste | Acessar a tela inicial e selecionar tipo de usuário |
| Responsável | Ingrid Almeida |
| Data do teste | 14/11/2026 |
| Versão do Sistema | v2.0   |
| Módulo/Tela | Tela Inicial |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

### Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se a tela inicial do SchedulEsty é apresentada corretamente, disponibilizando as opções de acesso para clientes e profissionais, além das opções de cadastro. |
| Explicação da tela | A tela inicial apresenta a identidade visual do SchedulEsty, com logotipo, slogan e duas opções principais de acesso: "Sou cliente", destinada aos usuários que desejam buscar serviços e agendar horários, e "Sou profissional", destinada aos profissionais que desejam gerenciar suas agendas e clientes. Também disponibiliza links para cadastro de novos usuários. |
| Pré-condições | O usuário deve acessar o endereço do sistema SchedulEsty por meio de um navegador com acesso à internet. |
| Dados de entrada | Não são necessários dados de entrada para visualizar a tela inicial. |
| Passos para execução | 1. Acessar o endereço do SchedulEsty pelo navegador. / 2. Aguardar o carregamento da página inicial. / 3. Verificar a apresentação do logotipo e do slogan do sistema. / 4. Verificar a opção "Sou cliente". / 5. Verificar a opção "Sou profissional". / 6. Verificar os links de cadastro para novos clientes e profissionais. |
| Resultado Esperado | O sistema deve apresentar corretamente a tela inicial, com sua identidade visual, as opções de acesso para clientes e profissionais e os respectivos links de cadastro, permitindo que o usuário escolha como deseja utilizar a plataforma. |
| Resultado Obtido | A tela inicial foi apresentada corretamente, exibindo o logotipo SchedulEsty, o slogan "Agendamentos de estética, do jeito simples", as opções "Sou cliente" e "Sou profissional", além dos links para cadastro de novos usuários. |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |



# 2. Caso de Teste: Cadastro de Cliente


https://github.com/user-attachments/assets/3b7014ce-596a-4239-8bb7-3b631e37aff8


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-002 |
| Nome do Teste | Realizar cadastro como cliente |
| Responsável | Ingrid Almeida |
| Data do teste | 14/11/2026 |
| Versão do Sistema | v2.0 |
| Módulo/Tela | Cadastro de Cliente |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se um novo usuário consegue realizar seu cadastro como cliente, preenchendo corretamente todas as informações solicitadas pelo sistema. |
| Explicação da tela | A tela de cadastro permite que novos usuários criem uma conta na plataforma SchedulEsty, informando seus dados pessoais e criando uma senha para acessar o sistema. Após o envio do cadastro, o sistema encaminha um e-mail para confirmação do endereço eletrônico informado. |
| Pré-condições | O usuário deve acessar a página inicial do SchedulEsty e selecionar a opção de cadastro como cliente. |
| Dados de entrada | Nome completo, e-mail, telefone, data de nascimento, senha e confirmação de senha. |
| Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Cadastre-se como cliente". / 3. Acessar o formulário de cadastro. / 4. Preencher o campo de nome completo. / 5. Informar o endereço de e-mail. / 6. Preencher o número de telefone. / 7. Informar a data de nascimento. / 8. Criar uma senha. / 9. Confirmar a senha no campo correspondente. / 10. Enviar o formulário de cadastro. / 11. Verificar a resposta apresentada pelo sistema após o envio. |
| Resultado Esperado | O sistema deve permitir o preenchimento de todos os campos obrigatórios e realizar o cadastro do cliente após o envio das informações. Também deve encaminhar um e-mail para o endereço informado, solicitando a confirmação do cadastro. |
| Resultado Obtido | O cadastro foi realizado por meio do preenchimento dos dados pessoais e das informações de acesso solicitadas pelo sistema. Após o envio, foi encaminhado um e-mail ao endereço eletrônico informado para confirmação. |
| Status | **Aprovado** |
| Evidências | Vídeo |
| Observações | Nenhuma|


# 3. Caso de Teste: Cadastro de Profissional


https://github.com/user-attachments/assets/e162c572-f32b-4515-909a-77bcc3a6a4b1


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-003 |
| Nome do Teste | Realizar cadastro como profissional |
| Responsável | Ingrid Almeida |
| Data do teste | 14/11/2026 |
| Versão do Sistema | v2.0 |
| Módulo/Tela | Cadastro de Profissional |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se um novo usuário consegue realizar seu cadastro como profissional, preenchendo corretamente todas as informações solicitadas pelo sistema. |
| Explicação da tela | A tela de cadastro permite que profissionais criem uma conta na plataforma SchedulEsty, informando seus dados pessoais, informações do estabelecimento e especialidade de atuação, além de definir uma senha para acessar o sistema. |
| Pré-condições | O usuário deve acessar a página inicial do SchedulEsty e selecionar a opção de cadastro como profissional. |
| Dados de entrada | Nome completo, e-mail, nome da empresa/estabelecimento, especialidade, senha e confirmação de senha. |
| Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção "Cadastre-se como profissional". / 3. Acessar o formulário de cadastro. / 4. Preencher o nome completo. / 5. Informar o e-mail. / 6. Preencher o nome da empresa ou estabelecimento. / 7. Informar a especialidade profissional. / 8. Criar uma senha. / 9. Confirmar a senha. / 10. Enviar o formulário de cadastro. |
| Resultado Esperado | O sistema deve permitir o preenchimento dos campos obrigatórios e realizar corretamente o cadastro do profissional. |
| Resultado Obtido | O cadastro foi realizado com sucesso por meio do preenchimento dos dados pessoais, informações do estabelecimento, especialidade e dados de acesso. |
| Status | **Aprovado** |
| Evidências | Vídeo |
| Observações | A confirmação do endereço de e-mail será documentada separadamente no CT-004, contemplando clientes e profissionais. |

# 4. Caso de Teste: Confirmação de E-mail

**Imagem 1: E-mail de confirmação recebido:**

<img src="https://github.com/user-attachments/assets/0f821e77-ac17-4a3d-9cbe-c188403427aa" width="400"/>

**Imagem 2: Confirmação do e-mail:**

<img src="https://github.com/user-attachments/assets/ee7ba4bd-5b2c-4db7-bdd4-4eda4552ba45" width="400"/> 

| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-004 |
| Nome do Teste | Confirmar endereço de e-mail do usuário |
| Responsável | Ingrid Almeida |
| Data do teste | 14/11/2026 |
| Versão do Sistema | v2.0 |
| Módulo/Tela | Verificação de E-mail |
| Tipo de teste | Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o sistema envia corretamente um e-mail de confirmação após o cadastro e permite validar o endereço eletrônico do usuário. |
| Explicação da tela | A funcionalidade realiza a confirmação do endereço eletrônico informado durante o cadastro, enviando uma mensagem com um link de verificação. O procedimento é o mesmo para clientes e profissionais. |
| Pré-condições | O usuário deve ter realizado o cadastro como cliente ou profissional no SchedulEsty e informado um endereço de e-mail válido. |
| Dados de entrada | Endereço de e-mail informado durante o cadastro e mensagem de confirmação recebida. |
| Passos para execução | 1. Realizar o cadastro como cliente ou profissional. / 2. Aguardar o envio do e-mail de confirmação. / 3. Acessar a caixa de entrada do endereço eletrônico informado. / 4. Localizar a mensagem enviada pelo SchedulEsty. / 5. Abrir o e-mail recebido. / 6. Acessar o link de confirmação disponibilizado na mensagem. / 7. Verificar se o endereço eletrônico foi confirmado pelo sistema. |
| Resultado Esperado | O sistema deve enviar um e-mail de confirmação ao endereço informado e permitir que o usuário valide seu e-mail por meio do link disponibilizado. |
| Resultado Obtido | O usuário recebeu o e-mail de confirmação e realizou o procedimento de validação do endereço eletrônico com sucesso. |
| Status | **Aprovado** |
| Evidências | Captura de tela do e-mail. |
| Observações | A funcionalidade é compartilhada entre os cadastros de clientes e profissionais, não sendo necessário criar casos de teste separados para cada tipo de usuário. |


# 5. Caso de Teste: Recuperação e Redefinição de Senha

**Imagem 3: E-mail de redefinição recebido:**

<img src="https://github.com/user-attachments/assets/683823bc-5dbd-4164-82cf-f4b2197c8a29" width="400"/> 

**Imagem 4: Redefinição da senha:**

<img src="https://github.com/user-attachments/assets/37f5d67c-adbd-4dba-a2b3-5cedffe18357" width="400"/> 

**Imagem 5: Confirmação da senha:**

<img src="https://github.com/user-attachments/assets/b40b659a-2f05-41da-ba6f-ea5acc03f766" width="400"/> 


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-005 |
| Nome do Teste | Recuperar e redefinir senha do usuário |
| Responsável | Ingrid Almeida |
| Data do teste | 14/11/2026 |
| Versão do Sistema | v2.0 |
| Módulo/Tela | Recuperação de Senha |
| Tipo de teste | Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se clientes e profissionais conseguem recuperar o acesso às suas contas por meio da solicitação de redefinição de senha. |
| Explicação da tela | A funcionalidade permite que o usuário solicite a recuperação de sua senha informando o e-mail cadastrado. Após a solicitação, o sistema deve enviar uma mensagem contendo um link para redefinição, permitindo a criação de uma nova senha. |
| Pré-condições | O usuário deve possuir uma conta cadastrada no SchedulEsty e ter acesso ao endereço de e-mail vinculado à conta. |
| Dados de entrada | Endereço de e-mail cadastrado na plataforma. |
| Passos para execução | 1. Acessar a página inicial do SchedulEsty. / 2. Selecionar a opção de acesso como cliente ou profissional. / 3. Acessar a tela de login correspondente. / 4. Selecionar a opção "Esqueci minha senha". / 5. Informar o e-mail cadastrado. / 6. Enviar a solicitação de recuperação. / 7. Acessar a caixa de entrada do e-mail informado. / 8. Localizar a mensagem enviada pelo SchedulEsty. / 9. Acessar o link de redefinição de senha. / 10. Criar e confirmar uma nova senha. / 11. Verificar se a alteração foi realizada com sucesso. |
| Resultado Esperado | O sistema deve receber a solicitação, enviar um e-mail com o link de redefinição e permitir que o usuário cadastre uma nova senha para acessar sua conta. |
| Resultado Obtido | A recuperação de senha foi realizada com sucesso. O sistema enviou o e-mail com o link de redefinição, permitindo cadastrar uma nova senha. |
| Status | **Aprovado**|
| Evidências | Captura de tela |
| Observações | A funcionalidade atende tanto clientes quanto profissionais, utilizando o mesmo procedimento de recuperação de senha. |

# 6. Caso de Teste: Login do cliente

<img src="https://github.com/user-attachments/assets/78261b76-5097-487d-a788-3d53e15eb269" width="700">

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-006 |
| **Nome do Teste** | Login do cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Login do cliente |
| **Tipo de teste** | Funcional |
| **Prioridade** | Alta |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue acessar sua conta utilizando e-mail e senha cadastrados. |
| **Explicação da tela** | A tela de login do cliente permite que usuários cadastrados acessem suas contas por meio dos campos de e-mail e senha. |
| **Pré-condições** | O cliente deve possuir uma conta cadastrada e com e-mail confirmado. |
| **Dados de entrada** | E-mail cadastrado e senha correspondente. |
| **Passos para execução** | 1. Acessar a tela de login do cliente. / 2. Preencher o campo de e-mail. / 3. Preencher o campo de senha. / 4. Clicar no botão de entrar. |
| **Resultado Esperado** | O sistema deve validar as credenciais e permitir o acesso à área do cliente. |
| **Resultado Obtido** | O login foi realizado com sucesso. O sistema validou o e-mail e a senha informados e permitiu o acesso à área do cliente, conforme esperado. |
| **Status** | **Aprovado** |
| **Evidências** | Captura de tela |
| **Observações** | Nenhuma|


# 7. Caso de Teste: Tela de explorar serviços


https://github.com/user-attachments/assets/d1dc46fb-30ed-4627-910f-eaeb6b93cfdf


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-007 |
| **Nome do Teste** | Explorar serviços |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Explorar serviços |
| **Tipo de teste** | Funcional |
| **Prioridade** | Alta |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue visualizar e explorar os estabelecimentos e profissionais disponíveis na plataforma. |
| **Explicação da tela** | A tela apresenta uma área de busca para localizar estabelecimentos ou profissionais, além de cartões com informações como nome, tipo de profissional, especialidade, quantidade de serviços e avaliações. |
| **Pré-condições** | O cliente deve estar conectado à sua conta. |
| **Dados de entrada** | Não se aplica. |
| **Passos para execução** | 1. Acessar a conta do cliente. / 2. Abrir a tela de explorar serviços. / 3. Verificar a exibição da barra de pesquisa. / 4. Verificar os cartões dos estabelecimentos e profissionais disponíveis. / 5. Conferir as informações apresentadas em cada cartão. |
| **Resultado Esperado** | O sistema deve apresentar corretamente os estabelecimentos e profissionais disponíveis, exibindo suas informações e avaliações. |
| **Resultado Obtido** | A tela de explorar serviços foi exibida com sucesso, apresentando a barra de pesquisa e os cartões dos profissionais, com suas respectivas informações e avaliações. |
| **Status** | **Aprovado** |
| **Evidências** | Vídeo |
| **Observações** | Nenhuma |


# 8. Caso de Teste: Tela de Meus Agendamentos do cliente

<img src="https://github.com/user-attachments/assets/f41877b5-46b1-4239-8cfa-2964d1637646" width="700">

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-008 |
| **Nome do Teste** | Tela de Meus Agendamentos do cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Meus agendamentos |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue visualizar seus agendamentos e consultar as informações de cada atendimento. |
| **Explicação da tela** | A tela apresenta a seção "Meus agendamentos", com os próximos horários organizados em uma tabela contendo profissional, serviço, data, horário, status do agendamento e opção para cancelamento. |
| **Pré-condições** | O cliente deve estar conectado à sua conta e possuir agendamentos registrados. |
| **Dados de entrada** | Não se aplica. |
| **Passos para execução** | 1. Acessar a conta do cliente. / 2. Abrir a seção "Meus agendamentos". / 3. Verificar os agendamentos exibidos. / 4. Conferir as informações de profissional, serviço, data, horário e status. / 5. Verificar a disponibilidade da opção de cancelamento. |
| **Resultado Esperado** | O sistema deve exibir corretamente os agendamentos do cliente, apresentando todas as informações correspondentes e a opção de cancelamento. |
| **Resultado Obtido** | Os agendamentos foram exibidos com sucesso, apresentando as informações do profissional, serviço, data, horário, status e opção de cancelamento. |
| **Status** | **Aprovado** |
| **Evidências** | Captura de tela|
| **Observações** | Nenhuma |


# 9. Caso de teste: Histórico de agendamentos do cliente

<img src="https://github.com/user-attachments/assets/c48fb0e7-262a-4378-97f7-c2213728708f"  width="700">

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-009 |
| **Nome do Teste** | Histórico de agendamentos do cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Histórico de agendamentos |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue consultar o histórico de seus agendamentos anteriores. |
| **Explicação da tela** | A tela apresenta exclusivamente os agendamentos anteriores do cliente, exibindo o nome do profissional, serviço, data, horário e status de cada atendimento, como cancelado ou concluído. Nos atendimentos concluídos, também é disponibilizada a opção de avaliação. |
| **Pré-condições** | O cliente deve estar conectado à sua conta e possuir agendamentos anteriores registrados. |
| **Dados de entrada** | Não se aplica. |
| **Passos para execução** | 1. Acessar a conta do cliente. / 2. Abrir a tela de histórico de agendamentos. / 3. Verificar os registros apresentados. / 4. Conferir as informações de cada agendamento e seus respectivos status. / 5. Verificar a opção de avaliação nos atendimentos concluídos. |
| **Resultado Esperado** | O sistema deve exibir corretamente o histórico de agendamentos do cliente, apresentando as informações dos atendimentos anteriores, seus respectivos status e a opção de avaliação para os atendimentos concluídos. |
| **Resultado Obtido** | O histórico foi exibido com sucesso, apresentando os agendamentos anteriores, suas informações, os status de cancelado e concluído e a opção de avaliação nos atendimentos concluídos. |
| **Status** | **Aprovado** |
| **Evidências** | Captura de tela da tela de histórico de agendamentos. |
| **Observações** | Nenhuma |


# 10. Caso de Teste: Avaliação de atendimento pelo cliente


https://github.com/user-attachments/assets/d7daa03b-4c3a-4b88-a7c9-c6c509b1f9bc


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-010 |
| **Nome do Teste** | Avaliação de atendimento pelo cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Avaliação de atendimento |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue avaliar um atendimento realizado. |
| **Explicação da tela** | A funcionalidade permite que o cliente registre sua experiência com o atendimento por meio de um comentário escrito e de uma classificação por estrelas. |
| **Pré-condições** | O cliente deve estar conectado à sua conta e possuir um atendimento concluído ainda não avaliado. |
| **Dados de entrada** | Comentário sobre o atendimento e classificação por estrelas. |
| **Passos para execução** | 1. Acessar o histórico de agendamentos. / 2. Localizar um atendimento concluído. / 3. Clicar no botão "Avaliar". / 4. Escrever um comentário sobre a experiência. / 5. Selecionar as estrelas correspondentes à avaliação. / 6. Confirmar o envio. |
| **Resultado Esperado** | O sistema deve registrar o comentário e a classificação por estrelas, identificando o atendimento como avaliado. |
| **Resultado Obtido** | A avaliação foi realizada com sucesso, registrando o comentário e a classificação por estrelas. O atendimento passou a apresentar o status "Avaliado". |
| **Status** | **Aprovado** |
| **Evidências** | Vídeo |
| **Observações** | Nenhuma |


# 11. Caso de Teste: Mensagens do cliente

<img src="https://github.com/user-attachments/assets/f3ebcb1a-a2d6-4071-9403-0567b4d5f261" width="700">


<img src="https://github.com/user-attachments/assets/1818e4bb-9483-4f5c-9118-f588e778e283" width="700">


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-011 |
| **Nome do Teste** | Mensagens do cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Mensagens |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue visualizar e localizar suas conversas com profissionais pela área de mensagens. |
| **Explicação da tela** | A tela apresenta a lista de conversas do cliente, exibindo o nome e a foto do contato, o horário da última mensagem, uma prévia da mensagem e indicadores de mensagens novas. Também possui um campo para pesquisar conversas. |
| **Pré-condições** | O cliente deve estar conectado à sua conta e possuir conversas registradas. |
| **Dados de entrada** | Nome do contato para pesquisa, quando necessário. |
| **Passos para execução** | 1. Acessar a conta do cliente. / 2. Abrir a seção "Mensagens". / 3. Verificar as conversas exibidas. / 4. Conferir os nomes dos contatos, horários e prévias das mensagens. / 5. Verificar os indicadores de mensagens novas. / 6. Utilizar o campo de pesquisa para localizar uma conversa. |
| **Resultado Esperado** | O sistema deve apresentar corretamente as conversas, suas informações e os indicadores de novas mensagens, permitindo também pesquisar contatos. |
| **Resultado Obtido** | A tela de mensagens foi exibida com sucesso, apresentando as conversas, informações dos contatos, horários, prévias das mensagens e indicadores de novas mensagens. |
| **Status** | **Aprovado** |
| **Evidências** | Captura de tela|
| **Observações** | Nenhuma |


# 12. Caso de Teste: Programa de fidelidade do cliente

<img src="https://github.com/user-attachments/assets/61621754-63e2-4d50-9fd1-4a1ee783c3d5" width="700">

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-012 |
| **Nome do Teste** | Programa de fidelidade do cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Fidelidade |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue consultar seus pontos acumulados, sua categoria no programa de fidelidade e os benefícios correspondentes. |
| **Explicação da tela** | A tela apresenta a quantidade total de pontos do cliente, sua categoria atual no programa de fidelidade, o benefício de desconto correspondente e uma barra de progresso que indica quantos pontos faltam para alcançar a próxima categoria. |
| **Pré-condições** | O cliente deve estar conectado à sua conta e possuir cadastro no programa de fidelidade. |
| **Dados de entrada** | Não se aplica. |
| **Passos para execução** | 1. Acessar a conta do cliente. / 2. Abrir a seção "Fidelidade". / 3. Verificar a quantidade total de pontos. / 4. Conferir a categoria atual e o benefício correspondente. / 5. Verificar a barra de progresso para a próxima categoria. |
| **Resultado Esperado** | O sistema deve apresentar corretamente a pontuação acumulada, a categoria do cliente, os benefícios disponíveis e o progresso necessário para alcançar o próximo nível. |
| **Resultado Obtido** | A tela de fidelidade foi exibida com sucesso, apresentando a pontuação total, a categoria Bronze, o benefício de 5% de desconto e o progresso para alcançar a categoria Prata. |
| **Status** | **Aprovado** |
| **Evidências** | Captura de tela |
| **Observações** | Nenhuma |


# 13. Caso de Teste: Perfil do cliente

<img src="https://github.com/user-attachments/assets/0b635621-199b-42e6-b79b-a05210a63ebb" width="700">

<img src="https://github.com/user-attachments/assets/e4726499-5234-4d5c-a17f-c95c2a2174ae"  width="700">


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-013 |
| **Nome do Teste** | Perfil do cliente |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 14/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Meu perfil |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o cliente consegue visualizar e atualizar seus dados pessoais e preencher sua ficha de saúde. |
| **Explicação da tela** | A área de perfil permite visualizar e editar informações pessoais, como foto, nome, telefone e data de nascimento. Também apresenta a opção de redefinição de senha e a ficha de saúde (anamnese), com campos para registrar informações importantes para a realização dos atendimentos. |
| **Pré-condições** | O cliente deve estar conectado à sua conta. |
| **Dados de entrada** | Dados pessoais atualizados e informações da ficha de saúde, como alergias, condições de pele, medicamentos em uso, cirurgias ou procedimentos recentes e observações gerais. |
| **Passos para execução** | 1. Acessar a conta do cliente. / 2. Abrir a seção "Meu perfil". / 3. Verificar os dados pessoais apresentados. / 4. Verificar a opção de alteração da foto. / 5. Conferir a opção de redefinição de senha. / 6. Preencher ou atualizar as informações da ficha de saúde. / 7. Clicar em "Salvar ficha". / 8. Verificar a opção "Salvar alterações" dos dados pessoais. |
| **Resultado Esperado** | O sistema deve permitir visualizar e atualizar os dados pessoais do cliente, além de preencher e salvar as informações da ficha de saúde. |
| **Resultado Obtido** | A área de perfil foi exibida corretamente, permitindo visualizar e atualizar os dados pessoais, acessar a opção de redefinição de senha e preencher e salvar as informações da ficha de saúde. |
| **Status** | **Aprovado** |
| **Evidências** | Vídeo |
| **Observações** | A funcionalidade de exclusão de conta ainda não está disponível no sistema, sendo considerada um plano de implementação futura. |


# 14. Caso de Teste: Login do Profissional

<img src="https://github.com/user-attachments/assets/02426ea9-d053-4dce-874d-ad2e9a4a8c22" width="700">



| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-014 |
| Nome do Teste | Acessar tela de login do profissional |
| Responsável | Ingrid Almeida |
| Data do teste | 24/08/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Login do Profissional |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se a tela de login do profissional é apresentada corretamente e se os campos de e-mail e senha permitem o preenchimento dos dados de acesso. |
| Explicação da tela | A tela de login do profissional permite que usuários cadastrados acessem a área profissional do Schedulesty por meio de suas credenciais. A interface apresenta os campos de e-mail e senha, o botão "Entrar", a opção "Esqueci minha senha", o acesso ao cadastro e a opção para retornar à tela anterior. O campo de e-mail também apresenta uma indicação visual quando o endereço informado é válido. |
| Pré-condições | O usuário deve possuir uma conta de profissional cadastrada e acessar a opção de entrada como profissional na tela de seleção de tipo de acesso. |
| Dados de entrada | Endereço de e-mail e senha cadastrados para uma conta de profissional. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Verificar a apresentação da tela de login. / 5. Informar um endereço de e-mail válido. / 6. Informar a senha cadastrada. / 7. Verificar a indicação de validação do e-mail e a apresentação dos demais elementos da tela. |
| Resultado Esperado | O sistema deve apresentar corretamente a tela de login do profissional, permitindo o preenchimento dos campos de e-mail e senha. O endereço de e-mail válido deve apresentar a indicação de validação, e os demais botões e opções devem estar disponíveis para utilização. |
| Resultado Obtido | A tela de login do profissional foi apresentada corretamente. Os campos de e-mail e senha foram exibidos, com os dados de acesso preenchidos. O sistema apresentou a indicação visual de e-mail válido, enquanto a senha permaneceu oculta por meio de caracteres de proteção. Também foram exibidas corretamente as opções "Entrar", "Esqueci minha senha", "Cadastre-se" e "Voltar". |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |


# 15. Caso de Teste: Painel Inicial do Profissional – Visão Geral

<img src="https://github.com/user-attachments/assets/0a0d66bb-d83d-4465-af76-a9f7dd006232" width="700">


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-015 |
| Nome do Teste | Visualizar painel inicial do profissional |
| Responsável | Ingrid Almeida |
| Data do teste | 16/11/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Painel Inicial do Profissional |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o painel inicial do profissional apresenta corretamente os indicadores de desempenho, os próximos agendamentos e as opções de navegação disponíveis no sistema. |
| Explicação da tela | O painel inicial apresenta uma visão geral das atividades do profissional. A tela disponibiliza indicadores referentes aos agendamentos do dia, pendências de confirmação, faturamento mensal e avaliação média. Também apresenta uma tabela com os próximos agendamentos, contendo informações sobre os clientes, serviços, datas, horários e status. O menu lateral permite acessar diferentes funcionalidades, como Agenda, Agendamentos, Histórico, Serviços, Disponibilidade, Feedbacks, Financeiro, Estoque, Relatórios e Notificações. |
| Pré-condições | O profissional deve possuir uma conta cadastrada, realizar o login corretamente e acessar a área profissional do sistema. |
| Dados de entrada | Dados cadastrados no sistema referentes aos agendamentos, faturamento, avaliações e informações dos clientes. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área profissional do sistema. / 6. Verificar a apresentação dos indicadores do painel inicial. / 7. Verificar a tabela de próximos agendamentos. / 8. Verificar as opções disponíveis no menu lateral. |
| Resultado Esperado | O sistema deve apresentar corretamente o painel inicial do profissional, exibindo os indicadores de agendamentos, pendências de confirmação, faturamento e avaliação média. A tabela deve apresentar os próximos agendamentos com suas respectivas informações, e o menu lateral deve disponibilizar as opções de navegação do sistema. |
| Resultado Obtido | O painel inicial foi apresentado corretamente, exibindo 3 agendamentos hoje, 0 pendências de confirmação, R$ 45,00 de faturamento do mês e avaliação média de 4,5. A tabela de próximos agendamentos apresentou os registros com informações dos clientes, serviços, datas, horários e status de confirmação. O menu lateral também apresentou as opções de navegação disponíveis na área profissional. |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |

# 16. Caso de Teste: Agenda do Profissional 

<img src="https://github.com/user-attachments/assets/95aaafb1-6a7d-43e4-86e1-cdc799baaa39" width="700">



| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-016 |
| Nome do Teste | Agenda do Profissional |
| Responsável | Ingrid Almeida |
| Data do teste | 16/11/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Agendamentos |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o profissional consegue visualizar e gerenciar as solicitações de agendamento realizadas pelos clientes, identificando seus respectivos horários, serviços e status. |
| Explicação da tela | A tela "Agendamentos" permite que o profissional gerencie as solicitações realizadas pelos clientes. A interface apresenta três categorias: "Pendentes", "Confirmados" e "Em aberto", permitindo organizar os agendamentos de acordo com seus status. Cada registro apresenta o nome do cliente, serviço solicitado, data, horário e situação do agendamento. Também disponibiliza opções de interação, como visualizar mensagens, consultar detalhes, confirmar, concluir ou cancelar um agendamento. |
| Pré-condições | O profissional deve possuir uma conta cadastrada, realizar o login corretamente e acessar a área profissional do sistema. Devem existir solicitações de agendamento registradas. |
| Dados de entrada | Dados de agendamento registrados no sistema, contendo informações do cliente, serviço solicitado, data, horário e status da solicitação. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área profissional do sistema. / 6. Selecionar a opção "Agendamentos" no menu lateral. / 7. Verificar as categorias "Pendentes", "Confirmados" e "Em aberto". / 8. Verificar as informações apresentadas na lista de solicitações. / 9. Identificar as opções de gerenciamento disponíveis para o agendamento. |
| Resultado Esperado | O sistema deve apresentar corretamente as solicitações de agendamento, organizadas de acordo com seus respectivos status. Cada registro deve exibir as informações do cliente, serviço, data e horário, disponibilizando as opções de gerenciamento correspondentes. |
| Resultado Obtido | A tela de gerenciamento de agendamentos foi acessada corretamente. Foram apresentadas as categorias "Pendentes", "Confirmados" e "Em aberto". Na categoria de pendentes, foi exibida uma solicitação da cliente Ana Lívia, referente ao serviço de Sobrancelha, agendado para 17/11/2026 às 10:45. O registro apresentou o status "Pendente" e as opções de visualizar mensagens, consultar detalhes, confirmar, concluir e cancelar o agendamento. |
| Status | **Aprovado** |
| Evidências | Captura de tela  |
| Observações | Nenhuma |

# 17. Caso de Teste: Histórico de Agendamentos do Profissional

<img src="https://github.com/user-attachments/assets/00755fb5-23c7-44be-b7c2-6a27cf68d5d8" width="700">


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-017 |
| Nome do Teste | Consultar histórico de agendamentos |
| Responsável | Ingrid Almeida |
| Data do teste | 16/11/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Histórico |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o profissional consegue consultar o histórico de agendamentos, visualizando os atendimentos concluídos e cancelados. |
| Explicação da tela | A tela "Histórico" permite que o profissional consulte os agendamentos realizados anteriormente. A interface apresenta uma tabela com informações dos clientes, serviços, datas, horários e status dos atendimentos. Os registros são identificados como "Concluído" ou "Cancelado", permitindo acompanhar os atendimentos anteriores. |
| Pré-condições | O profissional deve possuir uma conta cadastrada, realizar o login corretamente e acessar a área profissional do sistema. Devem existir registros de agendamentos anteriores. |
| Dados de entrada | Dados de agendamentos registrados no sistema, contendo nomes dos clientes, serviços realizados, datas, horários e respectivos status. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área profissional do sistema. / 6. Selecionar a opção "Histórico" no menu lateral. / 7. Verificar a apresentação dos registros de agendamentos anteriores. / 8. Conferir as informações dos clientes, serviços, datas, horários e status apresentados. |
| Resultado Esperado | O sistema deve apresentar corretamente o histórico de agendamentos, exibindo os registros anteriores com suas respectivas informações e identificando os atendimentos como concluídos ou cancelados. |
| Resultado Obtido | A tela de histórico foi acessada corretamente e apresentou os registros de agendamentos anteriores. Foram exibidos atendimentos referentes aos serviços de Sobrancelha, Unha e Design, com informações dos clientes, datas, horários e respectivos status. Os registros apresentaram corretamente as situações "Concluído" e "Cancelado". |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |

# 18. Caso de Teste: Gerenciamento de Serviços do Profissional

<img src="https://github.com/user-attachments/assets/3a403287-c5bc-48a4-bef8-c6dfdcc1a04b" width="700">

| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-018 |
| Nome do Teste | Visualizar serviços cadastrados |
| Responsável | Ingrid Almeida |
| Data do teste | 16/11/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Serviços |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o profissional consegue visualizar os serviços cadastrados no sistema, consultando suas informações e identificando as opções disponíveis para gerenciamento. |
| Explicação da tela | A tela "Serviços" permite que o profissional gerencie os serviços oferecidos aos clientes. A interface apresenta os serviços cadastrados em formato de cartões, contendo nome, categoria, valor, duração e situação. Também disponibiliza as opções "Novo serviço", "Editar", "Desativar" e "Excluir", permitindo o gerenciamento dos serviços oferecidos. |
| Pré-condições | O profissional deve possuir uma conta cadastrada, realizar o login corretamente e acessar a área profissional do sistema. Deve existir pelo menos um serviço cadastrado. |
| Dados de entrada | Dados dos serviços registrados no sistema, contendo nome, categoria, valor, duração e situação. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área profissional do sistema. / 6. Selecionar a opção "Serviços" no menu lateral. / 7. Verificar a apresentação dos serviços cadastrados. / 8. Conferir as informações de nome, categoria, valor, duração e situação. / 9. Verificar as opções disponíveis para gerenciamento dos serviços. |
| Resultado Esperado | O sistema deve apresentar corretamente os serviços cadastrados, exibindo suas respectivas informações e disponibilizando as opções para adicionar, editar, desativar ou excluir serviços. |
| Resultado Obtido | A tela de serviços foi acessada corretamente e apresentou o serviço "Sobrancelha", pertencente à categoria "Sobrancelhas". Foram exibidos o valor de R$ 45,00, a duração de 45 minutos e a situação "Ativo". Também foram apresentadas as opções "Novo serviço", "Editar", "Desativar" e "Excluir". |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |

# 19. Caso de Teste: Gerenciamento de Disponibilidade do Profissional

<img src="https://github.com/user-attachments/assets/c54632e0-692e-4ccc-a975-94caafb757a8" width= "700" >


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-019 |
| Nome do Teste | Visualizar horários de disponibilidade |
| Responsável | Ingrid Almeida |
| Data do teste | 16/11/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Disponibilidade |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o profissional consegue visualizar seus horários de atendimento, incluindo os dias disponíveis, períodos de trabalho e intervalos de pausa. |
| Explicação da tela | A tela "Disponibilidade" permite que o profissional organize seus horários de atendimento durante a semana. A interface apresenta os dias da semana e os respectivos períodos de trabalho cadastrados. Também disponibiliza opções para adicionar horários, configurar pausas, desativar e excluir períodos de disponibilidade. |
| Pré-condições | O profissional deve possuir uma conta cadastrada, realizar o login corretamente e acessar a área profissional do sistema. Devem existir horários de disponibilidade cadastrados. |
| Dados de entrada | Dados de disponibilidade registrados no sistema, contendo dias da semana, horários de início e término e períodos de pausa. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área profissional do sistema. / 6. Selecionar a opção "Disponibilidade" no menu lateral. / 7. Verificar a apresentação dos dias da semana. / 8. Conferir os horários de atendimento cadastrados. / 9. Verificar a apresentação dos intervalos de pausa e das opções de gerenciamento. |
| Resultado Esperado | O sistema deve apresentar corretamente os dias da semana e os horários de disponibilidade cadastrados, incluindo os períodos de pausa. Também deve disponibilizar as opções para adicionar horários, configurar pausas, desativar e excluir períodos. |
| Resultado Obtido | A tela de disponibilidade foi acessada corretamente e apresentou os horários cadastrados para os dias da semana. Foram exibidos os seguintes períodos: segunda-feira, das 13:00 às 17:00; terça-feira, das 10:00 às 17:00, com pausa das 12:30 às 13:30; e quarta-feira, das 10:00 às 16:00, com pausa das 12:00 às 13:00. O domingo foi apresentado sem horários cadastrados. Também foram exibidas as opções "+ Horário", "Pausa", "Desativar" e "Excluir". |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |

# 20. Caso de Teste: Consulta de Feedbacks do Profissional

<img src="https://github.com/user-attachments/assets/625b0c5d-06db-4583-b137-ec4ddca035ea" width= "700" >


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-020 |
| Nome do Teste | Consultar avaliações e feedbacks dos clientes |
| Responsável | Ingrid Almeida |
| Data do teste | 16/11/2026 |
| Versão do Sistema | v1.0 |
| Módulo/Tela | Feedbacks |
| Tipo de teste | Visual e Funcional |
| Prioridade | Média |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o profissional consegue consultar as avaliações realizadas pelos clientes, visualizando as notas atribuídas, os comentários e a média geral de satisfação. |
| Explicação da tela | A tela "Feedbacks" permite que o profissional acompanhe as avaliações recebidas pelos clientes após os atendimentos. A interface apresenta a média geral das avaliações e os feedbacks individuais, contendo o nome do cliente, serviço realizado, data, horário, quantidade de estrelas e comentário. |
| Pré-condições | O profissional deve possuir uma conta cadastrada, realizar o login corretamente e acessar a área profissional do sistema. Devem existir avaliações registradas pelos clientes. |
| Dados de entrada | Dados de avaliações cadastradas no sistema, contendo identificação dos clientes, serviços realizados, datas, horários, notas e comentários. |
| Passos para execução | 1. Acessar a página inicial do Schedulesty. / 2. Selecionar a opção "Entrar". / 3. Selecionar "Sou profissional". / 4. Informar os dados de login do profissional. / 5. Acessar a área profissional do sistema. / 6. Selecionar a opção "Feedbacks" no menu lateral. / 7. Verificar a apresentação da média geral das avaliações. / 8. Consultar os feedbacks registrados pelos clientes. / 9. Conferir as notas, os comentários, os serviços e as datas apresentados. |
| Resultado Esperado | O sistema deve apresentar corretamente a média geral das avaliações e os feedbacks registrados pelos clientes, exibindo suas respectivas notas, comentários, serviços realizados e datas dos atendimentos. |
| Resultado Obtido | A tela de feedbacks foi acessada corretamente e apresentou a avaliação média de 4,5 estrelas. Foram exibidas quatro avaliações realizadas pela cliente Ana Lívia, referentes aos serviços de Sobrancelha e Unha. Os registros apresentaram as respectivas datas, horários, notas atribuídas e comentários dos atendimentos. |
| Status | **Aprovado** |
| Evidências | Captura de tela |
| Observações | Nenhuma |


# CT-021 – Controle financeiro do profissional

<img src="https://github.com/user-attachments/assets/5b5dd5e2-9f29-4a9f-803e-1b268b58c6aa" width= "700" >
<img src="https://github.com/user-attachments/assets/b7744825-c3f0-47a0-a8a3-0f3000dacc9b" width= "700" >


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-021 |
| **Nome do Teste** | Controle financeiro do profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Financeiro |
| **Tipo de teste** | Funcional |
| **Prioridade** | Alta |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue acompanhar e gerenciar suas movimentações financeiras pelo sistema. |
| **Explicação da tela** | A tela de controle financeiro apresenta um resumo das receitas, despesas e lucro líquido do profissional. Também disponibiliza filtros por mês, semestre e ano, gráfico de evolução financeira e uma lista de lançamentos contendo data, descrição, categoria, forma de pagamento e valor. A funcionalidade permite adicionar novos lançamentos e excluir registros existentes. |
| **Pré-condições** | O profissional deve estar conectado à sua conta e possuir acesso ao módulo financeiro. |
| **Dados de entrada** | Informações de lançamentos financeiros, como descrição, categoria, forma de pagamento e valor. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Financeiro". / 3. Verificar os valores de receita, despesa e lucro líquido. / 4. Conferir os filtros de período disponíveis. / 5. Verificar o gráfico de evolução mensal. / 6. Conferir a lista de lançamentos financeiros. / 7. Verificar a opção de adicionar novo lançamento. / 8. Verificar a opção de excluir lançamentos existentes. |
| **Resultado Esperado** | O sistema deve apresentar corretamente o resumo financeiro, os gráficos e os lançamentos, permitindo adicionar e excluir registros e consultar os dados por diferentes períodos. |
| **Resultado Obtido** | A tela de controle financeiro foi exibida corretamente, apresentando os indicadores de receita, despesa e lucro líquido, o gráfico de evolução financeira e a lista de lançamentos, além das opções de adicionar e excluir registros. |
| **Status** | Aprovado |
| **Evidências** | Capturas de tela |
| **Observações** | Nenhuma |



# CT-022 – Controle de estoque do profissional

<img src="https://github.com/user-attachments/assets/547bc684-1f9c-49af-a484-320315efd14c" width= "700" >


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-022 |
| **Nome do Teste** | Controle de estoque do profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Estoque |
| **Tipo de teste** | Funcional |
| **Prioridade** | Alta |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue controlar e gerenciar os produtos cadastrados em seu estoque. |
| **Explicação da tela** | A tela apresenta os produtos cadastrados, suas categorias, quantidades atuais, quantidades mínimas, custos unitários e fornecedores. Também possui indicadores de estoque baixo ou zerado e filtros para visualizar todos os produtos ou separá-los por situação. Cada produto disponibiliza opções para movimentar, consultar histórico, editar e excluir. |
| **Pré-condições** | O profissional deve estar conectado à sua conta e possuir acesso ao módulo de estoque. |
| **Dados de entrada** | Nome do produto, categoria, quantidade, quantidade mínima, custo unitário e fornecedor. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Estoque". / 3. Verificar os produtos cadastrados e suas informações. / 4. Conferir os indicadores de estoque baixo ou zerado. / 5. Testar os filtros de visualização. / 6. Verificar a opção de adicionar novo produto. / 7. Conferir as opções de movimentação, histórico, edição e exclusão dos produtos. |
| **Resultado Esperado** | O sistema deve apresentar corretamente os produtos e suas informações, identificar situações de estoque baixo ou zerado e disponibilizar as funcionalidades de gerenciamento dos produtos. |
| **Resultado Obtido** | A tela de estoque foi exibida corretamente, apresentando os produtos cadastrados, suas quantidades, custos e demais informações, além dos indicadores de estoque baixo ou zerado e das opções de gerenciamento. |
| **Status** | Aprovado |
| **Evidências** | Captura de tela. |
| **Observações** | Nenhuma |


# CT-023 – Relatórios do profissional

<img src="https://github.com/user-attachments/assets/3ee2d3de-dfc8-4115-ba21-385f122b772c" width="700" >

<img src="https://github.com/user-attachments/assets/a98970a0-4bbe-4788-a207-8cde352f33a2" width="700" >


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-023 |
| **Nome do Teste** | Relatórios do profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Relatórios |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue visualizar e analisar relatórios relacionados aos atendimentos realizados. |
| **Explicação da tela** | A tela apresenta uma análise dos atendimentos, permitindo filtrar os dados por hoje, semana, mês ou período personalizado. Exibe indicadores de total de agendamentos, atendimentos concluídos, cancelados e taxa de cancelamento. Também apresenta gráficos, serviços mais realizados, horários de pico e detalhamento dos registros. Disponibiliza opções para exportar os relatórios nos formatos CSV e PDF. |
| **Pré-condições** | O profissional deve estar conectado à sua conta e possuir acesso ao módulo de relatórios. |
| **Dados de entrada** | Período desejado para consulta, incluindo data inicial e data final para filtros personalizados. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Relatórios". / 3. Selecionar um dos períodos disponíveis. / 4. Caso necessário, informar uma data inicial e final e clicar em "Filtrar". / 5. Conferir os indicadores e gráficos apresentados. / 6. Verificar os serviços mais realizados e os horários de pico. / 7. Conferir o detalhamento dos atendimentos. / 8. Verificar as opções de exportação CSV e PDF. |
| **Resultado Esperado** | O sistema deve apresentar os dados dos atendimentos de acordo com o período selecionado, disponibilizando indicadores, gráficos, detalhamentos e opções de exportação. |
| **Resultado Obtido** | Os relatórios foram apresentados corretamente, exibindo os indicadores, gráficos, serviços mais realizados, horários de pico e detalhamento dos registros, além das opções de exportação. |
| **Status** | Aprovado |
| **Evidências** | Capturas de tela|
| **Observações** | Nenhuma |


# CT-024 – Notificações do profissional

<img src="https://github.com/user-attachments/assets/73dc4c8f-2472-4c27-838a-ee58b345cce8" width= "700" >

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-024 |
| **Nome do Teste** | Notificações do profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Notificações |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue visualizar as notificações referentes aos agendamentos e cancelamentos realizados pelos clientes. |
| **Explicação da tela** | A tela apresenta uma lista de notificações com informações sobre novos agendamentos solicitados e cancelamentos realizados pelos clientes. Cada notificação exibe o nome do cliente, o serviço, a data e o horário do atendimento, além da data e hora em que a solicitação ou o cancelamento ocorreu. As notificações também apresentam o status de leitura. |
| **Pré-condições** | O profissional deve estar conectado à sua conta e possuir notificações registradas no sistema. |
| **Dados de entrada** | Registros de solicitações de agendamento e cancelamentos realizados por clientes. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Notificações". / 3. Visualizar a lista de notificações disponíveis. / 4. Conferir as informações dos agendamentos solicitados. / 5. Conferir as informações dos cancelamentos realizados. / 6. Verificar a identificação das notificações como lidas. |
| **Resultado Esperado** | O sistema deve apresentar corretamente as notificações de novos agendamentos e cancelamentos, exibindo os dados correspondentes e seus respectivos status de leitura. |
| **Resultado Obtido** | As notificações foram exibidas corretamente, apresentando os dados dos clientes, serviços, datas, horários e status de leitura. |
| **Status** | Aprovado |
| **Evidências** | Captura de tela |
| **Observações** | Nenhuma |


# CT-025 – Campanhas e promoções do profissional

<img src="https://github.com/user-attachments/assets/6b472daf-e7b5-4266-8da2-7266887b16cf" width= "700">

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-025 |
| **Nome do Teste** | Campanhas e promoções do profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Comunicação |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue criar, gerenciar e disparar campanhas e promoções destinadas aos clientes cadastrados. |
| **Explicação da tela** | A tela de Comunicação apresenta as campanhas e promoções cadastradas pelo profissional. Permite visualizar o título, a descrição, o status da campanha e os indicadores de mensagens enviadas, abertas e taxa de abertura. Também disponibiliza as opções de disparar, editar e excluir campanhas, além da criação de novas campanhas. |
| **Pré-condições** | O profissional deve estar conectado à sua conta e possuir acesso ao módulo de Comunicação. |
| **Dados de entrada** | Título, descrição e informações da campanha ou promoção. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Comunicação". / 3. Visualizar as campanhas cadastradas. / 4. Verificar as informações e os indicadores apresentados. / 5. Clicar em "Nova campanha" para cadastrar uma campanha ou selecionar uma já existente. / 6. Utilizar as opções de editar, excluir ou disparar a campanha. / 7. Verificar o status após o disparo. |
| **Resultado Esperado** | O sistema deve permitir o cadastro e gerenciamento das campanhas, além de realizar o envio das promoções aos clientes cadastrados, apresentando os indicadores de envio e abertura das mensagens. |
| **Resultado Obtido** | O sistema permite visualizar, cadastrar, editar, excluir e disparar campanhas. Ao realizar o disparo, a campanha é enfileirada para envio, porém as mensagens ainda não chegam efetivamente aos clientes. |
| **Status** | Aprovado |
| **Evidências** | Captura de tela|
| **Observações** | O disparo das campanhas funciona, mas o envio efetivo das mensagens aos clientes cadastrados ainda não está implementado ou funcionando corretamente. A conclusão dessa funcionalidade fica como melhoria futura do sistema. |


# CT-026 – Programa de fidelidade do profissional

<img src="https://github.com/user-attachments/assets/20d72a06-9ae8-47c8-ab5f-d3aedff32f63" width= "700">


| Campo | Informação |
|---|---|
| **Código do Teste** | CT-026 |
| **Nome do Teste** | Programa de fidelidade do profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Programa de fidelidade – Extras |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue visualizar e configurar o programa de fidelidade, acompanhando a pontuação e os benefícios oferecidos aos clientes. |
| **Explicação da tela** | A tela apresenta informações gerais do programa de fidelidade, como a quantidade de clientes cadastrados e a quantidade de pontos concedidos por real gasto. Também exibe os níveis Bronze, Prata, Ouro e Diamante, com suas respectivas faixas de pontuação e benefícios. Além disso, apresenta um ranking dos clientes participantes, organizado de acordo com a pontuação acumulada, e disponibiliza a opção "Configurar". |
| **Pré-condições** | O profissional deve estar conectado à sua conta e possuir acesso ao módulo de fidelidade. |
| **Dados de entrada** | Configurações do programa de fidelidade e dados de pontuação dos clientes participantes. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Extras". / 3. Visualizar os dados gerais do programa de fidelidade. / 4. Conferir os níveis e benefícios disponíveis. / 5. Verificar o ranking de clientes e suas respectivas pontuações. / 6. Clicar em "Configurar" para acessar as opções de configuração do programa. |
| **Resultado Esperado** | O sistema deve apresentar corretamente as informações do programa de fidelidade, os níveis, benefícios, pontuações e ranking dos clientes, permitindo o acesso às configurações. |
| **Resultado Obtido** | As informações do programa de fidelidade foram apresentadas corretamente, incluindo a quantidade de clientes participantes, a pontuação por real gasto, os níveis de benefícios e o ranking de clientes. |
| **Status** | Aprovado |
| **Evidências** | Captura de tela|
| **Observações** | Nenhuma |


# CT-027 – Perfil profissional

<img src="https://github.com/user-attachments/assets/662869b6-ac5c-44d1-a760-bab7d7d023cc" width= "700" >

| Campo | Informação |
|---|---|
| **Código do Teste** | CT-027 |
| **Nome do Teste** | Perfil profissional |
| **Responsável** | Ingrid Almeida |
| **Data do teste** | 16/11/2026 |
| **Versão do Sistema** | v2.0 |
| **Módulo/Tela** | Perfil |
| **Tipo de teste** | Funcional |
| **Prioridade** | Média |

## Descrição do Cenário ##

| Item | Descrição |
|---|---|
| **Objetivo do Teste** | Verificar se o profissional consegue visualizar e atualizar seus dados cadastrais, alterar sua foto de perfil e acessar a opção de redefinição de senha. |
| **Explicação da tela** | A tela apresenta os dados profissionais, incluindo foto, nome, especialidade, telefone e e-mail. Permite trocar a foto e salvar alterações nos dados editáveis. Também possui uma seção de segurança com a opção "Redefinir senha", que envia um link para alteração da senha por e-mail. |
| **Pré-condições** | O profissional deve estar conectado à sua conta. |
| **Dados de entrada** | Nome, especialidade, telefone, foto de perfil e e-mail cadastrado. |
| **Passos para execução** | 1. Acessar a conta do profissional. / 2. Abrir a seção "Perfil". / 3. Visualizar os dados profissionais cadastrados. / 4. Verificar a opção de trocar foto. / 5. Alterar os dados desejados. / 6. Clicar em "Salvar alterações". / 7. Conferir se as informações foram atualizadas. / 8. Verificar a seção "Segurança" e a opção "Redefinir senha". |
| **Resultado Esperado** | O sistema deve apresentar os dados profissionais corretamente, permitir a atualização das informações e disponibilizar a opção de redefinição de senha por e-mail. |
| **Resultado Obtido** | A tela de perfil apresentou os dados profissionais e as opções de edição, troca de foto, salvamento de alterações e redefinição de senha. |
| **Status** | Aprovado |
| **Evidências** | Captura de tela do perfil profissional. |
| **Observações** | O sistema ainda não disponibiliza uma opção para exclusão da conta profissional. A implementação dessa funcionalidade fica prevista como melhoria futura do sistema. |
