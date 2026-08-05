# Tecnologia
 O capítulo apresenta os principais recursos tecnológicos empregados no desenvolvimento do sistema Estetify, evidenciando a sua importância para a construção de uma aplicação web segura, organizada e eficiente. Inicialmente, é explicado que o desenvolvimento de sistemas modernos depende da integração de diferentes tecnologias, distribuídas em camadas responsáveis pela interface com o usuário, pelo processamento das informações e pelo armazenamento dos dados. Essa divisão possibilita maior organização do código, facilidade de manutenção e expansão da aplicação.
 Também é destacado que a utilização dessas tecnologias permite automatizar processos administrativos, como o cadastro de clientes, o gerenciamento de serviços e o controle  de agendamentos, substituindo procedimentos manuais e reduzindo a ocorrência de erros. Além disso, são abordados conceitos relacionados á engenharia de Software, boas práticas de programação e segurança da informação, ressaltando a necessidade de proteger os dados pessoais dos usuários e garantir a confiabilidade do nosso sistema.

## Lógica de Programação
 A lógica de programação foi um dos primeiros conceitos utilizados no desenvolvimento do Estetify. Antes de começar a programar, foi necessário definir como cada funcionalidade iria funcionar, criando uma sequência lógica para que o sistema executasse corretamente cada ação.
 Em nosso projeto, a lógica foi aplicada em funções como cadastro de clientes, login, agendamento de horários e organização dos serviços. Dessa forma, todas as informações são processadas de maneira correta, evitando erros e garantindo o funcionamento do sistema.

## Linguagem de Programação
 As linguagens de programação são responsáveis por transformar as ideias do projeto em um sistema funcional. No Estetify, utilizamos tecnologias voltadas para o desenvolvimento web, permitindo criar uma aplicação organizada, segura e de fácil manutenção.
 Cada linguagem possui uma função específica dentro do sistema e, juntas, fazem com que todas as funcionalidades funcionem corretamente.
### Desktop
 As aplicações desktop são programas instalados diretamente no computador do usuário. Elas costumam funcionar localmente e, em muitos casos, não dependem do navegador para serem utilizadas.
 Durante o desenvolvimento do projeto, estudamos esse tipo de aplicação, mas optamos por desenvolver uma aplicação web. Essa escolha permite que o Estetify seja acessado de qualquer lugar com internet, oferecendo mais praticidade para os profissionais da área da estética.
### Web
 O Estetify foi desenvolvido como uma aplicação web. O sistema pode ser utilizado diretamente pelo navegador, sem a necessidade de instalar programas no computador, notebook ou celular.
 Essa escolha facilita o acesso dos usuários, permitindo que clínicas e profissionais gerenciem clientes, serviços e agendamentos utilizando diferentes dispositivos conectados à internet.

## Navegadores
 O conteúdo aborda a função dos navegadores web como responsáveis pela interpretação e exibição das aplicações desenvolvidas para a internet. É explicado que esses programas processam códigos escritos em HTML, CSS e JavaScript, transformando-os em interfaces gráficas que possibilitam a interação entre o usuário e o sistema.
 Além de apresentar a evolução histórica dos navegadores, desde os primeiros softwares até os mais utilizados atualmente, o capítulo também descreve seu funcionamento técnico, enfatizando o uso dos motores de renderização e da estrutura DOM (Document Object Model), responsável pela organização dos elementos da página.
 Outro aspecto discutido refere-se á comunicação entre navegador e servidor por meio dos protocolos HTTP e HTTPS, bem como aos recursos oferecidos pelos navegadores, como armazenamento local, cookies e execução de scripts. No contexto do Estetify, é evidenciado que todas as funcionalidades do sistema dependem do navegador, tornando indispensável a compatibilidade com diferentes dispositivos e plataformas para garantir acessibilidade e boa experiência ao usuário.

