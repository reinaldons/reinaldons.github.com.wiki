# Introdução

Exemplo de um processo de deploy comum.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/Pipeline_de_Deploy_-_04-2015.png" width="600">

Os testes automatizados são escritos e executados pelos desenvolvedores. Estes testes são unitários e de integração. Não existem testes automatizados mantidos e desenvolvidos pela equipe de QA para a maioria dos sistemas. No momento existem alguns sistemas que usam cenários escritos para a ferramenta de BDD (Behavior-Driven Development) que ajudam a testar funcionalidades de maneira automatizada, mas estes cenários não recebem manutenção frequente e os desenvolvedores não usam estes cenários para desenvolver as funcionalidades, tornando ainda mais difícil a manutenção destes testes.

# Pipeline de Deploy

Em um processo de Continuous Delivery que realmente entrega as funcionalidades de forma continua e automatizada sem deixar na mão dos desenvolvedores todo o stress do deploy em vários ambientes e com maior controle do que esta indo para a produção. O diagrama a seguir mostra o fluxo proposto para melhorar o processo de entrega de uma funcionalidade e aproveitar melhor os profissionais envolvidos no desenvolvimento dos sistemas.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/Proposta_do_novo_Pipeline_de_Deploy_-_04-2015.png" width="1000">

Tarefas:

* [Automated Tests] - Testes automatizados criado pelos desenvolvedores e QAs
* [Doc Build] - Compilação das documentações das APIs
* [Verify Tests] - Testes automatizados e manuais da equipe de QA ou qualquer outro profissional responsável por testar um ou mais itens
* [System Integration Tests] - Testes que envolvem integração de um sistema com outras plataformas em ambiente de Verify ou Staging
* [Manual Verification] - Verificação manual feita por QA, PO ou outro profissional com objetivo de validar uma versão para produção

Ambientes:

* Dev - Equipe responsável pela geração de código e implementação de funcionalidades, tanto no backend como frontend
* GitHub - Sistema de versionamento do código fonte
* Jenkins - Sistema de Continuous Integration responsável por rodar testes automatizados e compilar documentações
* UAT - Ambiente para testes de funcionalidades que&nbsp;envolvem QA ou PO
* Staging - Ambiente para testes de validação de uma versão do sistema pronto para ser entregue para produção
* PROD - Ambiente de produção


# DevOps

Existe um conjunto de ferramentas para manter as configurações dos ambientes das aplicações. Um dos mais populares é o Chef para manter as configurações das aplicações e o Console da AWS para manter as instancias das aplicações.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/DevOps_-_Titans.png" width="1000">

# Ambientes

## Produção

No geral, uma aplicação em produção da Titans na AWS segue a estrutura do gráfico a seguir. Este documento não discute ainda detalhes de como as aplicações devem funcionar em produção e quais serviços devem usar, e sim como replicar esta estrutura de produção nos outros ambientes destinados a testes e validações de funcionalidades e novas versões.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/Production_Environment.png" width="600">

## Staging

Antes de uma nova versão chegar a produção, alguns testes são necessários em um ambiente mais próximo possível do ambiente de produção. Atualmente alguns sistemas da Titans tem o ambiente de _verify_ que se assemelha ao seu funcionamento em produção. Alguns serviços de terceiros tem ambientes de _staging_ ou _dev_ para testes com integração.

O ambiente de _Staging_ serve como ultimo passo de validação para uma nova versão ir para a produção.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/Staging_Environment.png" width="600">

## UAT

Para validar a entrega de novas funcionalidades, correção de bugs e outras implementações, usamos o ambiente de _UAT_. Este ambiente não serve como validação de uma nova versão do sistema pelas constantes modificações feitas e por ser o primeiro passo para testes fora da maquina do desenvolvedor.

