# Programação Orientada a Documentos

> A conversa é descartável. Documentos não.

Como manter a IA consistente no seu projeto, mesmo depois da compactação: a memória fica em arquivos `.md` dentro do repositório, e não na conversa nem na memória automática da IA.

- [Apresentação (HTML)](apresentacao/apresentacao.html): abra no navegador, use as setas e `F` para tela cheia.
- [Apresentação (PDF)](apresentacao/apresentacao.pdf)
- [Template para copiar](template/)

## O problema

A IA só enxerga o que cabe na janela de contexto. Quando ela enche, a ferramenta compacta: troca a conversa inteira por um resumo curto. O resumo guarda **o quê**, mas perde **o porquê**. A IA lembra que existe uma fila, mas não por que ela foi criada. Lembra que o cache foi avaliado, mas não que deu errado, então tenta de novo.

E a compactação automática chega na pior hora: ela dispara porque a conversa encheu, e não porque a tarefa terminou.

## Antes de tudo: duas configurações

No Claude Code:

1. **Desligue o Auto-compact:** `/config` → Auto-compact: off. Você decide quando compactar, depois de salvar os arquivos.
2. **Desligue a memória automática:** `/memory` → auto memory: off. E apague o que ela já salvou; o mesmo `/memory` abre a pasta onde ficam os arquivos. Se tiver algo útil lá, passe para o `CLAUDE.md` antes.

Com o Auto-compact desligado, acompanhe o espaço com `/context` e compacte você mesmo, com `/compact`, quando a etapa terminar.

## Os dois CLAUDE.md

O `CLAUDE.md` é o arquivo de regras que o Claude lê sozinho, sem você pedir. Existem dois:

| | Global (`~/.claude/CLAUDE.md`) | Local (`CLAUDE.md` na raiz do projeto) |
| --- | --- | --- |
| Fala de | Você | O projeto |
| Vale para | Todos os seus projetos | Só este projeto |
| Exemplos | Seu nível técnico e idioma, seu jeito de trabalhar, se pode fazer commit e push | Quais documentos ler e quando, comandos de build e teste, o que nunca fazer aqui |

Antes de colocar algo no global, pergunte: **"isso vale em um projeto que eu ainda nem criei?"** Na dúvida, deixe no local. Um "sempre use Tailwind" global atrapalha até a API que nem tem interface.

Usa outra IA? A ideia é a mesma: `AGENTS.md` no Codex, `GEMINI.md` no Gemini CLI.

## Cada documento responde a uma pergunta

**Oficiais** dizem o que o projeto é. **Efêmeros** dizem o que está acontecendo, e passam.

| Documento | Tipo | Pergunta | Quando criar |
| --- | --- | --- | --- |
| `README.md` | Oficial | O que é e como rodo? | Desde o início |
| `docs/ARCHITECTURE.md` | Oficial | Como funciona por dentro? | Desde o início |
| `API.md` | Oficial | Como uso de fora? | Quando o projeto cresce |
| `docs/DECISIONS.md` | Oficial | Por que é assim? | Quando o projeto cresce |
| `TODO.md` | Efêmero | Onde parei? | Desde o início |
| `docs/proposals/*.md` | Efêmero | O que queremos fazer? | Quando o projeto cresce |
| `docs/archived/*.md` | Efêmero | O que já passou? | Quando o projeto cresce |

Um projeto simples começa com **README, ARCHITECTURE e TODO**, além do `CLAUDE.md`. Os outros já existem escondidos dentro desses três, e você só separa quando o projeto pede:

| Novo documento | Sai de | Quando separar |
| --- | --- | --- |
| `API.md` | README | O uso da ferramenta começa a poluir o README |
| `docs/DECISIONS.md` | ARCHITECTURE | Os motivos se misturam com a descrição da estrutura |
| `docs/proposals/` | TODO | Você ou outra IA passa a pedir correções e features novas |

> Você não cria um documento novo. Você separa um que já estava lá dentro.

### API.md: para quem usa

O contrato público: entradas, saídas, erros e um exemplo mínimo. Uma IA de outro projeto usa o seu sem gastar tokens lendo o código interno, e sem passar a depender do que é privado. Se outro código consegue chamar o seu (package, rotas, CLI, ferramentas), existe um contrato. Um app final, que ninguém chama de fora, não precisa.

### ARCHITECTURE.md: para quem mexe

Documento interno e técnico, para quem desenvolve: módulos, fluxo e limites. No começo, também guarda as decisões, ainda implícitas.

### DECISIONS.md: o motivo

O git lembra o que mudou. O DECISIONS lembra por quê. É o que a prática chama de ADR (Architecture Decision Record): cada decisão numerada, com o motivo. Também guarda as **armadilhas**, os erros corrigidos que não podem voltar. Com o número, o código aponta para elas: `// ver D-002`. Uma decisão substituída é marcada como substituída, e o número nunca é reaproveitado.

### TODO.md: onde parei

O estado atual e os próximos passos, em checklist. É o que salva você na compactação: a sessão nova lê o TODO e continua de onde parou.

### proposals/: o que queremos fazer

Um pedido de correção ou de feature nova, seu ou de outra IA. Aprovada, vira decisão e passos no TODO. Encerrada, vai para `archived/`. Proposta é conversa; decisão é registro.

## Regras

- **Oficial nunca aponta para efêmero.** O efêmero muda ou some, e o link quebra. O contrário pode: o TODO cita uma decisão à vontade.
- **Só crie um documento se ele guarda algo novo.** O histórico de mudanças já está no git.
- **Documento desatualizado é memória falsa.** A IA confia no que lê. A tarefa só termina quando código e documentos dizem a mesma coisa.

## O ciclo

1. **Proposta:** a ideia escrita em `docs/proposals/`.
2. **Decisão:** o que e por quê, em `docs/DECISIONS.md`, antes do código.
3. **Passos:** a lista de tarefas no `TODO.md`.
4. **Código:** a IA programa seguindo os passos.
5. **Teste:** o comportamento é garantido.
6. **Seu OK:** a IA pede, você aprova.
7. **Documentos:** só agora a IA atualiza os oficiais.
8. **Arquivo:** a proposta vai para `docs/archived/`.

Só vira memória o que foi testado e aprovado. Se a IA documenta o tempo todo, ela registra tentativas que ainda vão mudar; o seu OK é o filtro.

> A IA escreve a memória. Você aprova o que ela vai lembrar.

## Como usar o template

1. Copie o conteúdo de [`template/`](template/) para a raiz do seu projeto.
2. Preencha o `README.md`, o `docs/ARCHITECTURE.md` e o `TODO.md`.
3. Ajuste as regras do `CLAUDE.md` ao seu jeito de trabalhar.
4. O `docs/DECISIONS.md` e as pastas `proposals/` e `archived/` estão prontos para quando o projeto crescer. Num projeto simples, você pode apagá-los e trazer de volta depois.
