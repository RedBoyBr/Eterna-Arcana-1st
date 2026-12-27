# Ataques

## Métodos de ataque

Os três métodos básicos são **Ataque Normal**, **Ataque Rápido** e **Ataque Pesado**.

- Ataque Normal: equilíbrio entre custo, dano e precisão.
- Ataque Rápido: menor custo de PM; o dano ou precisão podem ser menores conforme a arma.
- Ataque Pesado: maior compromisso de PM e dano, podendo exigir preparação ou causar consequências como Guarda Aberta, desvantagem ou reposicionamento da arma, conforme sua descrição.

Cada arma define quais métodos permite, o dano (dados e tipo), alcance, custo de PM, propriedades, eventuais requisitos de preparação e consequências. Os métodos indisponíveis são omitidos da ficha; por exemplo, uma arma sem Rápido não pode utilizá-lo. Bestas não têm Ataque Pesado, devido ao limite de potência do próprio equipamento. Os valores não são universais. [[Maestria|Maestrias]] podem melhorar a técnica, aumentar o dano (em vez de depender de bônus crescentes de acerto), reduzir custos ou evitar consequências específicas. Os aumentos de dano concretos serão balanceados.

## Rolagem de ataque

**Resultado de ataque = 3d6 + bônus natural do atributo aplicável + outros bônus ou penalidades aplicáveis.** O atributo utilizado é indicado pela arma, método ou magia. Como referência, Força em ataques corpo a corpo, Destreza à distância e o atributo de conjuração aplicável em ataques mágicos. A propriedade [[Propriedades das armas#Acuidade|Acuidade]] permite escolher Força ou Destreza. A aptidão natural é somada mesmo sem maestria; não se soma o valor bruto de 0–30 nem o mesmo bônus duas vezes. O atributo não é somado automaticamente ao dano: isso exige benefício ou regra expressa. Veja [[Atributos]] e [[Maestria]].

## Repetição de ataques

A penalidade cumulativa de +1 PM por ataque convencional anterior no ciclo é compartilhada por todos os métodos, independentemente de arma, alvo ou técnica vinculada. Trocar de método não reinicia a penalidade. [[Propriedades das armas#Leve|Leve]] permite que um par de ataques alternados com duas armas elegíveis compartilhe a mesma penalidade de repetição; não cria um segundo contador. O contador de ataques de oportunidade é independente, conforme [[Movimento#Ataque de oportunidade]]. Preparo e execução são etapas do mesmo ataque; a contabilização quando atravessam ciclos ainda será definida.

## Alcance à distância

A faixa de alcance da arma ou do método selecionado indica o mínimo e o máximo sem desvantagem por distância, incluindo os dois limites. Abaixo do mínimo ou acima do máximo, o ataque sofre desvantagem. Se o método tiver uma faixa própria, ela prevalece sobre a faixa geral da arma. Ver [[Armas#Alcance]]. Armas com Recarga Mágica consomem a Mana indicada a cada disparo.

## Resolução

1. Declarar arma, método de ataque, alvo e região (se [[Ataques direcionados|direcionado]]), verificando alcance, requisitos, preparação e PM. Identificar a DA, DP e proteção aplicáveis: armadura principal em ataques gerais e nas regiões que cobre; equipamento independente da região ou defesa natural em ataques localizados à cabeça, mãos ou pés.
2. Se o método declarado for Pesado e a arma possuir [[Propriedades das armas#Imparável|Imparável]], Aparar não é uma defesa elegível. Antes de qualquer rolagem de ataque, o alvo declara se utilizará uma defesa ativa (e qual) ou se confiará na proteção passiva. A reação consome PM. Só uma defesa ativa é permitida por ataque.
3. Conhecendo a defesa declarada, o atacante pode manter o ataque ou executar uma contra-defesa compatível (por exemplo, Fintar contra Aparar como ação adicional), mas não pode cancelar o ataque. Pagar os custos do ataque e das ações adicionais aplicáveis. Rolar 3d6 e somar o bônus natural do atributo e os modificadores aplicáveis. Se não atingir a DA, o golpe não causa dano efetivo; ainda verificar o grau de falha contra a DP. Caso contrário, resolver a defesa ativa declarada em disputa. Interpretação de trabalho: a defesa já declarada gasta PM mesmo se o ataque não alcançar a DA, mas não se presume falha da defesa por esse motivo.
4. Esquivar ou Aparar com sucesso anula o dano. Defender com escudo com sucesso garante a redução fixa pela Resistência efetiva do escudo. Se a reação falhar, o alvo sofre [[Guarda Aberta]], que afeta inclusive a DP naquele ataque.
5. Comparar o resultado final do ataque à DP efetiva (considerando modificadores aplicáveis, inclusive Guarda Aberta); uma margem de −5 ou inferior configura falha crítica do atacante, mesmo se o resultado não alcançar a DA. Uma margem ofensiva de 5 ou mais configura crítico. Se o golpe não alcançou a DA ou foi anulado, não há dano; caso contrário, calcular o dano bruto. Um ataque crítico causa **o dobro do dano do ataque** (interpretação de trabalho: dobrar o valor do dano rolado e seus modificadores pertinentes antes das reduções, não rolar dados adicionais). Um Defender bem-sucedido subtrai sua Resistência efetiva desse valor, até o mínimo de 0. Contra Pesado Imparável, a Resistência efetiva é a Resistência do escudo menos 1, com mínimo de 0.
6. Caso reste dano, aplicar a redução percentual da [[Defesa#Defesa passiva|Defesa Passiva (DP)]] quando aplicável, arredondando o dano final para cima. Armaduras médias/pesadas com proteção alta podem anular o dano quando a margem defensiva for de 5 ou mais, desde que o golpe tenha atingido a DA.

Após executar um Ataque Pesado com uma arma [[Propriedades das armas#Desequilibrada|Desequilibrada]], o atacante sofre Guarda Aberta, inclusive se errar. Contra um ataque de arma [[Propriedades das armas#Flexível|Flexível]], o defensor sofre −1 especificamente no teste de Aparar; isso não modifica o resultado da rolagem ofensiva nem a defesa passiva.

O modelo geral de [[Graus de sucesso]] continua adotado. Para a margem crítica ofensiva, **a referência é a DP, não a DA nem a rolagem de defesa ativa**. A DA continua sendo o limiar mínimo de dano efetivo, independentemente do grau. Uma falha crítica não implica automaticamente Guarda Aberta ou outra penalidade; suas consequências específicas ainda serão definidas. Uma margem defensiva de 5 ou mais frente à DP é usada para absorção, não para dobrar o dano. A relação dos extremos naturais com a DA, a defesa disputada e a anulação passiva ainda precisa ser fechada.

## Preparação e manobras

Certos ataques podem ser preparados num turno e executados no seguinte, conforme o custo e as condições indicados na descrição da arma. Dano integralmente absorvido não interrompe o preparo; receber dano positivo ou realizar outra ação com equipamento o interrompe por padrão, salvo propriedades como Armado. Ver [[Preparação de ataques]].

As [[Manobras de combate|manobras e habilidades]] vinculadas a métodos de ataque específicos normalmente usam o custo daquele ataque, salvo descrição própria. [[Fintar]] é ação separada, adicional ao Rápido declarado, requer maestria Iniciante ou superior e arma compatível; seu custo próprio de referência corresponde ao custo base do método, sem desconto exclusivo de primeiro ataque (modelo de teste). Mirar acrescenta 1 PM ao custo de um tiro para conceder +1 de acerto àquele tiro; os detalhes de duração e aplicação em caso de preparo permanecem em estudo. A descrição da arma determina quais manobras são compatíveis.

É possível atacar como reação à saída de um inimigo do alcance da arma, se houver PM, exceto no deslocamento concedido pela Esquiva. Apenas Normal e Rápido são permitidos, com custo base convencional e contador de repetição separado dos ataques comuns. Ver [[Movimento#Ataque de oportunidade]].

Ataques têm [[Tipos e origens de dano|tipo e origem de dano]].

[[Armas]] · [[Propriedades das armas]] · [[Defesa]] · [[Maestria]] · [[Graus de sucesso]] · [[Equipamentos]] · [[Guarda Aberta]]
