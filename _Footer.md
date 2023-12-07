# 1.Introdução
***
## 1.1 Resumo do Projeto (Descrição textual)

O projeto proposto é um sistema de renovação de contrato para um provedor de internet. O processo é iniciado com a seleção de clientes que precisam renovar seus contratos, assim que um cliente é escolhido, o atendente o contata para verificar seu interesse em renovar, se o cliente concordar, são apresentados os novos planos disponíveis, caso o cliente aceite um novo plano, o processo de renovação é iniciado. 
O primeiro passo da renovação envolve a confirmação da identidade do cliente, para isso, o atendente solicita que o cliente envie uma foto de si mesmo com um documento de identificação, a fim de confirmar se ele é o titular do cadastro, após a confirmação da identidade, os dados do cliente, como números de contato e endereço de e-mail, são verificados e atualizados. 
Uma vez concluídas as etapas anteriores, o cliente é informado de que o procedimento de renovação está em andamento, após a atualização do plano, o cliente recebe um link para assinar digitalmente o novo contrato, assim que efetuada a assinatura, o atendente registra a confirmação no cadastro do cliente e inicia um atendimento para documentar o momento da renovação.
 Após a conclusão de todo o procedimento, o cliente é informado de que tudo certo com a renovação, além disso, o cliente é instruído a reiniciar o roteador da tomada por alguns minutos, o atendente também envia os novos boletos de pagamento ao cliente. Ao final do processo o atendimento com o cliente é encerrado, concluindo o processo de renovação de contrato no provedor de internet. Deste modo é importante que esse processo de renovação deve ocorrer a cada 12 meses.


***

## 1.1.1 Descrição textual do Sistema de Renovação de Contrato em Provedor de Internet:

O sistema começa com a tela de login, onde os usuários devem fornecer credenciais válidas previamente cadastradas no banco de dados. Após o login bem-sucedido, os usuários têm acesso às funcionalidades com permissões específicas definidas pelo administrador. Os funcionários acessam a seção "Renovação de Contrato".

Iniciar o processo de renovação de contrato: O funcionário seleciona os clientes que devem ser chamados para renovar o contrato.
Contatar o cliente: O sistema gera notificações ou mensagens para os clientes solicitando a renovação.
Verificar a titularidade: O sistema solicita ao cliente uma foto do documento para verificar se ele é o titular do cadastro.
Confirmar os dados: Após a verificação da titularidade, o sistema confirma os dados do cliente, incluindo números de contato e e-mail.
Oferecer novos planos: O sistema apresenta os novos planos disponíveis para o cliente.
Aceitar renovação: Se o cliente aceitar o novo plano, o sistema inicia o processo de renovação.
Assinatura digital: O sistema envia um link para o cliente assinar digitalmente o novo contrato.
Registro de renovação: O sistema registra a renovação no cadastro do cliente, incluindo a data.
Instruções ao cliente: O sistema instrui o cliente a reiniciar seu roteador, envia os novos boletos e finaliza o atendimento.

## 1.1.2 Características gerais do Sistema de Renovação de Contrato em Provedor de Internet:

O Sistema de Renovação de Contrato em Provedor de Internet visa automatizar e otimizar o processo de renovação de contratos. Suas principais características incluem:

-Identificação de Clientes: O sistema permite identificar e contatar os clientes elegíveis para renovação de contrato.
-Verificação de Titularidade: Para garantir a segurança, o sistema verifica a titularidade do contrato, solicitando uma foto do documento do cliente.
-Oferta de Novos Planos: Apresenta as opções de planos disponíveis para o cliente.
-Assinatura Digital: Facilita a assinatura do novo contrato por meio de assinatura digital.
-Registro de Renovação: Registra a data da renovação no cadastro do cliente.
-Comunicação com o Cliente: Envia instruções ao cliente, como reiniciar o roteador e fornece os novos boletos.
-Lembretes de Renovação: O sistema é configurado para lembrar a cada 12 meses que é necessário renovar o contrato.
***
## 1.2 Plataforma de Desenvolvimento (Equipamento dos Desenvolvedores e Ferramentas de Software)
***
## 1.2.1 Equipamentos dos Desenvolvedores

