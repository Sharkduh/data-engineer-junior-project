# Data Engineer Junior Project — Airflow, MinIO e Docker

Projeto de portfólio em engenharia de dados que demonstra um pipeline local com Apache Airflow, MinIO compatível com S3, PostgreSQL e Docker. Os dados de produtos são simulados e percorrem buckets de landing, processing e curated.

> **Ambiente local de estudo:** o projeto usa credenciais e caminhos de desenvolvimento definidos nos arquivos de configuração. Antes de reutilizar a stack fora de um ambiente local, revise segredos, volumes, permissões e o acesso ao socket do Docker.

## Problema

Pipelines de dados precisam separar ingestão, transformação e refinamento, mantendo dependências claras entre etapas e armazenamento organizado por zona. Este projeto exercita esse desenho em uma stack reproduzível com containers.

## Solução

A DAG `dags/ingestion_dag.py` encadeia três tarefas executadas com `DockerOperator`:

1. **Landing:** `scripts/extract_data.py` gera produtos simulados em JSON e envia `raw_products.json` para o bucket `landing` do MinIO.
2. **Processing:** `scripts/transformation.py` lê o JSON, converte tipos, trata valores nulos de preço e grava Parquet no bucket `processing`.
3. **Curated:** `scripts/refine_data.py` lê o Parquet, seleciona e trata colunas e grava o arquivo refinado no bucket `curated`.

Scripts auxiliares apoiam setup do MinIO, validação do data mart e substituição do arquivo de entrada para novos testes.

## Tecnologias

- Python
- Apache Airflow 2.7.2
- MinIO, com API compatível com S3
- PostgreSQL, como banco de metadados do Airflow na stack local
- Docker e Docker Compose
- Pandas e Parquet
- Shell script para rotina de teste

## Estrutura do repositório

```text
data-engineer-junior-project/
├── dags/
│   └── ingestion_dag.py       # DAG e ordem das tarefas
├── scripts/
│   ├── extract_data.py        # produtos simulados → bucket landing
│   ├── transformation.py      # JSON → Parquet no bucket processing
│   ├── refine_data.py         # refinamento → bucket curated
│   ├── setup_minio.py         # apoio à configuração do MinIO
│   ├── check_datamart.py      # validação dos dados refinados
│   └── upload_override.py     # substituição do arquivo de entrada
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── run_test.sh
```

## Como executar

Pré-requisitos: Docker e Docker Compose.

```bash
git clone https://github.com/Sharkduh/data-engineer-junior-project.git
cd data-engineer-junior-project
docker compose up -d --build
```

Interfaces locais configuradas na stack:

- Airflow: `http://localhost:8080`
- Console do MinIO: `http://localhost:9001`
- API do MinIO: `http://localhost:9000`

Depois que os serviços estiverem saudáveis, ative e execute a DAG de ingestão na interface do Airflow.

### Ajustes antes da primeira execução

O repositório foi desenvolvido em ambiente Linux e contém configurações locais que podem precisar de adaptação:

- revise os volumes de `scripts` no `docker-compose.yml` e na DAG para apontarem para o caminho do projeto na sua máquina;
- revise o GID do grupo Docker no `Dockerfile`;
- troque chaves e senhas de desenvolvimento antes de qualquer uso compartilhado;
- confirme se o uso de `/var/run/docker.sock` é aceitável no seu ambiente.

O `run_test.sh` é uma rotina auxiliar de teste e também pode exigir ajuste de caminho absoluto e nome de container.

## Aprendizados

- Orquestração de dependências entre tarefas com Apache Airflow.
- Organização de um data lake local em buckets por etapa.
- Conversão de JSON para Parquet e tratamento de tipos/nulos com Pandas.
- Containerização de Airflow, PostgreSQL e MinIO com Docker Compose.
- Uso de variáveis de ambiente para conectar scripts ao armazenamento de objetos.

## Autor

Eduardo dos Santos Miranda — [LinkedIn](https://www.linkedin.com/in/eduardodossantosmiranda/) · [GitHub](https://github.com/Sharkduh)
