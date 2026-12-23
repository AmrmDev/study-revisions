# Meus gaps de entrevista — idempotência, race condition, escrita atômica
Mock em inglês, 21/12/2026, a partir do guia que estudei. SQL fora do foco.

## O que já sei
- Idempotência: retry depois de timeout não pode cobrar duas vezes; chave + validação do payload.
- Mutex: serializa goroutines numa instância só; com várias réplicas, cada pod tem o seu e ninguém coordena.
- Data race vs race condition: a distinção geral está na cabeça.
- Registrar a intenção no recebimento, antes de chamar o gateway, então crash depois da aprovação não apaga a operação.

## Gaps
1. **Fechar a resposta com a solução.** Explico o problema e paro antes. Na idempotência faltou: quem gera a chave (o cliente, uma por intenção), onde ela mora (banco, constraint UNIQUE), o que o retry recebe (o resultado armazenado), mesma chave com payload diferente = 409, chave em processamento não inicia outro pagamento.
2. **Solução distribuída da race condition.** Faltou dizer onde a coordenação mora fora do processo: no banco, com update condicional (só debita se o saldo aguenta), lock na linha dentro da transação e constraint de saldo não negativo. E nomear a janela do lost update: os dois leem 1.000, os dois validam, os dois gravam, um sobrescreve o outro.
3. **Atomicidade.** Não tinha de cabeça. Débito, crédito e registro na mesma transação: commit juntos ou rollback juntos. Não cobre sistema externo: gateway que já aprovou não desfaz com rollback local. Atomicidade não é isolamento.
4. **Reconciliação.** Log com request-id ajuda a depurar, mas não é fonte de verdade pra dinheiro. Chamada ao gateway leva referência estável ou a idempotency key do provedor; depois do crash, consultar o status lá e reconciliar. Enquanto não confirma, estado UNKNOWN/PENDING, nunca falho por chute: timeout não prova falha.
5. **Data race precisa de escrita.** Mesmo endereço, ao mesmo tempo, pelo menos uma escrita, sem sincronização. Race condition é mais larga: resultado depende de timing, pode ser entre pods e no banco, sem memória compartilhada. O -race pega data race nos caminhos executados, não race lógica; pra essa, teste concorrente validando invariante.
6. **Effectively-once.** Webhook duplicado não é bug eliminável: entrega é at-least-once, o provedor reenvia até confirmar. Deduplicar por id do evento e consumidor idempotente: a entrega repete, o efeito é um só.
7. **Síntese de ponta a ponta.** Sei cada peça separado, travei em contar as três juntas num fluxo só (Pix com retry, concorrência e crash). É o formato que a gringa usa.

## Frases pra guardar
- "The client sends an idempotency key per payment intent. We persist it with a unique constraint, so even concurrent retries cannot create two payments. On retry, we return the stored result. Same key with a different payload is a conflict. And a timeout doesn't mean failure, the outcome is unknown until we check."
- "All local changes go in one database transaction, so they commit together or roll back together. That does not cover external systems: if the gateway already approved, I need reconciliation or a compensating action, not a rollback."
- "We persist the intent before calling the gateway, with a stable reference. If we crash after approval, the retry finds the existing record, and we query the provider to reconcile the real status instead of charging again."
- "A data race is unsynchronized concurrent access to the same memory, with at least one write. A race condition is broader: the outcome depends on timing, even across services. The race detector catches the first, not the second."
- "Duplicate webhooks are expected, delivery is at-least-once. I deduplicate by event id and make the consumer idempotent, so the effect happens once even if the message arrives three times."

## Inglês
Natural, só tropeços de preposição: "due to a timeout", "prevent them from being charged", "the problem keeps happening", "use an idempotency key" (não "set a").