## Servidores
 O conteúdo apresenta os servidores como os componentes fundamentais para o funcionamento das aplicações web, responsáveis pelo processamento das solicitações enviadas pelos usuários e pela execução da lógica do sistema. Também é abordada a evolução dos servidores ao longo do desenvolvimento das redes de computadores, destacando sua capacidade atual de atender um grande número de acessos simultaneamente. 
 É explicado o funcionamento da arquitetura cliente-servidor, na qual o navegador realiza solicitações enquanto o servidor processa essas requisições e devolve as informações correspondentes. No desenvolvimento do Estetify, o servidor é responsável por validar informações, realizar autenticação de usuários, processar cadastros, gerenciar agendamentos e estabelecer comunicação com o banco de dados.
 Também é ressaltada a importância da estabilidade e da capacidade de processamento do servidor para garantir que diversos usuários possam utilizar a aplicação simultaneamente sem comprometer seu desempenho.

### Servidor Local 
O servidor local é utilizado durante o desenvolvimento da aplicação, permitindo que o sistema seja executado diretamente no computador do desenvolvedor antes de sua publicação. Esse ambiente possibilita a realização de testes, identificação de erros e validação das funcionalidades de forma prática e segura. No desenvolvimento do Estetify, o servidor local é empregado para verificar o funcionamento de recursos como login, cadastro e agendamentos, contribuindo para a qualidade e estabilidade do sistema. 
### Servidor Web
O servidor web é responsável por hospedar a aplicação de disponibilizá-la na internet para o acesso dos usuários. Seu funcionamento consiste em receber requisições dos navegadores, processá-las e enviar respostas correspondentes.
      Diferentemente do servidor local, deve suportar diversos acessos simultâneos, garantindo desempenho, segurança e disponibilidade. No Estetify, essa tecnologia permite que clientes e profissionais utilizem o sistema de qualquer lugar e em tempo real 

## XAMPP
 Para desenvolvermos o Estetify utilizamos o XAMPP, um ambiente que permite executar o sistema localmente durante o desenvolvimento.
Com ele foi possível utilizar o servidor Apache e o banco de dados MySQL para testar todas as funcionalidades antes da publicação do sistema, facilitando a identificação e correção de possíveis erros.

## HTML
 O HTML foi utilizado para criar toda a estrutura das páginas do Estetify. Com ele foram desenvolvidas telas como login, cadastro de clientes, cadastro de profissionais, agendamento e demais páginas do sistema.
Ele organiza todos os elementos que aparecem para o usuário, servindo como base para o desenvolvimento da interface.

## CSS
 O CSS foi utilizado para definir toda a aparência visual do Estetify. Por meio dele configuramos as cores, fontes, tamanhos, espaçamentos e posicionamento dos elementos da interface.
Além de deixar o sistema mais bonito, o CSS também contribui para oferecer uma navegação mais agradável e intuitiva aos usuários.

## Banco de Dados
  O banco de dados é responsável pelo armazenamento organizado das informações utilizadas pelo sistema. Sua função é garantir que os dados possam ser cadastrados, consultados, atualizados e recuperados sempre que necessário. No Estetify, são armazenadas informações como dados dos clientes, serviços oferecidos e agendamentos realizados, assegurando organização ,confiabilidade e persistência das informações. 
### Modelo Lógico
O modelo lógico representa a estrutura detalhada do banco de dados, definindo tabelas, atributos e relacionamentos entre as informações. Sua elaboração contribui para evitar redundâncias, garantir a integridade dos dados e organizar corretamente as entidades do sistema. No Estetify, esse modelo estabelece a relação entre clientes, profissionais, serviços e agendamentos.
### Modelo Conceitual
O modelo conceitual corresponde á representação inicial do banco de dados, identificando as entidades e seus relacionamentos sem considerar aspectos técnicos da implementação. Essa etapa facilita o planejamento da estrutura do sistema e serve como base para o desenvolvimento do modelo lógico e da implementação do banco de dados. 

## MySQL
 O MySQL foi escolhido como banco de dados do projeto por ser uma ferramenta gratuita, confiável e bastante utilizada no desenvolvimento de sistemas web que aprendemos.
