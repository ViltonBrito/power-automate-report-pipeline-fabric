# ⚡ Pipeline Híbrido de RPA & Ingestão Contínua no Microsoft Fabric

> **Solução de automação corporativa (Power Automate Desktop + Cloud) desenvolvida para superar limitações de sistemas legados, eliminando a extração manual de mais de 100 relatórios diários e orquestrando a ingestão automatizada no Microsoft Fabric (OneLake / Lakehouse).**

---

## 🛑 O Contexto e as Dores do Negócio (O Desafio)

Em um cenário corporativo tradicional, a empresa mantinha sua base de dados centralizada em um ambiente legado **IBM**. Devido a rígidas políticas de segurança e restrições arquiteturais, **não havia disponibilidade de APIs ou conexões diretas** para consumo dos dados pelas equipes de análise.

### Os Principais Gargalos Operacionais:
* **Dependência Operacional Crítica:** Mais de **100 relatórios analíticos** precisavam ser extraídos diariamente de forma manual por analistas.
* **Consumo Excessivo de Horas:** Profissionais qualificados de dados gastavam grande parte da sua jornada apenas navegando no portal, aplicando parâmetros, disparando downloads e salvando arquivos.
* **Atraso na Tomada de Decisão:** Os dashboards estratégicos só eram atualizados no final do dia ou no dia seguinte, prejudicando a agilidade dos líderes e diretores.
* **Fragilidade do Processo Antigo (Legado):** O fluxo anterior dependia de relatórios disparados por e-mail para serem capturados e salvos em pastas do SharePoint — um modelo passível de atrasos de mensageria, caixas lotadas e pouca governança.

---

## 💡 A Solução Proposta & Evolução Arquitetural

Diante da descoberta de que os relatórios no ambiente IBM poderiam ser parametrizados via URLs fixas de execução direta, idealizei e liderei a criação de um **pipeline híbrido de RPA e Nuvem**:

1. **Adeus ao fluxo por E-mail:** A rotina antiga foi substituída por um fluxo ativo que executa as extrações diretamente na origem.
2. **Orquestração por Fila Centralizada:** Controle de execução através de listas no SharePoint, permitindo definir prioridades manuais, periodicidade (diária ou mensal) e auditoria de status em tempo real.
3. **Ingestão Direta no Lakehouse (Microsoft Fabric):** Em vez de reter os dados em pastas compartilhadas, os arquivos são higienizados e transmitidos via API diretamente para a camada de *input* do OneLake/Lakehouse do Microsoft Fabric.

## 📈 Resultados & Impacto no Negócio

A implementação deste pipeline transformou radicalmente a eficiência operacional da equipe de dados:

* **Eliminação da Sobrecarga Matinal:** A rotina de extração manual que antes consumia **toda a manhã dos analistas de Business Intelligence** passou a ser executada e concluída de forma autônoma **nos primeiros 30 minutos do expediente**.
* **Foco em Inteligência e Estratégia:** Os analistas de BI foram liberados de tarefas operacionais repetitivas, dedicando sua jornada integralmente à **análise exploratória, geração de insights e apoio à tomada de decisão**.
* **Atendimento sob Demanda Otimizado:** O esforço humano diário foi reduzido a quase zero, restringindo intervenções manuais exclusivamente a downloads pontuais de exceção.
* **Governança, Rastreabilidade e Transparência:** Garantia de ingestão pontual no **Microsoft Fabric** com validação prévia de integridade (prevenção de arquivos corrompidos ou vazios). Toda a equipe possui visibilidade em tempo real via **SharePoint List**, acompanhando se cada relatório foi processado com êxito, se houve falha de execução ou se a base veio vazia da origem.
* 
---

## 🏗️ Arquitetura e Fluxo da Solução (Mermaid Diagram)

