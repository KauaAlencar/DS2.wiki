

### 1. Modelagem de Domínio

📌 **Modelo de Domínio – Sistema Hamburgueria**

![Imagem do WhatsApp de 2025-09-14 à(s) 23 38 44_1b423d83](https://github.com/user-attachments/assets/7a5511f9-4dbe-4b57-b070-830dfbac458e)


---

### 2. Forma de Modelagem Utilizada

➡️ **Utilizei o padrão Carrinho de Compras**

Esse padrão foi escolhido pois reflete diretamente o fluxo de um cliente dentro de uma hamburgueria: escolher produtos, adicionar ao pedido (carrinho), revisar, pagar e finalizar.

---

### 3. Descrição da Modelagem

Utilizamos o padrão Carrinho de Compras de forma integral, adaptando apenas as nomenclaturas para o contexto da hamburgueria (Pedido, ItemPedido, Produto). Não houve necessidade de grandes modificações na estrutura, apenas simplificamos a parte de pagamento, delegando ao PDV a responsabilidade de processar as transações. As entidades de estoque e usuários (atendente, cozinheiro, motoboy, gerente) foram descritas com base nos casos de uso definidos na TG1. 

## 🔹 Prototipação

### Ferramenta

As telas foram prototipadas em **baixa fidelidade (wireframes)** usando o **Figma**.

### Telas do Protótipo

#### **Tela Cardápio**

* **Objetivo:** Apresentar as opções de hambúrgueres, combos, acompanhamentos e bebidas.
* **Principais elementos e funções:**

  * Lista de produtos com nome, imagem e preço.
  * Botão **“Adicionar ao Pedido”**.
  * Barra de categorias (hambúrgueres, combos, batatas, bebidas).
  * Ícone de acesso rápido ao carrinho.
  * Ícone de acesso rápido ao perfil.
    
<img width="411" height="771" alt="image" src="https://github.com/user-attachments/assets/4b0ff958-325d-42ce-a599-2ed406c3a687" />


---

#### **Tela Carrinho**

* **Objetivo:** Revisar os itens escolhidos e finalizar o pedido.
* **Principais elementos e funções:**

  * Lista de itens adicionados, com opção de editar/remover.
  * Campo para observações (ex.: retirar cebola, ponto da carne).
  * Resumo do valor total do pedido.
  * Seleção da forma de pagamento (Pix, cartão, dinheiro).
  * Botão **“Finalizar Pedido”**.
    
<img width="400" height="806" alt="image" src="https://github.com/user-attachments/assets/9d6f8a8a-fb07-4887-a9c5-b84c50f15e07" />


---

#### **Tela Perfil do Cliente**

* **Objetivo:** Armazenar informações pessoais e histórico de pedidos.
* **Principais elementos e funções:**

  * Campos de cadastro/edição (nome, telefone, endereço).
  * Histórico dos últimos pedidos realizados.
  * Botão para atualizar dados.
   
<img width="335" height="687" alt="image" src="https://github.com/user-attachments/assets/491e0f5f-9265-4c43-9917-9405ed07ea4d" />


---

### Observação

Além das imagens exportadas do Figma, as descrições acima explicam **o objetivo de cada tela e as funções principais dos elementos**. 