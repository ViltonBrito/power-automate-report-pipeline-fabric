# ⚡ Pipeline Híbrido de RPA & Ingestão Contínua no Microsoft Fabric

> **Solução de automação corporativa (Power Automate Desktop + Cloud) desenvolvida para superar limitações de sistemas legados, eliminando a extração manual de mais de 100 relatórios diários e orquestrando a ingestão automatizada no Microsoft Fabric (OneLake / Lakehouse).**

**🛠️ Stack & Conceitos:** `Power Automate Desktop (PAD)` • `Power Automate Cloud` • `Microsoft Fabric (OneLake / Lakehouse)` • `SharePoint Lists` • `REST API (HTTP POST/PUT)` • `Base64` • `RPA & OCR` • `Microsoft Teams`

---

## 🛑 O Contexto e as Dores do Negócio (O Desafio)

Em um cenário corporativo tradicional, a empresa mantinha sua base de dados centralizada em um ambiente legado **IBM**. Devido a rígidas políticas de segurança e restrições arquiteturais, **não havia disponibilidade de APIs ou conexões diretas** para consumo dos dados pelas equipes de análise.

### Os Principais Gargalos Operacionais:
- **Dependência Operacional Crítica:** Mais de **100 relatórios analíticos** precisavam ser extraídos diariamente de forma manual por analistas.
- **Consumo Excessivo de Horas:** Profissionais qualificados de dados gastavam grande parte da sua jornada apenas navegando no portal, aplicando parâmetros, disparando downloads e salvando arquivos.
- **Atraso na Tomada de Decisão:** Os dashboards estratégicos só eram atualizados no final do dia ou no dia seguinte, prejudicando a agilidade dos líderes e diretores.
- **Fragilidade do Processo Antigo (Legado):** O fluxo anterior dependia de relatórios disparados por e-mail para serem capturados e salvos em pastas do SharePoint — um modelo passível de atrasos de mensageria, caixas lotadas e pouca governança.

---

## 💡 A Solução Proposta & Evolução Arquitetural

Diante da descoberta de que os relatórios no ambiente IBM poderiam ser parametrizados via URLs fixas de execução direta, idealizei e liderei a criação de um **pipeline híbrido de RPA e Nuvem**:

1. **Adeus ao fluxo por E-mail:** A rotina antiga foi substituída por um fluxo ativo que executa as extrações diretamente na origem.
2. **Orquestração por Fila Centralizada:** Controle de execução através de listas no SharePoint, permitindo definir prioridades manuais, periodicidade (diária ou mensal) e auditoria de status em tempo real.
3. **Ingestão Direta no Lakehouse (Microsoft Fabric):** Em vez de reter os dados em pastas compartilhadas, os arquivos são higienizados e transmitidos via API diretamente para a camada de *input* do OneLake/Lakehouse do Microsoft Fabric.

---

## 📈 Resultados & Impacto no Negócio

A implementação deste pipeline transformou radicalmente a eficiência operacional da equipe de dados:

- **Eliminação da Sobrecarga Matinal:** A rotina de extração manual que antes consumia **toda a manhã dos analistas de Business Intelligence** passou a ser executada e concluída de forma autônoma **nos primeiros 30 minutos do expediente**.
- **Foco em Inteligência e Estratégia:** Os analistas de BI foram liberados de tarefas operacionais repetitivas, dedicando sua jornada integralmente à **análise exploratória, geração de insights e apoio à tomada de decisão**.
- **Atendimento sob Demanda Otimizado:** O esforço humano diário foi reduzido a quase zero, restringindo intervenções manuais exclusivamente a downloads pontuais de exceção.
- **Governança, Rastreabilidade e Transparência:** Garantia de ingestão pontual no **Microsoft Fabric** com validação prévia de integridade (prevenção de arquivos corrompidos ou vazios). Toda a equipe possui visibilidade em tempo real via **SharePoint List**, acompanhando se cada relatório foi processado com êxito, se houve falha de execução ou se a base veio vazia da origem.

---

## 🏗️ Arquitetura e Fluxo da Solução

