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
8. [Evidências e Capturas de Tela](#-evidências-e-capturas-de-tela)
9. [Autora](#-autora)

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
