# System design: fundamentos

Revisão de 22/12/2026, a partir de vídeo explicativo que escala um sistema de 10 para 100 mil usuários.

## O ponto de partida

10 usuários: client, server, database. Simples funciona. O desenho só muda quando um número quebra.

## Latency vs throughput

- **Latency**: quanto tempo uma requisição leva.
- **Throughput**: quantas requisições o sistema aguenta por segundo.
- Melhorar um pode piorar o outro. Fila aumenta throughput percebido, mas adiciona latência até o trabalho terminar.

## Scale up vs horizontal scaling

- 10 mil usuários: **scale up** (vertical), máquina maior. Simples, mas tem teto e é ponto único de falha.
- 100 mil usuários: **horizontal scaling**, várias máquinas menores atrás de um load balancer.

## Load balancer e health check

- Distribui o tráfego entre os servidores.
- **Health check**: se um servidor morre, o load balancer para de mandar tráfego pra ele.

## Servidor stateless e shared store

- Com vários servidores, a sessão não pode morar na memória de um deles, porque a próxima requisição pode cair em outro.
- Solução: servidor **stateless**, sessão e token num **shared store** (ex.: Redis) que todos acessam.

## Quando o database sobrecarrega

Leitura repetida e busca pesada batem sempre no banco. Duas saídas:

### Cache (Redis)

- **Cache hit**: achou no cache, nem vai ao banco.
- **Cache miss**: não achou, busca no banco e guarda no cache.
- **TTL**: tempo de vida do dado no cache; venceu, busca de novo.
- **Cache invalidation**: o problema difícil. Dado mudou no banco, o cache precisa saber, senão serve dado velho. Tradeoff clássico: cache melhora latência de leitura, mas cria risco de inconsistência.

### Réplicas

- Primary recebe escrita, réplicas servem leitura.
- Tradeoff: replicação assíncrona pode servir dado atrasado (replication lag).

## Sharding

- Dividir os dados entre vários bancos, cada um com uma fatia.
- Resolve volume de escrita e armazenamento, mas complica query que cruza shards.

### Gap fechado: resharding e o problema do módulo

Decidir o shard por `user_id % número_de_shards` funciona até adicionar um shard. Com 4 shards, usuário 10 mora no shard 2 (10 % 4 = 2). Com 5 shards, 10 % 5 = 0: ele muda de casa, e quase todo mundo muda junto. Mover o banco inteiro com o sistema no ar é o resharding doloroso.

Solução: **consistent hashing**. Shards e chaves vivem num anel; cada chave mora no próximo shard do anel. Shard novo entra e só as chaves daquele trecho se movem.

Frase de entrevista: *"With modulo hashing, adding a shard remaps almost every key. Consistent hashing only remaps the keys in the affected range."*

## Frases prontas

- *"I would start simple: client, server, database, and only add components when a number breaks."*
- *"Vertical scaling is simple but has a ceiling and a single point of failure, so at this scale I would go horizontal behind a load balancer."*
- *"The servers are stateless, so sessions live in a shared store like Redis."*
- *"Cache improves read latency, but invalidation is the hard part: I need a TTL and a strategy for stale data."*
- *"Reads go to replicas, writes go to the primary, accepting some replication lag."*
