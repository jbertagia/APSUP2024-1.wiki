**PLATAFORMA HÓRUS**

<details>
<summary>Integrantes</summary>

```ruby
* RGM 37108182 - Anderson Torres Junior
* RGM 36913103 - Eduardo Diego Salustiano
* RGM 37298135 - João Paulo Bertagia
* RGM 39001814 - Maria Vitória Machado 
* RGM 38988879 - Matheus Gustavo Saldanha
* RGM 37996622 - Vinicius Mulling
```
</details>

<details>
<summary>Atividades: [A2] Entrega 1 (Definição do Projeto)</summary>

```ruby
Empresa: High Comunication LTDA.
Software: Horus.
```

## MISSÃO da sua empresa.

- _Proporcionar através da integração de diversos canais um atendimento com excelência e qualidade._

## VISÃO da sua empresa.

- _Nossa visão é ser o principal facilitador da comunicação entre os sistemas de atendimento ao cliente_

## VALORES da empresa.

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
<summary>Atividades: [A2] Entrega 2 (Modelagem BMPN)</summary>

## Modelos BPMN (as is & to be)

[BPMN - as is](https://drive.google.com/file/d/1I-hrg4CliSGo2UV6GyTr9KfpgxuFyIf9/view?usp=sharing)

![Diagrama AS IS](https://i.ibb.co/x2MrFN5/Atividade02-ASIS-drawio.png)

[BMPN - to be](https://drive.google.com/file/d/10iwupeMGehemXjeI03N-oQQbiBdUbbXa/view?usp=sharing)

![Diagrama TO BE](https://i.ibb.co/rFHMMrQ/Atividade02-TOBE-drawio.png)
</details>

<details>
<summary>Atividades: [A2] Entrega 3 (Requisitos do Sistema)</summary>

## Glossário

| Palavra | Significado |
|---------|-------------|
| **Browser** | Navegador de Internet (Chrome, Firefox, Edge, Opera). |
| **Centro de Custo** | Setor, equipe ou grupo de trabalho. |
| **ChatBOT** | Assistente de Chat, Robô de atendimento automático de mensagem. |
| **Dashboard** | Painel de informações, Indicadores, Métricas. |
| **HTTPS** | Hypertext Transfer Protocol Secure (Protocolo de Transferência de Hipertexto Seguro). |
| **Login** | Início de Sessão no sistema com suas credenciais. |
| **Logout** | Encerramento da Sessão. |
| **PABX** | Servidor de telefonia. |
| **Ramal** | Ferramenta de comunicação interna, Número direto do agente ou supervisor. |
| **Sessão** | Período em que o Agente, Supervisor ou Administrador fica logado no sistema. |
| **SSL** | Protocolo de segurança que cria um link criptografado entre um servidor Web e um navegador Web. |
| **URA** | Unidade de Resposta Audível, Assistente de Voz. |
| **VOIP** | Tecnologia de telefonia através da conexão de internet. |

## Estórias do Usuário (US - User Stories)

> **US01**: Como **agente**, eu **quero atender clientes por telefone** para **realizar uma tratativa rápida**.<br>
> **US02**: Como **supervisor**, eu **quero monitorar as ligações** para **qualificar o atendimento realizado**.<br>
> **US03**: Como **supervisor**, eu **quero gerar relatórios** para **avaliar o atendimento dos agentes**.<br>
> **US04**: Como **agente**, eu **quero poder visualizar meu histórico de atendimento** para **acompanhar meu progresso**.<br>
> **US05**: Como **supervisor**, eu **quero ter acesso a relatórios de desempenho** para **identificar pontos de melhoria no atendimento**.<br>
> **US06**: Como **analista de dados**, eu **quero poder exportar relatórios** para **ter maior gerenciamento dos dados**.<br>
> **US07**: Como **analista de marketing**, eu **quero relatórios de utilização de módulos,** para **criar campanhas direcionadas**.<br>
> **US08**: Como **gerente de qualidade**, eu **quero criar templates de monitoria,** para **agilizar o feedback aos agentes**.<br>
> **US09**: Como **administrador**, eu **quero configurar contas de e-mail,** para **direcionar os atendimentos aos agentes**.<br>
> **US10**: Como **supervisor**, eu **quero estar em cópia oculta dos e-mails enviados,** para **intervir no atendimento caso necessário**.<br>
> **US11**: Como **supervisor**, eu **quero baixar um arquivo com toda a tratativa do atendimento,** para **utilizar no feedback individual dos agentes**. <br>
> **US12**: Como **agente**, eu **quero ter uma lista de contatos,** para **ter mais agilidade no contato**.<br>
> **US13**: Como **administrador**, eu **quero programar o chatbot,** para **otimizar o fluxo de atendimento**.<br>
> **US14**: Como **agente**, eu **quero utilizar emojis,** para **personalizar o atendimento ao meu cliente**.<br>
> **US15**: Como **supervisor**, eu **quero visualizar o atendimento por chat em tempo real,** para **intervir no atendimento caso necessário**.<br>
> **US16**: Como **agente**, eu **quero ter acesso aos dados do cliente,** para **poder personalizar meu atendimento**.<br>
> **US17**: Como **cliente**, eu **quero poder avaliar meu atendimento**, para **poder ajudar a melhorar os serviços prestados pela empresa**.<br>
> **US18**: Como **supervisor**, eu **quero um aviso visual na conversa sobre palavras negativas**, para **intervir rapidamente no atendimento**.<br>
> **US19**: Como **supervisor**, eu **quero poder baixar a gravação ou arquivo do atendimento**, para **fornecer ao cliente que solicite informando o protocolo gerado**.<br>
> **US20**: Como **cliente**, eu **quero poder solicitar contato com um supervisor**, para **ter confiança de que minha questão será tratada com prioridade**.<br>

## Requisitos Funcionais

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

## Requisitos Não Funcionais

> **RQNF01**: O **agente** deve **permitir notificações do sistema operacional**, **para receber avisos importantes**.<br>
> **RQNF02**: O **agente** deve **dar permissão aos dispositivos de voz ao browser**, **para troca de áudio nas ligações**.<br>
> **RQNF03**: O **sistema** deve **finalizar as sessões inativas após 60 minutos**, **para garantir o logoff do agente**.<br>
> **RQNF04**: O **sistema** deve **garantir disponibilidade contínua**, **com um tempo de inatividade de no máximo 30 minutos**.<br>
> **RQNF05**: O **sistema** deve **garantir uma disponibilidade mínima de 99% do **sistema****, **durante todo o horário comercial**.<br>
> **RQNF06**: O **sistema** deve **responder a todas as requisições em menos de 5 segundos**.<br>
> **RQNF07**: O **sistema** deve **forçar o acesso via HTTPS**, **para garantir a segurança SSL**.<br>
> **RQNF08**: O **sistema** deve **prevenir tentativas de invasões**, **validando os IPs de origem a cada 5 segundos**.<br>
> **RQNF09**: O **agente** deve **acessar a plataforma através de navegadores da web**.<br>
> **RQNF10**: O **sistema** deve **filtrar emails suspeitos**, **com uma taxa de 70% de precisão**.<br>
> **RQNF11**: O **supervisor** deve **visualizar dados**, **apenas do seu centro de custo**.<br>
> **RQNF12**: O **sistema** deve **realizar o processamento dos emails em até 10 minutos**.<br>
> **RQNF13**: O **sistema** deve **realizar uma verificação de inatividade a cada 5 minutos na troca de mensagens**.<br>
> **RQNF14**: O **sistema** deve **garantir a troca de mensagens em até 1 minuto**, **para não prejudicar o atendimento**.<br>
> **RQNF15**: O **sistema** deve **garantir o atendimento de 1000 clientes simultâneos sem perda de desempenho**.<br>
> **RQNF16**: O **agente** deve **estacionar os atendimentos em standby**, **para receber novos atendimentos**.<br>
> **RQNF17**: O **sistema** deve **atender as leis de proteção de dados como LGPD ou GDPR**.<br>
> **RQNF18**: O **chatbot** deve **ter um fluxo simples e direto**, **sendo possível a resolução do atendimento com no máximo 6 interações**.<br>
> **RQNF19**: O **sistema** deve **ser desenvolvido de maneira sustentável**, **otimizando o uso de recursos de hardware e energia**.<br>
> **RQNF20**: O **sistema** deve **criptografas todos atendimentos salvos**, **garantindo a confidencialidade**.

## Matriz de Rastreabilidade

|  | US01 | US02 | US03 | US04 | US05 | US06 | US07 | US08 | US09 | US10 | US11 | US12 | US13 | US14 | US15 | US16 | US17 | US18 | US19 | US20 |
|:-|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| RF01 | X | X |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | X |
| RF02 |   |   | X |   | X | X | X |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RF03 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   | X |
| RF04 |   |   |   |   |   |   |   |   |   |   |   |   | X |   |   |   |   |   |   |   |
| RF05 | X | X |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF01 | X |   |   | X |   |   |   |   |   |   |   | X |   | X |   | X |   |   |   |   |
| RQNF02 | X |   |   | X |   |   |   |   |   |   |   | X |   | X |   | X |   |   |   |   |
| RQNF03 | X |   | X | X | X |   |   |   |   | X | X | X |   | X | X | X |   | X | X |   |
| RQNF04 | X | X |   | X |   |   |   |   |   |   |   | X |   | X |   | X |   |   |   |   |
| RQNF05 | X | X | X | X | X |   |   |   |   | X | X | X |   | X | X | X |   | X | X |   |
| RQNF06 | X | X | X | X | X |   |   |   |   | X | X | X |   | X | X | X |   | X | X |   |
| RQNF07 | X | X | X | X | X |   |   |   |   | X | X | X |   | X | X | X |   | X | X |   |
| RQNF08 | X | X | X | X | X |   |   |   |   | X | X | X |   | X | X | X |   | X | X |   |
| RQNF09 | X |   |   | X |   |   |   |   |   |   |   | X |   | X |   | X |   |   |   |   |
| RQNF10 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF11 |   | X |   |   | X |   |   |   |   | X | X |   |   |   | X |   |   | X | X |   |
| RQNF12 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF13 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF14 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF15 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF16 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF17 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF18 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF19 |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| RQNF20 | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X |
</details>

<details>
<summary>Atividades: [A2] Entrega 4 (Casos de Uso)</summary>

## Diagrama dos Casos de Uso

[Diagrama](https://drive.google.com/file/d/1iHNsvo5RRgVSMowi40gkd5TlFwkuuTO_/view?usp=sharing)

![Diagrama](https://i.ibb.co/vVVSPG1/DIAGRAMA-DE-CASO-DE-USO.jpg)

## Casos de Uso

>Requisito A1: O sistema permitirá que o agente realize um atendimento, desde que um cliente realize contato por telefone.
>
>Caso de Uso: UC001 – Atendimento por Telefone.<br>
>
| **Campo** | **Descrição** |
|:-------------|:----------------|
|Resquisitos Relacionados | Requisitos 01 e 05. |
|Descrição Detalhada | Cliente entra em contato para efetuar uma solicitação ou abrir chamado. |
|Pré Condição | Cliente precisa realizar ligação para o número receptivo. |
|Pós Condição de Sucesso | Agente realiza atendimento. |
|Pós Condição de Falha | Informa que um agente retornará o contato. |
|Atores Principais | Agente. |
|Atores Secundários | Cliente. |
|Gatilho | Cliente entrar em contato. |
|Casos Incluídos | Nenhum. |

>**Fluxo Principal**

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 01 | O cliente entra em contato através do número receptivo. |
| 02 | O cliente seleciona a opção do setor que deseja contato. |
| 03 | O robô direciona o cliente para um agente disponível. |
| 04 | O sistema gera um protocolo. |
| 05 | O agente recebe a transferência. |
| 06 | O agente efetua o atendimento. |
| 07 | O atendimento é encerrado. |

>**Fluxo Alternativo**

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 5.1 | Nenhum agente disponível para atendimento. |
| 5.2 | O robô informa ao cliente que um agente retornará o contato. |
| 5.3 | O atendimento é encerrado. |

> Requisito A2: O sistema gera um protocolo do atendimento, desde que um cliente entre em contato.
>
>Caso de Uso: UC002 – Gerar Protocolo.<br>

|**Campo** |**Descrição**|
|:-------------|:----------------|
|Resquisitos Relacionados | Requisitos 05. |
|Descrição Detalhada | Ao iniciar um atendimento, o sistema gera um protocolo automaticamente. |
|Pré Condição | Iniciar um atendimento. |
|Pós Condição de Sucesso | Protocolo é gerado. |
|Pós Condição de Falha | Não possui. |
|Atores Principais | Sistema. |
|Atores Secundários | Cliente. |
|Gatilho | O cliente inicia um atendimento. |
|Casos Incluídos | UC001. |

>Fluxo Principal

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 01 | O cliente entra em contato através do número receptivo. |
| 02 | O atendimento é iniciado. |
| 03 | O sistema gera um protocolo. |

### Requisito A3: O sistema informa o protocolo, desde que tenha sido gerado.

>Caso de Uso: UC003 – Informar Protocolo.<br>

| **Campo**  | **Descrição** |
|:-------------|:----------------|
|Requisitos Relacionados | Requisito 05. |
|Descrição Detalhada | Ao ser gerado um protocolo, ele é vocalizado par ao cliente. |
|Pré Condição | Protocolo ser gerado. |
|Pós Condição de Sucesso | Vocalização do protocolo para o cliente. |
|Pós Condição de Falha | Não possui. |
|Atores Principais | Sistema. |
|Atores Secundários | Cliente |
|Gatilho | Protocolo ser gerado. |
|Casos Incluídos | UC001, UC002. |

>Fluxo Principal

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 01 | Protocolo é gerado. |
| 02 | Protocolo é vocalizado. |

### Requisito A4: O cliente solicita a gravação de um atendimento anterior, desde que esteja em um atendimento.

>Caso de Uso: UC004 – Solicitar Gravação.<br>

| **Campo**  | **Descrição** |
|:-------------|:----------------|
|Requisitos Relacionados | Requisito 01 e 05. |
|Descrição Detalhada | O cliente entra em contato, solicitando a gravação de um atendimento finalizado. |
|Pré Condição | Possuir o protocolo desse atendimento. |
|Pós Condição de Sucesso | Solicitação é atendida. |
|Pós Condição de Falha | Solicitação não é atendida. |
|Atores Principais | Agente. |
|Atores Secundários | Cliente. |
|Gatilho | Solicitar gravação. |
|Casos Incluídos | UC001. |

>Fluxo Principal

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 01 | Cliente entra em contato. |
| 02 | Agente recebe o atendimento. |
| 03 | Cliente solicita gravação de atendimento anterior. |
| 04 | Agente solicita o protocolo do atendimento anterior. |
| 05 | Cliente informa protocolo. |

>Fluxo Alternativo

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 4.1 | Agente solicita o protocolo do atendimento anterior. |
| 4.2 | Cliente não possui protocolo. |

### Requisito A5: O sistema realizará a validação de um protocolo, desde que ele seja informado

>Caso de Uso: UC005 – Validar Protocolo.<br>

| **Campo**  | **Descrição** |
|:-------------|:----------------|
|Requisitos Relacionados | Requisito 01 e 05. |
|Descrição Detalhada | Sistema valida o protocolo informado na base de dados. |
|Pré Condição | Agente registrar o protocolo informado pelo cliente. |
|Pós Condição de Sucesso | Sistema valida o protocolo. |
|Pós Condição de Falha | Sistema não valida o protocolo. |
|Atores Principais | Sistema. |
|Atores Secundários | Agente. |
|Gatilho | Protocolo do atendimento anterior. |
|Casos Incluídos | UC001, UC004. |

>Fluxo Principal

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 01 | Agente registra o protocolo informado pelo cliente. |
| 02 | Sistema efetua a validação do protocolo. |

>Fluxo Alternativo

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 1.1 | Agente registra o protocolo informado pelo cliente. |
| 1.2 | Sistema não efetua a validação do protocolo. |

### Requisito A6: O sistema permitirá que o agente envie a gravação de um atendimento finalizado a um cliente, desde que o sistema tenha validado o protocolo registrado.

>Caso de Uso: UC006 – Envio de Gravação.<br>

| **Campo**  | **Descrição** |
|:-------------|:----------------|
|Requisitos Relacionados | Requisitos 01 e 05. |
|Descrição Detalhada | Cliente entra em contato solicitando a gravação de um atendimento anterior, o agente solicita o protocolo desse atendimento, registra o protocolo, o sistema faz a validação do protocolo e envia a gravação para o cliente. |
|Pré Condição | Possuir o protocolo válido do atendimento. |
|Pós Condição de Sucesso | A gravação é enviada para o e-mail de cadastro do cliente. |
|Pós Condição de Falha | A gravação não é enviada ao cliente. |
|Atores Principais | Agente, Sistema. |
|Atores Secundários | Cliente. |
|Gatilho | O cliente solicita o envio da gravação. |
|Casos Incluídos | UC001, UC004, UC005, UC006. |

>Fluxo Principal

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 01 | O cliente entra em contato e solicita a gravação de um atendimento anterior. |
| 02 | O agente solicita o protocolo do atendimento. |
| 03 | O cliente fornece o protocolo. |
| 04 | O agente registra o protocolo. |
| 05 | O sistema valida o protocolo. |
| 06 | O sistema envia a gravação para o e-mail de cadastro do cliente. |

>Fluxo Alternativo

| **Passo** | **Ação** |
|:-----------:|:-----------|
| 4.1 | O agente registra o protocolo. |
| 4.2 | O sistema não valida o protocolo |
| 4.2 | O atendimento é finalizado. |

</details>

<details>
<summary>Atividades: [A2] Entrega 5 (Diagrama de Classe)</summary>

[Diagrama de Classe](https://drive.google.com/file/d/1s1heGnpjmFYNpS_8S6lP52mTcDkI6ZDR/view?usp=drive_link)

![Diagrama de Classe](https://i.ibb.co/HT8v0M0/A2-Entrega-5-diagrama-de-classe.png)

</details