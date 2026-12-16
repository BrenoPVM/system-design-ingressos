# Arquitetura de Sistema de Venda de Ingressos (Alta Concorrência)

Especificação arquitetural de uma plataforma de venda de ingressos projetada para suportar **picos extremos de tráfego simultâneo** (abertura de vendas de grandes eventos) garantindo **alta disponibilidade**, **baixa latência de leitura** e **consistência forte (zero overselling)**.

---

## Diagrama de Arquitetura

![Arquitetura do Sistema de Ingressos](./arquitetura.png)

---

## Fluxo da Requisição (Ponta a Ponta)

1. **Borda e Proteção (`CDN / WAF / Rate Limit`):** Absorve conteúdo estático, bloqueia bots e aplica limitação de taxa por IP/usuário antes que o tráfego atinja a infraestrutura interna.
2. **Controle de Vazão (`Fila Virtual - Redis`):** Em momentos de pico, os usuários entram em uma *Waiting Room* (FIFO via `Redis Sorted Set`), sendo liberados em lotes controlados para evitar sobrecarga súbita no banco de dados.
3. **Balanceamento e Compute (`Kubernetes + Docker`):** O `Ingress / Load Balancer` distribui as requisições entre os Pods *stateless* da API, orquestrados no Kubernetes com **HPA (*Horizontal Pod Autoscaler*)**.
4. **Leitura de Disponibilidade (`Cache Redis`):** Consultas de eventos, lotes e mapas de assentos são atendidas em memória (*Cache-Aside*), reduzindo drasticamente operações de `SELECT` no banco relacional.
5. **Reserva Atômica (`PostgreSQL - ACID`):** A seleção do ingresso executa uma atualização atômica condicional no banco, garantindo exclusividade e travando o assento por 10 minutos.
6. **Checkout Assíncrono (`RabbitMQ / Kafka + Workers`):** A cobrança é enfileirada e processada de forma assíncrona por *Workers* dedicados junto ao gateway externo, utilizando chave de idempotência.

---

## Pilares e Decisões Arquiteturais

### 1. Escalabilidade Elástica (Docker + Kubernetes)
* **Containers Stateless:** Tanto a API quanto os *Workers* de pagamento são empacotados em imagens Docker leves e sem estado em memória local, permitindo subir ou encerrar réplicas em segundos.
* **Auto-Scaling (HPA):** O Kubernetes monitora CPU, memória e vazão de requisições para escalar horizontalmente os Pods durante a abertura das vendas e reduzir a frota após a estabilização do tráfego.

### 2. Prevenção de Overselling (Consistência Forte)
Para impedir que dois usuários comprem o mesmo assento simultaneamente sem depender de travas distribuídas frágeis, o controle de posse ocorre diretamente no **PostgreSQL** por meio de um `UPDATE` atômico condicional:


* **Validação de Concorrência:** Se a operação retornar `0` linhas afetadas, significa que outro usuário reservou o ingresso milissegundos antes, e a API retorna imediatamente um erro de conflito (`409 Conflict`).
* **Expiração por TTL:** Caso o pagamento não seja confirmado dentro da janela de **10 minutos**, um *worker* agendado (ou mensagem com *delay* na fila) reverte o status do ingresso para `AVAILABLE`.

### 3. Fila Virtual (Waiting Room)
* Utiliza `Sorted Sets` no **Redis** indexados pelo timestamp de chegada para manter a ordem justa (**FIFO**).
* Desacopla a explosão de acessos da camada transacional, transformando um pico abrupto em um fluxo constante compatível com a capacidade do banco de dados.

### 4. Pagamento Assíncrono e Idempotência
* **Desacoplamento de Latência:** Instabilidades ou lentidão em gateways externos (Pix, Cartão, Stripe) não bloqueiam os Pods da API principal, pois o checkout publica o evento de cobrança no **RabbitMQ / Kafka**.
* **Idempotência:** Cada pedido e callback de *webhook* carrega uma `idempotency_key` (`UUID`), garantindo que retentativas de rede nunca gerem cobranças duplicadas ou emissão dupla de ingressos.

---

## Stack Tecnológica

| Camada | Tecnologia | Papel na Arquitetura |
| :--- | :--- | :--- |
| **Borda & Segurança** | CDN / WAF / Rate Limiter | Cache estático, mitigação de DDoS/bots e controle de taxa |
| **Fila Virtual & Cache** | Redis | *Waiting room* (FIFO) e cache de leitura (*Cache-Aside*) |
| **Orquestração & Runtime** | Kubernetes (HPA) + Docker | Empacotamento *stateless* e escalabilidade horizontal automática |
| **Banco Transacional** | PostgreSQL (ACID) | Reserva atômica condicional e integridade de estoque |
| **Mensageria** | RabbitMQ / Apache Kafka | Processamento assíncrono de pagamentos e tolerância a falhas |
