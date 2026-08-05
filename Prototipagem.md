# Prototipagem

## Requisitos Funcionais

Os requisitos funcionais representam as funcionalidades que o sistema deverá executar para atender às necessidades dos usuários. Esses requisitos foram definidos durante o levantamento de requisitos e servem como base para o desenvolvimento da aplicação.

| Código | Requisito | Descrição |
|---------|-----------|-----------|
| RF01 | Cadastro de usuários | Permitir que novos usuários criem uma conta no sistema. |
| RF02 | Login | Permitir que usuários acessem o sistema utilizando e-mail e senha. |
| RF03 | Recuperação de senha | Possibilitar a redefinição da senha em caso de esquecimento. |
| RF04 | Cadastro de profissionais | Permitir o cadastro e gerenciamento dos profissionais da clínica. |
| RF05 | Cadastro de serviços | Cadastrar os serviços oferecidos pela clínica, contendo nome, descrição, duração e valor. |
| RF06 | Cadastro de clientes | Permitir cadastrar, editar e excluir informações dos clientes. |
| RF07 | Agendamento online | Permitir que o cliente selecione um serviço, profissional, data e horário disponível. |
| RF08 | Gerenciamento da agenda | Exibir e controlar todos os horários disponíveis e ocupados. |
| RF09 | Consulta de agendamentos | Permitir visualizar todos os agendamentos realizados. |
| RF10 | Cancelamento de agendamentos | Possibilitar o cancelamento de agendamentos conforme as regras estabelecidas pela clínica. |
| RF11 | Dashboard administrativo | Exibir informações resumidas sobre atendimentos, clientes e serviços. |
| RF12 | Pesquisa | Permitir localizar clientes, profissionais e serviços por meio de filtros de pesquisa. |
| RF13 | Controle de disponibilidade | Impedir que dois agendamentos sejam realizados para o mesmo profissional no mesmo horário. |
| RF14 | Logout | Permitir que o usuário encerre sua sessão de forma segura. |

---

## Requisitos Não Funcionais

Os requisitos não funcionais definem as características de qualidade que o sistema deverá apresentar durante sua utilização.

| Código | Requisito | Descrição |
|---------|-----------|-----------|
| RNF01 | Desempenho | O sistema deverá responder rapidamente às solicitações dos usuários. |
| RNF02 | Segurança | As informações dos usuários serão protegidas por autenticação e armazenamento seguro das senhas. |
| RNF03 | Disponibilidade | O sistema deverá permanecer disponível sempre que houver acesso ao servidor. |
| RNF04 | Usabilidade | A interface deverá ser intuitiva e de fácil utilização. |
| RNF05 | Compatibilidade | O sistema deverá funcionar corretamente nos principais navegadores. |
| RNF06 | Responsividade | As páginas deverão adaptar-se automaticamente a computadores, tablets e smartphones. |
| RNF07 | Escalabilidade | A estrutura do sistema permitirá futuras ampliações sem comprometer seu funcionamento. |

---

## Personas

Para compreender melhor as necessidades dos usuários, foram desenvolvidas personas que representam o público-alvo do Estetify.

### Persona 1 – Mariana Souza

**Idade:** 34 anos

**Profissão:** Proprietária de clínica de estética

**Objetivo:** Organizar a agenda da clínica e reduzir falhas nos agendamentos.

**Dificuldades:** Utiliza agenda física e WhatsApp para controlar os atendimentos, o que dificulta a organização da rotina.

**Conhecimento tecnológico:** Intermediário.

**Necessidades:** Um sistema intuitivo, seguro e que facilite o gerenciamento dos clientes e dos horários.

---

### Persona 2 – Ana Clara Oliveira

**Idade:** 27 anos

**Profissão:** Cliente

**Objetivo:** Agendar procedimentos de forma rápida e prática.

**Dificuldades:** Necessita entrar em contato com a clínica para verificar horários disponíveis.

**Conhecimento tecnológico:** Avançado.

**Necessidades:** Realizar agendamentos online com poucos cliques e visualizar facilmente os horários disponíveis.

---

## Fluxo de Interação de Dados

O fluxo de interação demonstra como as informações percorrem o sistema desde a ação do usuário até o armazenamento dos dados.

```text
Usuário
   │
   ▼
Tela de Login
   │
   ▼
Autenticação
   │
   ▼
Página Inicial
   │
   ├── Cadastro de Clientes
   ├── Cadastro de Profissionais
   └── Agendamentos
            │
            ▼
      Banco de Dados
            │
            ▼
Exibição das informações ao usuário
```

### Funcionamento do fluxo

1. O usuário acessa a tela de login.
2. O usuário informa seu e-mail e senha.
3. O sistema verifica se as credenciais informadas são válidas.
4. Caso estejam corretas, o acesso é autorizado e o usuário é direcionado para a página inicial.
5. O usuário pode realizar cadastros, agendamentos e demais operações disponíveis.
6. Todas as informações são armazenadas no banco de dados e recuperadas sempre que necessário.

---

## Heurísticas de Nielsen

