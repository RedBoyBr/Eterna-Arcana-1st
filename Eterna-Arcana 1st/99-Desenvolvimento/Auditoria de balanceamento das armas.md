# Auditoria de balanceamento das armas

> **Registro experimental, não é regra.** Auditoria das 50 fichas vigentes em 23/12/2026 (commit de referência `c9b44f5`). Não altera dano, custo, requisito, propriedade, manobra ou família de nenhuma arma. A intenção é que nenhuma escolha seja simplesmente superior a outra quando ambas atendem ao mesmo propósito. Diferenças de custo, defesa, alcance, tipo de dano e estilo devem sustentar escolhas reais; requisitos ou capacidades futuras, isoladamente, não são garantia de equilíbrio.

## Atualização após a revisão do autor (23/12/2026)

A hipótese de contador compartilhado foi **confirmada**: toda ação de ataque convencional entra no mesmo contador, mesmo se método, arma ou alvo forem alterados. Ataques de oportunidade mantêm contador próprio. A regra consta em [[Movimento#Custos e repetição]]. A contagem do preparo ao atravessar ciclos continua em aberto.

A maestria é por família, mas os benefícios não são obrigatoriamente iguais para todas as armas. Uma família pode conter benefícios gerais, condicionais e específicos; registrar as especializações na nota de maestria, sem exigir por padrão uma progressão independente da arma. Ver [[Maestria#Benefícios gerais e específicos]].

Os dados abaixo são o retrato histórico anterior aos ajustes. As seguintes alterações experimentais foram implementadas após esta auditoria:

| Arma | Antes | Proposta aplicada |
| --- | --- | --- |
| [[Adaga]] | Rápido 1d4, 2 PM | Rápido 1d4, 1 PM |
| [[Rapieira]] | Normal 1d10, 3 PM | Normal 1d8, 3 PM |
| [[Estoque]] | Pesado 1d12, 4 PM | Pesado 2d6, 4 PM |
| [[Besta de repetição]] | Rápido 1d4, 2 PM | Rápido 1d4, 1 PM |

O benefício proposto de aparo exclusivo do Punhal foi registrado em [[Maestria — Adagas]] (grau a definir). As direções da Tonfa, Bastão de três seções e demais armas também foram registradas nas notas de maestria pertinentes, ainda sem números ou desbloqueios definitivos. As fusões de famílias seguiam em discussão na data da auditoria; Chicotes e Correntes já foram reunidas em [[Maestria — Chicotes e Correntes]] após este registro. A tabela e as comparações abaixo continuam sendo referência do estado anterior ao ajuste; não representam as fichas atualizadas.

## Revisão de Leve, Acuidade, Flexível e Desequilibrada (23/12/2026)

Nova rodada: as 17 armas Leves foram comparadas em pares alternados, com acréscimos 0/0/1/1/2/2... e 12 PM de ataque. Dano bruto médio máximo, sem acerto, defesa, críticos, maestria, guarda aberta ou custos de empunhar/repor munição; dois exemplares iguais prontos, distância válida comum aos métodos para ataques à distância. Os valores são anteriores aos ajustes desta rodada, exceto a Adaga, cujo Rápido já foi considerado de 2 PM.

| Arma(s) | Uma arma | Duas armas |
| --- | ---: | ---: |
| Cimitarra | 14,5 | 17,5 |
| Espada curta | 13,5 | 16 |
| Machado de mão | 13,5 | 15,5 |
| Martelos de batalha | 11,5 | 14,5 |
| Besta leve (a 12 m, método Normal) | 13,5 | 13,5 |
| Manopla, Manopla com garras, Bastão curto, Bastão de duas seções, Foice de mão, Martelo leve e Tonfa | 10,5 | 12,5 |
| Adaga, Dardo, Azagaia e Leque de guerra | 10,5 | 12 |
| Punhal de aparo | 10,5 | 11 |

A Espada grande produz 18 de dano bruto médio máximo com 12 PM. Após comparar as fichas, os ajustes foram aprovados para teste: Rápido da Adaga retorna a 2 PM; Rápido da Espada curta cai para 1d4; Pesado da Cimitarra passa a 5 PM (3+2). As demais armas Leves mantêm os números. O ataque de 1 PM poderá retornar como benefício específico da maestria de Adaga com requisitos a definir, não como custo base. A recarga dupla de bestas e a reposição de armas arremessadas são hipóteses pendentes de teste.

Flexível impõe −1 na rolagem de Aparar, não em Esquivar/Defender. Em um teste disputado 3d6 sem outros modificadores, com desempate repetido mantendo a penalidade, chances de defesa caem de 50% para cerca de 40% com −1; −2 deixaria cerca de 30%. Desvantagem inteira é mais severa e não é aplicada pela propriedade.

Desequilibrada causa Guarda Aberta ao realizar um Pesado e deve compensar com potência. Espada grande e Maça de duas mãos ficam com 2d8/5 PM, sem a propriedade. Machado grande passa a 2d10/5 PM, Martelo de guerra a 2d12/6 PM, ambos Desequilibrados. Com os custos novos, o acréscimo da Guarda Aberta deve ser observado em ciclos que repetem pesados. Não aplicar a característica a toda arma de duas mãos. Ver [[Propriedades das armas]].

## Método (auditoria original)

- Dano médio de um dado dN = (N + 1)/2, somando os dados. Dano fixo mantém seu valor.
- PM efetivos por ciclo variam por armadura, deslocamento e reserva defensiva. Com base 15, comparar orçamentos de ataque 9, 12 e 15 PM. Por exemplo, 9 PM podem representar armadura média (−3 PM) e reserva de 3 PM; 12 PM representam um personagem sem perda de PM mantendo 3 para reagir; 15 PM pressupõem gastar tudo atacando.
- Hipótese de teste: todos os ataques convencionais compartilham um contador de repetição (+1 PM por novo ataque, mesmo ao mudar de método). Preparação integra custo total e é paga no mesmo ciclo. Sem ataques preparados anteriormente, penalidades adicionais, manobras, deslocamento, custos de repor guarda, críticos, acerto, defesa, munição/Mana ou maestria na tabela abaixo. Para Versátil, tabela na empunhadura de duas mãos. Armas arremessáveis com método corpo a corpo são comparadas no corpo a corpo; custos de arremesso de várias fichas não estão definidos. Para armas exclusivamente à distância, exercícios no melhor alcance válido em que os métodos da sequência não sofrem desvantagem (um único valor de distância por sequência).
- Busca exaustiva de combinações de métodos até o orçamento. A tabela mostra dano bruto médio máximo **condicional a acertar todos os golpes**, não DPS real. Não compara naturalmente efetividade de controle, acesso a técnicas avançadas ou mão livre. Os contadores compartilhados foram confirmados após a auditoria; contadores separados eram apenas cenário comparativo.

## Resultados de todas as armas

| Arma | Família | Cenário | 9 PM | 12 PM | 15 PM | Diagnóstico / proposta para teste |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [[Adaga]] | Adagas | Corpo a corpo | 7,5 | 10,5 | 11 | Agilidade e arremesso; testar R de 1 PM (mantendo 1d4), sem tornar universal a redução de PM de armas Leves. |
| [[Punhal de aparo]] | Adagas | Corpo a corpo | 7 | 10,5 | 10,5 | Mesmo N e R inferior à Adaga. Dar vantagem defensiva própria (proposta: primeiro Aparar do ciclo custa −1 PM, se houver maestria). |
| [[Arco composto]] | Arcos | Distância ideal | 11 | 13,5 | 16,5 | N menor que arco longo por mesmo PM, mas Força 8 e menor mínimo de alcance. Pode oferecer P mais econômico (testar), não buffar antes de testar. |
| [[Arco curto]] | Arcos | Distância ideal | 10,5 | 13,5 | 15 | N 1d6 por 2 PM, bom para reservar PM e distâncias curtas; comparar com Besta de repetição. |
| [[Arco longo]] | Arcos | Distância ideal | 13 | 16,5 | 19,5 | N 1d10 por 3 PM até 60 m, P até 180 m; muito forte sem custo de munição/Força relevante; reforçar nicho de alcance, testar preparo. |
| [[Bastão de duas seções]] | Armas articuladas | Corpo a corpo | 9 | 10,5 | 13,5 | Dano/custo iguais ao Bastão curto; peso menor, Força 3, Flexível ainda sem efeito numérico. Diferenciar por controle ao desbloquear manobras. |
| [[Bastão de três seções]] | Armas articuladas | Corpo a corpo | 9 | 11 | 13,5 | Mesmo alcance/peso/custos do Bastão longo, menos dano em duas mãos, Força maior e grip restrito; acesso a Desarmar é sua vantagem. Testar N 1d10 ou técnica de controle mais econômica. |
| [[Pistola]] | Armas de fogo rúnicas | Distância ideal | 10,5 | 13,5 | 15 | R 1d6 por 2 PM, requisito 2, Armado; custo 2 Mana por disparo deve ter peso real no balanceamento. |
| [[Rifle]] | Armas de fogo rúnicas | Distância ideal | 13 | 16,5 | 19,5 | N 1d10 por 3 PM, 3 Mana por disparo; comparar com Besta pesada e Arco longo incluindo mana recuperada por turno e Armado. |
| [[Bastão curto]] | Bastões | Corpo a corpo | 9 | 10,5 | 13,5 | Mesmo dano da Manopla, mais pesado e menos manobras. Diferenciar defesa/requisito ou custo de técnica, não tornar golpe universalmente melhor. |
| [[Bastão longo]] | Bastões | Corpo a corpo | 11 | 13,5 | 16,5 | O autor já aumentou PM para 3/4/5; manter para primeiro teste. Alcance 3 m, Versátil e controle; comparar com Tridente. |
| [[Tonfa]] | Bastões | Corpo a corpo | 9 | 10,5 | 13,5 | Igual dano/custos ao Bastão curto, Força 3 vs 2. Tem Fintar em vez de Empurrar. Testar nicho defensivo com maestria, evitando copiar o Punhal sem diferenças. |
| [[Besta de repetição]] | Bestas | Distância ideal | 10,5 | 10,5 | 14 | N 1d6 por 2 PM versus Besta leve N 1d8 por 3 PM. Testar R de 1 PM e capacidade de disparos/recarga fictícios definidos depois; pressão de defesa é forte. |
| [[Besta leve]] | Bestas | Distância ideal | 9 | 13,5 | 13,5 | Boa economia com uma mão e Armado; limita por faixa/munição. |
| [[Besta pesada]] | Bestas | Distância ideal | 13 | 13 | 19,5 | N 1d12 por 4 PM, Armado, faixa 24–120 m; valor por tiro. Requisito 10 é alto frente ao Rifle; testar preparação mantida e custo de mana concorrente. |
| [[Chicote]] | Chicotes | Corpo a corpo | 7 | 8 | 10,5 | Dano baixo; só compensa plenamente com Agarrar/Desarmar, que exigem grau de maestria. Mão livre distingue Corrente. |
| [[Corrente de combate]] | Correntes | Corpo a corpo | 9 | 10,5 | 13,5 | Derrubar adicional, dano maior que Chicote, mas duas mãos e maior Força; testar controle e custo antes de aumentar dado. |
| [[Dardo]] | Dardos | Distância ideal | 7,5 | 10,5 | 11 | Dedicado ao arremesso, alcance 24 m, peso baixo, Mirar; definir se uma Adaga arremessada usa método próprio para evitar duplicação. |
| [[Cimitarra]] | Espadas | Corpo a corpo | 13 | 14,5 | 19,5 | P 1d12 por 4 PM, R 1d6 por 2 PM; excelente, mas mais pesada e sem perfuração. Testar P 1d10 ou manter como corte especializado. |
| [[Espada curta]] | Espadas | Corpo a corpo | 11 | 13,5 | 16,5 | Conservar corte/perfuração, menor requisito e empunhadura de uma mão; referência versátil de armas leves. |
| [[Espada grande]] | Espadas | Corpo a corpo | 14 | 18 | 21 | Especialização em corte de alto dano por ataque e resistência de escudo; perde mão livre, R e mobilidade se houver custo de peso. |
| [[Espada longa]] | Espadas | Corpo a corpo | 13,5 | 16,5 | 19 | Versatilidade e dois dados maiores em duas mãos; em duas mãos, R de 1d8 por 2 PM é forte. Testar R 1d4/1d6, ou custo 3 PM. |
| [[Estoque]] | Espadas | Corpo a corpo | 13 | 16,5 | 19,5 | R e N iguais aos da Rapieira, mas duas mãos/Força 6; P é única vantagem básica. Testar N 1d10 e P 2d6 por 4 ou 2d8 por 5 PM. |
| [[Rapieira]] | Espadas | Corpo a corpo | 11 | 16,5 | 16,5 | N 1d10 por 3 PM, Força 3, uma mão: compete com armas de duas mãos. Testar N 1d8, reservando seu benefício para Fintar/Aparar. |
| [[Foice de guerra]] | Foices | Corpo a corpo | 11,5 | 14 | 16 | N por 3 PM e P 2d6 por 5 PM, alcance 3 m; controlar por maestria; especializada comparada à Alabarda (que tem perfuração/Empurrar). |
| [[Foice de mão]] | Foices | Corpo a corpo | 9 | 10,5 | 13,5 | Menor dano que Cimitarra, mas menor requisito, peso e Derrubar. Tornar a diferença de controle relevante; não só elevar dano. |
| [[Funda]] | Fundas | Distância ideal | 7,5 | 10,5 | 11 | Dano baixo, uma mão, requisito 2 e concussão à distância; conserva alternativas contra proteção de corte/perfuração. |
| [[Funda de haste]] | Fundas | Distância ideal | 9 | 10,5 | 13,5 | Maior alcance, duas mãos e dados maiores com custo maior; testar se seu alcance compensa sem tornar Funda curta obsoleta. |
| [[Alabarda]] | Lanças | Corpo a corpo | 11 | 14 | 16,5 | Corte/perfuração e controle amplo; comparar com Gleiva e Foice de guerra. Não dar o mesmo bônus de manobra a todas. |
| [[Azagaia]] | Lanças | Corpo a corpo | 7,5 | 10,5 | 11 | Alcance de arremesso superior ao da Adaga; esclarecer custo/método do arremesso e recuperação. |
| [[Gleiva]] | Lanças | Corpo a corpo | 11 | 14,5 | 18 | P 2d8 por 6 PM, maior pico que Alabarda, mas controle/versatilidade inferiores; avaliar P 2d8 por 5 PM ou propriedade específica. |
| [[Lança de cavalaria]] | Lanças | Corpo a corpo | 11 | 13 | 16,5 | Ainda sem empunhadura/combate montado. Não concluir equilíbrio antes de definir essa situação. |
| [[Lança de uma mão]] | Lanças | Corpo a corpo | 11 | 13,5 | 16,5 | Alcance 3 m, arremesso, mão livre e PM baixos; testar pequeno custo/limitação de uso muito próximo somente se necessário. |
| [[Pique]] | Lanças | Corpo a corpo | 11 | 13 | 16,5 | Alcance 4,5 m é seu nicho, não precisa igualar dano de arma curta. Delimitar alcance mínimo apenas se teste indicar problema. |
| [[Tridente]] | Lanças | Corpo a corpo | 12 | 16,5 | 17,5 | N de 1d10 por 3 PM em duas mãos e alcance 3 m; opção forte. Preservar controle, mas testar N 1d8 em duas mãos (ou 4 PM para N). |
| [[Leque de guerra]] | Leques | Corpo a corpo | 7,5 | 10,5 | 11 | Dano/custos idênticos à Adaga, sem arremesso; Desarmar por maestria e corte. Considerar arquétipo de lâmina defensiva/controle; sem bônus de dissimulação automático. |
| [[Maça de duas mãos]] | Maças | Corpo a corpo | 13 | 18 | 19,5 | Mesmo dano/custos e requisito que Mangual de duas mãos; distinguir Empurrar, Aparo e manobras, ou igualar peso se for variante estética. |
| [[Maça de uma mão]] | Maças | Corpo a corpo | 11 | 13,5 | 16,5 | N 1d8 por 3 PM; menos portátil que Manopla, mas dano bruto e Derrubar avançado justificam. |
| [[Machado de batalha]] | Machados | Corpo a corpo | 12 | 16,5 | 17,5 | Dano N/P em duas mãos similar à Espada longa, R menor e Força maior; Derrubar em vez de Fintar. Testar P 2d6 mantendo 5 PM ou benefício de Derrubar. |
| [[Machado de mão]] | Machados | Corpo a corpo | 11 | 13,5 | 16,5 | Dano N/P similar à Maça de uma mão, menor peso, arremesso, corte; preserva utilidade. |
| [[Machado grande]] | Machados | Corpo a corpo | 13 | 17,5 | 22 | P 2d10 por 6 PM, corte; N 1d12 por 4 PM inferior ao 2d6 da Espada grande na média. Pico é seu nicho; avaliar 2d6 N ou manter e testar P. |
| [[Mangual]] | Manguais | Corpo a corpo | 13 | 13,5 | 19,5 | N 1d8/P 1d12 por 3/4 PM, sem R; diferenciar por controle em vez de dar penalidade genérica a toda defesa inimiga. |
| [[Mangual de duas mãos]] | Manguais | Corpo a corpo | 13 | 18 | 19,5 | Mesmo perfil da Maça de duas mãos; peso menor, Desarmar em vez de Empurrar. Flexível e especializações precisam de utilidade concreta. |
| [[Manopla]] | Manoplas | Corpo a corpo | 9 | 10,5 | 13,5 | Comparada ao Bastão curto, igual dano/custos/Força, metade do peso e manobra adicional. Decidir limites de Aparar e mãos ocupadas. |
| [[Manopla com garras]] | Manoplas | Corpo a corpo | 9 | 10,5 | 13,5 | Mesmo dano, mais pesada e menos manobras; corte/perfuração são alternativas, testar com armaduras de proteções distintas. |
| [[Martelo de guerra]] | Martelos | Corpo a corpo | 14 | 18 | 22 | 2d10 por 6 PM; concussão e excelente contra escudos. Comprometimento de PM alto; parear com outras armas de duas mãos. |
| [[Martelo leve]] | Martelos | Corpo a corpo | 9 | 10,5 | 13,5 | Arremesso e menor requisito frente ao Martelo de batalha; mantém utilidade de suporte. |
| [[Martelos de batalha]] | Martelos | Corpo a corpo | 11 | 11,5 | 16,5 | P mais forte que Martelo leve (1d10 vs 1d8), mas sem arremesso; pode manter. |
| [[Picareta de guerra]] | Martelos | Corpo a corpo | 13 | 13,5 | 19,5 | Perfuração em uma mão com P 1d12 por 4 PM; nicho por tipo, não conceder penetração de armadura automática. |
| [[Zarabatana]] | Zarabatanas | Distância ideal | 6 | 6 | 8 | Dano fixo 2 por 2 PM; baixa demais como arma de dano principal. Só fechar após definir munições mágicas/efeitos ficcionais, sem bônus padrão inventado. |

## Pontos prioritários

1. **Repetição:** fazer todos os ataques convencionais compartilharem o mesmo contador, independentemente do método ou arma usada, como proposta inicial. Ex.: Espada longa (duas mãos) produz máximo de 16,5 de dano bruto médio com 12 PM assim; contadores separados elevam a 20. Cimitarra: 14,5 vs 18. A troca de método deve ser escolhida por contexto, não para zerar a penalidade. Ataques de oportunidade continuam com contador separado, conforme regra já definida. Definir o preparo/execução como uma única ação para efeito de repetição (não cobrar repetição duas vezes); como cobrar se atravessar ciclos precisa de teste.
2. **Armas curtas:** Manopla e Bastão curto têm mesmos PM, dano, alcance e requisito; Manopla pesa 0,5 kg vs 1 kg, oferece Agarrar adicional. O Bastão curto precisa de uma vantagem, por exemplo especialização de aparo. Não pressupor que a Manopla tenha mão livre ou imunidade a desarmar; isso exigiria decisão. Punhal de aparo tem rápido inferior à Adaga e perde seu arremesso; precisa concretizar utilidade defensiva. Uma opção a testar é −1 PM no primeiro Aparar do ciclo, condicionado à maestria, não acumulável. Tonfa pode ter outra vantagem defensiva/contra-defesa. Adaga pode experimentar R de 1 PM (1d4): mesmo sendo mais fraca por ataque, reserva PM e pressiona reações. Não aplicar esse desconto a toda arma Leve.
3. **Lâminas e alcance:** Rapieira tem N 1d10/3 PM com uma mão e Força 3; Estoque tem o mesmo N, duas mãos e Força 6, mas permite P. Proposta: N da Rapieira 1d8; Estoque mantém N 1d10 e ganha um pesado mais significativo. Tridente: N 1d10 por 3 PM, alcance 3 m, Versátil e manobras; avaliar N 1d8 em duas mãos ou aumentar PM de N a 4. Bastão longo já ajustado para 3/4/5 PM; não reduzir de novo sem teste. Bastão de três seções precisa de nicho técnico, pois o Bastão longo tem mesmo alcance/custos e dados maiores em duas mãos.
4. **Escudos:** a Resistência 3/5/7 cria especialização natural de dano alto por golpe, mas os três escudos ainda não têm custos ou requisitos próprios. Se a defesa sempre tiver custo 2 PM, a Resistência 7 é simplesmente melhor que 5 e 3. Hipótese: Batalha 3 (Defender 2 PM, sem perda adicional de PM), Cavaleiro 5 (2 PM, perda de 1 PM) e Grande 7 (3 PM, perda de 2 PM). Avaliar requisitos e uso de mão junto das armaduras. São valores experimentais, não alterações.
5. **À distância:** definir alcance absoluto ou adjudicação para impossibilidade física (a faixa atual não impede disparar além do máximo, só dá desvantagem), efeitos de cobertura, munição, carregamento e custo/recuperação de Mana. Besta de repetição precisa de cadência real frente à Besta leve, mas um R de 1 PM pode drenar rapidamente os PM defensivos; calibrar. Não concluir que o Arco longo é sempre superior ao Rifle: alcance, Armado, Força e recurso de Mana são diferentes. Zarabatana deve ganhar função específica de jogo pelas munições especiais antes de receber números definitivos. Armas à distância não devem ameaçar com ataque de oportunidade em todo o intervalo de disparo; revisar a regra (proposta de limitar aos alcances corpo a corpo, sem fechar regra aqui).
6. **Controle:** Chicote (8 de dano bruto a 12 PM) e Corrente (10,5) são escolhas válidas se Agarrar/Desarmar/Derrubar funcionarem com regularidade. Não maximizar dano de arma de controle. Uma técnica prometida que só aparece muito tarde ou que tem teste desproporcionalmente difícil não deve contar como vantagem disponível desde o início.

## Cenários defensivos de verificação

Valores abaixo são calculados exatamente pelas distribuições dos dados, com orçamento 12 PM, contador compartilhado e empunhadura de duas mãos quando disponível. O cenário Escudo é um teste-limite: cada ataque é bloqueado com sucesso, sem crítico nem armadura e sem considerar orçamento do defensor; a resistência fixa 5 é subtraída de cada golpe. O cenário Malha usa DP 10, DA 5, sem defesa ativa, rolagem 3d6 sem bônus, crítico por margem +5 e proteções alta contra corte, média contra perfuração, baixa contra concussão, incluindo redução percentual e arredondamento da ficha. Naturais especiais não considerados. A otimização permite escolher método e tipo listado por ataque em cada cenário; não representa uma luta real.

| Arma | Bruto | Escudo 5 | Cota de malha |
| --- | ---: | ---: | ---: |
| [[Adaga]] | 10,5 | 0,50 | 10,47 |
| [[Manopla]] | 10,5 | 1,50 | 11,24 |
| [[Espada curta]] | 13,5 | 3,00 | 13,31 |
| [[Rapieira]] | 16,5 | 4,50 | 16,15 |
| [[Espada grande]] | 18 | 8,31 | 14,98 |
| [[Martelo de guerra]] | 18 | 8,38 | 18,86 |
| [[Pique]] | 13 | 4,67 | 12,66 |
| [[Chicote]] | 8 | 0,33 | 6,78 |

O dano estimado com malha pode superar o bruto sem crítico por conta da margem ofensiva. A conclusão não é igualar as linhas. A Espada grande é forte contra escudo e tem maior dano por golpe; o Martelo de guerra tem vantagem contra a malha protótipo; Adaga poderia ganhar eficiência e reserva de PM; Pique e Chicote valem por alcance/controle, não por dano puro. Defesas ativas bem-sucedidas e orçamento real do defensor precisam ser simulados/testados separadamente.

## Famílias de maestria — possíveis fusões

A semelhança de dano não é suficiente para agrupar. A regra de trabalho é família = técnicas compartilhadas; equipamentos podem continuar com fichas próprias. Proposta conservadora: 18 famílias em vez de 20.

| Situação atual | Sugestão | Por quê |
| --- | --- | --- |
| Maças + Martelos | Armas de impacto (Maças, Martelos e Picareta como especializações) | Movimento e domínio básico próximos no sistema, mesmo quando a picareta causa perfuração. |
| Chicotes + Correntes | Armas flexíveis de alcance — união aprovada posteriormente | Controle e alcance semelhantes, especialização de empunhadura/arma. Ver [[Maestria — Chicotes e Correntes]]. |
| Lanças | Renomear para Armas de haste (sem alterar contagem) | Já reúne Alabarda e Gleiva, além de lanças. A Foice de guerra pode integrar como especialização se o autor preferir, mantendo a Foice de mão em sua categoria. |
| Manguais + Armas articuladas | Manter separados inicialmente | Nem toda arma flexível exige a mesma técnica; possível família superior organizacional ou ramos caso o autor prefira. |
| Dardos, Zarabatanas e Leques | Manter por ora | Uma única arma numa família não é problema se tiver técnica de fato própria; não unir como maestria genérica de "armas exóticas" ou "arremessáveis". |

## Próximas decisões

- [x] Confirmar contador de repetição compartilhado entre todos os ataques convencionais.
- [ ] Definir contabilização do preparo/executar atravessando ciclos.
- [x] Definir efeitos iniciais de Leve, Acuidade, Flexível e Desequilibrada e registrar ajustes de teste nas fichas.
- [ ] Fixar requisitos/graus dos benefícios condicionais, testar recarga/reposição e aplicação de Leve fora do turno, sem empilhar bônus universais.
- [ ] Fechar custos/requisitos de escudos e os limites de defesa de cada equipamento.
- [ ] Rever armas com dominância aparente, começando por Manopla/Bastão curto, Rapieira/Estoque, Bastão longo/Bastão de três seções e Besta leve/de repetição.
- [ ] Testar pelo menos três estilos: agressor com escudo (uma mão), guerreiro de duas mãos e controlador móvel. Testar contra alvo sem defesa ativa, proteção passiva e inimigo com 9/12/15 PM que escolhe defender/reservar PM; depois adicionar arma à distância e magia. Medir dano final, ataques anulados, PM remanescentes, guarda aberta e casos em que a manobra altera o resultado.
- [ ] Reavaliar danos quando Vida, Mana e Recuperação de Mana variarem por classe. Ainda não é possível garantir equilíbrio global sem esses parâmetros.

[[Desenvolvimento]] · [[Armas e ataques - balanceamento]] · [[Armas]] · [[Maestria]] · [[Defesa]] · [[Escudos]] · [[Movimento]] · [[Manobras de combate]]

## Migração de atributos

As comparações e os requisitos numéricos documentados nas tabelas de auditoria anteriores são históricos (escala 0–20). Os 50 requisitos vigentes estão nas fichas de armas, agora na escala 0–30, convertidos proporcionalmente e arredondados para cima. A migração não altera danos, custos ou propriedades auditadas.

## Ajuste posterior — Rapieira

A configuração usada nesta auditoria é histórica. Rapieira sem maestria volta a ter Normal 1d10 e recebe Rápido 1d6, com os mesmos custos 3/2 PM, respectivamente. A maestria técnica foi desenvolvida com Riposta e Estocada precisa; avaliar novamente a comparação com Espada curta e Estoque, inclusive o benefício de Leve e a ausência de Pesado na Rapieira. Ver [[Maestria — Espadas]].

## Cenários de orçamento de PM

> [!note] Referência de balanceamento — não constitui nova regra.
> O autor reforçou que os 15 PM base são compartilhados entre ataque, movimento e defesas (inclusive reações fora do turno); o máximo efetivo pode ser menor devido a armaduras, requisitos ou outros modificadores. Avaliar habilidades em turnos realistas, não como se todos os PM fossem sempre destinados a ataques.

| Cenário | PM destinados à ofensiva (referência) | PM restantes em máximo efetivo de 15 |
| --- | ---: | ---: |
| Defensivo | 5 | 10 |
| Equilibrado | 8 | 7 |
| Agressivo | 11 | 4 |

Os valores são limites aproximados para comparações; cabem no máximo efetivo após reservar deslocamento e defesas, não são reservas independentes ou custos obrigatórios. Adaptar ao equipamento e contexto; PM ofensivos incluem preparo, execução, repetição, Mirar e técnicas adicionais. Considerar PM que precisam permanecer até o próximo turno para Esquivar, Defender, Aparar e outras reações. A tabela histórica de 9/12/15 PM exclusivamente ofensivos permanece como referência do potencial máximo, não uma expectativa de turno equilibrado.

Exemplo (Mestre, [[Funda de haste]]): Bombardeio custa 5 PM de base, mais repetição se já houve ataques; com dois alvos, 2d6 por alvo correspondem a 14 de dano bruto médio total, e com três, a 21 de dano bruto médio total **(dano, não PM)**. Em 15 PM, Bombardeio como primeiro ataque (5 PM) seguido de um deslocamento completo (2 PM) deixa 8 PM para defesa/reação. Dois Pesados convencionais (4 + 5 PM) deixam 4 PM após o mesmo deslocamento. A comparação não considera DA/DP, crítico, defesas ativas, alcance, agrupamento ou munição, que precisam de testes separados.

[[Movimento]] · [[Defesa]] · [[Maestria — Fundas]] · [[Desenvolvimento]]
