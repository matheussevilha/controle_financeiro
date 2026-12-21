<img src="assets/banner.png" alt="controle_financeiro" width="100%">

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/Google_Sheets-34A853?style=flat-square&logo=googlesheets&logoColor=white" alt="Google Sheets">
</p>

API em **FastAPI** que recebe o texto das notificações do banco (compra no crédito, Pix enviado e Pix recebido), extrai o valor e a data e registra cada movimentação numa planilha do **Google Sheets**. Assim o controle de gastos se atualiza sozinho, sem digitar nada.

## Como funciona

```mermaid
flowchart LR
    N[Notificação do banco<br/>no celular] -->|POST /webhook| A[API FastAPI]
    A -->|regex: tipo, valor, data| A
    A -->|nova linha| S[(Google Sheets<br/>BalançoFinanceiro)]
```

1. Um serviço externo (por exemplo, uma automação no celular) envia o texto da notificação para `POST /webhook`.
2. A API identifica o tipo de movimentação (crédito, Pix enviado ou Pix recebido), o valor e a data, com expressões regulares.
3. Uma nova linha é adicionada na aba `BalançoFinanceiro` da planilha: data, classificação, valor e se é entrada ou saída.

## Como rodar

Variáveis de ambiente:

| Variável | O que é |
|---|---|
| `GOOGLE_CREDENTIALS` | JSON da conta de serviço do Google com acesso à planilha |
| `ID_DA_PLANILHA` | ID da planilha no Google Sheets |

```bash
pip install -r requirements.txt
fastapi dev main.py
```

## Exemplo

```bash
curl -X POST http://localhost:8000/webhook \
  -H "Content-Type: application/json" \
  -d '{"notificacao": "Compra aprovada de R$ 45,90 em 18/12/2026"}'
```

## Próximos passos

- Proteger o endpoint com um token de autenticação
- Testes automatizados para os formatos de notificação
