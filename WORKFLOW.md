# Workflow

How the data moves from the raw CSVs through the KNIME workflows to the Power BI dashboard and the report.

```mermaid
flowchart TD
    raw[("Raw CSVs<br/>Person A only")] --> ex["01_extract<br/>Person A"]
    ex --> sample[("Sample CSV<br/>OneDrive")]
    sample --> mice["02_mice<br/>Person A"]
    sample --> clean["03_clean<br/>Person A"]
    mice --> imp[("imputed_mi.csv<br/>OneDrive")]
    clean --> cleaned[("clean_orders.csv<br/>clean_items.csv<br/>OneDrive")]
    cleaned --> seg["04_Segmentation<br/>Person B"]
    cleaned --> churn["05_churn<br/>Person C"]
    cleaned --> chan["06_channel<br/>Person C"]
    imp -. optional .-> seg
    imp -. optional .-> churn
    imp -. optional .-> chan
    seg --> fin[("final_*.csv<br/>OneDrive")]
    churn --> fin
    chan --> fin
    fin --> pbi["Power BI dashboard<br/>Person D"]
    fin --> rep["Report<br/>Person E"]

    classDef data fill:#E6E6FA,stroke:#333,stroke-width:2px,color:darkblue
    classDef knime fill:#FFD700,stroke:#333,stroke-width:2px,color:black
    classDef out fill:#90EE90,stroke:#333,stroke-width:2px,color:darkgreen
    class raw,sample,imp,cleaned,fin data
    class ex,mice,clean,seg,churn,chan knime
    class pbi,rep out
```

[Back to the README](README.md)
