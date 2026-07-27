# Requisitos

## Objetivo do sistema

Acompanhar inclinação e vibração de torres em função do ambiente, fornecendo evidências para inspeção por profissional habilitado.

## Requisitos funcionais iniciais

| ID | Requisito | Verificação prevista |
|---|---|---|
| F-19-01 | inclinação | teste, inspeção ou demonstração documentada |
| F-19-02 | temperatura | teste, inspeção ou demonstração documentada |
| F-19-03 | vibração | teste, inspeção ou demonstração documentada |
| F-19-04 | baseline | teste, inspeção ou demonstração documentada |
| F-19-05 | telemetria | teste, inspeção ou demonstração documentada |
| F-19-06 | evidências para relatório | teste, inspeção ou demonstração documentada |

## Requisitos de aceite do MVP

| ID | Critério | Evidência requerida |
|---|---|---|
| A-19-01 | resolução e deriva verificadas | evidência anexada ao relatório de validação |
| A-19-02 | montagem reproduzível | evidência anexada ao relatório de validação |
| A-19-03 | falha de sensor/link explícita | evidência anexada ao relatório de validação |
| A-19-04 | mudança conhecida detectada | evidência anexada ao relatório de validação |
| A-19-05 | dados brutos preservados | evidência anexada ao relatório de validação |

## Requisitos não funcionais comuns

- estado de falha deve ser explícito e registrável;
- configurações e formatos de dados devem possuir versão;
- atualização não pode apagar calibração ou identidade sem confirmação;
- logs precisam distinguir tempo de aquisição e de recepção quando aplicável;
- montagem, teste e recuperação devem ser reproduzíveis por outra pessoa;
- nenhuma meta de desempenho será convertida em alegação comercial sem ensaio.

## Dentro do escopo

- inclinação
- temperatura
- vibração
- baseline
- telemetria
- evidências para relatório

## Fora do escopo da primeira versão

- substituir inspeção/ART
- prever colapso sem modelo
- laudo automático sem responsável habilitado

## Dependências

- engenheiro de estruturas
- mastro/torre piloto
- procedimento de altura
- sensor industrial

Mudanças de requisito serão registradas no changelog e, quando alterarem uma
decisão estrutural, em `project-management/DECISIONS.md`.
