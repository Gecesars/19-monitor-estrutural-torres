# Software e firmware

## Componentes previstos

| ID | Componente | Estado |
|---|---|---|
| SW-19-01 | aquisição sincronizada | planejado |
| SW-19-02 | compensação térmica | planejado |
| SW-19-03 | análise espectral | planejado |
| SW-19-04 | baseline por condição | planejado |
| SW-19-05 | alarmística | planejado |
| SW-19-06 | relatório de evidências | planejado |

## Organização proposta

- `firmware/`: HAL, drivers, serviços de domínio e testes embarcados;
- `software/backend/`: ingestão, regras, persistência e APIs;
- `software/frontend/`: interface de usuário;
- `software/tools/`: calibração, provisionamento, exportação e diagnóstico;
- configurações e protocolos terão schema e número de versão.

## Requisitos de qualidade

- build reproduzível e dependências fixadas;
- análise estática, formatação e testes executáveis em CI;
- testes unitários do domínio sem exigir hardware;
- simuladores/fakes para sensores e protocolos;
- watchdog, métricas de saúde e logs sem segredos;
- atualização com verificação, migração de configuração e recuperação;
- limites de fila, timeout, repetição e descarte explicitamente definidos.

## Dados fundamentais

- orientação/calibração
- inclinação/temperatura
- série de aceleração/espectro
- vento futuro
- baseline/evento

## Estado atual

Não há implementação nesta baseline. O primeiro commit de código deverá incluir
instruções de build/teste e um teste mínimo automatizado.
