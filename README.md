# Nome do Software (ou Biblioteca):

- GeoForense (Forensic Petroleum Geochemistry)

Nota: "BDLGQF" continua sendo o identificador técnico usado no
repositório e no código-fonte, por continuidade.

# Resumo e/ou informação extra:

- Desenvolver um banco de dados dotado de interface gráfica, destinado ao
  Laboratório de Geoquímica Forense do LENEP, para gerenciamento,
  comparação, análise estatística, classificação e correlação de amostras
  de óleo, incluindo perfil geoquímico (biomarcadores de FID e MS) e
  visualização geográfica de origem.

# Versão:

- 1.0

# Data:

- 2026/12

# Autor de Contato:

- Igor Benjamin de Souza - igorsouza@lenep.uenf.br

# Lista dos Autores:

- Igor Benjamin de Souza

# Orientação:

- Dr. Laércio Lopes Martins (Orientador)
- Profª Drª Georgiana Feitosa da Cruz (Coorientadora)

(Ambos chefes do Laboratório de Geoquímica Forense do LENEP.)

# Áreas de pesquisa vinculadas:

- Geoquímica Forense
- Engenharia de Petróleo
- Banco de Dados

# Vinculo com:

- Trabalho da disciplina de Programação Prática — LENEP/UENF (Prof. André
  Duarte Bueno)

# Paradigmas:

- POO — Programação Orientada a Objeto (C++)

# Tipo de Interface:

- Gráfica (Qt Widgets)

# Plataformas Suportadas:

- GNU/Linux e Windows (build nativo via GitHub Actions em ambos)

# Linguagens Utilizadas:

- C++17

# Bibliotecas Utilizadas (dependências):

- Qt6 (Widgets, Sql, PrintSupport, Svg, Charts; opcionalmente WebEngineWidgets e Network para o mapa online)
- SQLite (via QtSql/QSQLITE — embutido, sem instalação separada)
- Eigen3 (somente cabeçalhos, usado na análise multivariada)

# Softwares utilizados (dependências)

- CMake (>= 3.16)
- Compilador com suporte a C++17 (GCC/Clang no Linux, MSVC no Windows)

# Tipo de Licença:

- GNU GPL v3 — veja o arquivo LICENSE. O programa usa o Qt Charts (GPL v3);
  as licenças dos componentes de terceiros estão em licenses/AVISOS-DE-TERCEIROS.md.

# Uso e Contato:

- O GeoForense é desenvolvido para o Laboratório de Geoquímica Forense do
  LENEP/UENF. Para usar o programa fora do laboratório, ou para propor
  colaboração, entre em contato com o autor (igorsouza@lenep.uenf.br) ou com a
  coordenação do laboratório antes de redistribuir ou adaptar o código.

# Links:

- Manual do Desenvolvedor: `4-Execucao-Detalhamento-Construcao-Versao-1/doc/ManualDoDesenvolvedor/DocumentoMestre-GeoForense.pdf`
- Manual do Usuário: `4-Execucao-Detalhamento-Construcao-Versao-1/doc/ManualDoUsuario/ManualDoUsuario-GeoForense.pdf`
- Mapa dos capítulos do modelo: `4-Execucao-Detalhamento-Construcao-Versao-1/doc/MAPA-DOS-CAPITULOS.md`
- Histórico de versões: `CHANGELOG.md`
- Roteiro de construção: `6-Gestao/BDLGQF_Planejamento.md`
- Diagramas UML (fonte + imagem): `4-Execucao-Detalhamento-Construcao-Versao-1/uml/`
