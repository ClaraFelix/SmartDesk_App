# 🎫 SmartDesk — Sistema Inteligente de Gestão de Chamados (OutSystems ODC)

![Platform](https://img.shields.io/badge/Platform-OutSystems%20ODC-red?style=for-the-badge&logo=outsystems)
![Architecture](https://img.shields.io/badge/Architecture-Canvas%20%2F%20Microservices-blue?style=for-the-badge)
![AI & Automation](https://img.shields.io/badge/Automation-Service%20Action%20IA-purple?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

O **SmartDesk** é uma aplicação web corporativa desenvolvida em **OutSystems Developer Cloud (ODC)** para centralizar a abertura, triagem e monitoramento de chamados de suporte interno. O sistema substitui controles manuais e planilhas descentralizadas por um fluxo digital estruturado, integrando persistência em banco de dados relacional, dashboard analítico em tempo real e um serviço desacoplado de classificação automática de prioridade.

---

## 📋 Índice

1. [Problema e Solução](#-problema-e-solução)
2. [Arquitetura da Aplicação (Arquitetura Canvas no ODC)](#-arquitetura-da-aplicação-arquitetura-canvas-no-odc)
3. [Modelagem de Dados](#-modelagem-de-dados)
4. [Motor de IA / Automação](#-motor-de-ia--automação)
5. [Funcionalidades Principais](#-funcionalidades-principais)
6. [Tecnologias e Componentes Utilizados](#-tecnologias-e-componentes-utilizados)
7. [Como Testar a Aplicação](#-como-testar-a-aplicação)
8. [Autora](#-autora)

---

## 🎯 Problema e Solução

* **O Problema:** Em ambientes operacionais, o atendimento de incidentes e solicitações internas via e-mail, mensagens informais ou planilhas gera perda de histórico, demora na identificação de problemas críticos, subjetividade humana na definição de prioridades e falta de visibilidade gerencial sobre o volume de demandas.
* **A Solução:** Uma plataforma centralizada onde colaboradores registram solicitações através de um formulário validado, acionam um serviço de triagem inteligente para classificar automaticamente a criticidade da demanda (`ALTA`, `MÉDIA` ou `BAIXA`) e permitem que gestores acompanhem os indicadores operacionais em tempo real.

---

## 🏗️ Arquitetura da Aplicação (Arquitetura Canvas no ODC)

A solução foi projetada seguindo os princípios da **Arquitetura Canvas** (baixo acoplamento, alta coesão, encapsulamento e separação de responsabilidades) adaptados ao modelo distribuído nativo do **OutSystems Developer Cloud (ODC)**:

```text
+-------------------------------------------------------------------+
|                   SmartDesk_App (Web App Principal)               |
|                                                                   |
|  +-----------------------------+   +---------------------------+  |
|  |       Camada Interface      |   |   Camada Foundation/Data  |  |
|  | - Chamadoes (Dashboard)     |   | - Entity: Chamado         |  |
|  | - ChamadoDetail (Form)      |   | - Wrapper Action:         |  |
|  | - OutSystems Charts (Pie)   |   |   ChamadoCreateOrUpdate   |  |
|  +--------------+--------------+   +-------------+-------------+  |
|                 |                                ^                |
|                 | Consome via                    | Encapsula      |
|                 | Manage Dependencies            | escrita        |
+-----------------|--------------------------------|----------------+
                  |                                |
                  v (Chamada de Service Action)    |
+-------------------------------------------------------------------+
|               SmartDesk_Core (Web App de Serviço)                 |
|                                                                   |
|  +-------------------------------------------------------------+  |
|  |                    Camada Core / Regras IA                  |  |
|  | - Service Action Pública: ClassificarPrioridadeIA           |  |
|  | - Input: Descricao (Text)  --->  Output: Prioridade (Text)  |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+

Decisões Arquiteturais:
Desacoplamento em Dois Web Apps (SmartDesk_App e SmartDesk_Core): No ODC, Libraries são restritas a componentes visuais reutilizáveis e entidades estáticas. Para garantir o isolamento real entre a interface e o motor de inteligência, a lógica de classificação foi isolada em um aplicativo independente (SmartDesk_Core) e exposta como uma Service Action (ClassificarPrioridadeIA), consumida pelo SmartDesk_App via Manage Dependencies.

Encapsulamento da Persistência: Nenhuma tela realiza escrita direta na tabela Chamado. Toda operação de inserção ou atualização passa pela Server Action encapsulada ChamadoCreateOrUpdate, assegurando integridade dos dados.

🗄️ Modelagem de DadosA persistência transacional é sustentada pela entidade Chamado no banco de dados relacional do ODC:AtributoTipo de DadoTamanho / RestriçãoDescrição TécnicaIdIdentifierAutoincremento (PK)Identificador único do registro no banco de dados.TituloText50 caracteresTítulo resumido do chamado ou incidente reportado.DescricaoText1000 caracteresRelato detalhado do problema; utilizado como entrada para o serviço de IA e filtros de busca.DataAberturaDate TimeUTCData e hora exata do registro da solicitação.StatusText50 caracteresEstado do fluxo de atendimento (Ativo, Em andamento, Concluído).PrioridadeIAText50 caracteresGrau de criticidade (ALTA, MÉDIA, BAIXA) calculado pelo serviço SmartDesk_Core.


Motor de IA / Automação
A triagem automatizada foi implementada na Service Action ClassificarPrioridadeIA (hospedada no SmartDesk_Core) e acionada sob demanda no formulário de cadastro (ChamadoDetail) através do botão "Sugerir Prioridade com IA":

Processamento Léxico: A ação recebe o texto livre da Descricao, normaliza os caracteres (ToLower) e executa análise heurística de palavras-chave e indicadores de impacto operacional:

🔴 ALTA: Detecta termos críticos de indisponibilidade ou emergência (ex.: "urgente", "parou", "erro").

🟡 MÉDIA: Detecta termos de degradação parcial ou dúvidas operacionais (ex.: "lento", "dúvida").

🟢 BAIXA: Classificação padrão para solicitações rotineiras sem impacto crítico imediato.

Human-in-the-Loop: O resultado preenche automaticamente o campo PrioridadeIA na tela antes da gravação no banco, permitindo que o usuário visualize e valide a sugestão antes de salvar.

Funcionalidades Principais
Dashboard Gerencial (Chamadoes):

Listagem tabular paginada e ordenável (TableSort) dos chamados registrados.

Gráfico de Pizza Dinâmico (OutSystems Charts): Exibição visual da distribuição de chamados por Status, sincronizado em tempo real com a fonte de dados GetChamadoes.List.

Busca Dinâmica em Tempo Real: Filtro parametrizado via Aggregate (SearchKeyword) que pesquisa correspondências parciais simultaneamente nos campos Titulo e Descricao.

Cadastro e Triagem (ChamadoDetail):

Formulário reativo com validação nativa de tipos e campos obrigatórios (Form.Valid?).

Integração assíncrona com o microsserviço SmartDesk_Core para sugestão de prioridade.

Persistência segura com redirecionamento automático para o Dashboard após conclusão.

Controle de Acesso:

Restrição de acesso às telas e fluxos apenas para usuários autenticados (Authenticated users) via ODC Portal.

ecnologias e Componentes Utilizados
Plataforma: OutSystems Developer Cloud (ODC Studio & ODC Portal)

Arquitetura: Reactive Web App + Service Actions (Microsserviços Internos)

Interface & UX: OutSystems UI (Layouts responsivos, Forms, Tables, Inputs e Feedback Messages)

Visualização de Dados: OutSystems Charts (Charts\PieChart)

Banco de Dados: OutSystems Cloud Database (Entities & Aggregates otimizados)

🧪 Como Testar a Aplicação
Pré-requisitos
Acesso ao link da aplicação publicada no ambiente ODC e uma conta de usuário autenticada (Authenticated user).

Roteiro de Teste Passo a Passo
Acessar o Dashboard: Abra o link da aplicação (SmartDesk_App) e realize o login. Você visualizará a tela principal (Chamadoes) com a tabela de registros e o gráfico de pizza.

Iniciar Novo Chamado: Clique no botão Add Chamado + no canto superior direito para abrir o formulário (ChamadoDetail).

Testar a Triagem por IA (Cenário Crítico):

Título: Falha no Servidor Principal

Descrição: O sistema parou completamente e está apresentando erro urgente na produção.

Data Abertura: Selecione a data e hora atual.

Status: Em andamento

Clique no botão Sugerir Prioridade com IA. Observe o campo de prioridade ser preenchido automaticamente com ALTA.

Salvar no Banco de Dados: Clique no botão Save. Você será redirecionado para a lista principal.

Validar Persistência e Indicadores:

Verifique se o novo chamado aparece na tabela com a prioridade ALTA.

Observe a atualização automática das fatias do Gráfico de Pizza.

Digite "servidor" na barra de pesquisa (Search) e confirme a filtragem instantânea dos dados.

Autora
Desenvolvido por Clara Patrícia Félix como projeto prático da disciplina de Desenvolvimento de Aplicações Web Low-Code (UniFECAF).
