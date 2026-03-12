# FIAPX Gateway (`fiapx-gateway`)

Este repositório está reservado para evolução de um gateway dedicado.

## Situação atual

No ambiente atual, o roteamento de entrada já é resolvido pelo `ingress-nginx` provisionado em `fiapx-infra`, com regras principais:

- `/api` -> serviço `fiapx`
- `/grafana` -> serviço `prometheus-stack-grafana`

## Responsabilidade planejada (futuro)

Caso o projeto evolua para um gateway de aplicação dedicado (ex.: Spring Cloud Gateway, Kong, etc.), este repositório pode centralizar:

- autenticação/autorização centralizada
- rate limiting
- roteamento avançado por políticas
- agregação de serviços
- logging/tracing de borda

## Observação de arquitetura

A ausência de implementação neste repositório não bloqueia o requisito de microsserviços da entrega, porque o gateway de borda está operacional via Ingress Kubernetes.