Nele são armazenadas todas as informações cadastradas no Estetify, como clientes, profissionais, serviços e agendamentos. Isso permite que os dados sejam organizados e consultados sempre que necessário.

## Segurança da Informação
 O MySQL foi escolhido como banco de dados do projeto por ser uma ferramenta gratuita, confiável e bastante utilizada no desenvolvimento de sistemas web que aprendemos.
Nele são armazenadas todas as informações cadastradas no Estetify, como clientes, profissionais, serviços e agendamentos. Isso permite que os dados sejam organizados e consultados sempre que necessário.

## Engenharia de Software
 Durante o desenvolvimento do Estetify, aplicamos os conceitos da Engenharia de Software para organizar todas as etapas do projeto. Inicialmente, realizamos o levantamento dos requisitos para identificar as necessidades do sistema. Em seguida, planejamos as funcionalidades, desenvolvemos a modelagem, implementamos a aplicação e realizamos os testes. Seguir essas etapas foi fundamental para manter o projeto organizado, facilitar a identificação e correção de erros e garantir que o sistema atendesse às necessidades dos usuários.

## Inteligência Artificial
A inteligência artificial é representada como uma área da computação voltada ao desenvolvimento de sistemas capazes de realizar tarefas que simulam a inteligência humana, como análise de dados e tomada de decisões. No Estetify, sua utilização é prevista como uma funcionalidade futura,  permitindo analisar o comportamento dos usuários e recomendar serviços personalizados, proporcionando uma experiência mais eficiente e personalizada. 

## Sistemas Similares 
A análise de sistemas similares permite identificar funcionalidades, limitações e oportunidades de melhoria em soluções já existentes. Esse processo contribui para o desenvolvimento de um sistema mais eficiente, competitivo  e alinhado ás necessidades dos usuários. No Estetify, essa análise auxilia na definição de recursos que agregam maior qualidade e diferencial á aplicação. 

## História da Estética 
 Os cuidados com a beleza existem há milhares de anos e fazem parte da história de diferentes civilizações. Com o passar do tempo, a área da estética evoluiu bastante, acompanhando o desenvolvimento de novas técnicas, equipamentos e procedimentos.
Hoje, além dos tratamentos estéticos, a tecnologia também faz parte desse mercado, ajudando profissionais a organizar atendimentos e melhorar a experiência dos clientes.

## Sistema de Agendamento na área da Estética 
 Os sistemas de agendamento são ferramentas digitais que ajudam clínicas e profissionais a organizar seus horários de atendimento.
No Estetify essa funcionalidade permite cadastrar clientes, escolher datas e horários disponíveis e evitar conflitos na agenda. Isso torna a rotina mais organizada e reduz problemas causados por marcações feitas manualmente.

## Gestão de Clientes na Área de Estética
A gestão de clientes consiste na organização das informações relacionadas aos atendimentos, como dados cadastrais, histórico de procedimentos e preferências dos usuários. A informatização desse processo facilita a administração do estabelecimento, melhora o relacionamento com os clientes e contribui para um atendimento mais eficiente. 
  No Estetify, essa funcionalidade permite maior controle e organização das atividades realizadas pelos profissionais da área da estética.

## Transformação Digital na Área da Estética  
 A transformação digital está presente em praticamente todos os setores, inclusive na área da estética.
Atividades que antes eram feitas em agendas de papel ou aplicativos de mensagens passaram a ser realizadas por sistemas específicos. O Estetify foi desenvolvido justamente com esse objetivo: facilitar a gestão da clínica, centralizando todas as informações em uma única plataforma.

## Importância da Automação de Processos
 Automatizar processos significa deixar que o próprio sistema execute tarefas que antes eram feitas manualmente.
No Estetify isso acontece em funções como organização da agenda, cadastro de clientes e gerenciamento dos atendimentos. Com essa automação, o profissional economiza tempo, reduz erros dos agendamentos e pagamentos e consegue focar mais na qualidade do atendimento.