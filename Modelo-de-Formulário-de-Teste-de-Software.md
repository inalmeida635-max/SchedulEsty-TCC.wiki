# Caso de Testes SchedulEsty 

## 1. Caso de Teste: Tela Inicial – Seleção de Tipo de Acesso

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
| Evidências | Vídeo demonstrando o preenchimento dos campos e a realização do cadastro como profissional. |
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
