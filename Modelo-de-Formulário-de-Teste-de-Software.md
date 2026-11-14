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
| Observações | A confirmação do endereço de e-mail será documentada separadamente no caso de teste CT-003. |


# 3. Caso de Teste: Confirmação de E-mail do Cliente


**Imagem 1 – E-mail de confirmação recebido:**

![E-mail recebido]
<img width="1080" height="2305" alt="1000299459" src="https://github.com/user-attachments/assets/0f821e77-ac17-4a3d-9cbe-c188403427aa" />

**Imagem 2 – Confirmação do e-mail:**

![E-mail confirmado]
<img width="1080" height="2325" alt="1000299460" src="https://github.com/user-attachments/assets/ee7ba4bd-5b2c-4db7-bdd4-4eda4552ba45" />


| Campo | Valor |
|--------|----------------|
| Código do Teste | CT-003 |
| Nome do Teste | Confirmar endereço de e-mail do cliente |
| Responsável | Ingrid Almeida |
| Data do teste | 14/11/2026 |
| Versão do Sistema | v2.0 |
| Módulo/Tela | Confirmação de E-mail |
| Tipo de teste | Visual e Funcional |
| Prioridade | Alta |

## Descrição do Cenário

| Campo | Valor |
|--------|----------------|
| Objetivo do Teste | Verificar se o sistema envia corretamente um e-mail de confirmação após o cadastro do cliente e se permite validar o endereço eletrônico informado. |
| Explicação da tela | Após a realização do cadastro como cliente, o sistema encaminha um e-mail para o endereço eletrônico informado. O usuário deve acessar sua caixa de entrada pelo celular e utilizar a opção de confirmação disponibilizada na mensagem para validar seu e-mail. |
| Pré-condições | O usuário deve ter realizado o cadastro como cliente no SchedulEsty e informado um endereço de e-mail válido. |
| Dados de entrada | Endereço de e-mail utilizado no cadastro do cliente e mensagem de confirmação recebida na caixa de entrada. |
| Passos para execução | 1. Realizar o cadastro como cliente no SchedulEsty. / 2. Aguardar o envio do e-mail de confirmação. / 3. Acessar a caixa de entrada do e-mail pelo celular. / 4. Localizar a mensagem enviada pelo SchedulEsty. / 5. Abrir o e-mail recebido. / 6. Selecionar o link ou botão de confirmação disponibilizado na mensagem. / 7. Verificar a resposta apresentada pelo sistema após a confirmação. |
| Resultado Esperado | O sistema deve encaminhar corretamente o e-mail de confirmação ao endereço informado pelo cliente. Após acessar o link ou botão de confirmação, o endereço eletrônico deve ser validado pelo sistema. |
| Resultado Obtido | O cliente recebeu o e-mail de confirmação no celular e realizou o procedimento de validação do endereço eletrônico por meio da mensagem enviada pelo sistema. |
| Status | **Aprovado** |
| Evidências | Captura da tela do e-mail |
| Observações | Este caso de teste complementa o CT-002, referente ao cadastro de cliente, verificando especificamente a funcionalidade de confirmação do endereço de e-mail. Este mesmo teste de verificação de e-mail vale tanto para o cadastro do cliente, quanto para o do profissional. |