# Projeto 19 — Monitor Estrutural de Torres

**Categoria:** Estruturas/IoT
**Estado:** concepção documentada; implementação ainda não iniciada
**Baseline documental:** 2026-07-26

## Objetivo

Acompanhar inclinação e vibração de torres em função do ambiente, fornecendo evidências para inspeção por profissional habilitado.

## Usuários

- proprietários de torres
- engenheiros estruturais
- ISPs e emissoras

## MVP

Inclinômetro de dois eixos, temperatura e aceleração em mastro de teste, com baseline, série temporal e alarme de mudança.

## Estrutura

- `docs/`: especificação técnica e operacional.
- `project-management/`: andamento, backlog, riscos, decisões e atas.
- `hardware/`: fontes eletrônicas e BOM quando o desenvolvimento começar.
- `firmware/`: software embarcado e testes.
- `software/`: backend, frontend, aplicativos e ferramentas.
- `mechanical/`: gabinetes, suportes e desenhos.
- `simulation/`: modelos e estudos.
- `tests/`: planos, fixtures, dados e evidências.
- `manufacturing/`: fabricação, montagem e implantação.
- `tools/`: automação reproduzível.

## Regras de estado

Uma caixa marcada representa evidência existente, não intenção. O projeto não
deve ser apresentado como protótipo, validado ou comercial até que os gates
correspondentes em `project-management/ROADMAP.md` estejam concluídos.

Comece por [`docs/README.md`](docs/README.md) e
[`project-management/STATUS.md`](project-management/STATUS.md).
