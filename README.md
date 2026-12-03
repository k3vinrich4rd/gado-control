# Gado Control (Processador de Bois)
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Este projeto Java implementa um sistema simples para gerenciar e processar informações de bois, permitindo operações como cadastro, cálculo de médias, somatórios e busca de características específicas.

## Estrutura

- **Boi**: Classe que representa um boi, contendo nome, idade e peso.
- **ProcessadorDeBois**: Classe responsável por armazenar uma lista de bois e fornecer métodos para análise e manipulação dos dados.

## Funcionalidades

- Adicionar bois à lista.
- Listar todos os bois cadastrados.
- Calcular o somatório dos pesos e das idades.
- Calcular a média dos pesos e das idades.
- Encontrar o boi mais jovem, mais velho, mais pesado e mais leve.

## O que pratiquei aqui
- Coleção de objetos `Boi` e métodos de análise em `ProcessadorDeBois` (somatórios, médias, mais jovem e mais pesado)
- Testes JUnit 5 com `@BeforeEach` e `@DisplayName` (`ProcessadorDeBoisTest`)

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)
- JUnit 5

## Como rodar
Sem build: abra a pasta no IntelliJ (com JUnit 5 na biblioteca do projeto) e rode `ProcessadorDeBoisTest`.

## Por onde começar a ler
- [`src/main/ProcessadorDeBois.java`](src/main/ProcessadorDeBois.java) — regras
- [`src/main/Boi.java`](src/main/Boi.java) — modelo
- [`src/main/test/ProcessadorDeBoisTest.java`](src/main/test/ProcessadorDeBoisTest.java) — testes

## O que eu faria diferente hoje
- Usar Maven e streams (`mapToDouble`, `max`) e `Optional` para listas vazias.
- Persistir o rebanho em banco em vez de memória.
