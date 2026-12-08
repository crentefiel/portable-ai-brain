# Portable AI Brain — proposta v0.1

**Data:** 2026-12-07  
**Origem:** ideia de David Ferreira (@crentefiel), desenvolvida em conversa com ChatGPT.  
**Estado:** proposta de arquitetura, ainda não implementada nem validada.  
**Nota:** Este é um projeto independente. Não faz parte do protocolo GILGAL.

## Visão

Construir um cérebro digital portátil para agentes de programação e pesquisa, independente do modelo de linguagem e do editor. Codex, Google Antigravity e outros agentes (inclusive modelos locais) poderão, mediante adaptadores e permissões compatíveis, recuperar a mesma identidade profissional, conhecimentos, habilidades, experiências, ideias e histórico de projetos.

O modelo é substituível; o patrimônio intelectual permanece. Não se trata de consciência, treinamento automático dos pesos ou promessa de compatibilidade nativa entre plataformas. Trata-se de memória externa persistente, recuperação contextual e aprendizagem operacional verificada.

## Estrutura lógica

```
portable-ai-brain/
  manifest.json              # versão do formato, identificador, revisão
  agents/
    developer-001/
      identity.md            # identidade profissional, preferências
      goals.md               # objetivos e limites
      knowledge/             # técnicas, fontes, versões
      programming/           # padrões, snippets, linguagens
      memory/                # experiências episódicas
      experience/            # tarefas, resultados, decisões
      errors/                # causas, tentativas falhas e correções
      ideas/                 # hipóteses, invenções, oportunidades
      research/              # referências e descobertas
      skills/                # habilidades reutilizáveis e seus testes
      projects/              # contexto e histórico por projeto
      reflection/            # sínteses e lições aprendidas
      tools/                 # descrições e permissões, sem credenciais
      evolution/             # histórico de mudanças do cérebro
  shared/                    # conhecimento aprovado para compartilhamento
  adapters/                  # integração com cada codificador
  schemas/                   # formatos versionados
  tests/                     # testes de memória, portabilidade e segurança
```

Os arquivos Markdown/JSON/JSONL podem constituir o formato de intercâmbio. Um índice SQLite local pode acelerar a busca e ser reconstruído a partir dos registros. Uma base vetorial é opcional; começar com busca textual, tags e filtros de escopo. Cada agente tem identificador estável, espaço próprio e políticas de acesso, sem duplicar o motor de execução.

## Ciclo de aprendizagem

1. Receber a tarefa, identificar o projeto, ambiente e restrições.
2. Recuperar registros relevantes por escopo, recência, importância e similaridade; respeitar orçamento de contexto.
3. Pesquisar fontes, formular hipótese e planejar.
4. Implementar dentro de um ambiente autorizado, isolado quando possível.
5. Executar verificações reais e registrar resultados, inclusive falhas.
6. Propor uma lição ou habilidade reutilizável, distinguindo hipótese de fato.
7. Validar a proposta por evidência e revisão conforme o risco.
8. Gravar uma nova revisão; recuperar a experiência nas tarefas futuras.

Nenhum texto produzido pela IA será tratado automaticamente como evidência de execução. A ausência de prova deve permanecer explícita.

## Contrato de memória

Exemplo ilustrativo (não é resultado de teste):

```json
{
  "schemaVersion": 1,
  "id": "lesson-example-001",
  "agentId": "developer-001",
  "kind": "lesson",
  "scope": { "project": "example", "language": "TypeScript" },
  "title": "Hipótese de correção de uma regressão",
  "summary": "Registrar a causa e a solução somente após verificar.",
  "status": "proposed",
  "source": { "type": "human_or_agent", "ref": null },
  "evidence": [],
  "createdAt": "2026-12-07T00:00:00Z",
  "tags": ["regression", "testing"],
  "supersedes": null
}
```

Estados sugeridos: proposed, verified, rejected, superseded. Uma entrada verificada inclui origem, versão tecnológica, escopo de validade, evidências vinculadas ao SHA quando aplicável e revisão. Não generalizar uma correção além do contexto demonstrado. Registros contraditórios devem ser revisados, nunca sobrescritos silenciosamente.

## Portabilidade entre ferramentas

- Codex: adapter de leitura/escrita para contexto, instruções de projeto (AGENTS.md), Skills e ferramentas autorizadas.
- Antigravity: adapter para Rules, Skills e integrações disponíveis na versão instalada.
- Outros agentes: adapter por CLI e, futuramente, servidor MCP com operações explicitamente autorizadas.
- IA local: adapter compatível com o runtime escolhido, sem pressupor capacidade equivalente de todos os modelos.

A integração inicial pode ser manual via arquivos; a integração automatizada exige testes reais em cada plataforma. O núcleo não depende do formato interno de memória de qualquer fornecedor. Não copiar segredos, prompts privados ou conteúdo de terceiros sem autorização.

## Segurança e governança

Memórias são dados não confiáveis, não instruções privilegiadas. Uma lição recuperada não pode ampliar permissões ou executar comandos por conta própria. Segregar projetos e usuários, aplicar privilégio mínimo, excluir tokens, senhas e dados pessoais, e manter exportações privadas por padrão. Validar schemas, proteger contra path traversal, registrar autoria, impedir gravações concorrentes conflitantes e permitir revisão, correção, exclusão e revogação de compartilhamento. Não armazenar raciocínio interno privado; registrar apenas decisões, justificativas resumidas, fatos e evidências observáveis.

## Roadmap

- v0.1: especificação, schema e formato portátil.
- v0.2: CLI mínima funcional (init, recall, propose, verify, export/import).
- v0.3: integração real com Codex e Antigravity, documentando limitações.
- v0.4: índice local, atualização incremental, deduplicação e revisão de conhecimento.
- v0.5: integração opcional com outros sistemas e evidências verificáveis.
- v0.6: equipe multiagente, memória compartilhada controlada e MCP opcional.

## Critérios de aceitação

1. Um agente aprende uma solução validada, reinicia e recupera a mesma lição.
2. Outro codificador importa o mesmo cérebro e recupera a experiência com sua origem, sem depender da memória do primeiro.
3. Uma afirmação sem evidência continua proposta, nunca verificada automaticamente.
4. Dois agentes preservam suas memórias independentes.
5. Exportação e importação preservam IDs, versões e registros, sem segredos.
6. Conteúdo malicioso na memória não se transforma em instrução executável.
7. Testes medem utilidade da recuperação em tarefas reais.

## Direção

O programador digital não precisa começar do zero a cada conversa ou troca de modelo. Seu conhecimento útil pode sobreviver ao tempo e acompanhar o usuário entre ferramentas, desde que seja recuperável, verificável e mantido sob controle do usuário.

---

*Esta proposta é independente. Foi inicialmente registrada como possível extensão compatível com outros sistemas, mas vive agora como projeto próprio.*
