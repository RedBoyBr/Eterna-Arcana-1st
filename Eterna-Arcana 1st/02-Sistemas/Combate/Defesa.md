# Defesa

Há duas formas de lidar com um ataque: utilizar uma defesa ativa ou depender da proteção passiva.

## Defesa ativa

Esquivar, defender e aparar são ações que podem ser realizadas fora do próprio turno, mediante o gasto de PM disponíveis. O defensor realiza um teste disputado com o atacante.

- Só é permitido realizar **uma tentativa de defesa ativa por ataque**.
- Esquivar e aparar com sucesso anulam o dano ao personagem. Defender com sucesso reduz o dano em um valor fixo determinado pelo escudo, podendo anulá-lo.
- Uma defesa ativa malsucedida causa [[Guarda Aberta]], inclusive para o ataque que causou a falha. A proteção passiva continua atuando, com a penalidade da condição.
- Repetir a mesma defesa eleva seu custo cumulativamente em 1 PM.
- Custos de referência para os primeiros testes: Defender 2 PM, Aparar 2 PM, Esquivar 3 PM. Os intervalos sugeridos são 2–3 PM para Defender/Aparar e 3–4 PM para Esquivar; equipamentos, atributos e maestrias podem influenciar os custos finais.
- Empates em testes disputados, momento de declarar reações e ataques que cada defesa é capaz de evitar ainda precisam ser definidos.

### Esquivar

Defesa ativa pela mobilidade da criatura. Não depende de arma ou escudo. Destreza, limitações de mobilidade e armadura podem influenciar suas condições de uso. O sucesso anula o dano e a falha abre a guarda. A cada repetição, o custo aumenta.

### Defender

Defesa ativa que exige um [[Escudos|escudo]] utilizável. Em caso de sucesso, subtrai-se do dano bruto o valor de resistência do escudo, até o mínimo de 0. O dano restante é submetido à proteção passiva se o ataque não a superar e ela for aplicável ao tipo de dano. Falhar abre a guarda e não concede a redução do escudo. A forma de aplicar desgaste/durabilidade continua em desenvolvimento.

### Aparar

Defesa ativa feita com uma arma; exige [[Maestria]] correspondente. O sucesso anula o dano. Uma falha abre a guarda, **sem penalidade adicional de reposicionamento da arma**. A hipótese anterior de acrescentar um PM por reposicionamento após falhar foi descartada, pois tornava aparar excessivamente arriscado. Isso não altera consequências próprias de outras ações, como reerguer a arma após um ataque pesado.

Exemplo: aparar custa 2 PM. Se a primeira tentativa falhar, outra tentativa com a guarda aberta custa 4 PM (2 base + 1 repetição + 1 por utilizar equipamento com a Guarda Aberta), além da penalidade de −1 na rolagem defensiva.

## Defesa passiva

Quando não se utiliza uma defesa ativa (por escolha, por falta de PM ou impossibilidade), quando ela falha ou quando Defender deixa dano restante, aplica-se a proteção passiva. Essa proteção pode vir de armaduras, roupas, proteção natural e efeitos mágicos passivos. Não é necessário rolar a defesa nem gastar PM para aplicar essa proteção.

Modelo adotado para os primeiros testes, sujeito a balanceamento:

- Se o resultado final do ataque superar a defesa passiva (DP), o dano atravessa a proteção passiva sem redução.
- Se o resultado for igual ou inferior à DP, calcula-se a **margem defensiva = DP − resultado final do ataque**.
- A eficácia percentual depende da margem e da proteção contra aquele tipo de dano. A origem mágica ou mundana também pode ser relevante conforme as propriedades do equipamento.
- Em caso de Guarda Aberta, a DP sofre −2 antes dessa comparação.

| Proteção aplicável | Margem 0–4 | Margem de 5 ou mais |
| --- | ---: | ---: |
| Nenhuma | 0% | 0% |
| Baixa | 10% | 25% |
| Média | 25% | 50% |
| Alta | 50% | 75% |
| Alta, com armadura média ou pesada | 50% | 100% |

A última linha permite que um ataque que falhe por 5 ou mais frente à DP seja completamente anulado por uma armadura média ou pesada com proteção alta contra aquele dano. Trata-se da margem da falha crítica do **atacante** contra a proteção passiva, não de uma falha crítica do defensor. É uma exceção ao dano mínimo.

Cálculo de trabalho: dano final = dano restante × (1 − porcentagem de redução). Para reduções parciais de dano positivo, arredondar o dano final para baixo, com mínimo de 1. Se a redução for de 100%, ou se o dano já for 0 por outra defesa, o resultado é 0. O arredondamento e dano mínimo são convenções provisórias dos primeiros testes.

Não se soma automaticamente a proteção passiva ao resultado de uma defesa ativa. Ainda falta decidir se um 3 natural que rebaixe o grau de ataque para falha crítica sem alcançar margem de 5 também permite a anulação passiva.

[[Ataques]] · [[Guarda Aberta]] · [[Movimento]] · [[Testes disputados]] · [[Armaduras]] · [[Escudos]] · [[Tipos e origens de dano]] · [[Redução de dano e defesas - pendências]]
