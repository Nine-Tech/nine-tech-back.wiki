CRIAR CRONOGRAMA PLANEJADO - **POST** [http://localhost:5000/cronograma/criar]

Modelo de JSON que precisa ser enviado:

```
{
    "projeto": {
        "id": 4
    },
    "porcentagens": [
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            96,
            100
        ]
    ]
}
```

MOSTRAR CRONOGRAMA POR ID DE PROJETO - **GET** [http://localhost:5000/cronograma/cronograma-por-wbe/{idProjeto}]

Retorna um array com as porcentagens estimadas daquele projeto para cada ID de WBE:
```
{
    "1": {
        "porcentagens": [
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
            85,
            100
        ],
        "nome": " 1.1 Air Vehicle"
    },
    "2": {
        "porcentagens": [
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
            85,
            100
        ],
        "nome": "    1.1.1 Airframe"
    },
    "3": {
        "porcentagens": [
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
            85,
            100
        ],
        "nome": "    1.1.2 Propulsion"
    },
    "4": {
        "porcentagens": [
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
            85,
            100
        ],
        "nome": "    1.1.3 Communications"
    },
    "5": {
        "porcentagens": [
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
            85,
            100
        ],
        "nome": " 1.2 Payload"
    },
    "6": {
        "porcentagens": [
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
            96,
            100
        ],
        "nome": " 1.3 Ground Segment"
    }
}
```

DELETAR CRONOGRAMAS POR ID DE PROJETO - **DELETE** [http://localhost:5000/cronograma/deletar/{projetoId}]

Possíveis retornos: 'Cronogramas do projeto foram deletados com sucesso.'

ATUALIZAR CRONOGRAMA - **PUT** [http://localhost:8080/cronograma/atualizar]

```
{
    "projeto": {
        "id": 4
    },
    "porcentagens": [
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            85,
            100
        ],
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
            100,
            100,
            100
        ]
    ]
}
```
