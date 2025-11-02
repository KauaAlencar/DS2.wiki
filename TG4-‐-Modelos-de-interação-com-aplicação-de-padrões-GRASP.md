Criamos um diagrama de sequência de projeto considerando o caso de uso principal do sistema.
Aplicamos padrões GRASP para definir adequadamente as responsabilidades dos objetos.

Considerando o caso de uso que especificamos no TG1 – **Aceitar Pedido**, construímos este diagrama de sequência de projeto como base para aplicar os padrões GRASP.

---

## Diagrama de Sequência — *Aceitar Pedido*

<img width="906" height="659" alt="image" src="https://github.com/user-attachments/assets/159f4dff-3ce4-4a44-b8fc-3a26e0381789" />

---

## Descrição dos Padrões GRASP Aplicados e Motivo da Utilização

### **Controlador**

O padrão *Controller* foi aplicado por meio da classe **`ctlPedido`**, que atua como intermediária entre a interface do usuário (**`TelaPedido`**) e as classes de domínio (**`Estoque`**, **`Pedido`** e **`Cozinha`**).
Essa classe é responsável por coordenar as ações do caso de uso *Aceitar Pedido*, como a verificação de estoque, a criação do objeto **`Pedido`** e o envio da solicitação para a cozinha iniciar a produção.
Dessa forma, o controle da lógica de aplicação fica concentrado no controlador, evitando que a interface assuma responsabilidades de negócio.

**Motivo da aplicação:** facilita a reutilização e a manutenção do sistema, separando claramente a interface gráfica da lógica de domínio.

---

### **Criador**

A responsabilidade de criação do objeto **`Pedido`** foi atribuída à classe **`ctlPedido`**, que contém as informações necessárias para instanciar um novo pedido após a validação do estoque.
Essa criação é representada pela mensagem **6: “criarPedido”**, na qual o controlador gera o objeto **`Pedido`** e define seu status como aceito.

**Motivo da aplicação:** o padrão *Creator* recomenda que a criação de um objeto seja feita por uma classe que possui ou utiliza fortemente esse objeto.
Isso mantém a **coesão** e reduz **dependências desnecessárias** entre classes.

---

### **Especialista na Informação**

O padrão *Information Expert* foi aplicado para garantir que cada classe execute apenas o que está dentro de sua área de conhecimento:

* **`Estoque`** é responsável por verificar a disponibilidade dos itens solicitados (mensagem 3: “verificaEstoque”), pois possui os dados necessários sobre produtos e quantidades.
* **`Pedido`** mantém o status do pedido, alterando-o para aceito conforme o retorno do estoque (mensagem 7: “statusPedidoAceito”).
* **`Cozinha`** recebe o pedido confirmado e executa a preparação (mensagem 8: “produzirPedido”).
* **`TelaPedido`** apenas apresenta as informações para o atendente (mensagens 1, 2, 4, 5 e 9).

**Motivo da aplicação:** o uso do *Information Expert* permite que as responsabilidades fiquem com os objetos que detêm as informações necessárias, garantindo **coesão** e **baixo acoplamento**.

---

### **Baixo Acoplamento e Alta Coesão**

As responsabilidades foram distribuídas de modo que cada classe tenha uma função clara e única:

* **`TelaPedido`** lida apenas com a interação com o usuário.
* **`ctlPedido`** coordena o caso de uso.
* **`Estoque`**, **`Pedido`** e **`Cozinha`** cuidam das regras específicas de cada etapa.

**Motivo da aplicação:** evita dependências diretas entre as camadas e facilita futuras modificações, como alterar a interface ou o processo de produção sem impactar o restante do sistema.

