# Redução de dano e defesas — pendências

> [!note] Modelo de trabalho para os primeiros testes
> Nesta etapa, escolhemos uma fórmula provisória de redução percentual por margem e eficácia do tipo de dano. Os valores numéricos, as fichas dos equipamentos e algumas exceções ainda precisam de balanceamento.

## Base atual

- [[Armaduras]] seguem o modelo modular híbrido (armadura principal cobre peito/braços/pernas; cabeça, mãos e pés independentes). Catálogo experimental atualizado com DP de 8 a 13 e perdas de 0 a 5 PM; 9 fichas individuais. A DP 8 sem proteção serve de referência contra críticos, mas não reduz dano. O antigo catálogo com DP 3–13 é hipótese substituída.
- [[Tipos e origens de dano|Tipo e origem do dano]] são distintos e podem interferir nas propriedades defensivas.
- A [[Defesa#Defesa Absoluta|Defesa Absoluta (DA)]] determina se há dano efetivo; abaixo dela o golpe pode tocar sem causar dano. Falha crítica é um erro do atacante, definido pela margem contra DP, não por ficar abaixo da DA. A DA base de 5–6 é a referência de teste; armaduras podem incrementá-la. A DP efetiva é a referência do crítico ofensivo.
- Em [[Defesa#Defesa passiva]], se o ataque atingir a DA e superar a DP, o dano passa integralmente pela proteção. Se igualar ou ficar abaixo dela, a margem defensiva e a proteção (nenhuma, baixa, média ou alta) determinam a redução percentual.
- Em armaduras médias/pesadas com proteção alta aplicável, uma margem defensiva de 5 ou mais anula integralmente o dano de um ataque que tenha atingido a DA. A aplicação desse efeito quando um 3 natural gera falha crítica sem margem suficiente ainda está em discussão.
- Esquivar e Aparar bem-sucedidos anulam o dano; Defender bem-sucedido subtrai a Resistência fixa do [[Escudos|escudo]], até 0. O dano restante pode ser reduzido pela DP. Esquiva bem-sucedida também permite deslocamento lateral de até 1,5 m sem penalidade ou custo adicional e sem provocar ataques de oportunidade.
- Ataques críticos dobram o dano; o ataque deve alcançar a DA e superar a DP efetiva em 5 ou mais. Uma defesa ativa não altera a referência do crítico.
- Custos de referência: Defender 2 PM, Aparar 2 PM, Esquivar 3 PM. Sugeridos intervalos 2–3 PM, 2–3 PM e 3–4 PM, respectivamente.
- [[Guarda Aberta]] aplica +1 PM em ações com equipamento, −1 nas rolagens de defesa ativa e −2 na DP. Cessa automaticamente ao resolver a próxima ação da criatura, após aplicação das penalidades pertinentes, salvo reaplicação ou duração/efeito específico.
- Aparar exige maestria. Não há mais penalidade adicional de reposicionamento após falhar ao aparar: apenas Guarda Aberta. Isso não elimina possíveis consequências de ataques pesados e outras ações.
- Escudos possuem Resistência fixa. Durabilidade formal ainda não decidida; preferência por deixar avarias a critério do Mestre sem controle contínuo de desgaste. Resistência não se consome a cada bloqueio. Catálogo inicial: escudo grande, de batalha e de cavaleiro (resistências provisórias propostas 7, 3 e 5).

## Hipóteses anteriores (registro histórico)

Foram discutidas redução fixa, percentual, por margem e híbrida, inclusive uma possível estatística separada de Absorção de Dano (AD), com exemplo de ataque 11, DP 14, dano bruto 10, AD 4. Também se discutiu DP base com modificadores por tipo (exemplo anterior: DP 12, +2 contra corte, −2 contra concussão). Essas alternativas foram substituídas como modelo principal pela tabela percentual por margem e nível de proteção. A redução fixa permanece como modelo de escudos. A cota de malha de DP 10 do novo catálogo substitui o exemplo anterior de DP 12.

Histórico: após falhar ao aparar, cogitou-se um custo adicional de reposicionamento da arma. A hipótese foi descartada porque a Guarda Aberta já pune ações com equipamento; aplicar as duas penalidades levaria um aparar de 2 PM a custar 5 PM na segunda tentativa quando a guarda estivesse aberta.

A recuperação automática da guarda no início do turno foi sugerida anteriormente, mas não é regra. O padrão atual é fechar a guarda ao realizar a próxima ação, sem uma ação independente de 1 PM.

## Fluxo de resolução a completar

- [x] Escolher catálogo inicial de armaduras (protótipo), categorias e proteção por tipo de dano.
- [x] Escolher modelo de redução e anulação passiva; valores de trabalho em [[Defesa#Defesa passiva]].
- [x] Definir efeitos iniciais da Guarda Aberta e simplificar a falha ao Aparar.
- [x] Diferenciar escudos por redução fixa de Resistência.
- [x] Estabelecer referências de custos defensivos e recursos de Vida/Mana por classe.
- [x] Guarda fecha automaticamente na próxima ação, sem pagar uma ação separada de Fechar a Guarda; penalidades aplicáveis e reaplicação na resolução (detalhes de timing e não acúmulo em teste).
- [x] Declaração da defesa ativa após anunciar ataque e antes da rolagem; atacante pode mudar para contra-defesa, sem cancelar ataque. Empate em teste disputado: nova verificação com 3d6.
- [ ] Confirmar gasto de PM/efeitos da defesa declarada se o ataque erra a DA; modificadores do desempate e efeitos dos naturais.
- [x] Definir DA como requisito de acerto, distinta de DP e Defesa Ativa; dobrar dano crítico.
- [x] DA de referência 5–6, modificável por armaduras, e DP efetiva +5 como crítico ofensivo.
- [ ] Ajustar DA/DP, definir modificadores concretos e demais efeitos dos graus críticos e naturais em disputas e anulação passiva.
- [x] Definir famílias, métodos de ataque, propriedades, manobras básicas e preparação por arma.
- [x] Criar fichas individuais de armas (50 no catálogo atual), incluindo campo de preparo e execução para cada método.
- [ ] Revisar as fichas preenchidas e completar dúvidas remanescentes com dados de dano, custos em PM, alcance, requisitos, manobras e especializações. Ver [[Armas e ataques - balanceamento]].
- [x] Criar fichas individuais experimentais de 9 armaduras e 3 escudos, com DA/DP, proteção física, requisitos de armadura propostos, resistência e custos.
- [x] Definir cobertura e defesa localizada: região desprotegida usa defesa natural, sem somar a armadura principal. Todo elmo metálico oferece no mínimo +1 em resistência psíquica.
- [ ] Validar fichas e completar estatísticas das peças complementares, proteção não física, peso, requisitos dos escudos, penalidades por insuficiência de Força e durabilidade.
- [ ] Definir quais ataques cada defesa consegue evitar, testar custos e efeitos da Guarda Aberta e a resistência dos escudos.
- [x] Registrar iniciativa em ordem decrescente, com redução voluntária em 2 para organizar aliados. Ver [[Iniciativa]].
- [x] PM base 15, todos começam com máximo efetivo após penalidades e recuperam tudo no início do turno. Iniciativa 2d6 + Destreza; empate entre jogadores por acordo, com inimigos por nova rolagem 2d6.
- [x] Todos os métodos de ataque convencional compartilham um contador de repetição, mesmo ao trocar de arma; Leve permite pares alternados com o mesmo acréscimo. Ver [[Propriedades das armas#Leve]].
- [ ] Confirmar valor integral ou bônus de Destreza na iniciativa e reinício dos contadores no início do turno (modelo de trabalho); definir a contabilização do preparo quando atravessa ciclos.
- [x] Esquiva desloca lateralmente até 1,5 m sem ataque de oportunidade; alcance corpo a corpo comum de 1,5 m (exceto alcances específicos da ficha). Dano integralmente absorvido não interrompe preparo; dano positivo ou outra ação com equipamento interrompe por padrão; Armado é exceção contra ataques físicos e falta de concentração.
- [x] Deslocamento curto 1 PM por até 1,5 m, completo 2 PM por até o deslocamento base da criatura (4,5 m na maioria); ambos compartilham o acréscimo por repetição.
- [x] Ataques de oportunidade só Normal/Rápido, custo convencional e contador independente.
- [x] Ataques direcionados e referências de resistência das manobras registrados.
- [ ] Testar alcances específicos (desvantagem abaixo do mínimo e acima do máximo nas faixas à distância) e fechar efeitos de terreno, momento exato do ataque de oportunidade e deslocamentos forçados; dificuldades específicas das manobras e efeitos não mágicos; fórmula geral e dificuldade padrão de magias já registradas em [[Testes de resistência]].
- [x] Aos 0 de Vida, cai e realiza testes contra a morte; ao recuperar consciência, recebe metade dos PM máximos efetivos, arredondando para baixo. Confirmar proposta 3d6 contra 11, três sucessos/falhas, efeitos adicionais.
- [x] Conjuração: custo de PM por magia, pode atravessar turnos; não pode interromper voluntariamente, pode deslocar e esquivar, teste de resistência ao ser atingido. Ver [[Conjuração em combate]].
- [ ] Na etapa de classes e suas habilidades, definir valores de [[Vida]], [[Mana]] e Recuperação de mana por classe; multiclasse, recuperação, duração de turnos e recuperação fora de combate.
- [x] Fixar arredondamento do dano final para cima (0 quando anulado; não arredondar o valor removido). Manter a tabela percentual atual para teste.
- [ ] Simular combate em diferentes situações: ataques pequenos repetidos, golpes pesados, magia, múltiplos inimigos e personagens especializados. Balancear defesa, dano, PM, Vida e Mana em conjunto.

## Próximo foco recomendado

Testar as fichas de armas, armaduras e escudos, a frequência de críticos (referência DP efetiva +5), o arredondamento para cima e os percentuais adotados. Definir os valores dos complementos (estrutura e cobertura acordadas) e dificuldades específicas de resistência, modificadores do desempate, efeitos de deslocamento forçado, e a economia de preparo quando atravessa ciclos (contador de repetição dos ataques definido). Desenvolver as maestrias antes das habilidades das classes marciais. Vida e Mana serão definidas na etapa das classes. Depois, criar protótipos de personagens e testar o combate antes de fechar a progressão das maestrias e classes.

[[Desenvolvimento]] · [[Requisitos de equipamentos e Pontos de Movimento]] · [[Combate]] · [[Armaduras]] · [[Escudos]] · [[Vida]] · [[Mana]]

## Imparável

A propriedade [[Propriedades das armas#Imparável|Imparável]] já foi definida: certos Ataques Pesados não admitem Aparar e reduzem a Resistência efetiva de um Defender bem-sucedido em 1 (mínimo 0). Testar a distribuição da propriedade entre as armas de maior impacto, sua interação com fortes golpes e os custos de Esquivar/Defender. Não é redução permanente de resistência nem perda de durabilidade.
