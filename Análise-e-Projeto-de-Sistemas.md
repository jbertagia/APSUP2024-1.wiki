**PLATAFORMA HÓRUS**

<details>
<summary>Integrantes</summary>

```ruby
* RGM 37108182 - Anderson Torres Junior
* RGM 36913103 - Eduardo Diego Salustiano
* RGM 37298135 - João Paulo Bertagia
* RGM 38988879 - Matheus Gustavo Saldanha
* RGM 37996622 - Vinicius Mulling
```
</details>

<details>
<summary>Atividades: [A2] Entrega 1</summary>

## Definição do Projeto

- **Empresa**: _High Comunication LTDA_.
- **Software**: **_Horus_**

### MISSÃO da sua empresa.

- _Proporcionar através da integração de diversos canais um atendimento com excelência e qualidade._

### VISÃO da sua empresa.

- _Nossa visão é ser o principal facilitador da comunicação entre os sistemas de atendimento ao cliente_

### VALORES da empresa.

* _Priorizar a satisfação do cliente em todos os canais._
* _Comunicação aberta e clara para construir confiança._
* _Contribuir para a comunidade de forma positiva._
* _Buscar oferecer serviço de alta qualidade e experiência ao usuário._
* _Adaptar-se às mudanças nas necessidades dos clientes e do mercado._
* _Garantir medidas robustas de proteção de dados e conformidade._
* _Responder rapidamente às mudanças no mercado e às demandas dos clientes._
* _Valorizar perspectivas diversas para inovação e inclusão._
* _Buscar constantemente maneiras de melhorar e evoluir._
* _Integrar práticas ecológicas nas operações._
</details>

<details>
<summary>Atividades: [A2] Entrega 2</summary>

## BPMN (as is & to be)

