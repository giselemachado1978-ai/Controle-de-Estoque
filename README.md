# Controle-de-Estoque
Controle de Estoque - Agente de IA 

PROBLEMA, INTERAÇÃO COM API E SAÍDA
Objetivo: construir agente para receber solicitações relacionadas à disponibilidade e à situação do estoque de produto. A solução consulta informações de produtos, analisa as quantidades disponíveis e os níveis mínimos de estoque, identificando situações que exigem atenção. Além disso, produz respostas úteis e verificáveis, fundamentadas nos dados consultados, sem inventar informações ou executar operações não autorizadas e trata solicitações ambíguas, produtos inexistentes ou situações fora do escopo de maneira controlada.

TESTES MÍNIMOS
Os três cenários de teste abaixo foram implementados:

1. Análise de estoque
Consulta um produto existente, identifica a quantidade disponível e verifica sua situação em relação ao estoque mínimo.
2. Produto inexistente
Consulta um código não cadastrado e trata adequadamente a ausência de informações.
3. Comportamento alternativo
Responde a uma pergunta conceitual sobre estoque sem realizar consulta desnecessária à API.

LLM E ORQUESTRAÇÃO COM LANGGRAPH
O fluxo principal da aplicação é implementado utilizando Python e LangGraph, contemplando:
Utilização de um LLM para interpretar solicitações e participar das decisões do agente.
Definição de um estado compartilhado para transportar informações entre as etapas.
Implementação de nós e transições para controlar a execução.
Transição condicional, permitindo ao agente decidir entre utilizar uma ferramenta e seguir outro caminho de execução.
Definição de uma condição de encerramento, evitando execuções indefinidas.

AUTOMAÇÃO COMPLEMENTAR COM N8N
Cria o arquivo Json que pode ser importado para configuração dos alertas de nivel de estoque crítico.


