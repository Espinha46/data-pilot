# Data Pilot

Painel de vendas em Python que também conversa. Você pergunta em português, o modelo escolhe qual função chamar e o pandas faz a conta. A regra é simples: **o Python calcula, a IA só explica**.

Projeto do desafio da DIO (formação Santander, Dados com Python e IA).

## De onde vêm os dados

Os dados de vendas são fictícios. O app gera a planilha na primeira execução com o `scripts/gerar_vendas.py`, usando semente fixa. Ela vem suja de propósito: data em dois formatos, status escrito de vários jeitos e pedido duplicado. O app limpa tudo e salva uma versão tratada, com separador `;` e vírgula decimal.

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate        # Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env        # Linux/Mac: cp .env.example .env
streamlit run app.py
```

No `.env`, coloque sua chave do [OpenRouter](https://openrouter.ai/keys). O modelo padrão é o `openrouter/free`. Sem chave, o painel funciona, só o chat fica desligado.

Testes: `python -m unittest -v`

## Ferramentas que o modelo pode chamar

| Ferramenta | O que devolve |
| --- | --- |
| `receita_total` | Receita dos pedidos concluídos |
| `total_pedidos` | Quantidade de pedidos concluídos |
| `ticket_medio` | Média por pedido |
| `clientes_unicos` | Clientes diferentes |
| `receita_por_cliente` | Média por cliente |
| `taxa_cancelamento` | % de pedidos cancelados |
| `receita_mensal` | Receita mês a mês |
| `top_cidades` | Cidades que mais vendem |

Todas aceitam `categoria`, `inicio` e `fim`.

## Melhorias que fiz

- Métrica de receita média por cliente
- Gráfico das 5 cidades que mais vendem
- Perguntas por período ("quanto vendeu em março?")