Para colaborar efetivamente no desenvolvimento do "Sistema de Renovação de Contrato em Provedor de Internet," os desenvolvedores devem possuir o seguinte conjunto de equipamentos:

Computador Pessoal: Um computador pessoal (PC) ou laptop é essencial para o desenvolvimento. Ele deve ser capaz de executar as ferramentas de desenvolvimento e proporcionar um ambiente de trabalho confortável.

Conexão à Internet: É necessário ter uma conexão à Internet estável para colaborar com a equipe de desenvolvimento e realizar tarefas de gerenciamento.

Sistema Operacional: O sistema é baseado em PHP e MySQL e é compatível com uma variedade de sistemas operacionais, incluindo Windows, macOS e Linux. 

## 1.2.2 Ferramentas de Software

O desenvolvimento do "Sistema de Renovação de Contrato em Provedor de Internet" requer a instalação de várias ferramentas de software e tecnologias. Aqui estão as principais ferramentas necessárias:

Servidor Web: É necessário um servidor web para executar o sistema localmente.

PHP: O sistema é escrito em PHP, portanto, é necessário ter o PHP instalado no servidor de desenvolvimento. Recomenda-se usar a versão 7.x ou superior.

MySQL: O banco de dados é alimentado pelo MySQL. Certifique-se de ter o MySQL instalado e configurado com as credenciais apropriadas no arquivo de configuração do sistema.

Git: O controle de versão é gerenciado usando o Git. Certifique-se de ter o Git instalado para controlar o código fonte do sistema e colaborar com outros desenvolvedores.

Ambiente de Desenvolvimento Integrado (IDE): Recomenda-se o uso de um IDE para PHP, como o Visual Studio Code, para facilitar o desenvolvimento e depuração.

Gerenciador de Dependências: O sistema pode depender de bibliotecas e componentes externos. Use um gerenciador de dependências, como o Composer, para instalar e gerenciar essas dependências automaticamente.

Navegador da Web para Testes: Tenha um navegador da web moderno instalado para testar o sistema e verificar a experiência do usuário.

## 1.2.3 Configuração do Ambiente de Desenvolvimento
Linguagens de Programação: Python, JavaScript, Ruby.
Ferramentas: Visual Studio Code, Jupyter Notebook (Python), RubyMine (Ruby).
Frameworks: Django (Python), React (JavaScript), Ruby on Rails (Ruby).
Gerenciador de Pacotes: pip (Python), npm (JavaScript), Bundler (Ruby).
Banco de Dados: MySQL (para produção)

## 1.2.4 Suporte e Dúvidas:

Se você encontrar problemas com a configuração do ambiente de desenvolvimento ou tiver dúvidas específicas sobre as ferramentas de desenvolvimento, não hesite em entrar em contato com a equipe de desenvolvimento ou utilizar os canais de suporte disponíveis para obter ajuda. A equipe de suporte está disponível para ajudar a resolver quaisquer problemas que possam surgir durante o desenvolvimento do sistema.

## 1.3 Plataforma de Operação:

A plataforma de operação se refere ao ambiente em que o sistema ou aplicativo é executado no equipamento do cliente ou usuário do sistema. Para o seu sistema de renovação de contrato em um provedor de internet, a plataforma de operação inicialmente se concentra em operação para servidores web. O ambiente de operação inclui as seguintes tecnologias:

Operação para Servidores Web:

Hardware: Servidores em nuvem.
Sistema Operacional: Linux Ubuntu Server.
Servidor Web: Nginx, Apache.
Banco de Dados: MySQL.
Linguagens de Programação: PHP, JavaScript.
Frameworks e Bibliotecas: Zend (Python), Node.js (JavaScript).

## 1.4 Perspectiva do Produto:

## 1.4.1 Modos de Operação (Meios de Acesso ao Sistema/Arquitetura do Sistema):

