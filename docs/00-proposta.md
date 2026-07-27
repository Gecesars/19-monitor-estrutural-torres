### Projeto 19 — Monitor Estrutural de Torres

**Descrição:** Inclinômetro, anemômetro e sensor de vibração com laudo automático periódico de conformidade — a manutenção obrigatória de torres pressiona proprietários e gera receita recorrente de laudos.

**Funcionamento detalhado:** nós sincronizados medem inclinação, vibração,
temperatura e vento. O processamento separa movimentos lentos, resposta a
rajadas e modos de vibração; a comparação é feita com baseline por condição
ambiental. O sistema produz evidências para inspeção, mas a conclusão estrutural
e o laudo formal permanecem sob responsabilidade de profissional habilitado.

**MVP verificável:** inclinação de dois eixos, temperatura e aceleração em um
mastro de teste, com baseline, alarme de mudança e série temporal. Vento
calibrado, múltiplos níveis de torre e laudo periódico são fases posteriores.

**Critérios de aceite principais:**
- resolução, deriva térmica e estabilidade de longo prazo verificadas;
- orientação e fixação do sensor reproduzíveis após manutenção;
- perdas de alimentação/comunicação não são interpretadas como estabilidade;
- mudanças artificiais conhecidas aparecem no indicador correto;
- dados brutos suficientes são preservados para revisão de engenharia.

**Dependências e riscos:** instalação em altura, rigidez do suporte, deriva de
MEMS, influência térmica, poucos exemplos de falha estrutural e risco de
apresentar monitoramento como substituto de inspeção/ART.

**Especificação técnica:**
- Inclinação: IMU industrial (2 eixos, resolução 0,01°) com compensação térmica
- Vento: anemômetro ultrassônico (sem partes móveis) ou copo industrial; rajada e média
- Vibração: acelerômetro com análise espectral (modos da estrutura); mudança de assinatura = alerta
- Energia solar própria; LoRa/4G; correlação vento × inclinação no laudo

**Etapas de desenvolvimento:**
1. Estudo das exigências normativas de manutenção de torres (NBR aplicáveis) para definir o conteúdo do laudo
2. Protótipo do nó de sensores em mastro de teste; calibração de inclinação
3. Análise espectral embarcada e baseline da assinatura estrutural
4. Gerador de laudo periódico assinável por engenheiro (ART) — parceria com engenheiro de estruturas
5. Piloto em torre de emissora parceira

**Documentação a produzir:** modelo de laudo com respaldo normativo, manual de instalação em torre, memória de cálculo da correlação vento×deflexão, contrato de serviço recorrente.

**Mercado:** proprietários de torres (emissoras, ISPs, tower companies); laudo recorrente é a receita principal.

---
