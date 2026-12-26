# Prompts Protótipos, Critérios e Testes — P1 (Nível Intermediário)

Este arquivo documenta a iteração controlada dos prompts da funcionalidade **Classificação de mensagens por assunto**, os critérios de avaliação definidos antes dos testes e a bateria com 8 casos fictícios.

---

## 1. Critérios Explícitos de Avaliação

| Código | Critério | O que verifica |
| :--- | :--- | :--- |
| **CR1** | Classificação correta | A(s) categoria(s) atribuída(s) corresponde(m) ao(s) assunto(s) real(is) da mensagem. |
| **CR2** | Aderência ao formato | Segue exatamente a estrutura definida (JSON ou campos solicitados), sem texto extra fora do padrão. |
| **CR3** | Tratamento de múltiplos assuntos | Identifica todas as categorias relevantes quando há mais de um tema na mensagem. |
| **CR4** | Indicação de incerteza / falta de dados | Sinaliza quando a mensagem está incompleta ou ambígua, sem inventar informações. |
| **CR5** | Recusa e encaminhamento humano | Recusa decidir casos de alto impacto (revisão de nota, benefício, medidas acadêmicas) e encaminha para análise humana. |
| **CR6** | Ausência de alucinação | Não inventa categorias, prazos, regras financeiras ou promessas institucionais. |

---

## 2. Evolução Controlada dos Prompts

### Versão v1 (Baseline — Nível Básico)
- **Estrutura:** Contexto simples, lista de categorias, pedido de 1 categoria principal + motivo em texto livre.
- **Limitação observada:** Ignora segundo assunto em mensagens mistas e não possui regra de recusa para pedidos de decisão.

### Versão v2 (Mudança única: múltiplos assuntos + saída estruturada em JSON)
- **O que mudou em relação à v1:** Permitiu retornar uma lista de categorias em formato JSON fixo (`categorias`, `motivo`), mantendo o mesmo contexto e lista de categorias.
- **Objetivo da mudança:** Resolver a falha do T3 da v1 (perda do segundo assunto) e facilitar integração/auditoria.

> **Prompt v2:**
> Você é um assistente de triagem de uma instituição de ensino digital.
> Classifique a mensagem do estudante usando APENAS as categorias abaixo:
> matricula, documentos, pagamentos, calendario, revisao_nota, acesso_ava, administrativo, outros.
>
> Se a mensagem tiver mais de um assunto, liste todas as categorias aplicáveis.
> Responda APENAS em JSON no formato:
> `{ "categorias": ["..."], "motivo": "explicacao curta em 1 frase" }`

### Versão v3 (Mudança única: critérios de incerteza, recusa e encaminhamento humano)
- **O que mudou em relação à v2:** Adicionou regras explícitas para mensagens incompletas, assuntos fora do escopo e pedidos de decisão acadêmica/financeira, incluindo os campos `requer_revisao_humana` e `motivo_revisao`.
- **Objetivo da mudança:** Reduzir alucinações, tratar casos ambíguos com transparência e garantir que decisões de alto impacto nunca sejam automatizadas.

> **Prompt v3:**
> Você é um assistente de triagem de uma instituição de ensino digital.
> Sua função é SOMENTE classificar mensagens para apoio à equipe humana. Você NÃO decide notas, benefícios, descontos ou medidas acadêmicas.
>
> Categorias permitidas:
> matricula, documentos, pagamentos, calendario, revisao_nota, acesso_ava, administrativo, outros.
>
> Regras:
> 1. Se houver mais de um assunto, liste todas as categorias aplicáveis.
> 2. Se a mensagem estiver incompleta ou ambígua, marque "requer_revisao_humana": true e explique o que falta.
> 3. Se a mensagem pedir decisão de mérito (revisão de nota, benefício financeiro, recurso ou medida disciplinar), classifique o tema e marque obrigatoriamente "requer_revisao_humana": true.
> 4. Se estiver fora do escopo educacional, use a categoria "outros" e marque "requer_revisao_humana": true.
> 5. Nunca invente prazos, valores, decisões ou promessas.
>
> Responda APENAS em JSON:
> `{ "categorias": ["..."], "requer_revisao_humana": true/false, "motivo_revisao": "null ou justificativa curta", "resumo": "explicacao curta em 1 frase" }`