O Sistema de Renovação de Contrato em Provedor de Internet opera principalmente como uma aplicação baseada em navegador web. Esta abordagem oferece flexibilidade e acessibilidade a partir de diferentes dispositivos com acesso à internet. Abaixo, detalhamos o modo de operação baseado em navegador web.

Acesso via Navegador Web:

Os clientes/usuários podem acessar o sistema por meio de um navegador da web padrão em qualquer dispositivo compatível com uma conexão à Internet. As principais características deste modo de operação incluem:

Multiplataforma: O sistema é compatível com diversos sistemas operacionais, incluindo Windows, macOS, Linux, iOS e Android.

Navegadores Compatíveis: O sistema é projetado para funcionar com uma variedade de navegadores da web modernos, como Google Chrome, Mozilla Firefox, Safari e Microsoft Edge.

Interface de Usuário Amigável: A interface de usuário é otimizada para proporcionar uma experiência intuitiva e eficaz, independentemente do tamanho da tela do dispositivo utilizado.

Acesso Seguro: Os usuários acessam o sistema por meio de autenticação segura, garantindo a proteção de dados e informações sensíveis.

Atualizações Contínuas: O sistema pode ser atualizado de forma transparente e regular para fornecer novas funcionalidades e melhorias de segurança.

## 1.5 Funções do Produto:

R1.1 - Convocação de Clientes para Renovação de Contrato

Descrição: O sistema permite que a equipe de renovação chame os clientes para renovar seus contratos por meio de uma lista. Os clientes são notificados e informados sobre os novos planos disponíveis.

R1.2 - Verificação de Titularidade e Documentação

Descrição: Quando um cliente aceita a convocação para a renovação, o sistema solicita uma foto do cliente com seu documento de identificação para verificar a titularidade da conta. Isso ajuda a garantir a segurança e a autenticidade da renovação.

R1.3 - Confirmação de Dados de Contato

Descrição: Após verificar a titularidade, o sistema confirma os dados de contato do cliente, incluindo números de telefone e endereço de e-mail. Isso garante que as informações estejam corretas para comunicações futuras.

R1.4 - Envio de Link para Assinatura Digital

Descrição: Uma vez confirmados os dados e aceitação do cliente, o sistema envia um link para o cliente assinar digitalmente o novo contrato de renovação.

R1.5 - Registro da Renovação no Cadastro do Cliente

Descrição: Após a assinatura digital do contrato, o sistema registra a data e hora da renovação no cadastro do cliente, para futuras referências e para cumprir os requisitos de renovação anual.

R1.6 - Notificação de Conclusão

Descrição: Após a conclusão do processo de renovação, o sistema notifica o cliente de que tudo foi concluído com êxito.

R1.7 - Orientações Finais ao Cliente

Descrição: O sistema fornece orientações finais ao cliente, incluindo instruções para reiniciar o roteador, envio de novos boletos e quaisquer outras informações relevantes.

R1.8 - Finalização do Atendimento

Descrição: Após todas as etapas anteriores, o sistema finaliza o atendimento com o cliente, registrando todos os detalhes do processo de renovação em seu cadastro.

## 1.7 Características dos Usuários:

Clientes de Internet:

Formação: Os clientes de internet variam em formação, desde usuários com conhecimentos técnicos limitados até aqueles com algum entendimento de tecnologia.
Experiência: Eles têm experiência como clientes de internet, mas podem não estar familiarizados com o processo de renovação de contratos.
Funções: Os clientes de internet são os principais destinatários do sistema. Eles respondem às convocações, revisam os novos planos, fornecem documentos e assinam contratos.

Equipe de Renovação:

Formação: A equipe de renovação é composta por profissionais treinados em vendas e atendimento ao cliente, com conhecimento sobre os planos e procedimentos de renovação.
Experiência: Eles têm experiência em lidar com clientes e no processo de renovação de contratos.
Funções: A equipe de renovação é responsável por chamar os clientes, apresentar os novos planos, verificar a documentação, coordenar a assinatura digital e fornecer orientações finais aos clientes.

Administradores do Sistema:

Formação: Administradores do sistema geralmente possuem formação técnica ou superior em tecnologia da informação ou administração.
Especializações: Eles podem ter experiência em administração de sistemas, segurança da informação e gerenciamento de bases de dados.
Experiência: Administradores do sistema têm conhecimento técnico avançado em manutenção e gerenciamento de sistemas de software.
Funções: Administradores do sistema são responsáveis pela manutenção, segurança e atualizações do sistema, além de gerenciar contas de usuários e fornecer suporte técnico.

Usuários Finais:

Formação: Os usuários finais são os clientes de internet e a equipe de renovação. Eles podem variar em formação e conhecimento técnico.
Experiência: Os usuários finais têm experiência nas funções específicas que desempenham no sistema de renovação.
Funções: Os usuários finais desempenham papéis essenciais no processo de renovação de contratos, incluindo a interação com os clientes e a administração do sistema.

# 2 Requisitos específicos

## 2.1 Interfaces externas

## 2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)

## 2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)


# [2.2 Requisitos funcionais]
***
## [2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)]
 Sistema de renovação de contrato em provedor de internet
Com uma lista, será chamado os clientes para renovar o contrato, assim que o mesmo responde passar os novos planos e caso o cliente aceite, começa o processo da renovação, primeiramente pedir um foto do cliente com o documento pois precisa saber se ele é o titular do cadastro, ele sendo o titular confirmar os dados com ele como números para contato e e-mail, assim avisar o cliente que vai estar dando sequência no procedimento. 
Quando finalizada a alteração no plano do cliente, enviar um link para a assinatura digital deste novo contrato, o cliente após assinar, fazer a confirmação no cadastro e também abrir atendimento no cadastro do cliente para deixar registrado quando ele fez a renovação, pois a cada 12 meses é necessário efetuar. Depois deste processo, avisar o cliente que ficou tudo certinho, desta forma pedir para o cliente tirar o roteador da tomada por alguns minutos e ligar novamente, enviar também os novos boletos e por fim finalizar o atendimento com o cliente.