Durante a criação da interface do Estetify, foram consideradas as dez heurísticas de usabilidade propostas por Jakob Nielsen.

| Heurística | Aplicação no Estetify |
|------------|-----------------------|
| Visibilidade do status do sistema | O sistema apresenta mensagens informando quando uma ação foi realizada com sucesso. |
| Correspondência com o mundo real | Utilização de termos simples e familiares aos profissionais da área da estética. |
| Controle e liberdade do usuário | Possibilidade de cancelar ações e retornar às telas anteriores. |
| Consistência e padrões | Botões, menus e cores seguem um padrão em todas as telas. |
| Prevenção de erros | Os formulários validam informações obrigatórias antes do envio. |
| Reconhecimento em vez de memorização | Menus intuitivos e ícones facilitam a navegação. |
| Flexibilidade e eficiência | As funcionalidades podem ser acessadas de forma rápida e organizada. |
| Design estético e minimalista | Interface limpa, organizada e sem excesso de informações. |
| Reconhecimento e recuperação de erros | Mensagens claras orientam o usuário quando ocorre algum problema. |
| Ajuda e documentação | O sistema utiliza textos explicativos e organização intuitiva para facilitar sua utilização. |

---

## Protótipo

O protótipo de alta fidelidade foi desenvolvido afim de permitir a visualização do funcionamento da plataforma antes do início da programação.

As principais telas desenvolvidas foram:

- Página Inicial;
- Login;
- Cadastro de Usuário;
- Recuperação de Senha;
- Painel Administrativo;
- Cadastro de Clientes;
- Cadastro de Profissionais;
- Cadastro de Serviços;
- Agenda;
- Agendamento;
- Perfil do Usuário.

Cada tela foi projetada com foco na simplicidade, organização das informações e facilidade de navegação, buscando oferecer uma experiência agradável para os usuários.

## Tela de Login

<img width="700" alt="Tela de Login" src="https://github.com/user-attachments/assets/d70c97de-3e59-4777-905a-39d0d330e3af">

**Objetivo:** Permitir que o usuário acesse sua conta por meio de e-mail e senha.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de cadastro permite que uma nova clínica ou administrador crie uma conta no sistema. Nela são solicitadas informações como nome, sobrenome, e-mail, telefone e senha, possibilitando o registro inicial do usuário para utilização da plataforma.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
Após realizar o login, o usuário escolhe qual perfil deseja utilizar. Ao selecionar Clínica/Admin, o sistema libera todas as funcionalidades administrativas.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
Após a realização do cadastro, o sistema direciona o usuário para a tela de verificação de e-mail, onde é necessário informar o código enviado ao endereço eletrônico cadastrado. Esse procedimento garante maior segurança e confirma a autenticidade do e-mail informado.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de recuperação de senha possibilita que o administrador solicite o envio de um link para redefinir sua senha caso não consiga acessar a conta. Basta informar o e-mail cadastrado para iniciar o processo de recuperação.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
 
Fonte: (AUTORIA PRÓPRIA, 2026)
É a tela principal do sistema. Nela são apresentados indicadores importantes para a gestão da clínica, como quantidade de agendamentos do dia, faturamento mensal, número de clientes ativos, avaliação média dos atendimentos, serviços mais procurados, agenda do dia e notificações recentes. Seu objetivo é fornecer uma visão rápida da situação da empresa.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de agenda permite organizar todos os atendimentos da clínica por meio das visualizações diária, semanal e mensal. O administrador pode acompanhar a disponibilidade dos profissionais, visualizar os horários ocupados, consultar informações dos atendimentos e cadastrar novos agendamentos, tornando o gerenciamento da rotina mais prático e organizado.

 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de clientes reúne todos os usuários cadastrados na clínica, permitindo pesquisar, filtrar e visualizar informações de cada cliente. Além disso, o administrador pode cadastrar novos clientes, editar seus dados, acessar o perfil completo e iniciar contato por meio do WhatsApp.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de agendamentos apresenta uma listagem completa de todos os atendimentos cadastrados, exibindo informações como cliente, profissional responsável, serviço, data, horário, valor e situação do agendamento. Nessa mesma tela o administrador pode editar, reagendar ou cancelar um atendimento quando necessário.

 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de serviços permite cadastrar e gerenciar todos os procedimentos oferecidos pela clínica. Para cada serviço podem ser definidos o nome, categoria, duração, descrição e valor, facilitando sua utilização durante os agendamentos e mantendo o catálogo sempre atualizado.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de profissionais concentra o cadastro da equipe da clínica, apresentando informações como especialidade, avaliações, quantidade de atendimentos realizados e percentual de comissão. Dessa forma, o administrador consegue acompanhar o desempenho e organizar melhor a equipe de trabalho.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela financeira permite controlar toda a movimentação econômica da clínica, reunindo informações sobre receitas, despesas, faturamento e pagamentos realizados. Esses dados auxiliam no acompanhamento da saúde financeira do estabelecimento e facilitam a tomada de decisões administrativas.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de relatórios disponibiliza indicadores e gráficos relacionados ao funcionamento da clínica, apresentando informações como faturamento, crescimento da carteira de clientes, produtividade dos profissionais e serviços mais realizados. Esses relatórios fornecem uma visão estratégica para auxiliar no planejamento do negócio.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de mensagens centraliza a comunicação entre a clínica e seus clientes, permitindo acompanhar conversas, responder solicitações e manter um histórico organizado dos contatos realizados.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de notificações reúne todos os avisos importantes do sistema, como novos agendamentos, cancelamentos, estoque baixo, mensagens recebidas e avaliações realizadas pelos clientes, mantendo o administrador sempre atualizado sobre os acontecimentos da clínica.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de campanhas permite criar ações promocionais para divulgação dos serviços da clínica, possibilitando o envio de ofertas, descontos e comunicados aos clientes cadastrados, fortalecendo o relacionamento e incentivando novos agendamentos.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de fidelidade possibilita acompanhar a pontuação acumulada pelos clientes e gerenciar os benefícios oferecidos pela clínica. Esse recurso contribui para aumentar a retenção de clientes e incentivar a realização de novos procedimentos.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela do assistente virtual disponibiliza um recurso de apoio ao administrador, oferecendo respostas rápidas sobre funcionalidades do sistema e auxiliando na execução de tarefas relacionadas à gestão da clínica.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de estoque é responsável pelo controle dos produtos utilizados nos procedimentos estéticos. Nela é possível acompanhar a quantidade disponível, produtos próximos do vencimento, estoque mínimo e fornecedores, evitando desperdícios e falta de materiais.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de fornecedores reúne as informações das empresas responsáveis pelo abastecimento da clínica, permitindo organizar contatos, acompanhar os parceiros comerciais e facilitar futuras compras de produtos.
 
