# Controle Financeiro

API em **FastAPI** que recebe o texto das notificações do banco (compra no crédito, Pix enviado e Pix recebido), extrai o valor e a data e registra cada movimentação numa planilha do **Google Sheets**. Assim o controle de gastos se atualiza sozinho, sem digitar nada.

## Como funciona

1. Um serviço externo (por exemplo, uma automação no celular) envia o texto da notificação para `POST /webhook`.
2. A API identifica o tipo de movimentação (crédito, Pix enviado ou Pix recebido), o valor e a data, com expressões regulares.
3. Uma nova linha é adicionada na aba `BalançoFinanceiro` da planilha: data, classificação, valor e se é entrada ou saída.

## Tecnologias

Python · FastAPI · Pydantic · gspread · Google Sheets API (conta de serviço)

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
