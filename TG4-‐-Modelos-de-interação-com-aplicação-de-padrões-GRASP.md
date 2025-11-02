
Criamos um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.
Aplicamos padrões GRASP para definir adequadamente responsabilidades aos objetos.

Considerando o caso de uso que especificamos no TG1 – **Aceitar Pedido**.
---

## Diagrama de Sequência — *Aceitar Pedido*

<img width="912" height="658" alt="image" src="https://github.com/user-attachments/assets/841ec9c5-b896-49c2-8bef-dd5dd446b28f" />

---

## Descrição dos Padrões GRASP Aplicados e Motivo da Utilização

### **Controlador (Controller)**

O padrão *Controller* foi aplicado por meio da classe **`PedidoController`**, que atua como intermediária entre a interface do usuário (**`TelaPedido`**) e as regras de negócio.
Essa classe é responsável por coordenar as ações do caso de uso, como a verificação de estoque, a criação do objeto **`Pedido`** e o acionamento da produção na cozinha.
Isso centraliza o controle da lógica de aplicação e evita que a interface contenha responsabilidades de domínio.

**Motivo da aplicação:** facilita a reutilização e a manutenção, separando claramente a interface da lógica de negócio.

---

### **Criador (Creator)**

A responsabilidade de criação do objeto **`Pedido`** foi atribuída à classe **`PedidoService`**, pois ela possui as informações necessárias para criar a instância e já está fortemente relacionada ao processo.
A criação ocorre de forma encapsulada, a partir das informações validadas pelo carrinho e pelo estoque.

**Motivo da aplicação:** o padrão *Creator* recomenda que a criação de um objeto seja feita por uma classe que possui ou utiliza fortemente esse objeto. Isso promove **coesão** e evita **dependências desnecessárias**.

---

### **Especialista na Informação (Information Expert)**

A verificação de disponibilidade no estoque é delegada ao objeto **`EstoqueService`**, que é o especialista em manter e fornecer dados sobre os itens disponíveis.
Da mesma forma, a responsabilidade de **produzir o pedido** é atribuída à **`CozinhaService`**, especialista no processo de preparação.
O **`Carrinho`** valida os itens e calcula o valor total, enquanto o **`Pedido`** gerencia seu próprio status (como “Aceito” e “Em preparo”).

**Motivo da aplicação:** o uso do *Information Expert* garante que cada responsabilidade seja atribuída ao objeto que possui as informações necessárias, promovendo **baixo acoplamento** e **alta coesão**.

---

### **Baixo Acoplamento e Alta Coesão**

O **`PedidoService`** atua como orquestrador do caso de uso e se comunica apenas com **interfaces estáveis** (`EstoqueService`, `CozinhaService`, `PedidoRepository`).
Essa abordagem evita dependências diretas entre camadas e permite a substituição de componentes sem impactar o domínio.

**Motivo da aplicação:** mantém o código modular, fácil de testar e de evoluir.

---

### **Indireção e Protected Variations**

As integrações externas, como estoque e cozinha, são acessadas por meio de **interfaces (ports)**.
Assim, o domínio fica protegido de mudanças nas implementações dessas camadas.

**Motivo da aplicação:** permite variação de comportamento sem alterar o núcleo do sistema, tornando o projeto mais estável e flexível.

---

### **Polimorfismo (Opcional)**

Caso existam diferentes estratégias de produção (como lanches, bebidas ou sobremesas), o serviço de cozinha pode adotar **múltiplas implementações** da mesma interface.

**Motivo da aplicação:** evita estruturas condicionais complexas e facilita a extensão do sistema com novos tipos de produção.


