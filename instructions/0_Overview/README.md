# E2E (End to End) Workflow: Overview 

> **Conceptual workflow:** This repository does not contain the Function code,
> blob trigger, extraction logic, summarization model, or output writer shown
> below. Build and validate those components separately; the diagram is not a
> description of an implemented end-to-end solution.

<details markdown="1">
<summary><b>List of references</b> (Click to expand)</summary>

- [Azure Vision Image Analysis migration options](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options) (Image Analysis retires September 25, 2028; evaluate Document Intelligence for OCR)
- [Quickstart: Azure Blob Storage client library for Python](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-python?tabs=managed-identity%2Croles-azure-portal%2Csign-in-azure-cli&pivots=blob-storage-quickstart-scratch)
- [Create a function in Azure that's triggered by Blob storage](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function)
- [Quickstart: Azure Key Vault secret client library for Python](https://learn.microsoft.com/en-us/azure/key-vault/secrets/quick-create-python?tabs=azure-cli)
- [Azure Monitor OpenTelemetry for Python](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?tabs=python)
- [Create a Log Analytics workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/quick-create-workspace?tabs=azure-portal)
- [Quickstart: Use the Azure portal to create a virtual network](https://learn.microsoft.com/en-us/azure/virtual-network/quick-create-portal)

</details>

<details markdown="1">
<summary><b>List of Contents</b> (Click to expand)</summary>

- [Workflow](#workflow)
- [Architecture: Components and Interactions](#architecture-components-and-interactions)

</details>

## Workflow

```mermaid
graph TD
    A[Upload File to Blob Storage] -->|Trigger| B[Azure Function]
    B --> C[Read KeyTable from BlobStg]
    B --> D[Read InputFile from BlobStg]
    C --> E[Process Data]
    D --> E[Process Data]
    E --> F[Generate Summary]
    F --> G[Save Summary to Container]
    G --> H[Summary Available for Dwnld]

    subgraph Azure Resources
        A
        B
        C
        D
        G
    end

    subgraph Processing Steps
        E
        F
        H
    end
```


1. **Upload File to Blob Storage**: Users upload files to the input container in Azure Blob Storage.
2. **Azure Function**: The Azure Function is triggered by the file upload.
3. **Read Key Table from Blob Storage**: The function reads the key table from the input container.
4. **Read Input File from Blob Storage**: The function reads the uploaded input file from the input container.
5. **Process Data**: The function processes the data by searching for key values and extracting relevant information.
6. **Generate Summary**: The function generates a summary based on the processed data.
7. **Save Summary to Output Container**: The function saves the summary to the output container in Azure Blob Storage.
8. **Summary Available for Download**: The summary is available for download from the output container.

## Architecture: Components and Interactions 

<div align="center">
  <img src="https://github.com/user-attachments/assets/beaa73fb-e677-48d9-a3d9-a4367c3d7974" alt="Centered Image" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px; width: 700px;"/>
</div>
