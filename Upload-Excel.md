# ENDPOINT SEGUIDO DA RESPOSTA ENVIADA AO FRONT

## PROJETO
**get (captura todos os projetos criados) -> localhost:5000/projeto/listar**

`[
    {
        "nome": "1. UAV Design",
        "data_inicio": "2023-09-21",
        "data_final": "2024-09-21",
        "engenheiroChefe": {
            "engenheiro_chefe_id": 1,
            "nome": "Engenheiro Chefe 1"
        },
        "id": 1
    }
]`

**put (atualiza qualquer dado de um projeto) -> localhost:5000/projeto/atualizar/{id}**

``

## PACOTES
**post (para onde se envia o excel) -> localhost:5000/upload/criarWBS**

`[{"wbe":" 1.1 Air Vehicle","valor":400300.0,"hh":4000.0,"projeto":{"nome":"1. UAV Design","data_inicio":"2023-09-21","data_final":"2024-09-21","engenheiroChefe":{"engenheiro_chefe_id":1,"nome":"Engenheiro Chefe 1"},"id":1},"id":1},{"wbe":"    1.1.1 Airframe","valor":100100.0,"hh":1000.0,"projeto":{"nome":"1. UAV Design","data_inicio":"2023-09-21","data_final":"2024-09-21","engenheiroChefe":{"engenheiro_chefe_id":1,"nome":"Engenheiro Chefe 1"},"id":1},"id":2},{"wbe":"    1.1.2 Propulsion","valor":100100.0,"hh":1000.0,"projeto":{"nome":"1. UAV Design","data_inicio":"2023-09-21","data_final":"2024-09-21","engenheiroChefe":{"engenheiro_chefe_id":1,"nome":"Engenheiro Chefe 1"},"id":1},"id":3},{"wbe":"    1.1.3 Communications","valor":200100.0,"hh":2000.0,"projeto":{"nome":"1. UAV Design","data_inicio":"2023-09-21","data_final":"2024-09-21","engenheiroChefe":{"engenheiro_chefe_id":1,"nome":"Engenheiro Chefe 1"},"id":1},"id":4},{"wbe":" 1.2 Payload","valor":300800.0,"hh":3000.0,"projeto":{"nome":"1. UAV Design","data_inicio":"2023-09-21","data_final":"2024-09-21","engenheiroChefe":{"engenheiro_chefe_id":1,"nome":"Engenheiro Chefe 1"},"id":1},"id":5},{"wbe":" 1.3 Ground Segment","valor":300750.0,"hh":3000.0,"projeto":{"nome":"1. UAV Design","data_inicio":"2023-09-21","data_final":"2024-09-21","engenheiroChefe":{"engenheiro_chefe_id":1,"nome":"Engenheiro Chefe 1"},"id":1},"id":6}]`

**get (captura todos os pacotes pelo id do projeto) -> localhost:5000/upload/listarWBS/{id}**

`{
    "wbe": " 1.1 Air Vehicle",
    "valor": 400300.0,
    "hh": 4000.0,
    "projeto": {
        "nome": "1. UAV Design",
        "data_inicio": "2023-09-21",
        "data_final": "2024-09-21",
        "engenheiroChefe": {
            "engenheiro_chefe_id": 1,
            "nome": "Engenheiro Chefe 1"
        },
        "id": 1
    },
    "id": 1
}`

## LIDER DE PROJETO

**get (captura todos os lideres de projeto cadastrados) -> localhost:5000/lider/listar**

`[
    {
        "lider_de_projeto_id": 1,
        "nome": "Líder de Projeto 1"
    },
    {
        "lider_de_projeto_id": 2,
        "nome": "Líder de Projeto 2"
    }
]`


