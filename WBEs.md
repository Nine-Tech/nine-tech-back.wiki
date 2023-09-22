# WBEs

### **put  (Atualizar linha completa do WBE)  -> localhost:5000/wbe/atualizar/{wbeId}**

_EXEMPLO DE JSON ENVIADO_

`{
  "novoHH": 10.5,
  "novoValor": 1500.0,
  "novoWbe": "WBE12345",
  "novoProjetoId": 1,
  "novoLiderDeProjetoId": 2
}`

_RESPOSTA_

`{
    "wbe": "WBE12345",
    "valor": 1500.0,
    "hh": 10.5,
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
    "liderDeProjeto": {
        "lider_de_projeto_id": 2,
        "nome": "Líder de Projeto 2"
    },
    "id": 1
}`

### **post (adicionar linha WBE) -> localhost:5000/wbe/adicionarLinha**

_EXEMPLO DE JSON ENVIADO_

`{
  "wbe": "Booba",
  "valor": 1000.0,
  "hh": 10.5,
  "projeto_id": 1,
  "lider_de_projeto_id": 1
}`

_RESPOSTA_

`{
    "wbe": "Booba",
    "valor": 1000.0,
    "hh": 10.5,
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
    "liderDeProjeto": {
        "lider_de_projeto_id": 1,
        "nome": "Líder de Projeto 1"
    },
    "id": 10
}`

### **delete (deleta uma linha wbe, e retorna a planilha com a linha deletada do projeto_id) -> localhost:5000/wbe/delete/{wbeId}**

_RESPOSTA_

`{
    "tabelaNova": [
        {
            "wbe": "WBE12345",
            "valor": 1500.0,
            "hh": 10.5,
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
            "liderDeProjeto": {
                "lider_de_projeto_id": 2,
                "nome": "Líder de Projeto 2"
            },
            "id": 1
        },
        {
            "wbe": "WBE12345",
            "valor": 1500.0,
            "hh": 10.5,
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
            "liderDeProjeto": {
                "lider_de_projeto_id": 2,
                "nome": "Líder de Projeto 2"
            },
            "id": 2
        },
        {
            "wbe": "Booba",
            "valor": 1000.0,
            "hh": 10.5,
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
            "liderDeProjeto": {
                "lider_de_projeto_id": 1,
                "nome": "Líder de Projeto 1"
            },
            "id": 9
        },
        {
            "wbe": "Booba",
            "valor": 1000.0,
            "hh": 10.5,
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
            "liderDeProjeto": {
                "lider_de_projeto_id": 1,
                "nome": "Líder de Projeto 1"
            },
            "id": 10
        }
    ]
}`

### **post (lista as linhas wbes relacionadas ao projeto_id informado) -> http://localhost:5000/wbe/listarPorProjetoId**

_EXEMPLO DE JSON ENVIADO_

`{
  "projetoId": 1
}`

_RESPOSTA_

`[
    {
        "wbe": "WBE12345",
        "valor": 1500.0,
        "hh": 10.5,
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
        "liderDeProjeto": {
            "lider_de_projeto_id": 2,
            "nome": "Líder de Projeto 2"
        },
        "id": 1
    },
    {
        "wbe": "WBE12345",
        "valor": 1500.0,
        "hh": 10.5,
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
        "liderDeProjeto": {
            "lider_de_projeto_id": 2,
            "nome": "Líder de Projeto 2"
        },
        "id": 2
    },
    {
        "wbe": "Booba",
        "valor": 1000.0,
        "hh": 10.5,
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
        "liderDeProjeto": {
            "lider_de_projeto_id": 1,
            "nome": "Líder de Projeto 1"
        },
        "id": 9
    },
    {
        "wbe": "Booba",
        "valor": 1000.0,
        "hh": 10.5,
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
        "liderDeProjeto": {
            "lider_de_projeto_id": 1,
            "nome": "Líder de Projeto 1"
        },
        "id": 10
    }
]`