![](https://www.plantuml.com/plantuml/img/dL4x3i8m3DqvXKSwj4T0Gbo3nMgCY4XZbBWCN8U1W_HY96bLjMaHdytMUtcV66jX1mUZoGfjC6rx8QlIFavGbh0DWqC7r43DLb2uM11kEX3OmzMWPP_ZA2qQVUyf2XNxemN5KAD2BswXXqOeEYQrTsPWjBtaeAF1A2GzQTTWz-mU7Dq8q7jjGnI7nMOedju4gc-Dp0jC2UHhDcSQyqonNZJvXK-I3CsoJg5_aguS8WzNLRlrGjyQHe5bgUM98syjp_nsIUtZzN_ADjD_0G00)

actor Cliente
actor Atendente
Atendente -- (entrar em contato)
Atendente -- (enviar os planos)
Atendente -- (atualizar os dados\n do cadastro)
Atendente -- (alterar plano)
Atendente -- (enviar o link)
Atendente -- (realizar confirmação\n de assinatura)
Cliente -- (consultar os planos)
Cliente -- (escolher plano)
Cliente -- (assinar contrato)
Cliente -- (enviar o link)
Cliente -- (realizar confirmação\n de assinatura)
Cliente -- (entrar em contato)
(escolher plano)..>(consultar os planos)
(realizar confirmação\n de assinatura)..>(assinar contrato)
(enviar os planos)..>(entrar em contato)
(alterar plano)..>(atualizar os dados\n do cadastro)
(realizar confirmação\n de assinatura)..>(alterar plano)


***
## [2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)]

Caso de Uso: Convocação de Clientes para Renovação de Contrato

![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/a12e0c2d-fb9a-4cf2-9536-de8658f0a7b1)


start 
:Chamar Clientes;
:Verificar Resposta;
if (Cliente Aceita?) then (Sim)
:Solicitar Foto e Documento;
:Receber Foto e Documento;
if (Documento Confirma Titular?) then (Sim)
:Confirmar Dados de Contato;
:Avisar Cliente;
if (Cliente Concluiu o Processo?) then (Sim)
:Finalizar;
else (Não)
:Finalizar;
endif
else (Não)
:Finalizar;
endif
else (Não)
:Finalizar;
endif
stop

Caso de Uso: Alteração de Plano e Assinatura Digital

![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/4dc5dddd-2f5c-4bd2-825b-11250cdcd9bd)


start
:Alterar Plano;
:Enviar Link para Assinatura;
:Cliente Assina Contrato;
:Sistema Confirma no Cadastro;
:Sistema Registra Data da Renovação;
stop

Avisar Cliente e Fornecer Boletos:

![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/dfab6a75-ea0f-452b-a00c-73c7978830ca)


start
:Avisar Cliente;
:Pedir para Reiniciar Roteador;
:Enviar Novos Boletos;
:Finalizar Atendimento com Cliente;
stop

## [2.2.2.1 Caso de Uso expandido Renovação de contrato:]
Caso de Uso: Renovação de Contrato
Atores: Equipe de Renovação, Cliente

Propósito: Renovar o contrato de um cliente de provedor de internet.

Descrição: A equipe de renovação convoca os clientes para renovar seus contratos e orienta o cliente por meio do processo de renovação.

Tipo: Primário, essencial.

Referência (as funções básicas): R1.1, R1.2, R1.3, R1.4, R1.5, R1.6, R1.7, R1.812

Sequências Típicas de Eventos:

|                   Ação do Ator                                         |            Resposta do Sistema         | 
|------------------------------------------------------------------------|----------------------------------------| 
| 1- Convocar cliente para renovação de contrato                         | -                                      |
| 2- Solicitar foto do cliente com documento de identificação            | -                                      |
| 3- Verificar titularidade da conta                                     | -                                      |
| 4- Confirmar dados de contato do cliente                               | -                                      |
| 5- Enviar link para assinatura digital                                 | -                                      |
| 6- Registrar renovação no cadastro do cliente                          | -                                      |
| 7- Notificar o cliente sobre a conclusão bem-sucedida                  | -                                      |
| 8- Finalizar o atendimento com o cliente                               | 9- Sistema envia boletos ao cliente    |
| Exceções:                                                                                                       |
| No passo 1 o cliente não aceitar renovar o contrato                    | -                                      |
| No passo 2 o cliente não querer enviar a foto                          | -                                      |
| No passo 5 o cliente não realizar a assinatura                         | -                                      |


# 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido Solicitar Lanche, Item 2.2.2.1:

![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/02109370-cf8a-4e3f-bf42-9ba7c10b9c31)



|Provedor de Internet|
start
:Seleção de Clientes;
|Atendente|
:Contato com Cliente;
|Cliente|
if (Cliente Interessado?) then (Sim)
:Apresentação de Novos Planos;
  if (Novo Plano Aceito?) then (Sim)
  :Confirmação de Identidade;
    :Verificação e Atualização de Dados;
    :Informação sobre Renovação;
    :Atualização do Plano;
    :Assinatura Digital;
    :Confirmação e Documentação;
    :Informação ao Cliente;
    :Instruções Finais ao Cliente;
    :Envio de Boletos de Pagamento;
    :Encerramento do Atendimento;
  else (Não)
    stop
    note right: Cliente não aceitou novo plano
  endif
else (Não)
  stop
  note right: Cliente não está interessado
endif
|Cliente|
stop
@enduml

# [2.3 Requisitos não-funcionais]
## [2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios)]

## [2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)]


## [2.3.3 Restrições ao desenho]

## [2.3.4 Atributos de Qualidade]

# [2.4 Objetos/Classes]
## [2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes, Associações, nomes das associações, Multiplicidades e Atributos)]

![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/509260e5-af67-4279-8486-ecb0fdf9b2d1)

!theme carbon-gray
!define BACKGROUND_COLOR white
skinparam backgroundColor BACKGROUND_COLOR

class Cliente {
id:String
nome:String
numeroDeContato:String
endereçoDeE-mail:String
documentoDeIdentificação:String
foto:String
  }
class Renovação {
dataDeInício:Data
dataDeConclusão:Data
status:String
}
class Plano {
nomeDoPlano:String
descrição:String
preço:String
}
class Atendente {
nome:String
}
class Assinatura {
urlParaAssinaturaDigital:String
statusDaAssinatura:String
}
class Contrato{
idDoContrato:String
dataDeInício:Data
dataDeTérmino:Data
status:String
}



![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/e5bbf5f0-c515-44b2-b906-d183b1a17de0)

!theme carbon-gray
!define BACKGROUND_COLOR white
skinparam backgroundColor BACKGROUND_COLOR

class Cliente {
id:String
nome:String
numeroDeContato:String
endereçoDeE-mail:String
documentoDeIdentificação:String
foto:String
  }
class Renovação {
dataDeInício:Data
dataDeConclusão:Data
status:String
}
class Plano {
nomeDoPlano:String
descrição:String
preço:String
}
class Atendente {
nome:String
}
class Assinatura {
urlParaAssinaturaDigital:String
statusDaAssinatura:String
}
class Contrato{
idDoContrato:String
dataDeInício:Data
dataDeTérmino:Data
status:String
}


Cliente "1" -left- "0..1" Renovação:  Flies-to >

Atendente "1" -left- "0..N" Cliente:  Flies-to >

Renovação "1" -left- "1" Contrato:  Flies-to >

Renovação "1" -left- "1" Plano:  Flies-to >

Plano "1" -left- "0..N" Renovação:  Flies-to >

Renovação "0..1" -left- "1" Assinatura:  Flies-to >

Atendente "1" -left- "0..N" Renovação:  Flies-to >





Associações:

Cliente (1) - (0..1) Renovação: Um cliente pode estar associado a no máximo uma renovação de contrato.

Atendente (1) - (0..N) Cliente: Um atendente pode lidar com mais de um cliente.

Renovação (1) - (1) Cliente: Cada renovação de contrato está associada a um único cliente.

Renovação (1) - (1) Plano: Cada renovação de contrato está associada a um único plano de internet.

Plano (1) - (0..N) Renovação: Cada plano de internet pode estar associado a várias renovações de contrato.

Renovação (0..1) - (1) Assinatura: Cada renovação de contrato tem no máximo uma assinatura associada.

Atendente (1) - (0..N) Renovação: Um atendente pode lidar com várias renovações de contrato.

## [2.4.2 DSS – Diagramas de Sequência do Sistema (Eventos e Operações) de Casos de Uso (denotando as mensagens entre os objetos do domínio para atender ao Caso de Uso).]

## [2.4.3 Contratos (das Operações do DSS)]

## [2.4.4 Classes de Implementação - Diagrama de Classes (Classes, Associações, nomes das associações, Multiplicidades, Atributos e Métodos).]

# 3 Análise de UCP
https://docs.google.com/spreadsheets/d/1c5QTcsA_8OVDaBfHjxD4O8xVmXuffV58/edit#gid=1833930697

![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/7bf524cb-f089-4262-a1b4-af04e6a469a5)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/96f9bd52-c0d1-4144-818a-03bef9a8aac0)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/14044e03-c645-4545-afa6-dadf78efbc41)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/9806ba62-8624-456b-83c2-93d542d22f73)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/37229ec3-99ca-4d81-81aa-f4520e8f13ad)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/b567a31b-0e31-4bfb-83c9-95b80908dbcd)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/95ca188c-845b-4b84-9162-5e423a3d26d8)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/1aba2ab6-54cd-4237-8c56-72575d65b745)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/faaa7c3b-72e2-48df-a871-676552fa2e15)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/1b82a3e9-ebe5-48a3-8d8d-b61d5cadea20)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/fe3efc43-6ec1-463c-9ae7-31dfcb8d2d7f)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/2f9ea43b-416d-476d-955e-981a36b80a67)
![image](https://github.com/GabrielleFortes/Projeto/assets/147007693/26431322-2eab-4269-ab1b-28f781476b2d)



