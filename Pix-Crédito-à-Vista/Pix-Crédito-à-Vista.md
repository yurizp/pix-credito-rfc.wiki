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

![PIX CREDITO-Página-2 drawio](https://github.com/user-attachments/assets/a0fab914-2dad-49a1-9322-11ebd2f8384c)

## Componentes Principais e Interações

### 1. App Cliente (Squad APP Cliente)

* Inicia a requisição de um Pix Crédito via interface mobile.
* Deve enviar o token JWT do cliente como autenticação da transação.
* Toda a comunicação deve ocorrer via HTTPS.
* As chamadas devem ser direcionadas sempre ao Gateway.

---

### 2. Gateway / API Management

* Camada responsável por expor e rotear as APIs.
* Deve conter mecanismos contra ataques DDoS e tentativas de brute force.
* Nenhuma API deve ser exposta por padrã, a liberação deve ser feita de forma intencional (manualmente).

---

### 3. pix-backend.app

* BFF responsável por adaptar e entregar dados ao app com foco na jornada do cliente.
* Utiliza o token JWT para identificar de forma segura o cliente logado.
* Orquestra chamadas aos microsserviços internos, consolidando e adaptando respostas.
* Requisição de envio do Pix é feita via HTTP síncrono; resposta do sucesso/falha da operação vem via Kafka (assíncrona).

---

### 4. pix-service.pix

* Serviço central de negócio responsável por processar transações Pix.
* Ponto de integração comum utilizado por todos os squads internos.
* Executa a lógica de negócio para garantir segurança e integridade da operação:

  * Validação de crédito via `core-service.core`;
  * Análise antifraude via `fraud-service.antifraude`;
  * Encaminha a transação para o `pix-facede.pix`, que realiza a interface com o SPI.

---

### 5. core-service.core

* Serviço responsável pela lógica de crédito do cliente.
* Funções:

  * Verificar disponibilidade de limite;
  * Reservar valor de crédito;
  * Confirmar ou reverter a reserva conforme o resultado da operação Pix.

---

### 6. fraud-service.antifraude

* Motor de risco utilizado para proteção contra fraudes.
* Avalia e responde com autorização ou rejeição da transação, determinando sua continuidade.

---

### 7. pix-facede.pix

* Serviço especializado na integração com o SPI (Sistema de Pagamentos Instantâneos).
* Responsabilidades:

  * Montar e enviar mensagens ao SPI via infraestrutura RSFN;
  * Receber e interpretar as respostas, repassando para o `pix-service.pix`.

---
