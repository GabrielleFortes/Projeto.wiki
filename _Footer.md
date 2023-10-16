1.Introdução
***
1.1 Resumo do Projeto (Descrição textual)


***

1.1.1 Descrição textual do Sistema de Renovação de Contrato em Provedor de Internet:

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

1.1.2 Características gerais do Sistema de Renovação de Contrato em Provedor de Internet:

O Sistema de Renovação de Contrato em Provedor de Internet visa automatizar e otimizar o processo de renovação de contratos. Suas principais características incluem:

-Identificação de Clientes: O sistema permite identificar e contatar os clientes elegíveis para renovação de contrato.
-Verificação de Titularidade: Para garantir a segurança, o sistema verifica a titularidade do contrato, solicitando uma foto do documento do cliente.
-Oferta de Novos Planos: Apresenta as opções de planos disponíveis para o cliente.
-Assinatura Digital: Facilita a assinatura do novo contrato por meio de assinatura digital.
-Registro de Renovação: Registra a data da renovação no cadastro do cliente.
-Comunicação com o Cliente: Envia instruções ao cliente, como reiniciar o roteador e fornece os novos boletos.
-Lembretes de Renovação: O sistema é configurado para lembrar a cada 12 meses que é necessário renovar o contrato.

1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)

Plataforma de operação: Navegadores da web (por exemplo, Chrome, Firefox), sistema operacional (por exemplo, Windows, macOS, Linux).
1.4 Definições e siglas (quaisquer siglas utilizadas no domínio, do vocabulário do usuário)
 (Não aplicável)
1.5 Perspectiva do produto
1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)

O sistema será acessado principalmente por meio de navegadores da web, utilizando uma arquitetura cliente-servidor.
1.5.2 Requisitos de adaptação ao ambiente (Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria, automação, protocolos de comunicação específicos)


O sistema deve estar em conformidade com as regulamentações de proteção de dados, como a Lei Geral de Proteção de Dados (LGPD) no Brasil.
2 Requisitos específicos
2.1 Interfaces externas
2.1.1 Visão geral (Tipos de interface, relatórios, gráficos, dashboards)

O sistema deve oferecer interfaces de usuário amigáveis para clientes e funcionários.
Deve ser capaz de gerar relatórios sobre renovações de contrato e registros de atendimento.
Deve incluir um dashboard para funcionários acompanharem o progresso das renovações.
2.1.2 Requisitos para interfaces gráficas de usuário (mokups/wireframes)

Devem ser fornecidos esboços de layout para as interfaces de usuário.
Deve haver uma descrição dos relacionamentos com outras interfaces.
Deve incluir diagramas de atividades se necessário.
2.2 Requisitos funcionais
2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)

Caso de Uso 1: Contato com cliente
Caso de Uso 2: Verificação de identidade
Caso de Uso 3: Confirmação de dados
Caso de Uso 4: Renovação de plano
Caso de Uso 5: Assinatura digital do contrato
Caso de Uso 6: Registro de renovação no cadastro
Caso de Uso 7: Instruções pós-renovação
2.2.2 Fluxos dos casos de uso (Casos de Uso Expandidos e Diagramas de Atividades)

Cada caso de uso deve ser detalhado com pré-condições, fluxo principal, fluxos alternativos e descrições formais conforme necessário.


2.3 Requisitos não-funcionais
2.3.1 Requisitos de desempenho (Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios)

O sistema deve ser responsivo para fornecer uma experiência de usuário eficiente.
Deve ser capaz de lidar com um grande número de renovações simultaneamente.
2.3.2 Requisitos de dados persistentes (Sistemas de gerenciamento de banco de dados e modelo de persistência)

O sistema deve utilizar um banco de dados para armazenar informações de renovação e cadastro do cliente.
2.3.3 Restrições ao desenho

O sistema deve cumprir todas as regulamentações legais aplicáveis, incluindo a proteção de dados.
2.3.4 Atributos de Qualidade

O sistema deve ser seguro e garantir a confidencialidade das informações do cliente.
Deve ser escalável para acomodar o crescimento da base de clientes.
Deve ser compatível com vários navegadores da web para acesso do cliente.

2.4 Objetos/Classes

(Não aplicável)