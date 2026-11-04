# SolarCheck

Protótipo do MVP de um simulador de viabilidade de energia solar residencial. A pessoa informa o CEP e o consumo mensal e vê a potência em kWp, a quantidade de módulos, o custo estimado, a economia na conta de luz e o payback.

O protótipo foi feito para o perfil **proprietário de imóvel residencial**.

## Como executar

Baixe o `index.html` e abra no navegador. Não há instalação nem backend.

## Fontes de dados

Os serviços são abertos, gratuitos e não exigem credenciais:

- [ViaCEP](https://viacep.com.br): endereço a partir do CEP
- [Nominatim / OpenStreetMap](https://nominatim.openstreetmap.org): latitude e longitude
- [NASA POWER](https://power.larc.nasa.gov): irradiação solar

## Requisitos atendidos

| Prioridade | Requisitos |
|---|---|
| Alta | RF01 a RF07, RNF03, RN01, RN02, RN04 |
| Média | RF08, RF09, RNF01, RNF02, RN03, RN05 |
| Baixa | RNF04 |

A exportação do resumo (RF10, prioridade baixa) não faz parte deste MVP.

## Para demonstrar

O **Painel de avaliação do protótipo**, no fim da página, alterna entre APIs reais e dados de exemplo, simula falhas dos serviços e indica onde demonstrar cada requisito.

## Limitações

- As tabelas de tarifa e de custo por kWp são **ilustrativas e não oficiais**.
- O resultado é uma estimativa inicial e não substitui o orçamento de um instalador.
