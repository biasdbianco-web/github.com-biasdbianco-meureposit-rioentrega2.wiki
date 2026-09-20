Diagrama de Classes de Domínio — Assinar Plano de Refeições

Passos 1–3 · Leitura do cenário e substantivos candidatos a classe

Substantivos grifados no texto do Fluxo Principal (passos 1 a 32 do cenário "Assinar Plano de Refeições"), listados como candidatos iniciais a classe:

Assinante · Sistema · celular · código de confirmação · planos de assinatura · quantidade de refeições · periodicidade de entrega · valor · preferências alimentares · pratos principais · cardápio · acompanhamentos · sobremesas · pedido · composição do pedido · endereço de entrega · status da assinatura · assinatura · pagamento · dados do cartão de crédito · autorização do pagamento · Operadora de Cartão de Crédito · protocolo · mensagem de confirmação · previsão da primeira entrega

Passo 4 · Eliminação, agrupamento e refinamento
Substantivo	|       Decisão	        |  Justificativa
Sistema	                | Descartado |	Representa o próprio software (ator/fronteira), não é um conceito do domínio de negócio.

código de confirmação   |  Descartado	|Detalhe do mecanismo de autenticação (implementação), não é um conceito persistente do domínio.

composição do pedido	|  Descartado (redundante) |mesmo conceito de "Pedido" — não é uma classe separada.

status da assinatura	|  Descartado (vira atributo)	|É uma propriedade de Assinatura, não uma classe própria.

autorização do pagamento | Descartado (vira atributo)|	É uma propriedade (status) de Pagamento.

mensagem de confirmação	 |  Descartado|	É uma saída/apresentação do sistema, não uma entidade persistente do domínio.

previsão da primeira entrega  |  Descartado (vira atributo)|	O cenário não detalha um fluxo próprio de gestão de entregas recorrentes; tratado como atributo de Assinatura.

pratos principais, acompanhamentos, sobremesas	| Agrupados	|Mesmo conceito — "Prato" — diferenciado apenas pelo atributo categoria.

quantidade de refeições, periodicidade de entrega, valor  | Viram atributos|	Qualificam a classe PlanoAssinatura.

dados do cartão de crédito  |  Especificado	|     Vago no texto; especificado como classe CartaoCredito (número, validade, nome).

Assinante, planos de assinatura, preferências alimentares, cardápio, pedido, endereço de entrega, assinatura, pagamento, Operadora de Cartão de Crédito, protocolo |	Mantidos	| Conceitos relevantes do domínio, com identidade e significado de negócio próprios.



Passo 5 · Dicionário de Classes

Classe | Descrição
-- | --
Assinante | Pessoa que contrata um plano de refeições na plataforma Minha Refeição.
PreferenciaAlimentar | Restrição/preferência alimentar do assinante (ex.: vegetariana, tradicional, sem lactose).
PlanoAssinatura | Oferta comercial contratável, com quantidade de refeições, periodicidade de entrega e valor.
Assinatura | Contrato ativo entre o assinante e um plano, com status, protocolo e previsão de entrega.
Pedido | Conjunto de refeições selecionadas pelo assinante dentro de uma assinatura.
ItemPedido | Associação entre um Pedido e um Prato, com a quantidade escolhida (classe associativa).
Prato | Item do cardápio (prato principal, acompanhamento ou sobremesa).
Cardapio | Conjunto de pratos disponíveis em um período.
EnderecoEntrega | Endereço para onde as marmitas serão entregues.
Pagamento | Registro da cobrança da assinatura, com valor, status e data.
CartaoCredito | Meio de pagamento informado pelo assinante.
OperadoraCartaoCredito | Ator/entidade externa responsável por autorizar o pagamento.

Passos 6–8 · Associações: nome, sentido de leitura e multiplicidades
Classe A	Mult. A	Associação (sentido de leitura)	Mult. B	Classe B
Assinante	1	→ contrata →	0..*	Assinatura
Assinante	1	→ possui →	0..*	PreferenciaAlimentar
Assinatura	0..*	→ refere-se a →	1	PlanoAssinatura
Assinatura	1	→ gera →	1	Pedido
Assinatura	1	→ entrega em →	1	EnderecoEntrega
Assinatura	1	→ gera →	0..1	Pagamento
Pedido	1	→ contém →	1..*	ItemPedido
ItemPedido	0..*	→ refere-se a →	1	Prato
Cardapio	1	→ disponibiliza →	0..*	Prato
Pagamento	0..*	→ realizado com →	1	CartaoCredito
Pagamento	0..*	→ autorizado por →	1	OperadoraCartaoCredito


Passo 9 · Análise de agregação / composição

Relação | Tipo | Justificativa
-- | -- | --
Assinatura — Pedido |  Composição | Um Pedido só existe no contexto de uma Assinatura; se a assinatura é excluída, o pedido não faz sentido isolado.
Pedido — ItemPedido |  Composição | ItemPedido não existe sem o Pedido ao qual pertence.
Assinatura — Pagamento | Composição | O registro de pagamento é parte do ciclo de vida da assinatura específica.
Assinante — PreferenciaAlimentar |  Composição | As preferências só têm sentido vinculadas a um assinante específico.
Assinatura — EnderecoEntrega |  Agregação | O endereço pode existir/ser reaproveitado independentemente de uma assinatura específica.
Cardapio — Prato |  Agregação | Um Prato pode existir e ser referenciado em outros cardápios/períodos, não pertence exclusivamente a um.
Assinatura — PlanoAssinatura |  Associação simples | O Plano existe de forma independente e é reutilizado por muitas assinaturas.
ItemPedido — Prato |  Associação simples | O Prato é apenas referenciado pelo item do pedido.
Pagamento — CartaoCredito / OperadoraCartaoCredito |  Associação simples | Entidades externas apenas referenciadas no pagamento.

Passo 10 · Modelo refinado — Diagrama de Classes de Domínio

Legenda: —— associação simples · ◇—— agregação · ◆—— composição · <<classe associativa>> atributos próprios da associação.

<img width="900" height="1600" alt="WhatsApp Image 2026-09-20 at 14 58 11" src="https://github.com/user-attachments/assets/fab99479-5b7d-464d-b3f1-6f8f90e2b676" />
