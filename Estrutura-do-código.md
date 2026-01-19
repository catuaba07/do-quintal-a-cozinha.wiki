**Dessecando o código**

Este é um projeto em React, seguindo as boas práticas de organização do código.
Para facilitar a compreensão, abaixo segue uma breve descrição do que vive em cada pasta.

Quando instala as dependências do projeto, elas são guardadas nesta pasta
- node_modules

Toda informação relacionada ao bando de dados fica armazenada nesta pasta, como: alterações na estrutura das tabelas, script para popular com dados iniciais e o esquema das tabelas
- prisma
  - migrations
  - seeds
  - dev.db
  - schema.prisma
  - scripts

Armazena todas imagens apresentadas no site
- public

Aqui mora o código em React, suas configuração e API
- src
  - app   (contém as paginas, API, rotas e ações que são executadas)      
  - config (configurações do site)
  - hooks (combinado com as actions, usado para pegar dados que estão armazenados no banco de dados)
  - stories (usado para [Storybook](https://storybook.js.org/))
  - components (armazena os componentes usados no projeto, que pode ser reutilizado em outras áreas da aplicação)
  - lib (guarda funções utilitárias que não estão relacionadas às classes)
  - types (classes e estrutura de dados)