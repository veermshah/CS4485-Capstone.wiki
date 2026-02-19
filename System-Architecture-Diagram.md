```mermaid
flowchart LR
  %% Data sources
  PRE[Pre disaster imagery] --> STORE
  POST[Post disaster imagery] --> STORE
  LAB[FEMA labels and building polygons] --> DB

  %% Cloud storage and DB
  subgraph SUPA[Supabase Cloud Services]
    STORE[(Supabase Storage: raw imagery, crops, artifacts)]
    DB[(Supabase Postgres: buildings, predictions, runs, metrics)]
  end

  %% VLM pipeline
  subgraph PIPE[VLM Inference Pipeline]
    ALIGN[Geo alignment and pairing]
    CROP[Tiling and cropping]
    VLM[GPU VLM inference]
    POSTP[Post process: class, confidence, polygons]
  end

  STORE --> ALIGN --> CROP --> VLM --> POSTP
  POSTP --> DB
  CROP --> STORE

  %% Backend API
  API[FastAPI Backend API] --> DB
  API --> STORE

  %% Frontend and Chatbot
  DASH[Geospatial Dashboard] --> API
  CHAT[Chatbot Query Interface] --> API

  %% Users
  U1[Emergency analysts] --> DASH
  U2[Engineers] --> DASH

  %% CI CD
  subgraph CICD[GitHub CI CD]
    GH[GitHub Repo]
    ACT[GitHub Actions: lint, test, build, deploy]
  end
  GH --> ACT
  ACT --> API
  ACT --> DASH


```
