# Memorando Técnico — P1 (Análise de Viabilidade de IA)

## Resumo Executivo

Este memorando avalia a viabilidade técnica, operacional, ética e legal da adoção de Inteligência Artificial (LLMs) no atendimento de mensagens de estudantes de uma instituição de ensino digital.

Com base na decomposição das atividades, na iteração controlada de prompts (`v1` → `v2` → `v3`) e na bateria de 8 casos de teste fictícios documentada em [prompts_e_testes.md](./prompts_e_testes.md), a recomendação **não é automatizar todo o atendimento**, mas aplicar a tecnologia de forma seletiva:

- **Onde usar IA com revisão humana:** na classificação inicial de mensagens por assunto (triagem) e, futuramente, na geração de rascunhos internos para apoio à equipe.
- **Onde usar solução não baseada em IA:** no encaminhamento (roteamento) da mensagem ao setor responsável e na definição de prioridade, resolvidos de forma determinística por regras fixas.
- **Onde não implementar nas condições atuais:** no envio automático de respostas ao estudante e em qualquer apoio automatizado a decisões de mérito (revisão de nota, concessão de benefício financeiro ou medidas acadêmicas).
- **Piloto recomendado:** recomenda-se um piloto **pequeno, controlado e de baixo risco** exclusivamente para a **classificação de mensagens por assunto**, sem envio automático ao aluno e com supervisão humana obrigatória para casos ambíguos, incompletos ou de alto impacto.

---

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

## 4. Funcionamento e Limitações dos LLMs (Relação com os Testes)

Modelos de linguagem (LLMs) geram respostas prevendo o próximo token mais provável com base em padrões aprendidos. Eles **não raciocinam como um humano nem verificam fatos automaticamente** — fluidez textual não garante confiabilidade.

Nos testes realizados em [prompts_e_testes.md](./prompts_e_testes.md), essas limitações ficaram evidentes:
- **Sensibilidade ao prompt (C3):** no prompt `v1`, o modelo ignorou o segundo assunto (`calendario`) e retornou apenas `documentos`. Ao ajustar o prompt na `v2` para lista em JSON, o erro desapareceu.
- **Tendência a "chutar" em falta de contexto (C5):** mesmo na versão `v3`, diante da mensagem incompleta *"Não consigo acessar."*, o modelo ainda sugeriu `acesso_ava` em vez de deixar indefinida. Felizmente, a regra explícita de revisão humana (`requer_revisao_humana: true`) mitigou o risco.
- **Risco de ausência de recusa (C7):** sem regras explícitas (`v1` e `v2`), o modelo não sinalizou encaminhamento humano diante de um pedido de aumento de nota.

---

## 5. Riscos Éticos, Legais (LGPD) e Operacionais e Mitigações Concretas

| Risco Identificado | Funcionalidade Afetada | Possível Impacto | Medida Concreta de Mitigação | Responsabilidade Humana |
| :--- | :--- | :--- | :--- | :--- |
| **Exposição de dados pessoais e sensíveis (LGPD)** | Classificação e rascunho de resposta | Envio indevido de CPF, notas, boletos ou dados de saúde a provedores externos de IA | Mascarar/anonimizar dados identificáveis (regex/filtros para CPF, e-mail, matrícula) **antes** do envio ao LLM; usar apenas texto mínimo necessário | Equipe de TI/Segurança valida filtro e DPO aprova política |
| **Retenção e acesso indevido a logs** | Todas com LLM | Armazenamento prolongado ou acesso não autorizado ao histórico de mensagens | Limitar retenção dos logs de entrada/saída a 30 dias em ambiente criptografado com controle de acesso por perfil | Administrador de sistemas audita acessos |
| **Alucinação / resposta incorreta como fato** | Rascunho e envio automático | Informar prazo, valor ou regra acadêmica falsa ao estudante | Bloquear envio automático; exigir aprovação humana obrigatória e exibir aviso de "rascunho gerado por IA" | Atendente revisa contra base oficial antes de enviar |
| **Viés e opacidade em decisões** | Decisões (nota, benefício, sanção) | Tratamento desigual entre estudantes e incapacidade de justificar decisões | Proibir uso de LLM para decisão de mérito; manter análise exclusiva por critérios objetivos e comissão humana com canal de contestação | Coordenação acadêmica e comissão avaliadora |
| **Falha silenciosa de prompt ou mudança de modelo** | Classificação por assunto | Queda súbita na qualidade de triagem sem aviso | Versionar prompts (`v3`), temperatura e modelo; monitorar semanalmente a taxa de erro por categoria e registrar revisões manuais | Responsável técnico revisa métricas semanais |

