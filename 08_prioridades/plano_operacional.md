# PLANO OPERACIONAL — OPERAÇÃO KNOWLEDGE HUNTER

## 1. Contexto e missão

Agente autônomo de pesquisa, investigação, coleta e organização de conhecimento para concursos públicos (carreiras fiscais, bancárias, econômicas, tributárias e de fiscalização).

**Destino dos materiais:** diretório `banco_conhecimento/` do projeto Next.js existente, com 10 subdiretórios já criados (vazios).

## 2. Estado atual do ambiente (verificado)

| Item | Status |
|------|--------|
| Sistema | Windows (PowerShell) |
| Node.js | v26.13.1 |
| npm | disponível |
| Python | 3.12.10 |
| agent-browser | 0.45.0 (instalado) |
| Projeto | Next.js 16.5.3, `src/app` (App Router) |
| banco_conhecimento/ | 10 pastas criadas, **todas vazias** |
| Conteúdo existente | Nenhum arquivo (0 documentos) |

## 3. Skills disponíveis e relevantes (verificadas no disco)

| Skill | Uso na missão | Status |
|-------|----------------|--------|
| `agent-browser` | Navegação web, scraping, extração de dados, automação de navegador | Instalado (v0.45.0) — **ferramenta central** |
| `webapp-testing` | Testar apps web locais com Playwright (Python) | Instalado |
| `verification-before-completion` | Gate de verificação antes de claim de conclusão | Instalado |
| `scrapecreators-api` | Extração de dados públicos de redes sociais | Instalado |
| `transcript-intelligence` | Análise de transcrições de vídeo | Instalado |
| `ffmpeg-skill` | Edição de áudio/vídeo local | Instalado |
| `site-check` | Verificar páginas 3D/animadas em navegadores reais | Instalado |
| `frame-capture` | Gravar páginas web a 60 fps | Instalado |
| `diagnosing-bugs` | Diagnóstico de bugs/regressões | Instalado |
| `tdd` | Desenvolvimento guiado por testes | Instalado |
| `mcp-builder` | Criar servidores MCP | Instalado |
| `opencode-computer-use` | Automação de apps Windows | Instalado |
| `brainstorming` | Planejamento antes de criar | Invocado (este documento) |

**Não instaladas** (mencionadas na instrução, mas ausentes do disco): `deep-research`, `browser`. Não serão contadas.

## 4. Ciclos de execução (12 ciclos)

| Ciclo | Foco | Status |
|-------|------|--------|
| C1 | Inventário de Skills e ferramentas | ✅ Concluído |
| C2 | Inspeção do projeto e diretórios | ✅ Concluído |
| C3 | Pesquisa de editais e provas oficiais | Em andamento |
| C4 | Pesquisa de materiais didáticos | Pendente |
| C5 | Documentos públicos em nuvens e bibliotecas | Pendente |
| C6 | Pesquisa acadêmica e técnica | Pendente |
| C7 | Aquisição e verificação de arquivos | Pendente |
| C8 | Extração e classificação de conteúdos | Pendente |
| C9 | Organização e catalogação | Pendente |
| C10 | Integração com o banco de conhecimento | Pendente |
| C11 | Auditoria de qualidade e lacunas | Pendente |
| C12 | Relatório final | Pendente |

## 5. Estrutura de organização (banco_conhecimento/)

```
01_catalogo_concursos/   -> catálogo de concursos (JSON/CSV)
02_editais/              -> editais oficiais (PDF)
03_disciplinas/          -> materiais por disciplina (8 pastas)
04_materiais/            -> materiais didáticos gerais
05_questoes/             -> questões e gabaritos
06_bancas/               -> informações sobre bancas examinadoras
07_legislacao/           -> legislação tributária, constitucional, administrativa
08_prioridades/          -> plano, prioridades, relatórios
09_dados/                -> dados brutos, catálogos, JSON/CSV
10_plano_atualizacao/    -> monitoramento de atualidades
```

## 6. Regras de execução

- Não inventar links, documentos ou autores.
- Não contornar autenticação nem acessar documentos privados.
- Respeitar direitos autorais e licenças; materiais pagos/protegidos não são redistribuídos.
- Não baixar indiscriminadamente; cada download passa por relevância, procedência, segurança e integridade.
- Verificação de segurança: tipo real do arquivo, extensão, assinatura, origem, hash SHA-256, isolamento de downloads suspeitos.
- Não executar arquivos desconhecidos, scripts, instaladores, macros.
- Manter rastreabilidade (ID, fonte original, URL, data de consulta, licença).
- Classificar confiabilidade: Nível A (oficial), B (acadêmico), C (educacional), D (complementar).
- Priorizar documentos oficiais vigentes em caso de conflito.
- Não substituir arquivos existentes sem autorização específica.
- Relatório a cada ciclo com: sites investigados, fontes oficiais, documentos localizados, materiais baixados, rejeitados, links Drive, arquivos verificados/pendentes, disciplinas, lacunas, recomendações.

## 7. Disciplinas prioritárias

Direito Tributário, Contabilidade, Economia, Matemática e Raciocínio Lógico, Direito Constitucional, Direito Administrativo, Finanças Públicas e Orçamento, Tecnologia da Informação, Conhecimentos Bancários.

## 8. Concursos alvo

1. Auditor-Fiscal da Receita Federal
2. Analista-Tributário da Receita Federal
3. Especialista do Banco Central
4. Banco do Brasil
5. Auditorias fiscais estaduais e municipais
6. Controladorias e tribunais de contas
7. Tesouro Nacional
8. Carreiras econômicas, financeiras, tributárias e de fiscalização

## 9. Próximo passo imediato

Iniciar Ciclo 3: pesquisa de editais e provas oficiais nas instituições (Receita Federal, Banco Central, Banco do Brasil, Tesouro Nacional, DOU, etc.).
