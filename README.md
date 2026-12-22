# Banco de Conhecimento para Concursos Fiscais, Bancários e Econômicos

Este diretório organiza todo o conhecimento estruturado para preparação de concursos públicos, seguindo a hierarquia:

```
CONCURSO
  └── CARGO
       └── DISCIPLINA
            └── ASSUNTO
                 └── SUBASSUNTO
                      ├── Teoria
                      ├── Material
                      ├── Legislação
                      ├── Questões
                      ├── Resumos
                      ├── Revisões
                      └── Referências
```

## Diretórios

| Pasta | Conteúdo |
|-------|----------|
| `01_catalogo_concursos` | Catálogo de concursos, cargos, editais e bancas organizadoras |
| `02_editais` | Editais anteriores e atuais (metadados e links oficiais) |
| `03_disciplinas` | Matriz comparativa de disciplinas por concurso |
| `04_materiais` | Biblioteca de materiais didáticos (catálogo central) |
| `05_questoes` | Banco de questões referenciadas (metadados) + questões originais de treinamento |
| `06_bancas` | Análise estratégica por banca (Cebraspe, FGV, FCC, Cesgranrio, Vunesp, etc.) |
| `07_legislacao` | Base de legislação vigente (CTN, impostos federais, LRF, PPA/LDO/LOA, etc.) |
| `08_prioridades` | Relatórios de priorização (Alta / Média / Complementar) |
| `09_dados` | Estrutura de dados para importação (JSON, CSV, esquemas) |
| `10_plano_atualizacao` | Procedimento de atualização contínua |

## Regras de qualidade

1. **Toda informação possui fonte rastreável** (Nível 1: oficial / Nível 2: institucional / Nível 3: complementar).
2. **Nunca presumir** ausência de redação ou etapa discursiva sem conferir o edital.
3. **Não reproduzir** livros protegidos, apostilas privadas ou cursos pagos sem autorização.
4. **Não inventar questões** e não apresentar questões inéditas como oficiais.
5. **Não apresentar previsões de cobrança como certezas.**
6. Cada registro deve conter: `data_consulta` e `data_atualização`.

## Formatos de entrega

- JSON estruturado (`09_dados/`)
- CSV (`09_dados/`)
- Markdown (documentação em cada pasta)
- PDFs de referência (quando permitido)
