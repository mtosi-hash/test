```mermaid
graph TD
    %% Estilos de Nodos
    classDef tvf fill:#f9f,stroke:#333,stroke-width:2px;
    classDef persistent fill:#ff9,stroke:#333,stroke-width:2px;
    classDef ephemeral fill:#ddf,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5;
    classDef process fill:#9f9,stroke:#333,stroke-width:2px;
    classDef control fill:#ddd,stroke:#333,stroke-width:2px;
    classDef question fill:#faa,stroke:#333,stroke-width:2px;

    %% --- ETAPA 1 ---
    subgraph "ETAPA 1: Generación y Persistencia de Variables (Incremental)"
        
        %% Fuentes de Datos (implícitas en las TVFs)
        Src[Fuentes fct]:::persistent --> |Ingestión de Datos| TVF_N;

        %% 1. Generación de Variables (TVFs)
        Prm1(Periodo Inicial / Final):::control;
        
        subgraph TVFs_Variables ["TVFs Variables de Evaluación"]
            direction TB
            TVF_1("TVF_Variables_1 (Fct_1)"):::tvf;
            TVF_N("..."):::tvf;
            TVF_n("TVF_Variables_N (Fct_N)"):::tvf;
        end
        Prm1 --> TVFs_Variables;

        %% 2. Tablas Incrementales con Assertions
        subgraph Incr_N [Tabla Incremental N]
            direction TB
            Assert1_{Assertion: Tabla Origen Actualizada?}:::control;
            Assert2_{Assertion: Periodo no procesado con éxito?}:::control;
            Proc_Incr_N((Cálculo Incremental ICS)):::process;
            TblIncr_N[("Tabla_Incremental_Vars_N\n(Período, ClienteKey, Flag, Variable)")]:::persistent;

            TVF_n --> Proc_Incr_N;
            Proc_Incr_N --> TblIncr_N;
            TblIncr_N -.->|Revisar Periodo| Assert2_;
            Assert1_ -.->|OK| Proc_Incr_N;
            Assert2_ -.->|OK| Proc_Incr_N;
        end

        TVF_1 -.- Incr_1[Estructura Similar]:::ephemeral;

    end

    %% --- ETAPA 2 ---
    subgraph "ETAPA 2: Consolidación, Regla de Negocio y Cálculo (Vistas)"
        
        %% 1. Base de Clientes Activos
        ClienAct["Base Clientes Activos\n(Periodo, ClienteKey, BancaKey)"]:::persistent;
        ?Banca[¿BancaKey Única o Histórica?]:::question;
        ClienAct --> ?Banca;

        %% 2. Unión de Resultados
        UnionProc((Unión Resultados)):::process;
        TblIncr_N --> UnionProc;

        TblConsol[("Tabla_Consolidada_Vars (Union)\n(Periodo, ClienteKey, Flag, Variable, BancaKeyHist?)")]:::persistent;
        UnionProc --> TblConsol;

        %% 3. Parametría
        ParamSet[("Parametría ICS (Última Versión)\n(BancaKey, Flag, Reglas, ...)") ]:::persistent;

        %% Cálculos (Vistas)
        CalcJoin((Join Parametría)):::process;
        ?Banca -->|Decisión Diseño| CalcJoin;
        
        TblConsol --> CalcJoin;
        ParamSet --> CalcJoin;

        % Notas sobre el Join y la decisión de BancaKey
        JoinNote{{Si BancaKey es Última -> Join con Clientes Activos (1)\nSi BancaKey es Histórica -> Join con Tabla Consolidada (2)}}:::ephemeral;
        ?Banca -.-> JoinNote;
        ClienAct -->|Opción Última Banca| CalcJoin;

        CalcFlags((Cálculo Flags Cross-Sell)):::process;
        CalcJoin --> CalcFlags;
        
        InfoCompl((Combinación Info Complementaria)):::process;
        CalcFlags --> InfoCompl;
        ClienAct --> InfoCompl;

        Output[("Resultados ICS (Vista / No Persistente)\n(Cálculo de Flags y Atributos)") ]:::ephemeral;
        InfoCompl --> Output;

    end
```
