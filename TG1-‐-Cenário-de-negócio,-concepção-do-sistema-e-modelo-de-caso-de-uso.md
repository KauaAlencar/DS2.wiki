# TG1 — Cenário de negócio, concepção do sistema e modelo de caso de uso

## Sistema: **Hamburgueria**

## 1) Cenário de negócio / Concepção

### Problema ou oportunidade percebida

Hamburguerias de pequeno e médio porte ainda enfrentam dificuldades em organizar **pedidos (delivery (Ifood, 99Food), balcão, mesa, telefone/Whatsapp), estoque, produção e entregas**. Isso gera problemas como:

* Pedidos desorganizados vindos de múltiplos canais.
* Falta de visibilidade do **estoque de insumos** (pães, blends, queijos, molhos, batatas).
* **Erros em personalizações**: ponto da carne, troca de pão/ingredientes, adicionais ou remoções.
* Pouca análise de dados (vendas por horário, item mais vendido, margem por combo).

### Razão e justificativa

* **Organizar e centralizar pedidos** em um único sistema.
* **Reduzir erros de comunicação** entre atendente, cozinha e entregador.
* **Controlar estoque automaticamente** com baixa por receita.
* **Gerar relatórios** para decisões (ticket médio, CMV, margens, desempenho de equipe).
* **Dar mais autonomia** frente a aplicativos de terceiros e altas taxas.

### Descrição sucinta do produto

Plataforma **web integrada** (com módulos para atendimento, cozinha, expedição/entrega, estoque e relatórios), com suporte a **WhatsApp, QR Code em mesas, app próprio e balcão**.
Oferece pagamento integrado (**Pix, cartão, dinheiro**) e relatórios completos.

### Clientes, usuários e envolvidos

* **Cliente (empresa)**: hamburgueria que adquire o sistema.
* **Usuários diretos**:

  * Atendentes: registram pedidos, gerenciam estoque e pagamentos.
  * Cozinheiros/Chapeiros: visualizam fila de produção e atualizam status.
  * Entregadores: recebem rotas e atualizam entregas.
  * Gerentes: gerenciam cardápio, estoque, relatórios e promoções.
  * Clientes finais: fazem pedidos, acompanham status e avaliam atendimento.

### Critérios de qualidade

* **Facilidade de uso** – interface simples e intuitiva.
* **Automação com controle** – estoque baixado automaticamente, com ajustes manuais possíveis.
* **Integrações** – Pix, TEF, impressão de cupom, WhatsApp, delivery.
* **Segurança e estabilidade** – proteção de dados e alta disponibilidade.
* **Flexibilidade** – pedidos personalizados, combos e promoções configuráveis.
* **Suporte e evolução contínua** – atualizações e melhorias constantes.

---

## 2) Casos de uso resumidos (ator ↔ sistema)

### Atendente

* **Registrar pedido** → Atendente informa itens solicitados **→ Sistema registra pedido com ID e status “Aceito”**.
* **Editar pedido** → Atendente solicita alteração **→ Sistema atualiza itens e recalcula valores**.
* **Cancelar pedido** → Atendente solicita cancelamento **→ Sistema altera status e estorna estoque/pagamento**.
* **Definir prioridade de produção** → Atendente marca pedido como urgente **→ Sistema reorganiza fila da cozinha**.
* **Gerenciar estoque** → Atendente lança entradas/baixas **→ Sistema atualiza saldo de insumos**.
* **Finalizar pagamento** → Atendente seleciona método **→ Sistema processa transação e confirma**.
* **Gerar relatório operacional** → Atendente solicita relatório **→ Sistema exibe métricas básicas**.

### Cozinheiro/Chapeiro

* **Visualizar fila de produção** → Cozinheiro acessa tela de pedidos **→ Sistema exibe fila ordenada**.
* **Atualizar status de preparo** → Cozinheiro marca “Em preparo”/“Pronto” **→ Sistema atualiza status e notifica atendente**.

### Entregador

* **Visualizar rota de entrega** → Entregador acessa pedidos pendentes **→ Sistema exibe endereço e rota**.
* **Atualizar status de entrega** → Entregador marca “Em rota” ou “Entregue” **→ Sistema atualiza status e notifica cliente**.

### Gerente

* **Gerenciar cardápio** → Gerente altera itens/preços **→ Sistema atualiza cardápio em todos os canais**.
* **Analisar relatórios financeiros** → Gerente solicita relatório **→ Sistema gera indicadores detalhados**.
* **Planejar compras** → Gerente consulta estoque/giro **→ Sistema sugere reposição**.
* **Configurar promoções** → Gerente define regras **→ Sistema aplica automaticamente**.

### Cliente Final

* **Fazer pedido** → Cliente seleciona itens **→ Sistema registra pedido e envia confirmação**.
* **Acompanhar pedido** → Cliente solicita status **→ Sistema retorna se está aceito, em preparo, pronto ou em rota**.
* **Avaliar atendimento/produto** → Cliente envia feedback **→ Sistema armazena avaliação**.

---

## 3) Caso de uso crítico (UC-01 — Registrar e processar pedido)

**Objetivo**
Permitir que um pedido seja registrado, validado em estoque, pago e enviado à cozinha.

**Atores principais**: Atendente (primário), Cliente Final (quando autoatendimento).
**Atores secundários**: Cozinheiro, Entregador, Gerente, Gateway de pagamento.

**Pré-condições**

* Cardápio e insumos configurados.
* Canais de pedido disponíveis.

**Pós-condições**

* Pedido registrado com ID, status “Aceito” e fila de produção atualizada.
* Estoque ajustado.
* Pagamento registrado.

### Fluxo principal

1. Atendente selecionar itens do cardápio → Sistema exibir detalhes e preço.
2. Atendente definir personalizações → Sistema recalcular valores.
3. Atendente confirmar modalidade de entrega/retirada/mesa → Sistema registrar no pedido.
4. Sistema validar estoque.
5. Atendente selecionar forma de pagamento → Sistema processar transação.
6. Sistema gerar ID do pedido, registrar status “Aceito” e enviar para cozinha.
7. Sistema atualizar fila de produção e notificar cozinheiro.

### Fluxos alternativos

* **A1 – Insumo indisponível**

  * Sistema identificar falta de insumo.
  * Atendente sugerir substituição/remoção.
  * Sistema recalcular e atualizar pedido.

* **A2 – Pagamento não autorizado**

  * Sistema retornar falha.
  * Atendente selecionar outro método.
  * Sistema processar nova transação.

* **A3 – Pedido cancelado antes da produção**

  * Atendente solicitar cancelamento.
  * Sistema alterar status para “Cancelado” e estornar estoque/pagamento.

### Exceções

* **E1 – Falha no gateway de pagamento**

  * Sistema exibir mensagem de erro.
  * Atendente tentar novamente ou escolher outro método.

* **E2 – Queda de conexão**

  * Sistema operar em modo offline e registrar localmente.
  * Sistema sincronizar quando conexão retornar.

---

## 4) Lista de casos de uso

* Fazer pedido
* Acompanhar pedido
* Avaliar atendimento/produto
* Registrar pedido
* Editar pedido
* Cancelar pedido
* Definir prioridade de produção
* Gerenciar estoque
* Finalizar pagamento
* Visualizar fila de produção
* Atualizar status de preparo
* Visualizar rota de entrega
* Atualizar status de entrega
* Gerenciar cardápio
* Analisar relatórios financeiros
* Planejar compras
* Configurar promoções


<img width="380" height="669" alt="image" src="https://github.com/user-attachments/assets/d7e6b89c-308f-445d-b524-4fe2bdd5d831" />

---
