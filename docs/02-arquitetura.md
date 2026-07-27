# Arquitetura do sistema

## Contexto

Acompanhar inclinação e vibração de torres em função do ambiente, fornecendo evidências para inspeção por profissional habilitado.

## Fluxo funcional

```text
fontes/sensores → proteção e aquisição → processamento local
        → armazenamento/buffer → comunicação → aplicação/operador
        ← configuração autorizada, versionada e auditável
```

O sentido de retorno representa configuração; comandos que possam produzir
efeito físico só serão habilitados quando estiverem explicitamente no escopo e
possuírem intertravamentos.

## Blocos de hardware

- IMU/inclinômetro industrial
- acelerômetro
- sensor térmico
- LoRa/4G
- energia solar
- suporte e caixa externos

## Blocos de software

- aquisição sincronizada
- compensação térmica
- análise espectral
- baseline por condição
- alarmística
- relatório de evidências

## Interfaces de fronteira

- sensores
- GNSS/tempo
- LoRa/4G
- dashboard/exportação

## Princípios

- aquisição e função segura continuam operando sem backend;
- transporte não altera unidade, qualidade ou significado do dado;
- drivers, domínio e apresentação permanecem desacoplados;
- hardware específico fica atrás de uma HAL ou adaptador testável;
- estados de boot, reset, brownout, sensor inválido e link ausente são definidos;
- relógio, identidade, configuração e calibração têm origem conhecida.

## Distribuição prevista

- mastro de teste
- câmara/ensaio térmico
- injeção de movimento
- torre piloto acompanhada

Diagramas elétricos, de implantação, sequência e estados serão adicionados às
fontes editáveis antes do gate de protótipo.
