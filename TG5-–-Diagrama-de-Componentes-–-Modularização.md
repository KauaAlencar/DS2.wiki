
<img width="681" height="687" alt="image" src="https://github.com/user-attachments/assets/65f1e498-09be-45f0-bc0e-2f849081a712" />




 Visão geral do diagrama de componentes

O sistema é composto por cinco componentes principais: PDV, Estoque, SGBD (Banco de Dados), Pagamento e App Motoboy.
O PDV funciona como componente central de gerenciamento de vendas, orquestrando as operações de registro do pedido, atualização de estoque, integração com meios de pagamento e comunicação com aplicativos de entrega.

---

### ** Descrição dos Componentes e Conexões**

#### **SGBD – Banco de Dados**

Responsável por armazenar e gerenciar dados de vendas, produtos e estoque.

* Conectado ao **PDV**, que requisita seus serviços para registrar e consultar pedidos.
* Conectado ao **Estoque**, que utiliza o banco para atualizar quantidades de produtos.
* Atua como componente **gerenciador de persistência** e garante integridade transacional.

#### **Estoque**

Módulo responsável pelo **gerenciamento de quantidades disponíveis**, reserva de itens e baixa automática após venda.

* Utiliza o **SGBD** para consultar e atualizar informações.
* Apoia o PDV no controle de disponibilidade de produtos.

#### **PDV – Ponto de Venda**

Componente principal do sistema, gerencia todo o fluxo da venda.

* Integra-se ao **Estoque** e ao **SGBD** para validar itens e registrar o pedido.
* Requisita serviços do **Pagamento** para autorizar a transação financeira.
* Consome a API do **App Motoboy** para envio e acompanhamento de pedidos de entrega.
* Atua como **componente de gerenciamento de negócio**, coordenando os módulos.

#### **Pagamento**

Gateway externo de captura e autorização financeira.

* Fornece interface provedora utilizada pelo **PDV** para processar pagamentos (cartão, PIX, etc.).

#### **App Motoboy (iFood, 99, etc.)**

Aplicativos externos de logística e recebimento de pedidos.

* O **PDV consome a API** desses serviços para receber pedidos externos e atualizar status de entrega.
* Atua como **componente de gerenciamento de entregas**.


