# Redução de dano e defesas — pendências

> [!note] Próxima etapa de desenvolvimento
> Esta nota reúne hipóteses discutidas, não uma escolha de fórmula.

## Base acordada

- [[Armaduras]] seguem o modelo modular híbrido (armadura principal + complementos) e possuem categorias e características específicas.
- A proteção passiva determina se o ataque atravessa a proteção com dano integral ou recebe redução. Não é uma classe de armadura à D&D que faz todos os resultados inferiores errarem automaticamente.
- [[Tipos e origens de dano|Tipo e origem do dano]] são características distintas; podem interferir nas propriedades defensivas.
- [[Defesa]] ativa bem-sucedida anula o dano ao personagem; uma tentativa falha abre a guarda, mas preserva alguma proteção passiva quando ela seria aplicável.
- [[Guarda Aberta]] pode ser reutilizada por ações, ataques pesados, magias e manobras; dura até a criatura fechar a guarda, salvo efeito/duração específico.
- Aparar exige maestria e falhar compromete o uso da arma, com custo adicional. Defender exige escudo; a possibilidade de o escudo sofrer dano/desgaste mesmo no sucesso está em discussão.

## Hipóteses para a fórmula de proteção

| Modelo | Funcionamento |
| --- | --- |
| Redução fixa | Subtrai um valor de dano predeterminado |
| Redução percentual | Absorve uma parcela percentual do dano |
| Redução por margem | A diferença entre ataque e proteção define a redução |
| Redução híbrida | A margem determina a eficácia da absorção da armadura |

Um modelo possível, ainda não adotado, é separar **Defesa Passiva (DP)**, dificuldade de atravessar a proteção, de **Absorção de Dano (AD)**, quantidade de dano que pode ser absorvida. Exemplo meramente ilustrativo de redução fixa: ataque 11, proteção 14, dano bruto 10, absorção 4 → dano recebido 6. Importante: não tratar AD como estatística estabelecida até a decisão sobre o modelo.

Também se discutiu defesa passiva base com modificadores por tipo/origem, em vez de um valor por tipo. Exemplo ilustrativo: cota de malha com DP 12, +2 contra cortes e −2 contra concussão, 3 PM de perda, Força mínima 8 e ideal 12. Os valores e a própria fórmula permanecem abertos.

A fórmula deve funcionar com Guarda Aberta, evitando que falhar em uma reação elimine toda proteção sem motivo. Foram propostas: reduzir a absorção, reduzir o valor defensivo, acrescentar dano conforme margem. Nenhuma fórmula foi escolhida.

## Fluxo de resolução a completar

- [ ] Escolher catálogo inicial de armaduras, vestimentas e complementos.
- [ ] Definir proteção passiva, propriedades contra tipos e origens de dano, e tratamento de empate entre ataque e defesa passiva.
- [ ] Escolher a fórmula de redução do dano, arredondamento e eventual dano mínimo.
- [ ] Definir efeito numérico da Guarda Aberta, como fechar (ação, natural ou híbrido), custo, duração de exceções e acúmulo/reaplicação. A sugestão de recuperação automática no início do turno com fechamento antecipado por PM ainda não foi aceita.
- [ ] Definir declaração de defesa ativa: antes da rolagem de ataque, depois dela e antes do dano (sugestão), ou depois do dano.
- [ ] Resolver empates em disputas, efeitos de resultados naturais de ambas as partes, efeitos de graus críticos sobre ataque, defesa e dano.
- [ ] Definir custos e requisitos de esquivar, defender e aparar, e quais tipos de ataque cada ação pode evitar.
- [ ] Definir custo adicional quando a arma exige reposicionamento, como é consumido, se persiste entre turnos e se pode acumular após falhas consecutivas. Aplicabilidade às ações com a arma já está estabelecida.
- [ ] Definir escudos e seu dano/desgaste, incluindo se ocorre em todo bloqueio ou só em impactos específicos.
- [ ] Consolidar PM padrão, PM antes do primeiro turno, reinício de contadores de repetição e identidade das ações repetidas; depois balancear custos, dano e Vida.
- [ ] Verificar o impacto nos ataques pesados, magias, maestrias e equipamentos complementares.

[[Desenvolvimento]] · [[Requisitos de equipamentos e Pontos de Movimento]] · [[Combate]] · [[Armaduras]] · [[Escudos]]
