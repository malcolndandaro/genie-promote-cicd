# Glossário do Domínio — Vendas

Este documento define os termos de negócio do domínio de **vendas** usado nos
Genie Spaces de produção. Um Genie Space promovido para produção deve usar estes conceitos de forma
consistente com as definições abaixo. É um domínio de amostra, ilustrativo — um fork adapta estes
conceitos ao seu próprio domínio.

## Conceitos centrais

- **Venda**: registro de uma transação comercial de um produto para um cliente, com valor e data.
  É o fato central do domínio.
- **Cliente**: a empresa (pessoa jurídica) que realizou a compra. Identificada por **CNPJ**
  (identificador de empresa — dado de negócio, NÃO é PII de pessoa física).
- **Produto**: o item comercializado, classificado por **categoria** (ex.: Eletrônicos, Vestuário,
  Alimentos). Modelado na dimensão `dim_produto`.
- **Categoria**: o agrupamento de produtos usado nas análises de volume. Modelada como atributo de
  `dim_produto`.

## Camada Diamond (gold) — tabelas autoritativas

Os Genie Spaces de produção devem consultar SOMENTE a camada **diamond** (gold) do catálogo
`prod_vendas`. As tabelas canônicas:

- `prod_vendas.diamond.fato_vendas` — fato central: um registro por venda, com valor,
  data, cliente, produto. Grão: venda.
- `prod_vendas.diamond.dim_cliente` — dimensão de clientes (CNPJ, razão social, situação).
- `prod_vendas.diamond.dim_produto` — dimensão de produtos (categoria, descrição).

Nunca referenciar camadas bronze/silver diretamente em um espaço de produção — o consumo de negócio
é sempre pela diamond, que já aplica as regras de qualidade e conformidade.

## Métricas comuns (definições consistentes)

- **Volume de vendas**: soma de `valor` em `fato_vendas`, geralmente agrupada por categoria
  (`dim_produto`) ou por período.
- **Ticket médio**: `valor` médio por venda em um recorte.
- Ao responder perguntas de volume, prefira agrupar por dimensão de negócio (categoria, cliente,
  período) e sempre deixar claro o período/filtro aplicado.
