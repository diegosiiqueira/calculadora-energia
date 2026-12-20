# Calculadora de Energia para o Comércio

Calculadora web gratuita que mostra quanto um pequeno comércio gasta de energia por ano e quanto economiza desligando os equipamentos fora do horário.

**Acesse:** https://diegosiiqueira.github.io/calculadora-energia/

## Contexto

Projeto da Atividade Extensionista 4 do curso de Análise e Desenvolvimento de Sistemas (Gran Faculdade), alinhado ao **ODS 12 — Consumo e Produção Responsáveis**, meta **12.2**: alcançar a gestão sustentável e o uso eficiente dos recursos naturais até 2030.

A calculadora foi aplicada primeiro numa loja de moda masculina em Pelotas/RS e depois compartilhada com outros comerciantes da cidade.

## Como funciona

1. Informe o valor do kWh (da conta de luz) e os dias de funcionamento por semana.
2. Adicione os equipamentos da loja, com a potência em watts, a quantidade e as horas ligadas por dia, hoje e depois da mudança de hábito.
3. Veja o consumo anual, o custo e a economia em kWh e em reais.

Cálculo, para cada equipamento:

```
kWh por ano    = potência (W) × quantidade × horas por dia × dias por ano ÷ 1000
dias por ano   = dias por semana × 365 ÷ 7
economia (R$)  = (kWh hoje − kWh depois) × valor do kWh
```

## Tecnologia

- Página estática: HTML, CSS e JavaScript puro, em um único arquivo (`index.html`).
- Todo o cálculo roda no navegador. Não há servidor nem banco de dados, e nenhum dado é enviado: a lista fica salva só no navegador de quem usa.
- Publicada no GitHub Pages, sem custo de hospedagem.

## Autor

Diego Genske Siqueira — Pelotas/RS
