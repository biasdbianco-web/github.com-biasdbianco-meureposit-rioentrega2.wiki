<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Diagrama de Classes de Domínio — Assinar Plano de Refeições</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mermaid/10.9.1/mermaid.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#F7F5EF;
    --ink:#1F241F;
    --muted:#5B6157;
    --line:#D8D2C2;
    --accent:#2B4B3C;
    --accent2:#C97B32;
    --strike:#B23B3B;
    --keep:#2B4B3C;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    background:var(--bg);
    color:var(--ink);
    font-family:'Inter',sans-serif;
    padding:44px 48px 90px;
  }
  .wrap{max-width:1200px;margin:0 auto;}
  header{
    border-bottom:2px solid var(--accent);
    padding-bottom:18px;
    margin-bottom:34px;
  }
  .kicker{
    font-family:'Space Grotesk',sans-serif;
    font-size:13px;
    letter-spacing:.04em;
    text-transform:uppercase;
    color:var(--accent2);
    margin:0 0 8px;
  }
  h1{
    font-family:'Space Grotesk',sans-serif;
    font-size:30px;
    margin:0 0 10px;
    color:var(--accent);
  }
  header p{
    max-width:840px;
    font-size:14.5px;
    line-height:1.6;
    color:var(--muted);
    margin:0;
  }
  section{margin-bottom:44px;}
  .step-tag{
    display:inline-flex;
    align-items:center;
    gap:8px;
    font-family:'Space Grotesk',sans-serif;
    font-size:12px;
    color:#fff;
    background:var(--accent);
    padding:3px 10px;
    border-radius:100px;
    margin-bottom:10px;
  }
  h2{
    font-family:'Space Grotesk',sans-serif;
    font-size:19px;
    margin:0 0 6px;
    color:var(--ink);
  }
  .step-desc{font-size:13px;color:var(--muted);margin:0 0 16px;max-width:780px;line-height:1.55;}

  .noun-cloud{
    display:flex;flex-wrap:wrap;gap:8px;
    background:#fff;border:1px solid var(--line);border-radius:10px;
    padding:18px;
  }
  .noun{
    font-size:13px;
    padding:5px 11px;
    border-radius:100px;
    border:1px solid var(--line);
    background:#FBF8F1;
  }
  .noun.out{
    text-decoration:line-through;
    color:#A99E8C;
    border-style:dashed;
  }
  .noun.merge{border-color:var(--accent2);color:var(--accent2);}
  .noun.keep{border-color:var(--keep);color:var(--keep);font-weight:600;background:#EFF3EE;}

  table{
    width:100%;
    border-collapse:collapse;
    background:#fff;
    border:1px solid var(--line);
    border-radius:10px;
    overflow:hidden;
    font-size:13px;
  }
  thead th{
    background:var(--accent);
    color:#fff;
    text-align:left;
    padding:10px 12px;
    font-family:'Space Grotesk',sans-serif;
    font-weight:500;
    font-size:12.5px;
  }
  tbody td{
    padding:9px 12px;
    border-top:1px solid var(--line);
    vertical-align:top;
  }
  tbody tr:nth-child(even){background:#FBF8F1;}
  .why{color:var(--muted);font-size:12px;}
  .tag{
    display:inline-block;font-size:11px;padding:2px 8px;border-radius:100px;
    font-family:'Space Grotesk',sans-serif;
  }
  .tag.assoc{background:#E6ECE3;color:var(--accent);}
  .tag.agg{background:#F5E6D3;color:var(--accent2);}
  .tag.comp{background:#F0DEDE;color:var(--strike);}
  .tag.assocclass{background:#E3DCF0;color:#5B3B96;}

  .legend{
    display:flex;gap:26px;flex-wrap:wrap;font-size:12.5px;color:var(--muted);margin:14px 0 20px;
  }
  .diagram-wrap{
    background:#fff;
    border:1px solid var(--line);
    border-radius:10px;
    padding:30px 20px;
    overflow-x:auto;
  }
  .mermaid{min-width:1500px;}
  footer{font-size:12px;color:var(--muted);}
</style>
</head>
<body>
<div class="wrap">

<header>
  <p class="kicker">Minha Refeição — Modelo de Domínio</p>
  <h1>Diagrama de Classes de Domínio</h1>
  <p>Cenário de Uso: <b>Assinar Plano de Refeições</b>. Construído aplicando o método de 10 passos do Material de Apoio da Semana 08 (Método de Construção de Diagrama de Classes de Domínio), a partir do texto do Fluxo Principal do cenário de uso.</p>
</header>

<section>
  <span class="step-tag">Passos 1–3</span>
  <h2>Leitura do cenário e substantivos candidatos a classe</h2>
  <p class="step-desc">Substantivos grifados no texto do Fluxo Principal (passos 1 a 32 do cenário "Assinar Plano de Refeições"), listados como candidatos iniciais a classe.</p>
  <div class="noun-cloud">
    <span class="noun">Assinante</span>
    <span class="noun">Sistema</span>
    <span class="noun">celular</span>
    <span class="noun">código de confirmação</span>
    <span class="noun">planos de assinatura</span>
    <span class="noun">quantidade de refeições</span>
    <span class="noun">periodicidade de entrega</span>
    <span class="noun">valor</span>
    <span class="noun">preferências alimentares</span>
    <span class="noun">pratos principais</span>
    <span class="noun">cardápio</span>
    <span class="noun">acompanhamentos</span>
    <span class="noun">sobremesas</span>
    <span class="noun">pedido</span>
    <span class="noun">composição do pedido</span>
    <span class="noun">endereço de entrega</span>
    <span class="noun">status da assinatura</span>
    <span class="noun">assinatura</span>
    <span class="noun">pagamento</span>
    <span class="noun">dados do cartão de crédito</span>
    <span class="noun">autorização do pagamento</span>
    <span class="noun">Operadora de Cartão de Crédito</span>
    <span class="noun">protocolo</span>
    <span class="noun">mensagem de confirmação</span>
    <span class="noun">previsão da primeira entrega</span>
  </div>
</section>

<section>
  <span class="step-tag">Passo 4</span>
  <h2>Eliminação, agrupamento e refinamento</h2>
  <p class="step-desc">Cada candidato foi analisado: descartado (irrelevante/construção de implementação), agrupado em sinônimo (mesmo conceito) ou mantido como classe de domínio.</p>
  <table>
    <thead><tr><th>Substantivo</th><th>Decisão</th><th>Justificativa</th></tr></thead>
    <tbody>
      <tr><td>Sistema</td><td><span class="tag comp">Descartado</span></td><td class="why">Representa o próprio software (ator/fronteira), não é um conceito do domínio de negócio.</td></tr>
      <tr><td>código de confirmação</td><td><span class="tag comp">Descartado</span></td><td class="why">Detalhe do mecanismo de autenticação (implementação), não é um conceito persistente do domínio.</td></tr>
      <tr><td>composição do pedido</td><td><span class="tag comp">Descartado (redundante)</span></td><td class="why">Mesmo conceito de "Pedido" — não é uma classe separada.</td></tr>
      <tr><td>status da assinatura</td><td><span class="tag comp">Descartado (vira atributo)</span></td><td class="why">É uma propriedade de <b>Assinatura</b>, não uma classe própria.</td></tr>
      <tr><td>autorização do pagamento</td><td><span class="tag comp">Descartado (vira atributo)</span></td><td class="why">É uma propriedade (status) de <b>Pagamento</b>.</td></tr>
      <tr><td>mensagem de confirmação</td><td><span class="tag comp">Descartado</span></td><td class="why">É uma saída/apresentação do sistema, não uma entidade persistente do domínio.</td></tr>
      <tr><td>previsão da primeira entrega</td><td><span class="tag comp">Descartado (vira atributo)</span></td><td class="why">O cenário não detalha um fluxo próprio de gestão de entregas recorrentes; tratado como atributo de <b>Assinatura</b>.</td></tr>
      <tr><td>pratos principais, acompanhamentos, sobremesas</td><td><span class="tag agg">Agrupados</span></td><td class="why">Mesmo conceito — "Prato" — diferenciado apenas pelo atributo <b>categoria</b>.</td></tr>
      <tr><td>quantidade de refeições, periodicidade de entrega, valor</td><td><span class="tag agg">Viram atributos</span></td><td class="why">Qualificam a classe <b>PlanoAssinatura</b>.</td></tr>
      <tr><td>dados do cartão de crédito</td><td><span class="tag agg">Especificado</span></td><td class="why">Vago no texto; especificado como classe <b>CartaoCredito</b> (número, validade, nome).</td></tr>
      <tr><td>Assinante, planos de assinatura, preferências alimentares, cardápio, pedido, endereço de entrega, assinatura, pagamento, Operadora de Cartão de Crédito, protocolo</td><td><span class="tag assoc">Mantidos</span></td><td class="why">Conceitos relevantes do domínio, com identidade e significado de negócio próprios.</td></tr>
    </tbody>
  </table>
</section>

<section>
  <span class="step-tag">Passo 5</span>
  <h2>Dicionário de Classes</h2>
  <p class="step-desc">Descrição breve do significado de cada classe candidata final.</p>
  <table>
    <thead><tr><th>Classe</th><th>Descrição</th></tr></thead>
    <tbody>
      <tr><td><b>Assinante</b></td><td>Pessoa que contrata um plano de refeições na plataforma Minha Refeição.</td></tr>
      <tr><td><b>PreferenciaAlimentar</b></td><td>Restrição/preferência alimentar do assinante (ex.: vegetariana, tradicional, sem lactose).</td></tr>
      <tr><td><b>PlanoAssinatura</b></td><td>Oferta comercial contratável, com quantidade de refeições, periodicidade de entrega e valor.</td></tr>
      <tr><td><b>Assinatura</b></td><td>Contrato ativo entre o assinante e um plano, com status, protocolo e previsão de entrega.</td></tr>
      <tr><td><b>Pedido</b></td><td>Conjunto de refeições selecionadas pelo assinante dentro de uma assinatura.</td></tr>
      <tr><td><b>ItemPedido</b></td><td>Associação entre um Pedido e um Prato, com a quantidade escolhida (classe associativa).</td></tr>
      <tr><td><b>Prato</b></td><td>Item do cardápio (prato principal, acompanhamento ou sobremesa).</td></tr>
      <tr><td><b>Cardapio</b></td><td>Conjunto de pratos disponíveis em um período.</td></tr>
      <tr><td><b>EnderecoEntrega</b></td><td>Endereço para onde as marmitas serão entregues.</td></tr>
      <tr><td><b>Pagamento</b></td><td>Registro da cobrança da assinatura, com valor, status e data.</td></tr>
      <tr><td><b>CartaoCredito</b></td><td>Meio de pagamento informado pelo assinante.</td></tr>
      <tr><td><b>OperadoraCartaoCredito</b></td><td>Ator/entidade externa responsável por autorizar o pagamento.</td></tr>
    </tbody>
  </table>
</section>

<section>
  <span class="step-tag">Passos 6–8</span>
  <h2>Associações: nome, sentido de leitura e multiplicidades</h2>
  <p class="step-desc">Para cada par de classes com relação no mundo real, foi identificado o verbo que nomeia a associação e a multiplicidade nas duas extremidades.</p>
  <table>
    <thead><tr><th>Classe A</th><th>Mult. A</th><th>Associação (sentido de leitura)</th><th>Mult. B</th><th>Classe B</th></tr></thead>
    <tbody>
      <tr><td>Assinante</td><td>1</td><td>→ contrata →</td><td>0..*</td><td>Assinatura</td></tr>
      <tr><td>Assinante</td><td>1</td><td>→ possui →</td><td>0..*</td><td>PreferenciaAlimentar</td></tr>
      <tr><td>Assinatura</td><td>0..*</td><td>→ refere-se a →</td><td>1</td><td>PlanoAssinatura</td></tr>
      <tr><td>Assinatura</td><td>1</td><td>→ gera →</td><td>1</td><td>Pedido</td></tr>
      <tr><td>Assinatura</td><td>1</td><td>→ entrega em →</td><td>1</td><td>EnderecoEntrega</td></tr>
      <tr><td>Assinatura</td><td>1</td><td>→ gera →</td><td>0..1</td><td>Pagamento</td></tr>
      <tr><td>Pedido</td><td>1</td><td>→ contém →</td><td>1..*</td><td>ItemPedido</td></tr>
      <tr><td>ItemPedido</td><td>0..*</td><td>→ refere-se a →</td><td>1</td><td>Prato</td></tr>
      <tr><td>Cardapio</td><td>1</td><td>→ disponibiliza →</td><td>0..*</td><td>Prato</td></tr>
      <tr><td>Pagamento</td><td>0..*</td><td>→ realizado com →</td><td>1</td><td>CartaoCredito</td></tr>
      <tr><td>Pagamento</td><td>0..*</td><td>→ autorizado por →</td><td>1</td><td>OperadoraCartaoCredito</td></tr>
    </tbody>
  </table>
</section>

<section>
  <span class="step-tag">Passo 9</span>
  <h2>Análise de agregação / composição</h2>
  <p class="step-desc">Aplicação da semântica "todo/parte": composição quando a parte não tem sentido de existir sem o todo (mesmo ciclo de vida); agregação quando a parte pode existir e ser compartilhada independentemente do todo.</p>
  <table>
    <thead><tr><th>Relação</th><th>Tipo</th><th>Justificativa</th></tr></thead>
    <tbody>
      <tr><td>Assinatura — Pedido</td><td><span class="tag comp">Composição</span></td><td class="why">Um Pedido só existe no contexto de uma Assinatura; se a assinatura é excluída, o pedido não faz sentido isolado.</td></tr>
      <tr><td>Pedido — ItemPedido</td><td><span class="tag comp">Composição</span></td><td class="why">ItemPedido não existe sem o Pedido ao qual pertence.</td></tr>
      <tr><td>Assinatura — Pagamento</td><td><span class="tag comp">Composição</span></td><td class="why">O registro de pagamento é parte do ciclo de vida da assinatura específica.</td></tr>
      <tr><td>Assinante — PreferenciaAlimentar</td><td><span class="tag comp">Composição</span></td><td class="why">As preferências só têm sentido vinculadas a um assinante específico.</td></tr>
      <tr><td>Assinatura — EnderecoEntrega</td><td><span class="tag agg">Agregação</span></td><td class="why">O endereço pode existir/ser reaproveitado independentemente de uma assinatura específica.</td></tr>
      <tr><td>Cardapio — Prato</td><td><span class="tag agg">Agregação</span></td><td class="why">Um Prato pode existir e ser referenciado em outros cardápios/períodos, não pertence exclusivamente a um.</td></tr>
      <tr><td>Assinatura — PlanoAssinatura</td><td><span class="tag assoc">Associação simples</span></td><td class="why">O Plano existe de forma independente e é reutilizado por muitas assinaturas.</td></tr>
      <tr><td>ItemPedido — Prato</td><td><span class="tag assoc">Associação simples</span></td><td class="why">O Prato é apenas referenciado pelo item do pedido.</td></tr>
      <tr><td>Pagamento — CartaoCredito / OperadoraCartaoCredito</td><td><span class="tag assoc">Associação simples</span></td><td class="why">Entidades externas apenas referenciadas no pagamento.</td></tr>
    </tbody>
  </table>
</section>

<section>
  <span class="step-tag">Passo 10</span>
  <h2>Modelo refinado — Diagrama de Classes de Domínio</h2>
  <p class="step-desc">Versão final do diagrama, já incorporando as decisões dos passos anteriores.</p>
  <div class="legend">
    <span>—— Associação simples</span>
    <span>◇—— Agregação</span>
    <span>◆—— Composição</span>
    <span>«classe associativa» — atributos próprios da associação</span>
  </div>
  <div class="diagram-wrap">
<pre class="mermaid">
classDiagram
    direction LR

    class Assinante {
        +celular
        +nome
    }

    class PreferenciaAlimentar {
        +tipo
    }

    class PlanoAssinatura {
        +tipo
        +quantidadeRefeicoes
        +periodicidade
        +valor
    }

    class Assinatura {
        +status
        +numeroProtocolo
        +dataContratacao
        +previsaoPrimeiraEntrega
    }

    class Pedido {
        +status
        +dataCriacao
    }

    class ItemPedido {
        <<classe associativa>>
        +quantidade
    }

    class Prato {
        +nome
        +categoria
        +descricao
    }

    class Cardapio {
        +semanaVigencia
    }

    class EnderecoEntrega {
        +rua
        +numero
        +cidade
        +cep
        +complemento
    }

    class Pagamento {
        +valor
        +status
        +dataPagamento
    }

    class CartaoCredito {
        +numero
        +validade
        +nomeImpresso
    }

    class OperadoraCartaoCredito {
        +nome
    }

    Assinante "1" --> "0..*" Assinatura : contrata
    Assinante "1" *-- "0..*" PreferenciaAlimentar : possui
    Assinatura "0..*" --> "1" PlanoAssinatura : refere-se a
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" o-- "1" EnderecoEntrega : entrega em
    Assinatura "1" *-- "0..1" Pagamento : gera
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --> "1" Prato : refere-se a
    Cardapio "1" o-- "0..*" Prato : disponibiliza
    Pagamento "0..*" --> "1" CartaoCredito : realizado com
    Pagamento "0..*" --> "1" OperadoraCartaoCredito : autorizado por
</pre>
  </div>
</section>

<footer>
  Método aplicado: Material de Apoio — Semana 08 — Método de Construção de Diagrama de Classes de Domínio (BLAHA &amp; RUMBAUGH, 2006; BOOCH, 2007), Disciplina de Projeto de Software.
</footer>

</div>
<script>
  mermaid.initialize({ startOnLoad: true, theme: 'base', themeVariables: {
    primaryColor: '#F3EFE3',
    primaryTextColor: '#1F241F',
    primaryBorderColor: '#2B4B3C',
    lineColor: '#2B4B3C',
    tertiaryColor: '#FBF8F1',
    fontFamily: 'Inter, sans-serif'
  }});
</script>
</body>
</html>