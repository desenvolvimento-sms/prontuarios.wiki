# ARQUITETURA
## Contracts: Nesta pasta, ficam as interfaces dos repositórios. Cada interface representa um contrato que define quais métodos devem ser implementados nos repositórios que a utilizam. Isso ajuda a definir uma camada de abstração entre os serviços e os repositórios.

## Repositories: Aqui, ficam as classes que implementam as interfaces definidas em Contracts. Os repositórios são responsáveis por lidar diretamente com a camada de acesso a dados (banco de dados, API externa, etc.). Eles encapsulam as operações de busca, salvamento e exclusão de dados.

## Services: Nesta pasta, ficam as classes responsáveis por conter as regras de negócios da aplicação. Cada serviço é uma camada intermediária entre os controladores e os repositórios. Eles orquestram a lógica de negócios, fazendo uso dos repositórios para manipular os dados.

## Http: Esta pasta é onde ficam os controladores, middlewares e outros componentes relacionados à camada de apresentação do projeto.

## Models: Aqui, ficam as classes que representam os modelos de dados da aplicação, que geralmente refletem a estrutura do banco de dados.