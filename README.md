graph TD
    %% Estilos de Nodos
    classDef tvf fill:#f9f,stroke:#333,stroke-width:2px;
    classDef persistent fill:#ff9,stroke:#333,stroke-width:2px;
    classDef ephemeral fill:#ddf,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5;
    classDef process fill:#9f9,stroke:#333,stroke-width:2px;
    classDef control fill:#ddd,stroke:#333,stroke-width:2px;
    classDef question fill:#faa,stroke:#333,stroke-width:2px;

    %% --- ETAPA 1 ---
    subgraph "ETAPA 1: Generacion y Persistencia de Variables (Incremental)"
        
        Src[Fuentes fct]:::persistent --> |Ingestion de Datos| TVF_N;

        Prm1("Periodo Inicial / Final"):::control;
        
        subgraph TVFs_Variables ["TVFs Variables de Evaluacion"]
            direction TB
            TVF_1("TVF_Variables_1 (Fct_1)"):::tvf;
            TVF_N("..."):::tvf;
            TVF_n("TVF_Variables_N (Fct_N)"):::tvf;
        end
        Prm1 --> TVFs_Variables;

        subgraph Incr_N [Tabla Incremental N]
            direction TB
            Assert1_{"Assertion: Tabla Origen Actualizada?"}:::control;
            Assert2_{"Assertion: Periodo no procesado con exito?"}:::control;
            Proc_Incr_N(("Calculo Incremental ICS")):::process;
            TblIncr_N[("Tabla_Incremental_Vars_N<br/>(Periodo, ClienteKey, Flag, Variable)")]:::persistent;

            TVF_n --> Proc_Incr_N;
            Proc_Incr_N --> TblIncr_N;
            TblIncr_N -.->|Revisar Periodo| Assert2_;
            Assert1_ -.->|OK| Proc_Incr_N;
            Assert2_ -.->|OK| Proc_Incr_N;
        end

        TVF_1 -.- Incr_1["Estructura Similar"]:::ephemeral;

    end

    %% --- ETAPA 2 ---
    subgraph "ETAPA 2: Consolidacion, Regla de Negocio y Calculo (Vistas)"
        
        ClienAct["Base Clientes Activos<br/>(Periodo, ClienteKey, BancaKey)"]:::persistent;
        ?Banca["¿BancaKey Unica o Historica?"]:::question;
        ClienAct --> ?Banca;

        UnionProc(("Union Resultados")):::process;
        TblIncr_N --> UnionProc;

        TblConsol[("Tabla_Consolidada_Vars (Union)<br/>(Periodo, ClienteKey, Flag, Variable, BancaKeyHist?)")]:::persistent;
        UnionProc --> TblConsol;

        ParamSet[("Parametria ICS (Ultima Version)<br/>(BancaKey, Flag, Reglas, ...)")]:::persistent;

        CalcJoin(("Join Parametria")):::process;
        ?Banca -->|Decision Diseno| CalcJoin;
        
        TblConsol --> CalcJoin;
        ParamSet --> CalcJoin;

        JoinNote{{"Si BancaKey es Ultima -> Join con Clientes Activos (1)<br/>Si BancaKey es Historica -> Join con Tabla Consolidada (2)"}}:::ephemeral;
        ?Banca -.-> JoinNote;
        ClienAct -->|Opcion Ultima Banca| CalcJoin;

        CalcFlags(("Calculo Flags Cross-Sell")):::process;
        CalcJoin --> CalcFlags;
        
        InfoCompl(("Combinacion Info Complementaria")):::process;
        CalcFlags --> InfoCompl;
        ClienAct --> InfoCompl;

        Output[("Resultados ICS (Vista / No Persistente)<br/>(Calculo de Flags y Atributos)")]:::ephemeral;
        InfoCompl --> Output;

    end
