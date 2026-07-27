# Interfaces e modelo de dados

## Interfaces

| ID | Interface | Contrato a documentar |
|---|---|---|
| IF-19-01 | sensores | direção, níveis, conector/protocolo e falhas a definir |
| IF-19-02 | GNSS/tempo | direção, níveis, conector/protocolo e falhas a definir |
| IF-19-03 | LoRa/4G | direção, níveis, conector/protocolo e falhas a definir |
| IF-19-04 | dashboard/exportação | direção, níveis, conector/protocolo e falhas a definir |

Para cada interface elétrica serão registrados pinos, níveis absolutos,
referência de terra, isolação, proteção, direção, estado em reset e chicote. Para
cada protocolo serão registrados framing, versão, autenticação, timeout,
repetição, idempotência e compatibilidade.

## Entidades e grandezas

| ID | Dado | Metadados obrigatórios |
|---|---|---|
| D-19-01 | orientação/calibração | unidade, faixa, qualidade e retenção a definir |
| D-19-02 | inclinação/temperatura | unidade, faixa, qualidade e retenção a definir |
| D-19-03 | série de aceleração/espectro | unidade, faixa, qualidade e retenção a definir |
| D-19-04 | vento futuro | unidade, faixa, qualidade e retenção a definir |
| D-19-05 | baseline/evento | unidade, faixa, qualidade e retenção a definir |

## Regras de dados

- valor inválido não é zero;
- unidade e escala pertencem ao contrato;
- dado atrasado ou reconstruído deve ser identificável;
- identidade de dispositivo e calibração não podem ser inferidas pelo endereço;
- alterações de schema exigem migração e teste de compatibilidade;
- retenção e acesso devem respeitar a finalidade declarada.
