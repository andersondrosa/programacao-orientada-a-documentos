# Regras para a IA neste projeto

Este arquivo é para a IA. Para entender o projeto, comece pelo README.md.

## Ao começar uma sessão

- Leia o `README.md` e o `TODO.md`.
- Antes de mudar a arquitetura, leia `docs/ARCHITECTURE.md` e `docs/DECISIONS.md`.
- Leia só os documentos que a tarefa precisa.

## Documentos

| Arquivo | Tipo | Guarda |
| --- | --- | --- |
| `README.md` | Oficial | O que é o projeto e como rodar |
| `API.md` | Oficial | O contrato público, se existir |
| `docs/ARCHITECTURE.md` | Oficial | Estrutura interna: módulos, fluxo e limites |
| `docs/DECISIONS.md` | Oficial | Decisões e armadilhas numeradas (D-001, D-002...) |
| `TODO.md` | Efêmero | Estado atual e próximos passos |
| `docs/proposals/` | Efêmero | Propostas ainda não aprovadas |
| `docs/archived/` | Efêmero | Propostas encerradas |

## Ao trabalhar

- Decisão nova: proponha e, depois de aprovada, registre em `docs/DECISIONS.md` antes de programar.
- Siga os passos do `TODO.md` e marque o que terminar.
- Antes de "simplificar" um trecho estranho, procure no código e no DECISIONS uma armadilha que explique (`// ver D-XXX`).
- Teste antes de dizer que terminou.

## Ao terminar uma tarefa

- Peça meu OK para atualizar os documentos oficiais. Não atualize sem ele.
- A tarefa só termina quando código e documentos dizem a mesma coisa.
- Documento e código divergem? Pare e me avise. Não escolha um lado sozinho.

## Regras dos documentos

- Documento oficial nunca aponta para `TODO.md`, `docs/proposals/` ou `docs/archived/`.
- Não crie documentos novos sem me perguntar.
- Nunca reaproveite o número de uma decisão. Substituída, ela é marcada como substituída.

## Antes de compactar

- Atualize o `TODO.md` com onde parou e qual é o próximo passo.
