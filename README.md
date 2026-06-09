# Diagramas
graph LR
    %% Configuración de Estilos y Colores Estratégicos
    classDef fuente fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef notebook fill:#2b579a,stroke:#1e3f73,stroke-width:2px,color:#fff;
    classDef capa fill:#f5f5f5,stroke:#ccc,stroke-width:1px,stroke-dasharray: 5 5;
    classDef golden fill:#ffc107,stroke:#b58900,stroke-width:3px,color:#000,font-weight:bold;
    classDef storage fill:#e1f5fe,stroke:#0288d1,stroke-width:1px;

    %% 1. CAPA FUENTES ORIGEN
    subgraph Fuentes ["Sistemas Origen (Inputs)"]
        F1[(CRM Clientes)]:::fuente
        F2[(ERP / Transaccional)]:::fuente
    end

    %% 2. ARQUITECTURA MEDALLION EN DATABRICKS
    subgraph Databricks ["Plataforma Azure Databricks (MVP Golden Record)"]
        
        subgraph CapaBronze ["1. Capa Bronze (Ingesta)"]
            N1["💻 Notebook 1:<br>Ingesta y Estandarización"]:::notebook
            T_Bronze[("Tablas Delta<br>(Datos Crudos)")]:::storage
            N1 --> T_Bronze
        end

        subgraph CapaSilver ["2. Capa Silver (Calidad)"]
            N2["💻 Notebook 2:<br>Calidad, Tipificación<br>y Perfilado"]:::notebook
            T_Silver[("Tablas Delta<br>(Datos Limpios)")]:::storage
            T_Bronze --> N2 --> T_Silver
        end

        subgraph CapaGold ["3. Capa Gold (El Motor de Matching)"]
            N3["💻 Notebook 3:<br>Blocking<br>(Segmentación Eficiente)"]:::notebook
            N4["💻 Notebook 4:<br>Motor de Reglas<br>(Score de Similitud)"]:::notebook
            N5["💻 Notebook 5:<br>Sobrevivencia<br>(Survivorship)"]:::notebook
            
            T_Silver --> N3 --> N4 --> N5
        end
    end

    %% 3. CAPA DESTINO / VALOR DE NEGOCIO
    subgraph Destino ["Resultado Final"]
        GR(("🏆 GOLDEN RECORD<br>(Base Perfilada Única)")):::golden
    end

    %% Conexiones principales entre capas grandes
    F1 --> N1
    F2 --> N1
    N5 --> GR

    %% Asignación de estilos a las cajas contenedoras
    style Databricks fill:#fff,stroke:#ff6f00,stroke-width:2px;
    style CapaBronze fill:#fafafa,stroke:#b0bec5;
    style CapaSilver fill:#fafafa,stroke:#90caf9;
    style CapaGold fill:#fff8e1,stroke:#ffe082;
    style Fuentes fill:#fff,stroke:#9e9e9e;
    style Destino fill:#fff,stroke:#ffb300;
