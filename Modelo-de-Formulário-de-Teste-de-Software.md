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
| Evidências | Vídeo |
| Observações | A funcionalidade atende tanto clientes quanto profissionais, utilizando o mesmo procedimento de recuperação de senha. |


