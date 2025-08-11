## Visão Geral

Todos os serviços envolvidos no fluxo **Pix Crédito** devem expor métricas que permitam avaliar, em tempo real, a performance e a saúde da aplicação.  

As métricas devem contemplar, no mínimo:

- **Tempo de execução** da operação (latência por endpoint ou função crítica);
- **Taxa de sucesso e erro** das execuções;
- **Descrição detalhada do erro** nos casos de falha.

### Boas práticas de descrição de erros
- Em **exceções técnicas** não tratadas, como `NullPointerException`, a métrica deve registrar o nome da exceção para facilitar a análise de causa.
- Em **erros de negócio tratados**, a métrica deve registrar a mensagem da regra violada, por exemplo:
  - `"Cliente sem saldo para a operação"`
  - `"Limite de crédito indisponível"`

> **Nota:** O objetivo é permitir a identificação rápida de problemas, facilitando a correlação entre logs, traces e métricas para ações corretivas.

### Integração com Observabilidade
- Todas as métricas devem ser compatíveis com a pilha de observabilidade adotada (ex.: Prometheus + Grafana).
- Nomear métricas de forma padronizada (`pix_credito_execucao_tempo_ms`,`pix_credito_execucao`).
- Garantir que métricas críticas possuam **labels** que permitam filtragem por:
  - Serviço
  - Tipo de operação
  - Código ou descrição do erro

