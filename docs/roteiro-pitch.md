# Roteiro do pitch — Calango Agro

**Duração planejada:** aproximadamente 8 minutos.  
**Formato:** gravação de tela com narração.  
**Preparação:** iniciar o Compose, configurar o Secret Block e registrar os deployments. Não mostrar a chave da API nem a senha do banco.

## 0:00–0:35 — Apresentação

**Tela:** título do README e repositório.

**Fala:**

“Olá, sou Heraldo Moraes. Este é o projeto Calango Agro, desenvolvido para a disciplina de Orquestração de Workflows. Ele acompanha risco climático em uma carteira rural e usa Prefect para automatizar coleta, validação, cálculo e auditoria.”

## 0:35–1:25 — Problema

**Tela:** contexto do README e cabeçalho da carteira.

**Fala:**

“A carteira de exemplo reúne 40 apólices em 20 municípios de Minas Gerais. Consultas repetidas e decisões manuais aumentam o tempo e o risco de inconsistência. O pipeline reúne chuva dos últimos 30 dias, previsão dos próximos sete dias e temperaturas de duas fontes. As regras calculam valores e alertas. Dados ausentes ou divergentes vão para revisão humana. O sistema não movimenta dinheiro nem altera contratos.”

## 1:25–2:25 — Arquitetura

**Tela:** diagrama no README.

**Fala:**

“O Docker Compose inicia PostgreSQL, servidor Prefect e worker. O PostgreSQL preserva o estado das execuções. Às seis da manhã, o deployment de coleta cria uma tarefa por município. O executor limita a concorrência a dez. Open-Meteo fornece chuva e previsão; OpenWeatherMap fornece a segunda temperatura. Os relatórios ficam em um volume Docker compartilhado.”

## 2:25–3:20 — Resiliência e qualidade

**Tela:** regras e decisões técnicas.

**Fala:**

“Cada consulta pode ser repetida três vezes, com espera progressiva. Diferença superior a três graus, chuva acumulada igual a zero ou falha da API exige revisão manual. Se mais de vinte por cento dos municípios falharem, a coleta termina em erro. O Prefect não inicia o cálculo de indenizações com uma coleta parcial.”

## 3:20–4:15 — Regras e auditoria

**Tela:** regras por apólice e lista de arquivos no volume.

**Fala:**

“Quando a chuva dos 30 dias fica abaixo do limite da apólice, o relatório calcula valor segurado vezes fator. Se a chuva fica próxima do limite e a previsão de sete dias é inferior a cinco milímetros, registra um alerta. Os demais casos ficam sem gatilho. Os JSON são gravados por data; cada arquivo tem um hash SHA-256. Antes de calcular, o segundo fluxo valida o hash da coleta.”

## 4:15–6:35 — Demonstração real

**Tela:** interface Prefect em `http://localhost:4200`.

**Ações na gravação:**

1. Mostrar o worker ativo e os dois deployments.
2. Iniciar manualmente `coleta-clima-diaria`.
3. Mostrar tarefas municipais em execução e o resultado da coleta.
4. Mostrar a automação iniciando `indenizacao-apos-coleta`.
5. Mostrar logs sem credenciais e os JSON com os hashes.

**Fala:**

“Vou iniciar uma coleta pelo deployment. O grafo mostra as tarefas por município. Com a coleta aprovada, a automação inicia o fluxo de indenização. Aqui estão o resultado e os arquivos de auditoria. A chave da API e a senha do banco não aparecem na gravação.”

## 6:35–7:30 — Decisões técnicas

**Tela:** tabela de ferramentas.

**Fala:**

“Escolhi Prefect por reunir agendamento, retries, interface de acompanhamento e automação por estado. Compose torna o ambiente reproduzível. JSON e SHA-256 permitem ler e verificar os resultados. Decimal evita arredondamento binário em valores monetários. A concorrência tem limite explícito e falhas de API não expõem a URL com credencial.”

## 7:30–8:00 — Fechamento

**Tela:** README e endereço do repositório.

**Fala:**

“O Calango Agro transforma uma rotina climática em um pipeline observável, resiliente e auditável. O repositório contém o código, a documentação e as instruções de execução. Obrigado.”

## Publicação

Após gravar a demonstração real, publique como vídeo não listado no YouTube ou configure o Google Drive para permitir visualização por link. Insira a URL publicada no README e confirme o acesso em uma janela sem login.
