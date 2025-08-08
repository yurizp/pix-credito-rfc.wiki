# Pix Crédito

## O que é?

O **Pix Crédito** é uma modalidade de pagamento instantâneo que permite ao cliente utilizar um **limite de crédito pré-aprovado** para realizar transferências via Pix, substituindo o débito imediato na conta corrente por uma cobrança futura. A operação preserva a liquidação imediata do Pix, mas com a lógica de crédito semelhante à utilizada em cartões ou financiamentos.

O pagamento ao recebedor ocorre de forma imediata, enquanto a obrigação de pagamento do cliente é assumida pela **instituição financeira**, conforme as condições acordadas:

* **À vista**, com vencimento futuro (exemplo: em 30 dias);
* **Parcelado**, com ou sem juros, conforme as regras estabelecidas pela instituição emissora.

> Em operações com vencimento futuro ou parcelamento, é obrigatória a apresentação do **CET (Custo Efetivo Total)** ao cliente. O CET representa o custo total do crédito contratado, englobando encargos financeiros, juros, tributos e demais despesas operacionais previstas contratualmente.

---

## Estratégia de Entrega

A implantação do produto será realizada em duas fases, fundamentada em uma **arquitetura evolutiva** e incremental:

### Fase 1 – MVP: Pagamento à vista

* Lançamento da funcionalidade com suporte exclusivo ao **Pix Crédito à vista**;
* Foco na **agilidade**, **validação de hipóteses de negócio** e **coleta de feedbacks reais**;
* Redução de riscos técnicos e regulatórios, com menor custo de desenvolvimento e integração.

### Fase 2 – Parcelamento

* Ampliação do escopo com a introdução do **parcelamento com ou sem juros**;
* Maior complexidade técnica e regulatória (integração com simuladores de crédito, cálculo de CET, geração de contratos e ajustes na jornada);
* Evolução orientada por dados reais de uso e aprendizados obtidos na fase MVP.

Essa abordagem possibilita uma entrada rápida no mercado com uma versão funcional, permitindo ajustes iterativos e garantindo maior aderência às necessidades dos usuários finais.

---

## Requisitos Técnicos e Regulatórios

Os requisitos foram definidos com base em:

* Diretrizes técnicas e arquiteturais da solução;
* Requisitos operacionais internos;
* Normativos e manuais do Banco Central sobre o Pix:

  [Documentação Bacen – Regulamentação Pix](https://www.bcb.gov.br/estabilidadefinanceira/pix?modalAberto=regulamentacao_pix)

---

## Lógica da Transação

* Verificar se o cliente possui **limite de crédito disponível** no momento da solicitação;
* Consultar o **serviço antifraude** para análise de risco da transação:

  * O serviço deve responder de forma determinística: autorização (“sim”) ou recusa (“não”);
* Efetuar a **reserva do valor de crédito** antes da liquidação da transação Pix;
* Encaminhar a transação ao SPI somente após a reserva confirmada;
* Em caso de **sucesso no SPI**, efetivar a **apropriação definitiva da reserva**;
* Em caso de **falha no SPI**, realizar a **reversão automática** da reserva de crédito.

---

## Regras de Tempo (SPI)

* Transações Pix Crédito devem ser enviadas exclusivamente via **canal primário** do SPI;
* A prioridade da transação deve ser classificada como **HIGH**;
* A transação deve ser liquidada no SPI em até **40 segundos**;
* Se a resposta da contraparte não for recebida dentro desse tempo:

  * A transação será considerada em **timeout**;
  * A **reserva de crédito deverá ser cancelada** imediatamente;
  * A transação será **rejeitada**.

---

## Resiliência e Segurança

* **Prevenção de transações duplicadas**:

  * Considera-se duplicada qualquer transação que ocorra com:

    * Mesmo valor;
    * Mesmo recebedor;
    * Intervalo inferior a **5 minutos** da transação anterior.

* **Cancelamento automático de transações em falha**:

  * Devem ser canceladas transações com:

    * Timeout na comunicação com o SPI;
    * Falhas técnicas de infraestrutura;
    * Rejeição pela contraparte.

* **Feature flags para controle operacional**:

  * Permitir desligamento do fluxo de Pix Crédito de forma:

    * **Global**, para todos os clientes;
    * **Segmentada**, por instituição financeira (IF);
  * Garantir reações rápidas em cenários de falha ou risco sistêmico.

---
# Pix Crédito à Vista

## Diagrama de Fluxo

```mermaid
sequenceDiagram
  participant Cliente as Cliente
  participant Canais as Canais
  participant Pix as Pix
  participant Core as Core
  

  Cliente ->> Canais: Solicita Pix Crédito à vista
  Canais ->> Pix: Solicita Pix Crédito à vista.
  Pix ->> Core: Verifica limite de crédito disponível
  Pix ->> Antifraude: Consulta antifraude
  Antifraude -->> Pix: Resposta: Autorizado/Negado
  alt Autorizado por Fraudes
    Pix ->> Core: Reserva limite de crédito
    Pix ->> SPI: Envia transação Pix
    alt Sucesso no SPI
      SPI -->> Pix: Confirmação
      Pix ->> Core: Apropria reserva
      Pix -->> Canais: Transação concluída
      Canais -->> Cliente: Transação concluída
    else Falha ou Timeout
      SPI -->> Pix: Falha ou sem resposta
      Pix ->> Core: Reverte reserva de crédito
      Pix -->> Canais: Transação rejeitada
      Canais -->> Cliente: Transação rejeitada
    end
  else Negado por Fraudes
    Pix -->> Canais: Transação negada
    Canais -->> Cliente: Transação negada
  end
```

## Arquitetura de Integração entre Squads


<img width="1351" height="506" alt="PIX CREDITO-Página-2 drawio" src="https://github.com/user-attachments/assets/fdcd4990-b555-45eb-bf2c-7522178d627f" />