[BPMN - as is](https://drive.google.com/file/d/1I-hrg4CliSGo2UV6GyTr9KfpgxuFyIf9/view?usp=sharing)

![Diagrama AS IS](https://i.ibb.co/x2MrFN5/Atividade02-ASIS-drawio.png)

[BMPN - to be](https://drive.google.com/file/d/10iwupeMGehemXjeI03N-oQQbiBdUbbXa/view?usp=sharing)

![Diagrama TO BE](https://i.ibb.co/rFHMMrQ/Atividade02-TOBE-drawio.png)
</details>

<details>
<summary>Atividades: [A2] Entrega 3</summary>

## Requisitos do Sistema

### Glossário

>**Browser**: Navegador de Internet (Chrome, Firefox, Edge, Opera).
><br>**Centro de Cust**o – Setor, equipe ou grupo de trabalho.
><br>**ChatBOT**: Assistente de Chat, Robô de atendimento automático de mensagem.
><br>**Dashboard**: Painel de informações, Indicadores, Métricas.
><br>**HTTPS**: Hypertext Transfer Protocol Secure (Protocolo de Transferência de Hipertexto Seguro).
><br>**Login**: Início de Sessão no sistema com suas credenciais.
><br>**Logout**: Encerramento da Sessão.
><br>**PABX**: Servidor de telefonia.
><br>**Ramal**: Ferramenta de comunicação interna, Número direto do agente ou supervisor.
><br>**Sessão**: Período em que o Agente, Supervisor ou Administrador fica logado no sistema.
><br>**SSL**: Protocolo de segurança que cria um link criptografado entre um servidor Web e um navegador Web.
><br>**URA**: Unidade de Resposta Audível, Assistente de Voz;.
><br>**VOIP**: Tecnologia de telefonia através da conexão de internet.

### Estórias do Usuário (US - User Stories)

| US | Descrição |
|----|-----------|
| US01 | Como **agente**, eu **quero atender clientes por telefone** para **realizar uma tratativa rápida**. |
| US02 | Como **supervisor**, eu **quero monitorar as ligações** para **qualificar o atendimento realizado**. |
| US03 | Como **supervisor**, eu **quero gerar relatórios** para **avaliar o atendimento dos agentes**. |
| US04 | Como **agente**, eu **quero poder visualizar meu histórico de atendimento** para **acompanhar meu progresso**. |
| US05 | Como **supervisor**, eu **quero ter acesso a relatórios de desempenho** para **identificar pontos de melhoria no atendimento**. |
| US06 | Como **analista de dados**, eu **quero poder exportar relatórios** para **ter maior gerenciamento dos dados**. |
| US07 | Como **analista de marketing**, eu **quero relatórios de utilização de módulos,** para **criar campanhas direcionadas**. |
| US08 | Como **gerente de qualidade**, eu **quero criar templates de monitoria,** para **agilizar o feedback aos agentes**. |
| US09 | Como **administrador**, eu **quero configurar contas de e-mail,** para **direcionar os atendimentos aos agentes**. |
| US10 | Como **supervisor**, eu **quero estar em cópia oculta dos e-mails enviados,** para **intervir no atendimento caso necessário**. |
| US11 | Como **supervisor**, eu **quero baixar um arquivo com toda a tratativa do atendimento,** para **utilizar no feedback individual dos agentes**. |
| US12 | Como **agente**, eu **quero ter uma lista de contatos,** para **ter mais agilidade no contato**. |
| US13 | Como **administrador**, eu **quero programar o chatbot,** para **otimizar o fluxo de atendimento**. |
| US14 | Como **agente**, eu **quero utilizar emojis,** para **personalizar o atendimento ao meu cliente**. |
| US15 | Como **supervisor**, eu **quero visualizar o atendimento por chat em tempo real,** para **intervir no atendimento caso necessário**. |
| US16 | Como **agente**, eu **quero ter acesso aos dados do cliente,** para **poder personalizar meu atendimento**. |
| US17 | Como **cliente**, eu **quero poder avaliar meu atendimento**, para **poder ajudar a melhorar os serviços prestados pela empresa**. |
| US18 | Como **supervisor**, eu **quero um aviso visual na conversa sobre palavras negativas**, para **intervir rapidamente no atendimento**. |
| US19 | Como **supervisor**, eu **quero poder baixar a gravação ou arquivo do atendimento**, para **fornecer ao cliente que solicite informando o protocolo gerado**. |
| US20 | Como **cliente**, eu **quero poder solicitar contato com um supervisor**, para **ter confiança de que minha questão será tratada com prioridade**. |

### Requisitos Funcionais

|RQF01 | Atendimento por Voz |
|------|---------------------|
|Função | Atendimento ao cliente via ligação. |
|Descrição | Realizar o atendimento de clientes através do canal de voz. |
|Entradas | Número receptivo (fixo ou móvel); URA. |
|Origem | Cliente entrando em contato por telefone. | 
|Saídas | Leitura da opção informada na URA; Leitura dos dados do cliente (nome, CPF); Leitura de outros dados configurados nos componentes da URA. |
|Destino | Agente responsável; População do Dashboard de supervisão; Gravação do áudio da ligação; Armazenamento em banco de dados para geração de relatórios. |
|Ação | Vocaliza menu de atendimento e solicita dados de identificação do cliente, gera um protocolo de atendimento, direciona atendimento para ramal do agente, grava a conversa, finaliza atendimento, gera gravação da conversa. |
|Pré Condição | Entrar em contato pelo telefone receptivo. |
|Pós Condição | Gerar protocolo de atendimento e gravação da ligação. |
|Efeitos Colaterais | Má qualidade do áudio devido a condições adversas da telefonia do cliente ou de massivas das operadoras fornecedoras de linha telefônica. |

|RQF02 | Relatório de Atendimento |
|------|--------------------------|
|Função | Gerar relatórios personalizados. |
|Descrição | Possibilitar a geração e exportação de relatórios dos atendimentos realizados, seja por voz, chat ou e-mail, por meio de um filtro. |
|Entradas | Atendimentos já finalizados pelos agentes. |
|Origem | Banco de Dados da plataforma. |
|Saídas | Visualização em tela ou download. |
|Destino | Tela do painel de administração ou planilha xlsx exportada. |
|Ação | O supervisor seleciona o canal de atendimento e preenche os filtros que deseja (período, agente, protocolo, número do cliente) ou deixa os filtros em branco, trazendo todos os dados do canal selecionado na data atual como padrão. |
|Pré Condição | Ter atendimentos finalizados. |
|Pós Condição | Baixar o relatório gerado. |
|Efeitos Colaterais | Geração de relatórios incompletos ou divergentes derivados de informações incorretas nos filtros. |

|RQF03 | Atendimento por E-mail |
|------|------------------------|
|Função | Atendimento ao cliente via email. |
|Descrição | Realizar o atendimento ao cliente por email. |
|Entradas | Servidor de entrada. | 
|Origem | Endereço do e-mail do cliente. |
|Saída | Servidor de saída. |
|Destino | E-mail do cliente. |
|Ação | Agente recebe o e-mail, faz a tratativa e responde o cliente. |
|Pré Condição | Ter uma caixa de e-mail configurada. |
|Pós Condição | Resposta enviada ao cliente
|Efeitos Colaterais | Atrasos na resposta devido ao tamanho de e-mails com anexos ou à complexidade das consultas dos clientes. |

|RQF04 | Assistente de Chat (ChatBOT) |
|------|------------------------------|
|Função | Atendimento automático ao cliente. |
|Descrição | Possibilidade de atendimento de clientes por chat (seja WhatsApp, direct do Instagram, Messenger, Telegram ou WebCHAT) através de um chatbot parametrizado. |
|Entradas | WhatsApp, Instagram, Messenger, Telegram e WebChat. |
|Origem | Mensagem do cliente. |
|Saída | Robô. |
|Destino | Tratativa selecionada pelo cliente. |
|Ação | Cliente envia uma mensagem e um robô realiza um atendimento efetuando perguntas e solicitando dados ao cliente com a finalidade de resolver o problema ou a solicitação sem a necessidade de um agente. |
|Pré Condição | Cliente enviar mensagem para um dos canais configurados. |
|Pós Condição | Gera protocolo de atendimento e registro de conversa. |
|Efeitos Colaterais | Devido a um fluxo de atendimento não previsto o robô pode não dar a sequência adequada ao atendimento automático. |

|RQF05 | Protocolo de Atendimento |
|------|--------------------------|
|Função | Emissão de protocolo. |
|Descrição | Disponibilizar a emissão de um protocolo único para todo atendimento feito entre o cliente e o agente. |
|Entradas | Ligação, mensagem ou e-mail. |
|Origem | Cliente entra em contato. |
|Saídas | Protocolo único gerado após a interação. |
|Destino | Vocalização em ligação, mensagem ou e-mail. |
|Ação | Quando cliente entra em contato automaticamente é gerado um protocolo do atendimento, esse protocolo repassado para o agente e fica armazenado no banco de dados. |
|Pré Condição | O cliente entrar em contato. |
|Pós Condição | O protocolo fica armazenado para uma futura consulta e é disponibilizado para o cliente. |
|Efeitos Colaterais | Nenhum |

### Requisitos Não Funcionais

| RGNF | Descrição |
|------|-----------|
| RQNF01 | O **agente** deve **permitir notificações do sistema operacional**, **para receber avisos importantes**. |
| RQNF02 | O **agente** deve **dar permissão aos dispositivos de voz ao browser**, **para troca de áudio nas ligações**. |
| RQNF03 | O **sistema** deve **finalizar as sessões inativas após 60 minutos**, **para garantir o logoff do agente**. |
| RQNF04 | O **sistema** deve **garantir disponibilidade contínua**, **com um tempo de inatividade de no máximo 30 minutos**. |
| RQNF05 | O **sistema** deve **garantir uma disponibilidade mínima de 99% do **sistema****, **durante todo o horário comercial**. |
| RQNF06 | O **sistema** deve **responder a todas as requisições em menos de 5 segundos**. |
| RQNF07 | O **sistema** deve **forçar o acesso via HTTPS**, **para garantir a segurança SSL**. |
| RQNF08 | O **sistema** deve **prevenir tentativas de invasões**, **validando os IPs de origem a cada 5 segundos**. |
| RQNF09 | O **agente** deve **acessar a plataforma através de navegadores da web**. |
| RQNF10 | O **sistema** deve **filtrar emails suspeitos**, **com uma taxa de 70% de precisão**. |
| RQNF11 | O **supervisor** deve **visualizar dados**, **apenas do seu centro de custo**. |
| RQNF12 | O **sistema** deve **realizar o processamento dos emails em até 10 minutos**. |
| RQNF13 | O **sistema** deve **realizar uma verificação de inatividade a cada 5 minutos na troca de mensagens**. |
| RQNF14 | O **sistema** deve **garantir a troca de mensagens em até 1 minuto**, **para não prejudicar o atendimento**. |
| RQNF15 | O **sistema** deve **garantir o atendimento de 1000 clientes simultâneos sem perda de desempenho**. |
| RQNF16 | O **agente** deve **estacionar os atendimentos em standby**, **para receber novos atendimentos**. |
| RQNF17 | **O sistema** deve **atender as leis de proteção de dados como LGPD ou GDPR**. |
| RQNF18 | **O chatbot** deve **ter um fluxo simples e direto**, **sendo possível a resolução do atendimento com no máximo 6 interações**. |
| RQNF19 | **O sistema** deve **ser desenvolvido de maneira sustentável**, **otimizando o uso de recursos de hardware e energia**. |
| RQNF20 | **O sistema** deve **criptografas todos atendimentos salvos**, **garantindo a confidencialidade**. |

### Matriz de Rastreabilidade

| | **RQF01** | **RQF02** | **RQF03** | **RQF04** | **RQF05** |
|:-|:-------:|:-------:|:-------:|:-------:|:-------:|
| **US01** | **X** | | | | |
| **US02** | | | | | |
| **US03** | | | | | |
| **US04** | | | | | |
| **US05** | | | | | |
| **US06** | | **X** | | | |
| **US07** | | **X** | | | |
| **US08** | | | | | |
| **US09** | | | **X** | | |
| **US10** | | | **X** | | |
| **US11** | | | | | |
| **US12** | | | | | |
| **US13** | | | | **X** | |
| **US14** | **X** | | **X** | | |
| **US15** | | | | | |
| **US16** | | | | | |
</details>