# Infra

## Visão Geral
Serviço de infraestrutura que orquestra todos os microsserviços, bancos de dados e mensageria.  

## Funcionalidade
- Orquestração via Docker Compose.
- Containers de Postgres para cada serviço.
- RabbitMQ como barramento de eventos.
- Rede unificada para comunicação entre microsserviços.

## Arquitetura
- Docker Compose com estratégia `depends_on`.
- Imagens baseadas em Alpine para otimização.
- Volumes para persistência de dados.

## Serviços
- **PostgreSQL**: 4 bancos (user, triage, queue, notification).
- **RabbitMQ**: mensageria para integração.
- **Microsserviços**: user, triage, queue, notification.

## Execução
```bash
docker-compose up -d
docker-compose ps
docker-compose down -v
```

## Testes
- Garantia de inicialização encadeada com `depends_on`.
- Containers reiniciam automaticamente (`restart: always`).

## Próximos Passos
- Incluir Prometheus + Grafana para observabilidade.
- Melhorar scripts de inicialização para produção.
