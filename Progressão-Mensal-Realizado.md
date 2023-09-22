# ENDPOINT SEGUIDO DA RESPOSTA ENVIADA AO FRONT

## LISTAGEM PROGRESSÃO MENSAL
**get (captura todas as progressões mensais criadas) -> localhost:5000/progressaomensal**

## CADASTRAR PROGRESSÃO MENSAL
**post (envia para o banco a progressão mensal criado) -> localhost:5000/progressaomensal/cadastrar**
### COMO ENVIAR?
* peso(peso da atividade em fibonacci) é obrigatório!
* execucao por padrão é 0 - false, mas pode ser alterado ao cadastrar, colocando como 1 ou true 
* data não é obrigatório, mas pode adicionar
#### ENVIANDO PELO POSTMAN:
{
  "peso": "8",
  "data": "2023-02-01"
}
#### RESPOSTA:
{
    "id": 7,
    "peso": "8",
    "execucao": false,
    "data": "2023-02-01"
}

## LISTAGEM PROGRESSÃO MENSAL REALIZADO ESPECIFICO
**get (captura a progressão mensal criada em especifico pelo id) -> localhost:5000/progressaomensal/{id}**

## DELETAR ALGUMA PROGRESSÃO MENSAL EM ESPECIFICO
**delete (deleta a progressão mensal criada em especifico pelo id) -> localhost:5000/progressaomensal/{id}**

## ATUALIZA PROGRESSÃO MENSAL EM ESPECIFICO
**put (atualiza as informações fornecidas, que foram criadas na progressão mensal, pelo id) -> localhost/progressaomensal/{id}
### COMO ENVIAR?
* peso(peso da atividade em fibonacci) não é obrigatório, pois você já fez o cadastro no post!
* execucao por padrão é 0 - false, mas pode ser alterado ao cadastrar, colocando como 1 ou true
### ENVIANDO PELO POSTMAN:
{
  "peso": 8,
  "execucao": 1
}
### RESPOSTA:
{
    "id": 5,
    "peso": "8",
    "execucao": true,
    "data": "2021-02-01"
}

## CALCULO DO QUE FALTA NA PROGRESSÃO MENSAL REALIZADO
**get (faz o cálculo do total do projeto entregue) -> localhost:5000/progressaomensal/calculo**
### EXEMPLO:
* tenho 10 progressões mensais, todos com peso 8, nenhum feito
* atualizo a execução de 3 progressões mensais para 1 - true
* a resposta que vai vir do postman será -> 30.0, pois 30% do projeto foi realizado, faltando 70%