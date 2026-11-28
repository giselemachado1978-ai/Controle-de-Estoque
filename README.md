# Agente de Consulta de Estoque Inteligente com LangGraph & n8n

Este projeto demonstra a implementação de um agente inteligente para análise e consulta de estoque, utilizando **LangGraph** para orquestração de estados e controle de fluxo, e uma estrutura complementar integrada ao **n8n** para automação de alertas de segurança.

## 🚀 Funcionalidades

- **Roteamento Inteligente de Intenção**: Identifica se o usuário precisa de informações de um produto específico (chamada de API) ou uma explicação de conceito técnico (resposta imediata).
- **Fallback Resiliente**: Caso a API de estoque esteja fora do ar, o sistema conta com um banco mockado local para garantir a continuidade da operação.
- **Ciclo de Segurança (Prevenção de Loops)**: Mecanismo de parada caso o grafo exceda o número aceitável de iterações.
- **Automação com n8n**: Exportação de arquivo JSON pronto para ser importado no n8n para alertar canais ou e-mails sobre estoque crítico.

## 🛠️ Arquitetura do Grafo (LangGraph)

O fluxo de execução segue as seguintes etapas estruturadas:

1. **`classificador`**: Analisa a pergunta utilizando regras/regex para extrair IDs de produtos e decidir o próximo nó.
2. **`consultador_api`**: Faz a requisição HTTP ou aciona o fallback com dados fictícios.
3. **`gerador_resposta`**: Consolida os dados e apresenta um relatório formatado ao usuário final.

---

## 📊 Estrutura do Arquivo de Alerta n8n
O arquivo gerado `workflow_n8n.json` pode ser importado diretamente no n8n. Ele configura:
- Um **Webhook** de entrada para receber dados do produto.
- Um nó **If (Condicional)** para verificar se a quantidade atual está abaixo do estoque mínimo.
- Um nó de **Notificação (E-mail)** para alertas automáticos.
```


