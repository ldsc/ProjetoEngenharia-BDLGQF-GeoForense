# CHANGELOG

Registro das versões do GeoForense (identificador técnico: BDLGQF), no formato
"Keep a Changelog". Cada etapa da metodologia termina numa tag Git.

## [1.0] - 2026-12-16

Primeira versão completa, com instaladores para Windows e Linux.

### Adicionado

- Banco de dados SQLite portátil, com perfis (vários bancos), exportação,
  mesclagem de bancos e cópia de segurança automática antes de migrar o
  banco, mesclar ou aplicar tipos em massa.
- Biblioteca de amostras em tabela ordenável, com filtros, painel de ficha,
  cromatogramas e fotos anexados a cada amostra.
- Dashboard, Comparar (similaridade de cadastro, com aviso de dados
  insuficientes), Estatísticas, Classificação (sugestão pelo grau API e
  pelos cromatogramas) e Relatórios (CSV, JSON e PDF).
- Perfil geoquímico por amostra (FID e GC-MS), editor de fórmulas de razões
  diagnósticas com valor ao vivo e correlação entre amostras.
- Importação em lote de pastas .D do equipamento, com integração automática
  dos picos, realinhamento pela série de n-alcanos, descarte de cópias
  idênticas e comparação de cada amostra nova com o banco.
- Biblioteca de referência com 118 óleos do Biomarker Guide
  (Peters et al., 2005).
- Busca de similaridade e origem; sugestão e revisão de tipos de amostra
  (Óleo cru, Derramado, Combustível, Rocha geradora, Desemulsificante, Outro).
- Mapa de origem (offline, e online quando há QtWebEngine), Análise
  Multivariada (PCA e dendrograma), Gráficos do artigo do MPB e grade,
  sobreposição e cascata de cromatogramas.
- Interface em português, inglês e espanhol; tema claro e escuro.
- Avisos de licenças de terceiros (Ajuda > Licenças de terceiros).
- Instaladores: Windows (.exe), Linux (.deb e AppImage), gerados pela CI.
- Testes automatizados (ctest) executados na CI, que também compila o
  programa no Windows e no Linux.
- Manual do Usuário e Manual do Desenvolvedor em LyX, com PDF.

## Tags de etapa

| Tag | Etapa | Conteúdo |
|---|---|---|
| `PreProjeto-final` | 1-PreProjeto | `PreProjeto.md` |
| `Projeto-final` | 2-Projeto | `Projeto.md` |
| `v1.0-final` | 4-Execucao (versão 1.0) | código, testes, UML, manuais, instaladores e CI |

As etapas 0 (proposta do desafio) e 3 (modelos de engenharia) ainda não têm
tag: a primeira depende do documento da proposta e a segunda tem os diagramas
em `4-Execucao-Detalhamento-Construcao-Versao-1/uml/`.
