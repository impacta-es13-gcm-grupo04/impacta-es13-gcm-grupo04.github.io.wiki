#  Sistema de Gerenciamento de Comandas

# Introdução
***


## Objetivo

Este documento descreve a organização, nomenclatura e regras para o versionamento do projeto Sistema de Gerenciamento de Comandas.

## Descrição

< Descrição textual>
< EAP/WBS>

## Envolvidos

| Envolvido | Papel | Permissões  |
| :------------- |:-------------| :-----|
| Gerente de Projetos | Gerenciar o projeto | Alterar plano de projeto, planejar atividades, alocar recursos, alterar planejamento;
| Analista Funcional | Analisar e documentar as necessidades do cliente | Alterar documentos de especificação funcional
| Analista Desenvolvedor |Analisar as especificações e transformar os requisitos em funcionalidades do sistema | Alterar código fonte, realizar teste unitários, alterar documentos de especificação técnica
| Analista de Testes | Testar e validar as funcionalidades implantadas no sistema | Testar funcionalidades, alterar documentos de teste
| Cliente | Aprovar as mudanças	|

## Definições e Termos

| Termo | Descrição |
| :-------------  | :-------------  |
| Git | Sistema de controle de versão distribuído
| GitHub | Serviço de Web Hosting Compartilhado para projetos que usam o controle de versionamento Git

## Abreviações

Nesta seção são descritos as convenções, termos e abreviações utilizadas neste documento.

| Abreviação | Descrição |
| :-------------  | :-------------  |
| | |

# Gerenciamento de Configuração
***

## Baselines do Projeto

| Nome | Descrição | Padrão |
| :-------------  | :-------------  | :-------------  |
| Requisitos | Requisitos | REQ.1 |
| Release 1 | | 0.X |
| Release 2 | | 0.X |

## Padrão de Identificação dos Itens de Configuração

| Artefato | Padrão de Identificação |
| :-------------  | :-------------  |
| Cronograma do Projeto | CNXX - \<Título\> |
| Especificação de Requisitos | ERXX - \<Título\> |
| Casos de Uso | UCXX - \<Título\> |
| Plano de Testes | PTXX - \<Título\> |
| Casos de testes | CTXX - \<Título\> |
| Manual de Instalação | MINXX - \<Título\> |
| Manual de Implantação | MIMXX - \<Título\> |
| Manual Operacional | MOXX - \<Título\> |

## Localização dos Artefatos

| Diretório | Conteúdo |
| :-------------  | :-------------  |
| .../Análise-do-Problema/ | Artefatos referentes ao Release 1 |
| .../Modelagem-Processos-de-Negócio/ | Artefatos referentes ao Release 2 |
| .../Projeto-do-Sistema/ | Artefatos referentes ao Release 3 |
| .../Análise-de-Software/ | Artefatos referentes ao Release 4 |
| .../Projeto-de-Software/ | Artefatos referentes ao Release 5 |
| .../Implementação-de-Software/ | Artefatos referentes ao Release 6 |

# Gerenciamento de Configuração de Ambiente
***

## Ferramentas de Controle de Versão

O controle de versão dos artefatos será realizo no GitHub que será acessado pelo seguinte endereço:

https://impacta-es13-gcm-grupo04.github.io/

## Ferramentas de Desenvolvimento Utilizadas

| Ferramenta | Versão | Artefatos Relacionados |
| :-------------  | :-------------  | :-------------  |
| Eclipse | Neon | Código Fonte |
| Enterprise Architect | 12.1 | Diagramas, Modelo de Dados |
| Git | 2.9.3 | Todos artefatos visionáveis |
| Oracle Database | 12c | Bando de Dados |

## Ambiente de Desenvolvimento
| Ferramenta | Versão |
| :-------------  | :-------------  |
| Sistema Operacional | Windows 7 Professional (x64) |
| Processador | Intel Core i5-4310, 2.60 GHz |
| Memória RAM | 16GB |

## Ambiente de Homologação
| Ferramenta | Versão |
| :-------------  | :-------------  |
| Sistema Operacional | Windows 7 Professional (x64) |
| Processador | Intel Core i5-4310, 2.60 GHz |
| Memória RAM | 16GB |

## Ambiente de Produção
| Ferramenta | Versão |
| :-------------  | :-------------  |
| Sistema Operacional | Windows 7 |
| Processador | Intel Core 2 Duo 2.4Ghz |
| Memória RAM | 8GB |