Fonte: (AUTORIA PRÓPRIA, 2026)

 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de configurações permite personalizar o funcionamento do sistema, possibilitando alterar informações da clínica, gerenciar usuários, definir permissões e configurar preferências gerais da plataforma.
2.3.1 – Interface do Cliente
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A página inicial apresenta um resumo das principais informações do cliente dentro da plataforma, exibindo os próximos agendamentos, pontuação do programa de fidelidade, promoções disponíveis e demais informações relevantes, proporcionando uma visão rápida dos serviços da clínica.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de agendamento permite que o cliente escolha o procedimento desejado, selecione o profissional responsável, defina a data e visualize os horários disponíveis para realizar a marcação do atendimento de forma simples e rápida.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de meus agendamentos reúne todos os atendimentos futuros do cliente, permitindo consultar informações sobre cada procedimento e, quando permitido pela clínica, reagendar ou cancelar um horário previamente marcado.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de histórico apresenta todos os procedimentos já realizados pelo cliente, permitindo consultar datas, profissionais responsáveis, serviços executados e demais informações referentes aos atendimentos anteriores.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de avaliações permite que o cliente registre sua opinião sobre os atendimentos recebidos, atribuindo notas e comentários que poderão ser utilizados pela clínica para acompanhar a satisfação dos usuários e promover melhorias nos serviços.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de pagamentos reúne todas as informações financeiras relacionadas aos atendimentos do cliente, permitindo consultar pagamentos realizados, valores pendentes e o histórico das transações efetuadas na clínica.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de fidelidade apresenta a pontuação acumulada pelo cliente e os benefícios disponíveis para utilização, incentivando sua permanência na clínica por meio de recompensas e vantagens exclusivas.
 
Fonte: (AUTORIA PRÓPRIA, 2026)
A tela de perfil permite que o cliente visualize e atualize seus dados cadastrais, como telefone, e-mail e demais informações pessoais, garantindo que seus dados permaneçam sempre atualizados no sistema.



---

## UI / UX

A identidade visual do Estetify foi desenvolvida com o objetivo de transmitir modernidade, organização e confiança, características importantes para um sistema voltado ao segmento da estética.

### Identidade Visual

Foi adotado um layout limpo e moderno, utilizando elementos visuais que facilitam a navegação e valorizam a experiência do usuário.

### Paleta de Cores

A interface utiliza tons claros combinados com detalhes em rosa, transmitindo delicadeza, sofisticação e associação ao segmento da beleza.

### Tipografia

A fonte **Poppins** foi escolhida por oferecer excelente legibilidade e aparência moderna.

### Ícones

Os ícones seguem um padrão simples e intuitivo, facilitando a identificação das funcionalidades disponíveis.

### Acessibilidade

Foram adotados contrastes adequados entre textos e fundos, além de botões bem dimensionados e organização visual que facilita a utilização por diferentes perfis de usuários.

### Responsividade

O sistema foi planejado para adaptar automaticamente sua interface a computadores, tablets e smartphones, garantindo uma experiência consistente em diferentes dispositivos.

### Experiência do Usuário (UX)

Toda a navegação foi planejada para reduzir a quantidade de etapas necessárias para executar uma ação, proporcionando maior agilidade, simplicidade e conforto durante a utilização do sistema.