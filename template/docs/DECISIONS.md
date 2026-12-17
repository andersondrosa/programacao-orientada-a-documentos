# Decisões

Cada decisão tem um número que nunca muda. O código pode apontar para ela com um comentário como `// ver D-002`.

- **Decisão:** o que foi escolhido e por quê. Registrada antes de programar.
- **Armadilha:** um erro corrigido que não pode voltar. Registrada depois da correção.
- **Substituída:** quando uma decisão muda, marque a antiga como substituída e crie uma nova. Nunca reaproveite o número.

## Índice

| Número | Tipo | Resumo | Situação |
| --- | --- | --- | --- |
| D-001 | Decisão | Usar fila para enviar e-mails | Ativa |
| D-002 | Armadilha | Não remover o delay ao reconectar | Ativa |

---

## D-001 · Decisão (exemplo)

**Escolha:** usar fila para enviar e-mails.

**Motivo:** o envio direto travava a resposta da rota.

## D-002 · Armadilha (exemplo)

**Não fazer:** remover o delay antes de reconectar.

**O que houve:** sem ele, todos os clientes reconectavam juntos e derrubavam o servidor.

**No código:** `// ver D-002`