Para facilitar e deixar mais rápido o deploy, tanto da aplicação, quanto de todo o ecossistema envolvido, é recomendável o uso do _Docker_ neste ambiente. As vantagens de usar _Docker_ neste ambientes são as seguintes:
* _Deploy rápido_: os containers incluem o minimo para rodar uma aplicação, reduzindo o tamanho e tempo do deploy.
* _Portabilidade_: a aplicação e todas suas dependências estão no pacote do container que é independente do Linux que roda na instancia de UAT. Este container pode ser transferido para qualquer outra instancia que roda _Docker_ sem nenhum problema de compatibilidade.
* _Versionamento_: pode existir varias versões de um container, testes de integração com uma nova versão de um sistema da Titans ou software podem ser feitos de forma rápida e simples em ambiente UAT.
* _Compartilhamento_: o time que desenvolveu o sistema ou que usa um determinado sistema pode criar e compartilhar o container com outros times sem a necessidade destes outros times conhecerem como rodar a aplicação.

Para o ambiente de UAT podemos ter apenas 1 instancia para integrações e banco de dados sem precisar manter configurações do nginx, mysql, rabbitmq para cada aplicação replicado, e sistemas como _TCM_ e _SMS-GW_ portável para uso fácil e especializado.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/UAT_Environment.png" width="600">


# Desenvolvimento

## git

### git commit

As mensagens de commit são escrita em português na Titans. O time de desenvolvimento da Titans é composta apenas por brasileiros, fluentes e português, e seria uma complicação desnecessária exigir o uso de uma linguá em que apenas alguns membros tem fluência sem uma real necessidade.

O texto _Git Commit Good Practice_ (https://wiki.openstack.org/wiki/GitCommitMessages) fala o suficiente sobre o assunto. É importante seguir alguns passos para escrever a mensagem do commit, para que a informação seja completa e proporciona entendimento completo do que esta feito no commit. A pessoa que esta fazendo o code review ou vai fazer a manutenção quando um commit da errado, precisa saber o que estava planejado nesta modificação contida no commit.

A regra principal é:

_A mensagem de commit deve conter toda a informação necessária para um entendimento completo & revisão do patch para confirmação do que foi feito. Menos não é mais. Mais é mais._

[Commit messages - Good practices](http://www.slideshare.net/TarinGamberini/commit-messages-goodpractices)

Importante também definir uma referencia externa para este commit. O número do Card no FogBugz/ScrumDo/Trello/Jira.

### git-flow

A branch _master_ é o código principal. Todo o código passou por _code review_ e serve de base para toda nova feature.

Cada nova implementação tem seu branch _feature/feature_name_. Esta branch segue individualmente até sua implementação estar completa.

Se o desenvolvimento esta completo e passou pelos testes dos desenvolvedores, esta branch vai para a validação do _QA_.

Quando todos os testes necessários para validar esta branch estiverem OK. Esta branch passa pelo _code review_, e depois disso vai para _master_. Uma nova _tag_ é criada depois do merge na master. Pode ser determinado que esta _tag_ seja criada depois da entrega de mais de uma feature ou hotfix branch. 

As branches normalmente não estão sincronizadas. Em um sprint a branch _develop_ tem mais coisas pelo fato de ser o primeiro ponto de merge depois que o desenvolvimento de uma feature é concluído, a branch _qa_ tem menos, apenas as que estão sendo testadas pelo time de QA, e na _master_ apenas as branches que tem seu desenvolvimento completo e o código revisado, pronto para ir para produção.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/Creating_a_new_Release.png" width="1000">

## pull request

_Need to be made!_

# QA

A responsabilidade do time de QA é acompanhar a definição dos critérios de aceite das estórias e da aceitação destes critérios depois da funcionalidade implementada ou do bug corrigido.

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/QA_Flow.png" width="600">

# Jenkins (CI)

O deploy em UAT é feito de forma automática depois de um build com sucesso feito pelo Jenkins. Esta build é configurada pela equipe que desenvolve o projeto e nesta build esta contido todos os passos necessários para validar uma versão nova em UAT. No momento não temos como ter múltiplas versões de um mesmo aplicativo em UAT, sendo de extrema importância a comunicação entre os desenvolvedores. 

<img src="https://raw.githubusercontent.com/wiki/reinaldons/reinaldons.github.com/images/Continuous-Delivery/Git-push-Jenkins-trigger.png" width="500">