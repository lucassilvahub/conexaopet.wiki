## Diagrama
![Fase 3 - Engenharia de Software-Página-4 drawio](https://github.com/user-attachments/assets/9e2557ce-40db-4a79-81a6-a49c97744436)

### Especificação das classes
* **Usuário e Pet:** **1..*** (um usuário pode ter vários pets, mas um pet pertence a um único usuário)
* **Usuário e Solicitação de Serviço:** **1..*** (um usuário pode fazer várias solicitações de serviço)
* **Prestador de Serviço e Serviço:** **1..*** (um prestador pode oferecer múltiplos tipos de serviços)
* **Serviço e Solicitação de Serviço:** ***..1** (um serviço pode ser solicitado várias vezes, mas uma solicitação é para um serviço específico)
* **Solicitação de Serviço e Pagamento:** **1..1** (uma solicitação de serviço tem um pagamento associado)
* **Solicitação de Serviço e Avaliação:** **1..1** (uma solicitação concluída pode receber uma única avaliação)
* **Usuário e Suporte:** **1..*** (um usuário pode abrir vários chamados de suporte)
