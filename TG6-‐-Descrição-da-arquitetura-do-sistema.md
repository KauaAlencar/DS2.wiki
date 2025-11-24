

##  Arquitetura do Sistema (Visão em Camadas)

O projeto utiliza uma arquitetura dividida em quatro camadas principais, garantindo separação de responsabilidades e organização modular.

<img width="436" height="586" alt="image" src="https://github.com/user-attachments/assets/6526d2ca-c3ac-4630-b3ed-39e1eacef8c0" />

### **1. Camada de Apresentação**

* **Classes:** `UICliente`, `UIPedido`
* **Função:** Interface com o usuário; envia solicitações aos controladores.
* **Interações:**

  * `UICliente` → `ControladorPedido`
  * `UIPedido` → `ControladorPagamento`

---

### **2. Camada de Aplicação**

* **Classes:** `ControladorPedido`, `ControladorPagamento`, `ControladorRelatorio`
* **Função:** Orquestra fluxos do sistema sem implementar regras de negócio.
* **Interações:**

  * Controladores acessam entidades da camada de Negócio (`Pedido`, `Produto`, `Cliente`, `Carrinho`)
  * Realizam operações de persistência via DAOs (`DAOCliente`, `DAOPedido`, `DAOEstoque`)

---

### **3. Camada de Negócio**

* **Classes:** `Pedido`, `Produto`, `Carrinho`, `Cliente`
* **Função:** Contém regras de negócio e modelos do domínio.
* **Interações:**

  * `Pedido` relaciona-se com `Produto` e `Cliente`
  * `Carrinho` manipulado por `ControladorPagamento` e usa `Produto`

---

### **4. Camada de Persistência**

* **Classes:** `DAOCliente`, `DAOPedido`, `DAOEstoque`
* **Função:** Acesso e manipulação dos dados no banco.
* **Interações:**

  * `ControladorPedido` ↔ `DAOCliente` / `DAOPedido`
  * `ControladorPagamento` ↔ `DAOEstoque`

<img width="399" height="495" alt="image" src="https://github.com/user-attachments/assets/1761db00-1771-49e2-9c49-beec321aec0b" />
