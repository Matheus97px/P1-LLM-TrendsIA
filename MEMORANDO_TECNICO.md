# Memorando Técnico — P1 (Análise de Viabilidade de IA)

## 1. Decomposição do Fluxo Atual (Nível Básico)

A instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário acadêmico, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. Cada atividade proposta pela direção possui natureza e nível de risco distintos:

| Atividade Proposta | Natureza Principal | Nível de Risco |
| :--- | :--- | :--- |
| Classificar mensagens por assunto | Interpretação de linguagem | Baixo a Médio |
| Identificar a prioridade da solicitação | Interpretação de linguagem + aplicação de regra | Médio |
| Encaminhar a mensagem ao setor responsável | Aplicação de regra (roteamento) | Baixo |
| Produzir rascunho de resposta | Interpretação + geração de texto | Médio |
| Enviar automaticamente respostas simples | Geração de texto + decisão de envio | Alto |
| Apoiar decisões (revisão de nota, benefício financeiro, medidas acadêmicas) | Decisão de impacto + consulta a normas | Crítico |

---

## 2. Análise Aprofundada de 3 Funcionalidades

### Funcionalidade A — Classificação de mensagens por assunto *(Candidata a LLM)*
- **Entrada:** Mensagem em texto livre enviada pelo estudante (sem dados sensíveis reais).
- **Resultado esperado:** Categoria padronizada (`matricula`, `documentos`, `pagamentos`, `calendario`, `revisao_nota`, `acesso_ava`, `administrativo` ou `outros`) com justificativa breve.
- **Um LLM é adequado?** Sim, parcialmente. Mensagens informais variam em vocabulário, abreviações e mistura de assuntos, cenário onde interpretação semântica agrega valor.
- **Erros possíveis:** Classificação incorreta em mensagens ambíguas, escolha de apenas uma categoria quando há dois assuntos, ou alucinação de categoria inexistente.
- **Impacto dos erros:** Atraso no atendimento por encaminhamento ao setor errado (impacto operacional baixo/médio, reversível).
- **Existe alternativa mais simples?** Sim: formulário estruturado com seleção de assunto pelo estudante ou regras por palavras-chave. Porém, muitos estudantes ainda usam texto livre fora da opção correta.
- **Revisão humana necessária?** Sim, em casos de baixa confiança ou múltiplos assuntos.

### Funcionalidade B — Encaminhamento da mensagem ao setor responsável *(Resolvível sem IA)*
- **Entrada:** Categoria já definida (por formulário estruturado ou pela etapa de classificação).
- **Resultado esperado:** Direcionamento da solicitação para a fila correta (ex.: `pagamentos` → Financeiro; `acesso_ava` → Suporte Técnico).
- **Um LLM é adequado?** Não. É uma tarefa determinística de mapeamento `categoria -> setor`.
- **Erros possíveis:** Caso um LLM fizesse o roteamento livremente, poderia inventar nomes de setores ou alternar destinos para a mesma categoria.
- **Impacto dos erros:** Extravio de solicitações e retrabalho da equipe.
- **Existe alternativa mais simples?** Sim: tabela de regras fixas (`if/else` ou dicionário de roteamento) em sistema de chamados. Mais barato, 100% previsível, auditável e instantâneo.
- **Revisão humana necessária?** Apenas para mensagens sem categoria definida (`outros`).

### Funcionalidade C — Apoio a decisões sobre revisão de nota, benefício financeiro ou medidas acadêmicas *(Decisão de alto impacto)*
- **Entrada:** Histórico acadêmico, justificativas do estudante, documentos, critérios financeiros e regulamentos institucionais.
- **Resultado esperado:** Parecer ou recomendação sobre deferimento/indeferimento da solicitação.
- **Um LLM é adequado?** Não para decidir nem recomendar automaticamente decisões finais.
- **Erros possíveis:** Viés no tratamento de estudantes, interpretação equivocada de regulamentos, invenção de critérios inexistentes (alucinação) e opacidade para explicar o porquê da decisão.
- **Impacto dos erros:** Prejuízo acadêmico ou financeiro direto ao estudante, violação de direitos, risco jurídico e danos à reputação da instituição.
- **Existe alternativa mais simples?** Sim: fluxo administrativo estruturado com checklist baseado no regulamento oficial e análise exclusiva por comissão/profissional humano.
- **Revisão humana necessária?** Sim — decisão obrigatoriamente humana e fundamentada em normas verificáveis.

---

## 3. Prompt Protótipo v1 (Classificação de Mensagens)

- **Contexto:** Atendimento de uma instituição de ensino digital que recebe mensagens em texto livre de estudantes.
- **Tarefa:** Classificar a mensagem do estudante em uma das categorias permitidas.
- **Instruções:** Leia a mensagem e escolha a categoria que melhor representa o assunto principal. Categorias permitidas: `matricula`, `documentos`, `pagamentos`, `calendario`, `revisao_nota`, `acesso_ava`, `administrativo`, `outros`.
- **Formato esperado:** Responda em texto simples informando `Categoria:` e `Motivo:`.

### Testes iniciais com 3 exemplos fictícios (v1)

| Teste | Entrada fictícia | Resultado obtido (v1) | Observação |
| :--- | :--- | :--- | :--- |
| T1 (Comum) | *"Meu boleto de novembro venceu e não consigo gerar a segunda via no portal."* | `Categoria: pagamentos` / `Motivo: Estudante relata problema com boleto vencido e segunda via.` | Correto e direto. |
| T2 (Acesso) | *"Esqueci minha senha do AVA e está dando erro quando tento entrar."* | `Categoria: acesso_ava` / `Motivo: Dificuldade de login e acesso ao ambiente virtual.` | Correto e direto. |
| T3 (Ambíguo / Múltiplos assuntos) | *"Não consegui baixar meu histórico escolar e também queria saber quando começam as provas finais."* | `Categoria: documentos` / `Motivo: Solicitação relacionada ao histórico escolar.` | **Falha parcial:** ignorou o segundo assunto (`calendario`) porque o prompt v1 não instruía como lidar com múltiplos temas. |

---

## 4. Evolução por Nível

- **Nível Básico (`p1-basico`):** Decomposição das 6 atividades do caso, análise aprofundada de 3 funcionalidades representativas e criação/teste inicial do Prompt Protótipo v1 com 3 exemplos fictícios.

- **Nível Intermediário (p1-intermediario):** Criação dos prompts v2 (múltiplos assuntos em JSON) e v3 (regras de incerteza, recusa e revisão humana), definição de 6 critérios explícitos (CR1–CR6) e execução comparativa da bateria de 8 casos de teste fictícios em prompts_e_testes.md.