```mermaid
flowchart TD
    %% --- INÍCIO CENTRALIZADO ---
    Pre[Pré-requisitos: Pasta de Downloads Vazia + Sessão Ativa no Portal IBM] -.-> A
    A([Início do Fluxo Desktop - PAD]) --> B[Ler Fila no SharePoint - GetItems]
    B --> C{Modo Prioridade Ativo?}

    C -- SIM --> C2[Filtrar: EstaEmUso = EXECUTAR]
    C -- NÃO --> C3[Percorrer Fila Padrão]
    C2 --> D{Validação 1: Está em Uso?}
    C3 --> D

    %% --- VALIDAÇÕES DE ESTADO E PRAZO ---
    D -- NÃO --> D2[Status: Não Está Em Uso] --> U
    D -- SIM / EXECUTAR --> E{Validação 2: Mensal fora da janela?}
    E -- SIM: Ignora --> FimLoop([Próximo Item / Fim])
    E -- NÃO --> F[Mapear Arquivos + Abrir Navegador na URL]

    %% --- DOWNLOAD E MONITORAMENTO (RPA) ---
    F --> G1{OCR: Erro de Conexão?}
    G1 -- SIM --> G2[Alerta no Teams + Status Erro] --> U
    G1 -- NÃO --> H[Monitorar Download na Pasta Local]

    H --> I{Timeout > 12 tentativas ou .crdownload?}
    I -- Timeout --> I2[Fechar Navegador + Status Erro] --> U
    I -- Concluído --> K[Fechar Navegador - Sucesso]

    %% --- HIGIENIZAÇÃO ---
    K --> L{Substituição?}
    L -- SIM --> M[Renomear com Título Padrão] --> N
    L -- NÃO --> N{Tamanho <= 6KB?}

    N -- SIM: Vazio --> N2[Status: Arquivo Vazio + Limpar Pasta] --> U
    N -- NÃO: Íntegro --> O[Sanitizar Nome + Converter Base64 Nativo]
    O --> Q[HTTP POST para Nuvem]

    %% --- INTEGRAÇÃO NUVEM E FABRIC ---
    subgraph Nuvem ["Power Automate Cloud & Microsoft Fabric"]
        direction TB
        Cloud1([Gatilho HTTP]) --> Cloud2["base64ToBinary(decodeUriComponent(...))"]
        Cloud2 --> Cloud3[HTTP PUT no OneLake - Service Principal]
        Cloud3 --> Cloud4[(Fabric OneLake / Lakehouse)]
    end

    Q -. "Payload Base64 + Metadados" .-> Cloud1

    Q --> Q1{HTTP 200 OK?}
    Q1 -- SIM --> R[Status: Concluído + Excluir Arquivo Local] --> U
    Q1 -- NÃO --> Q2[Status: Erro no Envio Nuvem] --> U

    U[Atualizar Status no SharePoint - PatchItem] --> FimLoop

    %% --- ESTILOS VISUAIS ---
    style A fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:#fff
    style FimLoop fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:#fff
    style U fill:#2196F3,stroke:#1976D2,stroke-width:2px,color:#fff
    style Cloud4 fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:#fff
    style Nuvem fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
```

---

## 🔧 Desafios Técnicos & Decisões de Arquitetura

Durante o desenvolvimento e testes em produção, três desafios críticos de engenharia foram diagnosticados e resolvidos:

1. **Eliminação de falhas silenciosas na conversão Base64:** A versão inicial utilizava um script PowerShell customizado que ocasionalmente retornava payload vazio (`Content-Length: 0`) sem disparar erro. A substituição pela ação nativa do PAD (*Converter arquivo em Base64*) eliminou a falha e garantiu estabilidade na geração do conteúdo.
2. **Corrupção de arquivos `.xlsx` por URL-encoding no transporte HTTP:** Ao investigar arquivos que chegavam ilegíveis na nuvem, identificou-se que o transporte HTTP convertia caracteres especiais do Base64 (como `==` chegando como `%3d%3d`), inflando o tamanho da string. A causa raiz foi resolvida no Power Automate Cloud aplicando `base64ToBinary(decodeUriComponent(triggerBody()))` antes da gravação.
3. **Migração definitiva do SharePoint para o OneLake / Blob Storage:** Testes de estresse com relatórios volumosos (~20 MB) revelaram corrupção silenciosa na ação *Criar arquivo* do conector SharePoint, mesmo com o binário íntegro. Isso validou a decisão arquitetural de enviar os arquivos diretamente via API para o armazenamento em nuvem escalável do Microsoft Fabric.
