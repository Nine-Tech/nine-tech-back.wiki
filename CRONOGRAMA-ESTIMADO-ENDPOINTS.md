CRIAR CRONOGRAMA PLANEJADO - **POST** [http://localhost:5000/cronograma/criar]

Modelo de JSON que precisa ser enviado:

```
{
  "porcentagens": [0, 0, 0, 0, 10, 20, 30, 40, 50, 60, 85, 100], 
  "projeto": {
    "id": 2
  }
}
```

MOSTRAR CRONOGRAMA POR ID DE PROJETO - **GET** [http://localhost:5000/cronograma/{projetoId}]

Retorna um array com as porcentagens estimadas daquele projeto:
```
[
    0,
    0,
    0,
    0,
    10,
    20,
    30,
    40,
    50,
    60,
    70,
    100
]
```

DELETAR CRONOGRAMAS POR ID DE PROJETO - **DELETE** [http://localhost:5000/cronograma/deletar/{projetoId}]

Possíveis retornos: 'Cronogramas do projeto foram deletados com sucesso.'

ATUALIZAR CRONOGRAMA - **PUT** [http://localhost:8080/cronograma/atualizar]

```
{
  "porcentagens": [0, 0, 0, 0, 10, 20, 30, 40, 50, 60, 80, 100], 
  "projeto": {
    "id": 2
  }
}
```