```mermaid
graph TD
    %% --- PRÉ-REQUISITOS E INÍCIO ---
    Pre1[Pré-requisito: Pasta de Downloads Vazia] -.-> A
    Pre2[Pré-requisito: Sessão Ativa no Portal IBM] -.-> A
    A[Início do Fluxo Desktop PAD] --> B[Ler Fila no SharePoint - GetItems]
    B --> C1{Modo Prioridade Ativo?}
    
    C1 -- SIM --> C2{Loop: Procura item com EstaemUso = EXECUTAR}
    C1 -- NÃO --> C3{Loop: Para cada Relatório da Fila}
    
    C2 -- Encontrou Item Prioritário --> D
    C2 -- Fim da Lista --> Z([Fim do Processamento])
    
    C3 -- Fim da Fila --> Z
    C3 -- Próximo Item --> D{Validação 1: Está em Uso?}

    %% --- VALIDAÇÕES DE ESTADO E PRAZO ---
    D -- NÃO --> D2[Status: Não Está Em Uso]
    D2 --> U[Atualizar Item no SharePoint - PatchItem]
    
    D -- SIM ou EXECUTAR --> E{Validação 2: É Mensal e Fora da Janela?}
    E -- Fora do Prazo (Ignora) --> C3
    E -- No Prazo ou Diário --> F[Mapear Arquivos Locais na Pasta]

    %% --- DOWNLOAD E MONITORAMENTO (RPA) ---
    F --> G[Abrir Navegador Minimizado na URL Parametrizada]
    G --> H[Aguardar e Monitorar Download na Pasta Local]
    
    H --> I{Validação 3: Timeout > 12 Tentativas?}
    I -- Sim: Falha no Tempo --> I2[Status: Relatório Com Erro]
    I2 --> I3[Fechar Navegador - Erro]
    I3 --> U
    
    I -- Não: Concluído --> J{Validação 4: Arquivo Novo sem .crdownload?}
    J -- Ainda Baixando --> H
    J -- Download Concluído --> K[Fechar Navegador - Sucesso]

    %% --- HIGIENIZAÇÃO E PROCESSAMENTO LOCAL ---
    K --> L{Validação 5: Tipo de Salvamento = Substituição?}
    L -- SIM --> M[Renomear Arquivo Local com Título Padrão]
    M --> N
    L -- NÃO --> N{Validação 6: Tamanho do Arquivo <= 6KB?}
    
    N -- Arquivo Vazio / Erro de Origem --> N2[Status: Arquivo Vazio]
    N2 --> U
    
    N -- Arquivo Íntegro --> O[Sanitizar Nome: Remover Acentos e Caracteres Especiais]
    O --> P[Converter Arquivo para Payload Base64]
    P --> Q[Disparar Requisição HTTP POST para a Nuvem]

    %% --- INTEGRAÇÃO NUVEM E FABRIC ---
    Q -. "Payload JSON (Base64 + Metadados)" .-> Cloud1
    
    subgraph Nuvem ["Power Automate Cloud & Microsoft Fabric"]
        Cloud1([Gatilho HTTP: Recebe JSON]) --> Cloud2[Ação: Converter base64ToBinary]
        Cloud2 --> Cloud3[Ação HTTP: Método PUT no OneLake]
        Cloud3 --> CloudAuth{Autenticação: Conta de Serviço / Service Principal}
        CloudAuth -- Permissão de Membro / Escrita --> Cloud4[(Fabric OneLake / Lakehouse)]
    end
    
    Q --> R[Status: Concluído Com Êxito]
    R --> S[Limpeza: Excluir Arquivo Local Temporário]
    S --> U
    
    U --> C3

    %% --- ESTILOS VISUAIS ---
    style A fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:#fff
    style Z fill:#4CAF50,stroke:#388E3C,stroke-width:2px,color:#fff
    style U fill:#2196F3,stroke:#1976D2,stroke-width:2px,color:#fff
    style Cloud4 fill:#FF9800,stroke:#F57C00,stroke-width:2px,color:#fff
    style Nuvem fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style CloudAuth fill:#fff3e0,stroke:#e65100,stroke-width:2px
