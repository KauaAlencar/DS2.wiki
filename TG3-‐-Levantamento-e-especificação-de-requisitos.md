# **Especificação de Requisitos – Sistema Hamburgueria**

## 1. Histórico de Revisões  

| Versão              | Data       | Descrição                                                                 | Autor(es)                        |
|---------------------|-----------|---------------------------------------------------------------------------|----------------------------------|
| Minuta da Concepção | 01/01/2025 | Primeira minuta. A ser refinada, principalmente durante a elaboração.      | Gustavo                          |
| 1.0                 | 26/09/2025 | Consolidação inicial dos requisitos funcionais, não funcionais e de negócio | Kauã, Moisés, Gabriel, Victor    |
| 1.1                 | 27/09/2025 | Expansão dos requisitos não funcionais (segurança, usabilidade, confiabilidade, desempenho, acessibilidade e compatibilidade) | Kauã e equipe |

---

## 2. Introdução  

Este documento consolida os requisitos do **Sistema Hamburgueria**, resultado da evolução das etapas **TG1** (cenário de negócio, concepção e casos de uso) e **TG2** (modelagem de domínio e protótipos).  

O objetivo é formalizar, de maneira clara e organizada, os **requisitos funcionais**, **requisitos não funcionais** e as **regras de negócio** que orientam o desenvolvimento do sistema.  

A especificação será utilizada como base para:  
- Orientar o time de desenvolvimento na implementação.  
- Apoiar a equipe de análise e testes na verificação da aderência do sistema às necessidades levantadas.  
- Servir de documento de referência para revisões futuras do projeto.  

---

## 3. Requisitos Funcionais (RF)  

Baseados nos **casos de uso resumidos da TG1**:  

- **RF01** – O sistema deve permitir ao cliente final realizar pedidos via aplicativo, site ou QR Code em mesa.  
- **RF02** – O sistema deve permitir ao atendente registrar pedidos recebidos por balcão, telefone ou WhatsApp.  
- **RF03** – O sistema deve validar o estoque antes da confirmação de qualquer pedido.  
- **RF04** – O sistema deve permitir pagamento integrado (Pix, cartão, dinheiro).  
- **RF05** – O sistema deve notificar automaticamente a cozinha quando um pedido for aceito.  
- **RF06** – O cozinheiro deve poder atualizar o status de um pedido para “Em preparo” ou “Pronto”.  
- **RF07** – O motoboy deve poder atualizar o status da entrega (“Em rota”, “Entregue”).  
- **RF08** – O gerente deve poder acessar relatórios financeiros, de estoque e de vendas.  
- **RF09** – O sistema deve permitir cancelamento ou edição de pedidos até antes da produção.  
- **RF10** – O sistema deve registrar automaticamente a baixa de estoque a cada pedido confirmado.  
- **RF11** – O sistema deve permitir ao gerente configurar promoções e descontos automáticos.  
- **RF12** – O sistema deve armazenar avaliações enviadas pelos clientes sobre produtos e atendimento.  

---

## 4. Requisitos Não Funcionais (RNF)  

### 4.1 Segurança  
- **RNF01** – Toda utilização requer autenticação de usuário.  
- **RNF02** – Usuários devem alterar a senha mensalmente.  
- **RNF03** – Usuários com perfil de gerência devem autenticar utilizando duplo fator de verificação.  
- **RNF04** – Dados sensíveis (senhas, informações de pagamento) devem ser criptografados.  
- **RNF05** – O sistema deve estar em conformidade com a LGPD para tratamento de dados pessoais.  

### 4.2 Usabilidade  
- **RNF06** – O texto exibido no ponto de venda deve ser facilmente legível a até 1 metro de distância.  
- **RNF07** – O sistema deve evitar uso de cores que dificultem a leitura para daltônicos.  
- **RNF08** – Alertas e sinais devem ser apresentados também de forma sonora, além dos visuais.  
- **RNF09** – O sistema deve ter interface intuitiva, permitindo que novos usuários aprendam a utilizá-lo em até 15 minutos de uso.  
- **RNF10** – O sistema deve fornecer feedback imediato a cada ação do usuário (confirmação, erro ou carregamento).  

### 4.3 Confiabilidade  
- **RNF11** – Em caso de falha em serviços externos (ex.: pagamento), o sistema deve operar em modo contingência e sincronizar depois.  
- **RNF12** – O sistema deve ter disponibilidade mínima de 99% no horário comercial.  
- **RNF13** – O sistema deve realizar backup automático dos dados a cada 24 horas.  
- **RNF14** – Em caso de falha, o sistema deve recuperar informações críticas (pedidos em andamento) em até 5 minutos.  

### 4.4 Desempenho  
- **RNF15** – O sistema deve processar pedidos em até 3 segundos.  
- **RNF16** – Autorizações de pagamento devem ocorrer em até 1 minuto em 90% dos casos.  
- **RNF17** – O sistema deve suportar, no mínimo, 500 pedidos simultâneos sem degradação de desempenho.  
- **RNF18** – Consultas de relatórios devem ser processadas em menos de 10 segundos.  

### 4.5 Acessibilidade  
- **RNF19** – O sistema deve seguir diretrizes WCAG 2.1 para acessibilidade.  
- **RNF20** – Todas as imagens devem ter texto alternativo (alt text).  
- **RNF21** – O sistema deve oferecer opção de alto contraste para usuários com deficiência visual.  
- **RNF22** – O sistema deve permitir navegação por teclado em todas as telas.  

### 4.6 Compatibilidade e Portabilidade  
- **RNF23** – O sistema deve ser responsivo, funcionando em celulares, tablets e desktops.  
- **RNF24** – O sistema deve ser compatível com os principais navegadores (Chrome, Edge, Firefox, Safari).  
- **RNF25** – O sistema deve possuir versão web e integração com aplicativo mobile.  
- **RNF26** – O sistema deve possibilitar futura integração com marketplaces externos (iFood, 99Food).  

---

## 5. Regras de Negócio (RN)  

- **RN01** – Cada pedido deve estar vinculado a um cliente, atendente ou canal de origem.  
- **RN02** – Um pedido só pode ser cancelado antes de o status mudar para “Em preparo”.  
- **RN03** – O estoque deve ser atualizado automaticamente após cada pedido confirmado.  
- **RN04** – Relatórios podem ser gerados apenas por usuários com perfil de gerente.  
- **RN05** – Pedidos de promoções devem seguir regras previamente cadastradas (datas, combos, descontos).  
- **RN06** – Itens adicionais ou personalizados devem impactar o valor total do pedido de forma automática.  
- **RN07** – Avaliações dos clientes devem ser vinculadas ao pedido realizado e armazenadas no histórico.  
