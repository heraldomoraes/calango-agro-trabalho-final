# Calango Agro — projeto final de orquestração

**Aluno:** Heraldo Moraes  
**Orquestrador:** Prefect 3.7.6  
**Escopo:** coleta climática e cálculo acadêmico de indenizações rurais para uma carteira de exemplo em Minas Gerais.

## Problema e contexto

A Calango Agro precisa acompanhar risco de estiagem em uma carteira rural. O projeto reúne chuva acumulada dos últimos 30 dias, previsão dos próximos sete dias e temperatura atual de duas fontes. Em seguida, aplica regras por apólice, calcula valores, gera alertas e encaminha dados inconsistentes para conferência manual.

A carteira de exemplo contém 40 apólices em 20 municípios. O pipeline produz relatórios de cálculo; não envia dinheiro nem altera contratos. Falhas e divergências bloqueiam a indenização automática.

## Arquitetura

```mermaid
flowchart TD
    A[Agendamento diário às 06:00] --> B[Fluxo de coleta no Prefect]
    B --> C[Open-Meteo: chuva e previsão]
    B --> D[OpenWeatherMap: temperatura atual]
    C --> E[Relatório climático e SHA-256]
    D --> E
    E -->|Coleta aprovada| F[Automação do Prefect]
    F --> G[Fluxo de cálculo por apólice]
    G --> H[Relatório de indenizações e alertas]
    P[(PostgreSQL: estado do Prefect)] --- B
    V[(Volume Docker compartilhado)] --- E
    V --- H
```

O Docker Compose inicia PostgreSQL 16, servidor Prefect, inicializador do grupo de trabalho e worker. O banco guarda deployments, execuções e estados. O worker monta o volume `calango-audit`, que conserva os relatórios após a recriação dos contêineres.

`coleta-clima-diaria` roda às 06:00 no fuso `America/Sao_Paulo`. O Prefect cria uma tarefa por município, com até 10 consultas concorrentes via `ThreadPoolTaskRunner`. Uma automação inicia `indenizacao-apos-coleta` após o estado `Completed` da coleta. O segundo deployment não possui agendamento próprio.

## Ferramentas e justificativas

| Ferramenta | Aplicação | Justificativa |
|---|---|---|
| Prefect 3.7.6 | Tarefas, fluxos, agendamento, retries, automação e interface | Centraliza execução e observabilidade e permite ligar os fluxos por estado. |
| Python 3.12 | Consulta, validação, cálculo e auditoria | Mantém a lógica modular e legível. |
| Docker Compose | Servidor, banco e worker | Reproduz o ambiente com um comando. |
| PostgreSQL 16 | Estado do Prefect | Preserva o histórico de execuções e deployments. |
| Open-Meteo | Chuva diária e previsão | Fornece as janelas climáticas usadas pelas regras. |
| OpenWeatherMap | Segunda temperatura atual | Permite detectar divergência; a chave fica em Secret Block. |
| JSON e SHA-256 | Relatórios e integridade | Facilita leitura dos resultados e detecta alterações. |
| `Decimal` | Valores em reais | Evita erro de arredondamento binário. |

## Regras e decisões técnicas

1. A carteira é carregada e os municípios são deduplicados por coordenadas.
2. Cada tarefa tenta até três vezes, com esperas de 5, 15 e 30 segundos.
3. Divergência de temperatura acima de 3 °C, chuva de 30 dias igual a zero ou falha de consulta leva a conferência manual.
4. Acima de 20% de municípios com falha, a coleta termina em erro e não publica o marcador de sucesso. Assim, a automação não inicia cálculos com dados parciais.
5. Chuva abaixo do limite da apólice gera o valor calculado `valor segurado × fator`. Chuva entre o limite e 120% dele, combinada com previsão inferior a 5 mm, gera alerta. Os demais casos ficam sem gatilho.
6. Relatórios são gravados em JSON por data. A escrita é atômica e cada arquivo recebe SHA-256. O fluxo de indenização verifica o hash da coleta antes do cálculo.
7. Os caminhos por data são sobrescritos numa nova execução do mesmo dia, evitando duplicação por anexação. O marcador `latest_success.json` é invalidado enquanto a coleta está em andamento e só volta a apontar para uma coleta aprovada.
8. A chave OpenWeatherMap nunca é armazenada no repositório, em `.env`, em logs ou em capturas. O comando de configuração pede a chave interativamente.
9. O sistema só calcula e registra resultados. Não efetua pagamentos.

## Executar do zero

### Pré-requisitos

- Docker Desktop instalado e com o mecanismo Docker em execução.
- Acesso à internet.
- Chave válida da OpenWeatherMap para a consulta de clima atual.

### Passos

1. Clone o repositório e abra um terminal na pasta do projeto.
2. Copie `.env.example` para `.env` e defina `POSTGRES_PASSWORD`.
3. Construa e inicie o ambiente:

   ```powershell
   docker compose up -d --build
   ```

4. Cadastre a chave da API. O valor é solicitado sem ser exibido:

   ```powershell
   docker compose run --rm prefect-worker python scripts/configure_secret.py
   ```

5. Registre os deployments e a automação:

   ```powershell
   docker compose run --rm prefect-worker python deploy.py
   ```

6. Acesse `http://localhost:4200`. Confira o grupo `calango-pool`, o worker ativo, os deployments `coleta-clima-diaria` e `indenizacao-apos-coleta`, e a automação de conclusão.
7. Para uma coleta imediata, acesse **Deployments → coleta-clima-diaria → Run**. A coleta também roda diariamente às 06:00.
8. Consulte serviços e logs com `docker compose ps` e `docker compose logs -f prefect-worker`.
9. Encerre sem remover os dados com `docker compose down`.

O volume `calango-audit` contém `/data/AAAA-MM-DD/coleta.json`, `coleta.json.sha256`, `indenizacoes.json`, `indenizacoes.json.sha256` e `latest_success.json`.

## Pitch em vídeo

O vídeo exigido deve durar de 5 a 10 minutos e mostrar uma execução real na interface do Prefect. Deve explicar problema, arquitetura, demonstração e decisões técnicas. O roteiro temporizado está em [`docs/roteiro-pitch.md`](docs/roteiro-pitch.md).

Publique o vídeo como não listado no YouTube ou com permissão de visualização por link no Google Drive. Após gravar, substitua este texto pela URL final e teste o acesso sem login. Não use gravação simulada como prova de execução.

**Link do vídeo:** pendente de gravação e publicação.

## Referências técnicas

- [Prefect: executores de tarefas](https://docs.prefect.io/v3/concepts/task-runners)
- [Prefect: gatilhos de implantação](https://docs.prefect.io/v3/how-to-guides/automations/creating-deployment-triggers)
- [Open-Meteo: API de previsão](https://open-meteo.com/en/docs)
- [OpenWeatherMap: API de clima atual](https://openweathermap.org/api/current)
