## Indice
* Funções
* Modelo
* Telas
* Protótipo

## Funções do APP para versão 1.0
* Cadastro de abastecimento
* Histórico de consumo de combústivel
* Relatório de gasto com combustível

## Funções para versões futuras
* Cadastro de viagens (quilometros rodados entre ponto A e B)
* Relatório de viagens: maior caminho, média de quilómetros por tempo (mês, semana)

## Entidades do modelo
* Abastecimento
  * Data: dia que foi abastecido. Criado automaticamente
  * Litros: total de litros abastecido
  * Odômetro: total de quilômetros rodados pelo veículo
  * Trip (Opcional): total de km marcados no trip.
  * Localizacao: longitude e latitude. Extraído automaticamente
  * Posto: Nome do posto do abastecimento
  * Preço pago: total em reais pago
  * Tipo de combustível: Gasolina, Alcool, Dísel, Gasolina aditivada, Outro. Pode ser adicionado outras opções
Tipo de pagamento (Opcional): Cartão, dinheiro, sodexo. Pode ser adicionado outras opções

## Telas
+ Home 
+ Cadastro de abastecimento
+ Histórico de abastecimento
+ Relatório de gasto com combustível [[link|'Requisitos da versao 1.0'/#relatórios]]

### Home
Usuário poderá ver informações do último abastecimento. Poderá abrir cadastro de abastecimento e relatórios. As informações do abastecimento serão: total pago, km/L, Data e posto. Caso não tenha dados (dois abastecimentos) para calcular km/L, ocultar informação. Caso não tenha nenhum abastecimento, mostrar botão para adicionar um abastecimento e mensagem não há abastecimentos cadastrados.

### Cadastro de abastecimento
O usuário poderá inserir o odômetro atual, tipo de combustível, preço pago, total de litros, nome do posto, tipo de pagamento e trip. O usuário poderá escolher lançar depois, adicionando uma foto da bomba.
### Histórico de abastecimentos
O usuário poderá ver todos abastecimentos feitos. A lista deverá conter data, preço combustivel, tipo de combustivel, posto. A lista estará ordenada pela data em ordem decrescente.
### Relatórios
O usuário poderá escolher os seguintes relatórios:
+ média de Km/L por intervalos
+ Postos mais baratos/mais caros
+ Gasto por tempo com combustível