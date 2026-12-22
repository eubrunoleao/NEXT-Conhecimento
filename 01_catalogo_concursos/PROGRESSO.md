# Progresso - Banco de Conhecimento para Concursos Fiscais, Bancários e Econômicos

## Status Atual: Fases 0, 1, 3, 4, 5 Parcialmente Concluídas

### Fase 0 - Estrutura e Esquema de Dados ✅
- [x] Diretórios criados (01 a 10)
- [x] Esquema JSON definido (`09_dados/esquema.json`)
- [x] Catálogo de concursos (`09_dados/catalogo_concursos.json`)
- [x] Matriz de disciplinas (`09_dados/matriz_disciplinas.json`)
- [x] Registro de fontes (`09_dados/fontes.json`)
- [x] Plano de atualização contínua (`10_plano_atualizacao/plano_atualizacao.md`)
- [x] README geral (`README.md`)

### Fase 1 - Pesquisa de Editais - Concluída para 4 concursos

#### 1. Receita Federal 2026 ✅ (COMPLETO)
- Edital Nº 1/2026, de 18/12/2026, banca FGV
- 146 vagas (30 AFRFB + 116 ATRFB)
- Remuneração: AFRFB R$ 22.921,71 / ATRFB R$ 12.735,99
- 57 páginas extraídas
- Dados em: `02_editais/edital_rfb_2026.md`, `02_editais/rfb_edital_2026.txt`
- Prova discursiva: Sim / Redação: Não

#### 2. Banco Central do Brasil 2026 ✅ (PARCIAL - autorizado, sem edital)
- Concurso autorizado pela Portaria MGI nº 5.508/2026
- Cargos: Auditor e Técnico (Carreira de Especialista)
- Edital ainda não publicado
- Quadro: 6.470 cargos previstos, 3.259 ocupados, 3.211 vagos
- Dados em: `09_dados/catalogo_bcb.json`

#### 3. Comissão de Valores Mobiliários (CVM) 2024 ✅ (COMPLETO)
- Edital Nº 1/2024, de 11/01/2024, banca FGV
- 60 vagas (20 Inspetor + 40 Analista)
- Remuneração: R$ 20.924,80
- 39 páginas extraídas
- Dados em: `09_dados/catalogo_cvm.json`, `02_editais/cvm_edital_2024.txt`
- Prova discursiva: Sim / Redação: Não
- 9 perfis/especialidades

#### 4. Secretaria da Fazenda de Minas Gerais (SEFAZ-MG) 2022 ✅ (COMPLETO)
- Edital 01/2022, publicado em 30/06/2022, banca FGV
- 431 vagas - Auditor Fiscal da Receita Estadual (AFRE)
- Remuneração: R$ 5.711,35 + GEPI até R$ 19.580,00
- 50 páginas extraídas
- Dados em: `09_dados/catalogo_sefazmg.json`, `02_editais/sefazmg_edital_2022.txt`
- Prova discursiva: Sim / Redação: Não
- 3 áreas: Auditoria e Fiscalização (301), Tributação (40), TI (90)

#### 5. Banco do Brasil ❌ (BLOQUEADO - pendente)
- Site oficial (bb.com.br) bloqueado por Cloudflare
- DOU não retornou resultados
- FGV não tem concurso do BB cadastrado
- Dados pendentes em: `09_dados/catalogo_bb.json`

### Fase 3 - Biblioteca de Materiais Didáticos ✅ (AVANÇADA - 45 documentos catalogados)

**Materiais por categoria:**
- **Editais/Oficiais:** 6 (KB-001 a KB-006)
- **Vade Mecum/Legislação Compilada:** 1 (KB-003)
- **Apostilas/Materiais Didáticos Oficiais (Nível A):** 18 (ENAP, IFMG, IFPA, USP, TJSP, ESESP, PGFN, STN, MJ)
- **Apostilas Acadêmicas (Nível B):** 3 (UFF Direito Tributário/Constitucional, USP SQL, PGC Previdenciário)
- **Materiais Educacionais Gratuitos (Nível C):** 4 (Estratégia Vade Mecum, Conhecimentos Bancários, 200 Dicas, Análise Avançada)
- **Provas Anteriores e Gabaritos:** 8 (RFB 2009, 2014, 2022 - 2 tipos + 2 gabaritos)
- **Videoaulas/Playlists/Slides:** 9 (Estratégia, Gran Cursos, FGV, Canais especializados)

