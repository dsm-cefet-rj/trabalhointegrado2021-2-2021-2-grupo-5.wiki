## Pousada Villa Terracotta
**Propósito:** Possibilitar a reserva de forma simples e direta pela plataforma. Permitir o controle das reservas pelos proprietários da Pousada Villa Terracotta.

**Business case:** Uma plataforma para pousadas é uma importante ferramenta para promover o local e ser um fator decisivo para um possível hóspede decidir fazer ou não uma reserva. Dessa forma, facilitar a reserva é crucial para garantir uma boa experiência para o potencial cliente e aumentar a captação de hóspedes. Além disso, é possível reduzir os custos de comissões de outras plataformas e fazer promoções específicas por temporada. Esta plataforma para a Pousada Villa Terracotta também conseguiria facilitar o controle de reservas que é essencial para evitar possíveis erros e transtornos, garantindo que a qualidade do serviço prestado não seja afetada.

**Processo de negócio principal:** Primeiro o cliente seleciona o tipo de acomodação, a próxima etapa é onde o cliente insere os dados pessoais, tais como nome completo, CPF, telefone, email. Em seguida faz a reserva informando a data de check-in e check-out e a quantidade de hóspedes. Posteriormente, o sistema informa se há disponibilidade nas datas selecionadas, faz a cotação e retorna os valores na tela. . E por fim o cliente será redirecionado para a página de pagamento para inserir o método de pagamento. E por fim, se o pagamento for aprovado, a reserva é confirmada e será enviado um e-mail de confirmação para o e-mail cadastrado pelo cliente.

**Casos de uso(16 no total):**  Manter conta(4 casos de uso CRUD), Manter reserva (4 casos de uso CRUD), Visualizar lista de quartos (1 caso de uso), Manter Quarto (4 casos de uso CRUD), Logar como Cliente(1 caso de uso, Logar como gerente (1 caso de uso), Atribuir quarto ao cliente(1 caso de uso)

**Entidades:**

Agenda(Lucas)

Financeiro(Livia)

Reserva(Davi)

Quarto(Rafael) 

**Matriz CRUD:**

||Agenda|Reserva|Financeiro|Quarto|
|---|---|---|---|---|
|Manter conta|CRUD||CRUD||
|Manter reserva||CRUD|||
|Visualizar lista de quartos||||R|
|Manter quarto||||CRUD|
|Atribuir quarto ao cliente||R||R|

**Matriz Perfil X Funcionalidade:**

||Financeiro|Agenda|
|---|---|---|
|Manter conta|X|X|
|Manter reserva|X|X|
|Visualizar lista de quartos|X|X|
|Manter quarto|X||
|Atribuir quarto ao cliente|X||

[[https://github.com/dsm-cefet-rj/trabalhointegrado2021-2-2021-2-grupo-5/blob/main/telas/Perfil Funcionalidade.jpg|alt=matriz perfil funcionalidade]]

**Priorização de Requisitos:**

1-Manter Reserva

2-Visualizar Quartos

3-Manter Conta

4-Manter Quarto

5-Atribuir quarto ao cliente

6-Logar como Cliente

7-Logar como Gerente
