# Arquitetura

Documento interno, para quem desenvolve o projeto.

## Visão geral

Em poucas frases: o que o sistema faz e quais são as partes principais.

## Módulos

| Pasta | Responsabilidade |
| --- | --- |
| `src/api/` | Exemplo: rotas HTTP |
| `src/queue/` | Exemplo: envio de e-mails |

## Fluxo

Exemplo: rota → fila → worker → envio.

## Limites

O que cada módulo não faz, e quem pode chamar quem.

## Decisões

Enquanto o projeto é pequeno, anote aqui o porquê das escolhas importantes. Quando os motivos começarem a se misturar com a descrição da estrutura, mova-os para `DECISIONS.md`.