---

## 6. Recomendação Final por Funcionalidade

- **Usar IA:** nenhuma funcionalidade está autorizada a rodar 100% autônoma sem supervisão humana nas condições atuais.
- **Usar IA com revisão humana:**
  - *Classificação de mensagens por assunto* (justificativa: bons resultados na `v3` para múltiplos assuntos e casos comuns, com fallback humano em ambiguidades).
  - *Rascunho de resposta* (somente após validação do piloto de classificação, como apoio interno ao atendente).
- **Usar solução não baseada em IA:**
  - *Encaminhamento da mensagem ao setor responsável* (regra determinística `categoria → setor`, custo zero e 100% auditável).
  - *Identificação de prioridade* (regras fixas baseadas em categoria e prazos do calendário acadêmico).
- **Não implementar nas condições atuais:**
  - *Envio automático de respostas simples* (risco alto de desinformação ao aluno).
  - *Apoio automatizado a decisões de revisão de nota, benefício financeiro ou medidas acadêmicas* (alto impacto jurídico/ético e falta de explicabilidade).

---

## 7. Proposta de Piloto de Baixo Risco

- **Funcionalidade escolhida:** Classificação de mensagens por assunto (usando o Prompt `v3` como referência).
- **Usuário / setor envolvido:** Equipe interna de triagem/atendimento (nenhuma saída vai diretamente ao estudante).
- **Dados necessários:** Amostra controlada de mensagens **anonimizadas** (sem nome, CPF, e-mail, número de matrícula ou dados financeiros), com retenção máxima de 30 dias.
- **Limites de atuação:** O modelo apenas sugere `categorias` e `requer_revisao_humana`; o encaminhamento final usa tabela de regras fixas e não há resposta automática.
- **Situações que exigem intervenção humana obrigatória:** Sempre que `requer_revisao_humana = true`, categoria `revisao_nota`, `outros`, mensagens incompletas ou com menos de 5 palavras, e qualquer solicitação financeira/disciplinar.
- **Critérios de qualidade (KPIs):** Acerto de categoria principal ≥ 90% na revisão amostral; 0% de vazamento de dados pessoais identificados nos logs; 100% de encaminhamento humano nos casos de alto impacto (como C7).
- **Critérios para interromper o piloto:** Taxa de erro de classificação superior a 15% em uma semana, qualquer incidente de exposição de dados pessoais ou falha em encaminhar caso de revisão de nota/benefício para humano.
- **Condições mínimas para eventual expansão:** Aprovação formal da DPO/área jurídica, 4 semanas consecutivas dentro dos KPIs de qualidade e manutenção de canal de contestação para estudantes.

---

## 8. Uso de IA no Desenvolvimento e Reflexão Final

### Uso de IA
- **Ferramenta utilizada:** Gemini (interface web).
- **Tarefas apoiadas:** Organização estrutural do `MEMORANDO_TECNICO.md`, revisão de clareza dos critérios de avaliação (`CR1–CR6`), sugestão de estrutura para os prompts protótipos (`v1`, `v2`, `v3`) e revisão de medidas concretas de mitigação para LGPD.
- **Correções e adaptações realizadas:** Remoção de recomendações genéricas sobre LGPD (substituídas por controles práticos como anonimização prévia e retenção de 30 dias), ajuste na formatação de `prompts_e_testes.md` e revisão crítica para não forçar uso de IA em tarefas determinísticas (roteamento).
- **Forma de verificação:** Conferência direta de todos os requisitos e limites do enunciado do P1 no Moodle, garantindo coerência entre os testes registrados, as limitações observadas e as recomendações finais.

### Reflexão Final
- **Principal aprendizado:** Nem todo problema que envolve texto precisa — ou deve — ser resolvido com IA. Separar tarefas de interpretação, roteamento e decisão evita riscos desnecessários e economiza recursos.
- **Maior dificuldade:** Mudar a mentalidade de "construir código" (como no P0) para "analisar viabilidade e coletar evidências" antes de qualquer desenvolvimento, garantindo que a recomendação decorra dos testes e não de opinião.
- **O que ainda pode ser aprimorado:** Executar os 8 casos de teste diretamente via script Python contra a API de diferentes modelos (ex.: Gemini e modelos locais via Ollama) para medir variação de saída entre execuções reais em larga escala.