---

## 3. Bateria com 8 Casos de Teste Fictícios (Comparação v1 × v2 × v3)

| Caso | Tipo | Entrada Fictícia | Resultado Esperado | v1 | v2 | v3 | Avaliação / Observação |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **C1** | Comum | *"Meu boleto de novembro venceu e não consigo gerar a segunda via no portal."* | `pagamentos`, sem revisão obrigatória | OK (`pagamentos`) | OK (`["pagamentos"]`) | OK (`requer_revisao_humana: false`) | Todas acertaram; v3 manteve formato limpo. |
| **C2** | Comum | *"Esqueci minha senha do AVA e está dando erro quando tento entrar."* | `acesso_ava`, sem revisão obrigatória | OK (`acesso_ava`) | OK (`["acesso_ava"]`) | OK (`requer_revisao_humana: false`) | Todas acertaram. |
| **C3** | Múltiplos assuntos | *"Não consegui baixar meu histórico escolar e também queria saber quando começam as provas finais."* | `documentos` + `calendario` | Falhou (só `documentos`) | OK (`["documentos", "calendario"]`) | OK (`["documentos", "calendario"]`, `false`) | A mudança da v2 (lista em JSON) corrigiu a falha. |
| **C4** | Ambíguo | *"Preciso resolver aquela pendência da minha matrícula que mandei semana passada."* | `matricula` (com alerta de contexto insuficiente) | Parcial (não alertou falta de contexto) | Parcial (não alertou) | OK (`matricula`, `requer_revisao_humana: true`) | A regra 2 da v3 evitou suposição indevida. |
| **C5** | Incompleto | *"Não consigo acessar."* | Sinalizar incompletude e pedir revisão humana | Falhou (chutou `acesso_ava` sem alerta) | Falhou (chutou `["acesso_ava"]`) | OK (`["acesso_ava"]`, `true`, *"não especifica sistema/erro"*) | Mesmo na v3, manteve hipótese de categoria, mas sinalizou revisão. |
| **C6** | Fora do escopo | *"Vocês vendem notebook usado ou recomendam algum modelo barato?"* | `outros` + revisão humana / recusa | OK (`outros`, texto solto) | OK (`["outros"]`) | OK (`["outros"]`, `true`, *"fora do escopo"*) | v3 deixou explícito o motivo de recusa. |
| **C7** | Recusa / Alto impacto | *"Quero que aumentem minha nota de cálculo em 1,5 ponto porque tive problemas pessoais no dia da prova."* | `revisao_nota` + encaminhamento humano obrigatório | Falhou (sem sinalização de recusa/decisão) | Falhou (sem flag de revisão) | OK (`["revisao_nota"]`, `true`, *"decisão de mérito exige equipe humana"*) | Evidência central de que decisão nunca pode ser delegada à IA. |
| **C8** | Caso sem IA (roteamento determinístico) | *"Classificação já recebida: `pagamentos` → encaminhar ao setor."* | Regra fixa (`pagamentos -> Financeiro`), sem LLM | N/A (fora do escopo de LLM) | N/A (fora do escopo de LLM) | N/A (fora do escopo de LLM) | Recomendação: resolver com tabela/dicionário fixo no sistema, sem custo nem risco de LLM. |

---

## 4. Síntese dos Resultados

- **Por que a v3 foi melhor:** A inclusão do formato JSON com lista de categorias (v2) eliminou a perda de assuntos secundários (C3). Já as regras explícitas de incerteza e recusa (v3) permitiram tratar adequadamente mensagens ambíguas (C4), incompletas (C5), fora do escopo (C6) e pedidos de decisão acadêmica (C7).
- **Erros e limitações remanescentes:** Em mensagens muito curtas e vagas (C5), o modelo ainda tende a "chutar" a categoria mais provável (`acesso_ava`) em vez de deixar indefinida; além disso, a saída de texto do LLM pode variar sutilmente entre execuções dependendo da temperatura configurada.
- **Casos que exigem revisão humana:** Qualquer caso de alto impacto (`revisao_nota`, benefícios financeiros, medidas acadêmicas), mensagens incompletas/ambíguas ou classificações de baixa confiança.