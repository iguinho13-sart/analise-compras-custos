
<img width="1230" height="880" alt="dashboard" src="https://github.com/user-attachments/assets/9dd17726-da62-4ff1-8e35-7934f5029ce0" />
# Análise de Compras e Redução de Custos

Projeto de portfólio em Ciência de Dados que simula um ano de compras de
insumos e mostra quanto uma empresa poderia economizar escolhendo o
fornecedor mais barato.

## Problema de negócio
Pequenas diferenças de preço entre fornecedores passam despercebidas em
cada compra, mas somadas ao longo do ano podem representar um valor alto.
Este projeto quantifica essa diferença e mostra onde negociar primeiro.

## Dados
Dados **fictícios** gerados em Python (600 compras, 6 insumos e 3 fornecedores
em 2024), inspirados na rotina de compras e cotações que vivencio profissionalmente.
Nenhum dado real ou confidencial foi utilizado. O sorteio usa `np.random.seed(42)`
para que qualquer pessoa reproduza exatamente os mesmos resultados.

## Ferramentas
- Python (Pandas e NumPy) no Google Colab
- Looker Studio (Data Studio) para o dashboard
- GitHub para versionamento

## Método
1. Geração dos dados fictícios de compras.
2. Gasto por mês e preço médio por insumo e fornecedor.
3. Cálculo da economia potencial: (preço pago − menor preço médio do
   insumo) × quantidade.
4. Criação do dashboard.

## Principais resultados
- Gasto total no ano: cerca de **R$ 1,4 milhão**.
- O Fornecedor A cobra cerca de **20% a mais** que o C nos mesmos produtos.
- Economia potencial: **R$ 124.314,68** no ano (cerca de 9% do gasto).
- Cerca de **dois terços** dessa economia estão em três insumos:
  uniformes, sacos de lixo e luvas.

## Dashboard
[Acesse o dashboard](https://datastudio.google.com/reporting/c1fee40a-f3cd-4cae-a6ec-b1dbd13be906 )

<img width="1230" height="880" alt="dashboard" src="https://github.com/user-attachments/assets/9dd17726-da62-4ff1-8e35-7934f5029ce0" />.



## Limitações
A economia é um **limite máximo teórico**. Na prática, é preciso avaliar prazo
de entrega, qualidade e capacidade do fornecedor mais barato antes de trocar.

## O que aprendi
eu aprendi que dados faz nos evitar erros ao longo prazo, que panda e criação de dashboard facilita nossa visão geral sobre todos os dados que foram criados. 
## Autor
Igor Sousa Sartorello- www.linkedin.com/in/igor-sartorello-96b19926a]
