# P1 — Análise de Viabilidade de IA para Atendimento Educacional

## Resumo do Caso

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual (AVA) e solicitações administrativas. Antes de iniciar qualquer desenvolvimento, a direção solicitou uma análise técnica para avaliar onde o uso de Inteligência Artificial (LLMs) é realmente adequado, onde exige supervisão humana e onde alternativas mais simples são mais seguras e econômicas.

## Objetivo do Projeto

Produzir uma recomendação técnica fundamentada em evidências sobre o uso de LLMs no atendimento educacional, diferenciando atividades de interpretação de linguagem, roteamento determinístico e decisões de alto impacto, com base em critérios explícitos de avaliação, testes com mensagens fictícias e análise de riscos éticos e de conformidade com a LGPD.

## Estrutura dos Arquivos

- `MEMORANDO_TECNICO.md`: documento principal com resumo executivo, decomposição do problema, análise aprofundada das funcionalidades, limitações dos LLMs, riscos/LGPD, recomendação final e proposta de piloto.
- `prompts_e_testes.md`: critérios explícitos (`CR1–CR6`), evolução controlada dos prompts (`v1 → v2 → v3`) e bateria com 8 casos de teste fictícios.
- `README.md`: visão geral do projeto, instruções de reprodução e links da entrega.

## Ferramentas Utilizadas

- Git e GitHub (versionamento incremental com tags `p1-basico`, `p1-intermediario` e `p1-avancado`).
- Markdown para documentação técnica.
- Gemini (interface web) para apoio estrutural e prototipação/análise dos prompts.

## Como Reproduzir os Testes

Este projeto não exige instalação local nem uso de código/API, pois os testes foram conduzidos com mensagens fictícias (sem dados reais):

1. Abra o arquivo [prompts_e_testes.md](./prompts_e_testes.md).
2. Copie o texto do **Prompt v2** ou **Prompt v3** na seção *Evolução Controlada dos Prompts*.
3. Em uma interface de IA (como Gemini ou ChatGPT), cole o prompt seguido de qualquer uma das 8 mensagens fictícias (**C1 a C8**) listadas na tabela de testes.
4. Compare a saída gerada com os critérios `CR1–CR6` (formato JSON, identificação de múltiplos assuntos, sinalização de incerteza/falta de contexto e `requer_revisao_humana: true` para casos de alto impacto como **C7**).

## Links da Entrega

- **Memorando Técnico:** [MEMORANDO_TECNICO.md](./MEMORANDO_TECNICO.md)
- **Prompts, Critérios e Testes:** [prompts_e_testes.md](./prompts_e_testes.md)
- **Vídeo de Demonstração (YouTube — Não listado):** [https://www.youtube.com/watch?v=ZOR2cC2aeU0](https://www.youtube.com/watch?v=ZOR2cC2aeU0)]

## Autor

- **Nome:** Matheus Pereira Xavier
- **Curso:** trendsIA (Instituto Hardware BR / Softex)
- **Status:** Nível Avançado (`p1-avancado`) — Concluído