**Disciplinas cobertas com materiais de qualidade:**
✅ Comércio Internacional (ENAP - KB-027)  
✅ Legislação Aduaneira (ENAP - KB-028)  
✅ Contabilidade Geral e Avançada (ENAP - KB-029, KB-030)  
✅ Direito Tributário (UFF - KB-007, PGFN - KB-014, Vade Mecum - KB-003)  
✅ Direito Constitucional (UFF - KB-012)  
✅ Direito Administrativo (ESESP - KB-013)  
✅ Economia (IFMG - KB-008 download falhou, Fundamentos IFMG - KB-...)  
✅ Matemática Financeira (ENAP - KB-010)  
✅ Raciocínio Lógico (TJSP - KB-011)  
✅ Finanças Públicas/Orçamento (ENAP - KB-015, KB-016, MCASP - KB-005)  
✅ Tecnologia da Informação (USP SQL - KB-017, LGPD - KB-022)  
✅ Conhecimentos Bancários (Estratégia - KB-018)  
✅ Estatística (IFMG - KB-019, ENAP - KB-020)  
✅ Língua Portuguesa (Francisco Polís - KB-021)  
✅ Língua Inglesa (IFPA - KB-025)  
✅ Direito Previdenciário (PGC - KB-026)  

### Fase 4 - Banco de Questões ✅ (INICIADO - 8 provas/gabaritos baixados)
- RFB 2009 (ESAF) - 1 prova
- RFB 2014 (ESAF) - 1 prova específicos + 1 gabarito
- RFB 2022 (FGV) - 2 tipos de prova + gabarito preliminar + gabarito definitivo
- Textos extraídos prontos para parsing e organização por disciplina/assunto

### Fase 5 - Análise de Bancas 🔄 (EM ANDAMENTO)
- FGV: 4 concursos analisados (RFB 2022, 2026, CVM 2024, TCU 2025, SEFAZ-MG 2022)
- ESAF: 2 concursos históricos (RFB 2009, 2014)
- Cebraspe: 1 concurso (BCB 2024)

### Fase 6 - Sistema de Priorização ✅ (RELATÓRIOS CICLOS 3-7)
- Relatórios em `08_prioridades/` com classificação Alta/Média/Complementar
- Lacunas identificadas e documentadas a cada ciclo

### Próximos Passos Prioritários
1. **Organizar questões por disciplina/assunto** a partir das 8 provas baixadas (Ciclo 8)
2. **Buscar materiais de Auditoria** (foco auditoria pública/tributária/aduaneira)
3. **Buscar materiais de TI Avançado** (IA, Governança, Segurança, Redes - ENAP, SERPRO, Gov.br)
4. **Buscar videoaulas Direito Previdenciário** específico para AFRFB
5. **Buscar videoaulas Língua Inglesa** instrumental para concursos
6. **Buscar legislação tributária por tributo** (IPI, II, ITR, CIDE, PIS/COFINS, Simples, CBS, IS)
7. **Buscar materiais Administração Geral e Pública**
8. **Sincronizar com GitHub** (repositório NEXT-Conhecimento)
9. **Criar índices por disciplina** em `07_INDICES_E_CATALOGOS/`
10. **Preparar integração NEXT Desktop**

### Arquivos Principais Atualizados
```
banco_conhecimento/
├── 01_catalogo_concursos/PROGRESSO.md
├── 02_editais/ (6 PDFs + 6 TXTs)
├── 04_materiais/ (22 PDFs + 22 TXTs)
├── 05_questoes/ (8 PDFs + 8 TXTs)
├── 07_legislacao/ (3 PDFs + 3 TXTs)
├── 08_prioridades/ (5 relatórios: ciclos 3-7)
├── 09_dados/
│   ├── esquema.json
│   ├── catalogo_concursos.json
│   ├── catalogo_bcb.json
│   ├── catalogo_cvm.json
│   ├── catalogo_sefazmg.json
│   ├── catalogo_bb.json
│   ├── catalogo_materiais.json (45 entradas)
│   ├── catalogo_materiais.csv (45 entradas)
│   ├── matriz_disciplinas.json
│   ├── fontes.json (13 fontes)
│   └── relatorio_ciclo_7.md
└── 10_plano_atualizacao/plano_atualizacao.md
```

**Última atualização:** 22/12/2026  
**Total de documentos catalogados:** 45 (KB-001 a KB-045)  
**Concursos pesquisados com sucesso:** 4 (Receita Federal, BCB, CVM, SEFAZ-MG)  
**Concursos pendentes:** 1 (Banco do Brasil)  
**Fontes oficiais verificadas:** 13 fontes registradas (Níveis A, B, C)  
**Provas anteriores RFB:** 3 certames (2009, 2014, 2022) - 8 arquivos  
**Videoaulas/Playlists catalogadas:** 9 entradas
