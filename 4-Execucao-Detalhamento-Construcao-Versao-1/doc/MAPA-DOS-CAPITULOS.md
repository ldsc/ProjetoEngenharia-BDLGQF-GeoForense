# Mapa dos capítulos: modelo do professor → GeoForense

O modelo do professor (branch `modelo-original`) organiza a documentação em
capítulos com nomes próprios. O GeoForense usa outros nomes, em documentos
separados. Esta tabela diz onde está cada assunto e o que ainda falta.

## Manual do Desenvolvedor

Mestre do modelo: `ProjetoEngenharia-ManualDoDesenvolvedor.lyx`.
Mestre nosso: `ManualDoDesenvolvedor/DocumentoMestre-GeoForense.lyx` (com PDF).

| Capítulo do modelo | Onde está o nosso conteúdo | Situação |
|---|---|---|
| Cap0 Capa | — | Falta |
| Cap0 Introdução, escopo, objetivos, metodologia | `Cap1-Introducao` (escopo do problema, objetivos) | Parcial: sem metodologia |
| Cap0b Resumo e Abstract | — | Falta |
| Cap1 Concepção | `Cap2-Especificacao` (especificação, casos de uso) | Coberto, com outro nome |
| Cap2 Elaboração | `Cap3-Elaboracao` (análise de domínio, pacotes) | Coberto |
| Cap3 Análise orientada a objeto | `Cap4-AnaliseOrientadaAObjeto` (classes, sequência, colaboração, estados, atividades) | Coberto |
| Cap4 Projeto | `Cap5-Projeto` (projeto do sistema, componentes, execução) | Coberto |
| Cap5 Ciclos: planejamento e detalhamento | `6-Gestao/BDLGQF_Planejamento.md` (roteiro por fases) | Fora do manual |
| Cap6 Ciclos: construção e implementação | `Cap6-Implementacao` (código por pacote) | Coberto |
| Cap7 Teste | `Cap7-Testes` | Coberto |
| Cap8 Documentação do desenvolvedor | — | Sem capítulo próprio |
| Apêndices A e B | — | Faltam |

## Manual do Usuário

Mestre do modelo: `ProjetoEngenharia-ManualDoUsuario.lyx`.
Nosso: `ManualDoUsuario/ManualDoUsuario-GeoForense.lyx` (um arquivo só, com PDF).

| Capítulo do modelo | Onde está o nosso conteúdo | Situação |
|---|---|---|
| Cap0 Capa | — | Falta |
| Cap1 Instalação e dependências | Seção 1.1 "Instalação" | Coberto |
| Cap2 Interface e como usar | Seções 1.2 em diante (primeira execução, janela principal, menus, uma seção por tela, importação, ferramentas) | Coberto |
| Cap3 Exemplos de uso | — | Sem exemplos passo a passo; as seções mostram cada tela com o banco de demonstração |
| Cap4 Contatos | — | Falta |

## Etapas do checklist (`CHEKLIST.org`)

| Etapa | Onde está | Situação |
|---|---|---|
| 0 Proposta do desafio | `0-PropostaDeDesafio-…/lyx/` | LyX e PDF prontos |
| 1 Pré-projeto | `1-PreProjeto-…/lyx/` | LyX e PDF prontos |
| 2 Projeto | `2-Projeto-…/lyx/` | LyX e PDF prontos |
| 3 Modelos de engenharia | `3-Execucao-ModelosDeEngenharia/lyx/` e `uml/` | LyX e PDF prontos, com os fontes PlantUML |
| 4 Execução | `4-…/src`, `test`, `doc` | Uma versão (1.0), sem a divisão `src/v0.1…` |
| Apresentação | `4-…/doc/Apresentacao/` | Slides da defesa e vídeo demonstrativo |
| Tags e CHANGELOG | `CHANGELOG.md` | uma tag por etapa |

O texto dos capítulos de modelagem da etapa 3 é o mesmo dos capítulos 2 a 5 do
Manual do Desenvolvedor, com as mesmas figuras.
