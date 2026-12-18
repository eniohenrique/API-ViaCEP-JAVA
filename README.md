# ViaCEP — Java + SQLite

Consulta de endereços por CEP em uma aplicação de console Java, com integração HTTP/JSON e armazenamento local.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

## Funcionalidades
- Receber um CEP pelo console e consultar a API ViaCEP.
- Interpretar a resposta JSON com Gson.
- Registrar dados de endereço no SQLite via JDBC.
- Exibir os registros salvos.

## Estrutura
| Caminho | Finalidade |
| --- | --- |
| `src/bucarCEP/Main.java` | Entrada, integração HTTP e persistência |
| `data.sqlite` | Banco local do exemplo |

## Execução local
1. Clone este repositório e abra a pasta em uma IDE Java.
2. Configure o JDK, a pasta `src` e as bibliotecas Gson e SQLite JDBC no classpath. O projeto original não possui configuração Maven/Gradle.
3. Mantenha `data.sqlite` no diretório de trabalho, verifique a tabela `viaCEP` e execute a classe `bucarCEP.Main`.
4. Informe um CEP de oito dígitos (ex.: `01001000`).

## Evoluções planejadas
- Usar HTTPS, timeout HTTP e validação de respostas.
- Utilizar parâmetros SQL em vez de concatenar valores.
- Adicionar gerenciador de dependências, testes e criação automática da tabela.

Projeto de estudo histórico; não indicado para produção sem revisão. As instruções foram elaboradas a partir do fonte, sem execução nesta revisão.

## English
A Java CLI demonstrating ViaCEP HTTP/JSON integration, JDBC, and SQLite persistence. The original implementation is an educational example.
