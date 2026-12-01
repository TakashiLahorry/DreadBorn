# DreadBorn — Compêndio de Cartas e Disciplinas

> Disciplinas, Estelas, polarização, slots e catálogo de cartas.

**Projeto:** DreadBorn  
**Estado:** versão de playtest 0.1.

## Navegação

- [Sistemas de Cartas](#fonte-1)
- [Cartas Marciais](#fonte-2)
- [Cartas Técnicas](#fonte-3)
- [Magia Arcana](#fonte-4)
- [Cartas Sutis](#fonte-5)
- [Cartas Híbridas](#fonte-6)
- [Cartas Balísticas](#fonte-7)
- [Cartas Passivas](#cartas-passivas)
- [Decisões consolidadas](#decisoes-consolidadas)
- [Material consolidado](#material-consolidado)

## Decisões consolidadas

- Seis disciplinas ativas: Marcial, Técnica, Arcana, Sutil, Híbrida e Balística. 30 cartas por disciplina, **180 cartas**. A Linha Passiva é um espaço de passivas, não uma sétima disciplina ativa.
- Há **30 Cartas Passivas**. Cada personagem pode equipar uma por vez em seu único slot passivo já previsto; não se cria slot adicional. Enquanto equipada, a carta impede o uso da Habilidade Inata do arquétipo; a habilidade não é apagada e volta a poder ser usada quando a carta é removida.
- O slot passivo é separado dos slots de disciplinas ativas. Cartas Passivas não têm custo de ativação nem consomem Custo de Capacidade dos slots ativos.
- Polarização compatível: metade do Custo de Capacidade, arredondada para cima. Incompatível: Custo de Capacidade **dobrado** (2 vira 4); custo de ativação PVig/PM não se altera.
- Raridade e nível de aprimoramento são separados. A tabela de raridades, níveis e índice está no [Guia de Progressão e Consumíveis](09-Progressao-e-Consumiveis.md).
- O escalonamento padrão aplica `+I` ao efeito numérico principal: dano e impacto de postura em ataques; cura ou recursos restaurados em cartas de recuperação; bônus, penalidades, alcance, duração ou usos em cartas utilitárias. Em cartas ofensivas, Custo de Capacidade, custo de ativação e requisito principal também recebem `+I`, como no exemplo abaixo. Cartas utilitárias não aumentam custos se o benefício escalonado não justificar esse aumento. Um escalonamento explícito na ficha prevalece sobre esta regra geral; cartas sem resultado numérico escalável permanecem em Comum N1.
- Todas as cartas deste catálogo começam em **Comum N1**; a linha de raridade/nível de cada entrada é o estado-base, não uma melhoria já aplicada.
- Cartas Passivas podem escalar somente o efeito indicado; não recebem custo de ativação nem Custo de Capacidade.
- Um ataque com carta não soma seu dano aos dados-base nem ao modificador de atributo da arma: o dano da carta os substitui. Características e passivos da arma só se aplicam se forem compatíveis e explicitamente acionados; se a carta definir alcance ou tipo de dano, vale o da carta. A mão secundária só participa se a carta ou ação disser isso expressamente.
- Cartas não são necessárias para realizar ataques básicos. As regras de ataque físico e mágico básico, custos e recuperação de recursos estão no [Livro do Jogador](01-Livro-do-Jogador.md).
- Forma, Fluxo, Nexo e Vórtice são os quatro símbolos de polarização. Balística possui cartas e ramo próprios.
- As cartas são **Estelas de Runa**, fragmentos do Tear; o **Arnês Rúnico**, equipamento de todo jogador, permite guardá-las e canalizá-las.

### Campos do layout de cada Estela

Nome; disciplina; polarização; raridade `[R]`; nível `[N]`; Custo de Capacidade; custo de ativação (PVig/PM); requisito de atributo; tipo de ação (Ação, Ação Bônus ou Ação Extra/PER); alcance; efeito; impacto de postura (PP); escalonamento específico, quando houver exceção à regra padrão.

Cartas Passivas também registram raridade, nível, polarização, requisito, alcance e efeito; usam Custo de Capacidade 0 no slot passivo, ativação contínua ou por gatilho, não consomem ação e não causam impacto de postura, salvo quando o efeito indicar o contrário. Indique escalonamento específico quando a regra padrão não descrever corretamente a progressão do efeito.

### Raridade e nível de aprimoramento de cartas

Consulte o [Guia de Progressão e Consumíveis](09-Progressao-e-Consumiveis.md) para os valores de raridade, níveis e índice. A fórmula de cartas é `I_carta = [R] + piso(N/2)`; o campo **Escalonamento** nomeia cada valor que recebe `+I_carta`. Não aplique o índice a todo número da ficha automaticamente. Equipamentos usam uma progressão diferente.

## Material consolidado

> As decisões consolidadas e regras de playtest acima prevalecem sobre eventuais instruções divergentes no material de origem transcrito abaixo.

<a id="fonte-1"></a>

## Sistemas de Cartas

Fonte: [Sistemas de Cartas.pdf](<../Rascunhos/Sistemas de Cartas.pdf>)


🎴 FASE 3: DISCIPLINAS, SLOTS, POLARIZAÇÃO E RÓTULOS DAS CARTAS Nesta terceira fase, definimos a matemática de alocação de cartas , o funcionamento detalhado da Polarização de Slots e a estrutura padronizada (rótulo) que todas as 180 cartas do jogo utilizarão. 🗂

1. As 6 Disciplinas de Cartas + Linha Passiva As cartas de habilidades são divididas em 6 disciplinas ativas principais, além da linha dedicada a cartas passivas:
- Marcial (Impacto e Brutalidade Física)
- Foco : Golpes pesados, quebra direta de postura, varreduras e bloqueios corporais.
- Recurso Utilizado : Principalmente Vigor (PVig) .
- Requisito Dominante : Força (FOR) .
- Técnica (Precisão e Esgrima Tática)
- Foco : Manobras de contra-ataque, desarmar, reposicionamento rápido e aprimoramento de testes de Parry e Esquiva.
- Recurso Utilizado : Vigor (PVig) .
- Requisito Dominante : Destreza (DES) .
- Arcana (Conjuradores e Elementos)
- Foco : Magia elemental, explosões em área, barreiras protetoras e controle de terreno.
- Recurso Utilizado : Mana (PM) .
- Requisito Dominante : Inteligência (INT) ou Fé (FÉ) .
- Sutil (Emboscada e Pontos Vitais)
- Foco : Ataques furtivos, aplicação de venenos/sangramento e maximização de dano crítico contra alvos em Ruptura de Postura .
- Recurso Utilizado : Vigor (PVig) / Mana (PM) .
- Requisito Dominante : Destreza (DES) ou Sorte (SOR) .
- Híbrida (Sinergia Interdisciplinar)
- Foco : Combinação de duas disciplinas (ex: Marcial + Arcana = Lâmina Elemental; Técnica + Sutil = Lâmina Sombra).
- Recurso Utilizado : Consumo misto de Vigor + Mana .
- Requisito Dominante : Exige requisitos duplos de atributos.
- Balística (Combate à Distância)
- Foco : Disparos e arremessos com arcos, bestas e outras armas de projétil; precisão, perfuração de guarda e controle de distância.
- Recurso Utilizado : Predominantemente Vigor (PVig).
- Requisito Dominante : Destreza (DES).
- Linha Passiva (Efeitos Contínuos e Condicionais)
- Foco : Modificadores permanentes, aprimoramento de regeneração de recursos, auras e gatilhos automáticos de reação.
- Recurso Utilizado : Não consomem Vigor/Mana para ativar e não ocupam o Teto de Capacidade Ativa . ⚡

2. Mecânica de Polarização de Slots e Redução de Custo A polarização é a mecânica central para otimizar o Teto de Capacidade do personagem (que inicia em 10 pontos no Nível 1).


A. Os 4 Símbolos de Polarização Existem 4 marcas/marcações universais de Polarização no universo do jogo:
- 🟨 Forma (Alpha) : Cartas focadas em estrutura física, peso e retenção.
- 🟦 Fluxo (Beta) : Cartas focadas em agilidade, movimento e velocidade de reação.
- 🟣 Nexo (Gamma) : Cartas focadas em manipulação arcana, rituais e energia elemental.
- 🔴 Vórtice (Delta) : Cartas focadas em efeitos sombrios, rupturas e dano crítico. B. Regra do Desconto e da Penalidade
- Slot Neutro (Sem Polarização) :
- Equipar qualquer carta consome seu Custo de Capacidade Total (ex: uma carta de custo 4 consome 4 pontos do teto).
- Slot Polarizado Compatível (Símbolo Igual) :
- Quando a Polarização da carta corresponde à Polarização do Slot, o custo de capacidade é reduzido pela metade (arredondado para cima) .
- Exemplo : Uma carta de custo 4 equipada em um slot com a mesma polarização passa a custar apenas 2 pontos no teto.
- Slot Polarizado Incompatível (Conflito de Símbolos) :
- Tentar equipar uma carta com polarização diferente da do slot gera um conflito de energia, aplicando uma penalidade de custo de capacidade dobrado da carta.
- Exemplo : Uma carta de custo 4 em um slot com polarização divergente passa a custar 8 pontos . C. Como Polarizar um Slot

1. O jogador precisa obter um Catalisador de Ruptura (Núcleo de Polarização) (recurso raro de exploração ou recompensas de chefes).

2. Durante um descanso longo ou na forja, o jogador gasta 1 Catalisador para gravar um dos 4 símbolos de polarização em um dos seus slots de cartas. 🏷

3. Rótulo Padronizado das Cartas (Estrutura do Card): todas as 180 cartas seguem dez campos: nome; disciplina; polarização; Custo de Capacidade; custo de ativação; requisito de atributo; tipo de ação; alcance; efeito ativo; impacto de postura (PP). Disciplinas: Marcial, Técnica, Arcana, Sutil, Híbrida e Balística.

│ Impacto de Postura (PP): [-X PP no Alvo] │ └────────────────────────────────────────────────────────┘ 🎴

4. Exemplos de Cartas

#### 1. Exemplo Marcial — Golpe Sísmico
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 4 + I Pontos (se compatível, metade do total, arredondada para cima)
- Custo de Ativação : 4 + I Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14 + I
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Desfere uma pancada descendente com arma pesada. Causa 2d8 + I + Modificador de FOR de dano físico. Se o alvo estiver bloqueando ou em postura defensiva, quebra a guarda imediatamente.
- Impacto de Postura : -(6 + I) PP no alvo.
- Escalonamento: requisito de FOR, Custo de Capacidade, custo de ativação, dano e impacto de postura recebem +I.

#### 2. Exemplo Técnico — Aparada Fluida
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal
- Efeito Ativo : Executa um Parry perfeito contra um ataque físico de corpo a corpo. Se o teste d20 + DES vencer a jogada do atacante, cancela 100% do dano.
- Impacto de Postura : -4 PP diretamente no atacante ao realizar o Parry.

#### 3. Exemplo Arcano — Lança de Arcana Elemental
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Mana (PM)
- Requisito Mínimo : INT 14
- Tipo de Ação : Ação
- Alcance : Distância (18m)
- Efeito Ativo : Dispara um projétil concentrado de energia cristalina. Causa 3d6 + Modificador de INT de dano mágico elemental.
- Impacto de Postura : -3 PP no alvo.

#### 4. Exemplo Sutil — Corte na Jugular
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, SOR 12
- Tipo de Ação : Ação Bônus

-  Alcance : Corporal (1,5m)
- Efeito Ativo : Golpe rápido em Ponto Vital. Causa 1d6 + Mod de DES e aplica Sangramento (1d4 de dano por turno durante 3 turnos). Se o alvo estiver em Ruptura de Postura , causa +50% de dano crítico extra .
- Impacto de Postura : -2 PP no alvo.

#### 5. Exemplo Híbrido — Lâmina Trovão (Marcial + Arcana)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida | Polarização : 🟣 Nexo / 🟨 Forma
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 3 PVig + 3 PM
- Requisito Mínimo : FOR 13, INT 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m) + Cone de 3m atrás do alvo
- Efeito Ativo : Imbui a arma com eletricidade e desfere um corte transversal. Causa 1d10 + FOR de dano físico no alvo principal e 2d6 de dano elétrico em cone.
- Impacto de Postura : -5 PP no alvo principal e -2 PP nos inimigos atingidos pelo cone.

#### 6. Exemplo Passivo — Postura de Baluarte
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização : 🟨 Forma
- Custo de Capacidade : 0 Pontos (Equipada na Linha Passiva)
- Custo de Ativação : Passivo (Contínuo)
- Requisito Mínimo : VIG 13
- Tipo de Ação : Passiva
- Alcance : Pessoal
- Efeito Ativo : Aumenta o valor máximo de Postura (PP) do personagem em +5 Pontos e concede imunidade a efeitos de derrubada leve.
- Impacto de Postura : N/A. 🎯

<a id="fonte-2"></a>

## Cartas Marciais

Fonte: [Cartas Marciais.pdf](<../Rascunhos/Cartas Marciais.pdf>)


🎴 FASE 4: CATÁLOGO DAS 180 CARTAS DE DISCIPLINAS PARTE 1: AS 30 CARTAS MARCIAIS As Cartas Marciais são focadas em combate corpo a corpo, brutalidade física, quebra direta de guarda, varreduras e retenção de dano. Elas utilizam predominantemente Vigor (PVig) como recurso de ativação e exigem o atributo Força (FOR) como requisito central. 🔨 BLOCO 1: Quebra de Guarda e Impacto de Postura

#### 1. Golpe Sísmico
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Desfere uma pancada descendente violenta com arma pesada. Causa 2d8 + Modificador de FOR de dano físico. Se o alvo estiver bloqueando ou em postura defensiva, quebra a guarda imediatamente.
- Impacto de Postura : -6 PP no alvo.

#### 2. Esmagar Escudo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Ataca diretamente o escudo ou a arma de defesa do oponente. Causa 1d10 + FOR de dano físico. Se o alvo estiver utilizando escudo, anula o bônus de CA do escudo dele até o final do rodízio.
- Impacto de Postura : -5 PP no alvo.

#### 3. Investida Rompe-Linhas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 12, VIG 12
- Tipo de Ação : Ação
- Alcance : Avanço Médio (6m)


-  Efeito Ativo : O personagem corre em disparada contra um alvo e o atropela com o ombro/escudo. Causa 1d8 + FOR de dano de impacto e obriga o alvo a passar em teste de FOR contra derrubada.
- Impacto de Postura : -4 PP no alvo.

#### 4. Quebra-Crânio
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 15
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpe focado na cabeça do adversário. Causa 2d10 + FOR de dano físico. Se o ataque acertar, o alvo sofre o status Tonto (desvantagem no próximo ataque dele).
- Impacto de Postura : -5 PP no alvo.

#### 5. Golpe Estilhaçador
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 16
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Um ataque brutal projetado para deformar armaduras. Causa 3d8 + FOR de dano físico e reduz a Classe de Armadura (CA) do alvo em -2 pontos durante 2 turnos.
- Impacto de Postura : -7 PP no alvo.

#### 6. Pancada Desorientadora
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 12
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Um golpe rápido com o cabo da arma ou cotovelo. Causa 1d6 + FOR de dano e impede que o alvo utilize Ação Bônus no próximo turno dele.
- Impacto de Postura : -3 PP no alvo. 🪓 BLOCO 2: Controle de Área e Varreduras Marciais

#### 7. Varredura Circular
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)

-  Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13
- Tipo de Ação : Ação
- Alcance : Área (Raio de 3m ao redor)
- Efeito Ativo : Gira a arma em um arco completo de 360 graus. Atinge todos os inimigos adjacentes causando 1d8 + FOR de dano físico.
- Impacto de Postura : -4 PP em cada alvo atingido.

#### 8. Pisotão de Impacto
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14, VIG 13
- Tipo de Ação : Ação
- Alcance : Área (Raio de 2m)
- Efeito Ativo : Uma pisada violenta no solo que gera uma onda de choque. Causa 1d6 de dano de impacto e obriga todos os inimigos na área a passarem em teste de DES para não serem derrubados.
- Impacto de Postura : -4 PP na área.

#### 9. Onda de Pressão
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟣 Nexo
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 15
- Tipo de Ação : Ação
- Alcance : Linha Reta (9m)
- Efeito Ativo : Golpeia o ar com tanta força que projeta uma lâmina de ar comprimido. Causa 2d8 + FOR de dano físico a todos os alvos na linha.
- Impacto de Postura : -5 PP nos alvos em linha.

#### 10. Frenesi de Golpes Duplos
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14, DES 12
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Realiza dois ataques consecutivos rápidos no mesmo alvo, causando 1d8 + FOR em cada acerto individual.
- Impacto de Postura : -3 PP por acerto (Total: -6 PP) .

🛡 BLOCO 3: Preservação Física e Retenção Corporal

#### 11. Baluarte Inabalável
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13, VIG 14
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Flexiona a musculatura e adota uma postura firme. Absorve os próximos 10 pontos de dano físico sofridos até o início do seu próximo turno.
- Impacto de Postura : Regenera +3 PP próprios.

#### 12. Bloqueio de Impacto Corporal
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14, VIG 13
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal
- Efeito Ativo : Utiliza a arma ou o braço para absorver um ataque corporal direto. Reduz o dano sofrido em 75% .
- Impacto de Postura : Absorve o dano de postura que seria infligido pelo ataque.

#### 13. Grito de Provocação
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 12, VIG 12
- Tipo de Ação : Ação Bônus
- Alcance : Área (9m)
- Efeito Ativo : Desfere um urro intimidador. Obliterar a atenção dos inimigos na área, forçando-os a focar ataques no personagem no próximo turno.
- Impacto de Postura : Concede +2 PP temporários ao personagem.

#### 14. Retaliação de Impacto
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14, VIG 12
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Corporal (1,5m)
- Efeito Ativo : Ao receber dano físico em combate corpo a corpo, responde imediatamente com uma cotovelada ou cabeçada desferindo 1d8 + FOR .
- Impacto de Postura : -4 PP no atacante.

🤼 BLOCO 4: Agarramentos, Arremessos e Brutalidade

#### 15. Agarre Brutal
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Agarrameto direto em teste oposto de FOR. Se vencer, deixa o alvo Imobilizado por 1 turno.
- Impacto de Postura : -3 PP no alvo.

#### 16. Arremesso de Inimigo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 15 (Requer alvo previamente agarrado)
- Tipo de Ação : Ação
- Alcance : Corporal (Arremessa até 6m)
- Efeito Ativo : Ergue o inimigo agarrado e o lança contra o solo ou contra outro adversário. Causa 2d6 + FOR de dano a ambos os envolvidos.
- Impacto de Postura : -5 PP em ambos os alvos.

#### 17. Estrangulamento de Contenção
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13, DES 11 (Requer alvo agarrado)
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Sufoca o adversário sob contenção corporal. Impede o alvo de conjurar feitiços ou gastar Vigor no próximo turno dele.
- Impacto de Postura : -4 PP no alvo.

#### 18. Cravejar no Chão (Suplex)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 16, VIG 14 (Requer alvo agarrado)
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Ergue o adversário e lança a cabeça/costas dele violentamente contra o solo. Causa 3d10 + FOR de dano físico e deixa o alvo derrubado.
- Impacto de Postura : -8 PP no alvo.

💀 BLOCO 5: Execução e Finalizações Marciais

#### 19. Execução Berserker
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 16
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpe descendente devastador. Causa 3d10 + FOR de dano físico. Se o alvo estiver sob o estado de Ruptura de Postura , dobra o dano final causado.
- Impacto de Postura : -6 PP no alvo.

#### 20. Empalamento Físico
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 15
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Perfura ou prensa o alvo contra uma estrutura/parede adjacente. Causa 2d8 + FOR e impede o deslocamento do alvo no próximo turno.
- Impacto de Postura : -5 PP no alvo.

#### 21. Martelada Esmagadora
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Pancada vertical pesada na clavícula/ombro. Causa 2d8 + FOR . Se o alvo falhar em teste de VIG, fica impedido de realizar ataques físicos no próximo turno.
- Impacto de Postura : -5 PP no alvo.

#### 22. Corte de Ruptura Total
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 17
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : A técnica suprema de armas pesadas. Desfere um golpe colossal carregado com todo o peso do corpo. Causa 4d8 + FOR de dano físico e drena massivamente a barra de postura.

-  Impacto de Postura : -10 PP no alvo. 🧠 BLOCO 6: Manobras Táticas e Recondicionamento

#### 23. Arrancada Inesperada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 11, DES 11
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal (Avanço de 4,5m)
- Efeito Ativo : Avança 4,5m em linha reta ignorando terreno difícil antes de realizar um ataque físico.
- Impacto de Postura : N/A.

#### 24. Segunda Respiração
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 0 PVig (Consome Ação Bônus)
- Requisito Mínimo : FOR 12, VIG 13
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Recicla o ar dos pulmões e estabiliza o corpo. Recupera 1d8 + Modificador de VIG em Pontos de Vigor (PVig) instantaneamente (Uso: 1x por combate) .
- Impacto de Postura : Restaura +4 PP próprios.

#### 25. Postura do Urso
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 14, VIG 14
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Finca os pés no chão. Enquanto mantiver esta postura ativa, o personagem torna-se imune a efeitos de empurrão ou derrubada involuntária.
- Impacto de Postura : Concede +3 PP temporários.

#### 26. Desarme Violento
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13, DES 12
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)

-  Efeito Ativo : Golpeia a articulação do pulso ou braço do alvo com força bruta. Se o teste de ataque superar o alvo, obriga-o a soltar sua arma primária no chão.
- Impacto de Postura : -4 PP no alvo.

#### 27. Quebra-Pernas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Chuta ou golpeia os joelhos do adversário. Causa 1d8 + FOR de dano físico e reduz o deslocamento do alvo pela metade durante 2 turnos.
- Impacto de Postura : -4 PP no alvo.

#### 28. Arremesso de Detrito / Escudo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Arremessa um escudo, pedra ou pedaço de cenário pesado contra um alvo à distância. Causa 1d8 + FOR de dano físico de impacto.
- Impacto de Postura : -3 PP no alvo.

#### 29. Estocada de Empurrão
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpeia o peito do alvo com a haste ou o cabo da arma, empurrando-o 3 metros para trás.
- Impacto de Postura : -4 PP no alvo.

#### 30. Carga Imparável
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Marcial | Polarização : 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : FOR 16, VIG 15
- Tipo de Ação : Ação
- Alcance : Disparada em Linha (12m)

-  Efeito Ativo : Corre em velocidade total atravessando a linha de batalha. Atropela todos os inimigos de tamanho Médio ou menor no caminho, causando 2d6 + FOR de dano em cada um e derrubando-os.
- Impacto de Postura : -5 PP por alvo atingido.

<a id="fonte-3"></a>

## Cartas Técnicas

Fonte: [Cartas Técnicas.pdf](<../Rascunhos/Cartas Técnicas.pdf>)


🎴 FASE 4: CATÁLOGO DAS 180 CARTAS DE DISCIPLINAS PARTE 2: AS 30 CARTAS TÉCNICAS As Cartas Técnicas representam a maestria da esgrima, a precisão tática, o controle de fluxo de combate e o aprimoramento de manobras defensivas de Parry (Aparar), Esquiva e Contra-Ataque . Elas exigem predominantemente o atributo Destreza (DES) e consomem Vigor (PVig) como recurso principal de ativação. 🗡 BLOCO 1: Manobras de Parry e Contra-Ataque

#### 1. Aparada Fluida
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal (Corporal)
- Efeito Ativo : Realiza um Parry de precisão contra um ataque físico de corpo a corpo. Se o teste d20 + DES superador a jogada de ataque do inimigo, anula 100% do dano.
- Impacto de Postura : -4 PP no atacante ao concluir a aparada.

#### 2. Contra-Golpe Fulgurante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, FOR 11
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Corporal (1,5m)
- Efeito Ativo : Usada imediatamente após um Parry bem-sucedido. Desfere uma estocada instantânea de resposta desferindo 1d8 + Modificador de DES de dano perfurante imobilizando a defesa do inimigo.
- Impacto de Postura : -5 PP no alvo.

#### 3. Deflexão Espelhada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal


-  Efeito Ativo : Desvia a trajetória de uma arma leve ou Projétil Físico (como flechas ou adagas arremessadas). Se vencer o teste defensivo, desvia o impacto para um inimigo adjacente em até 3m.
- Impacto de Postura : -3 PP no novo alvo atingido.

#### 4. Parry Cruzado (Guarda Dupla)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, FOR 12
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal
- Efeito Ativo : Cruza duas lâminas ou arma/escudo leve para travar um ataque pesado. Concede +3 de bônus no teste de Parry . Se falhar no teste, absorve 50% do dano físico.
- Impacto de Postura : -3 PP no atacante se o Parry for bem-sucedido.

#### 5. Riposta Devastadora
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Corporal (1,5m)
- Efeito Ativo : Desencadeada após aparar o ataque de um inimigo que esteja com menos de 50% da barra de Postura. A riposta aplica acerto crítico automático causando 2d10 + DES .
- Impacto de Postura : -7 PP no alvo. 🤸 BLOCO 2: Esquiva Fluida e Reposicionamento

#### 6. Passo Sombra (Passo Lateral)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal (Deslocamento de 1,5m)
- Efeito Ativo : Esquiva-se de um ataque desviando o corpo e dando um passo para a lateral do atacante sem provocar ataque de oportunidade.
- Impacto de Postura : Regenera +2 PP próprios devido à preservação de equilíbrio.

#### 7. Rolamento Acrobático
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)

-  Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Evasão com deslocamento de 3m
- Efeito Ativo : Garante esquiva automática contra o golpe e projeta o personagem 3 metros na direção desejada, saindo do alcance de ameaça corporal.
- Impacto de Postura : N/A.

#### 8. Pivô Evasivo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Gira ao redor do adversário usando o peso dele como eixo. Coloca o personagem exatamente nas costas do alvo, concedendo vantagem no próximo ataque deste turno.
- Impacto de Postura : -2 PP no alvo por desorientação.

#### 9. Salto Evasivo com Recuo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Recuo de 4,5m
- Efeito Ativo : Dá um salto para trás ao ver a intenção de ataque do inimigo. Esquiva-se da investida e cria distância tática.
- Impacto de Postura : N/A.

#### 10. Esquiva Cadenciada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15, VIG 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Adota uma postura de esquiva perfeita por 1 turno. O custo de Vigor para realizar manobras de PER até o próximo turno cai em 1 ponto (mínimo 1) .
- Impacto de Postura : Restaura +3 PP próprios.

🎯 BLOCO 3: Estocadas de Precisão e Pontos Fracos

#### 11. Estocada Cirúrgica
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Busca a fresta da armadura do oponente. Causa 1d8 + DES de dano perfurante e ignora 50% do valor de CA vindo de armaduras pesadas.
- Impacto de Postura : -3 PP no alvo.

#### 12. Perfuração de Articulação
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Atinge o joelho ou o cotovelo do adversário. Causa 2d6 + DES de dano. O alvo deve passar em teste de VIG ou sofrer desvantagem em testes de ataque no próximo turno.
- Impacto de Postura : -4 PP no alvo.

#### 13. Flecha do Olho (Tiro de Precisão)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Distância (18m com Arco/Besta)
- Efeito Ativo : Disparo cirúrgico à distância. Causa 2d8 + DES de dano perfurante. Se resultar em acerto crítico, aplica o status Cegueira Parcial no alvo por 1 turno.
- Impacto de Postura : -4 PP no alvo.

#### 14. Tripla Estocada Rapidíssima
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Três perfurações sequenciais com arma rápida. Causa 1d6 + DES por golpe conectado (rolados separadamente).

-  Impacto de Postura : -2 PP por acerto (Total máximo: -6 PP) .

#### 15. Golpe do Tendão
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, SOR 11
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Um corte rasante no calcanhar ou tendão de aquiles. Causa 1d6 + DES e reduz a taxa de recuperação de Vigor do alvo em 1 ponto por turno durante 3 turnos.
- Impacto de Postura : -4 PP no alvo. 🤺 BLOCO 4: Desarme, Fintas e Manipulação de Lâminas

#### 16. Finta Enganadora
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Simula um ataque por cima antes de mudar a trajetória. O adversário gasta sua Reação/Ação Extra tentando defender um golpe falso.
- Impacto de Postura : -3 PP no alvo por quebra de ritmo.

#### 17. Desarme Elegante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Engata a lâmina na arma do oponente com uma torção de pulso. Teste oposto de DES vs. FOR/DES do Alvo. Se vencer, lança a arma do inimigo a 4,5m de distância.
- Impacto de Postura : -4 PP no alvo.

#### 18. Travar Lâmina (Bind)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, FOR 12
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Corporal (1,5m)

-  Efeito Ativo : Em vez de repelir o ataque, prende a arma do atacante contra a sua. Ambos ficam impossibilitados de usar a arma travada até o início do próximo turno.
- Impacto de Postura : -4 PP em ambos os combatentes.

#### 19. Corte de Varredura Báscula
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Passa a lâmina por baixo da guarda do alvo varrendo as pernas. Causa 1d6 + DES de dano e força o alvo a um teste de DES contra derrubada.
- Impacto de Postura : -4 PP no alvo.

#### 20. Desvio Mantida (Parry com Capa/Adaga)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Corporal (1,5m)
- Efeito Ativo : Usa um broquel, capa ou adaga de mão secundária para desviar o golpe. Garante +2 de bônus no teste de Parry .
- Impacto de Postura : -3 PP no atacante. ⚔ BLOCO 5: Dança de Lâminas e Combinação Ágil

#### 21. Dança do Duelista
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Pessoal (Permite mover 3m entre acertos)
- Efeito Ativo : Movimenta-se entre dois inimigos diferentes desferindo um corte em cada um. Causa 1d8 + DES de dano físico a cada alvo.
- Impacto de Postura : -3 PP em cada um dos alvos.

#### 22. Passo Fluído do Vento
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 1 Ponto de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação Bônus

-  Alcance : Pessoal
- Efeito Ativo : Concede o status Desengajar automático, permitindo mover-se fora do alcance de ameaça de qualquer inimigo sem provocar ataques de oportunidade.
- Impacto de Postura : N/A.

#### 23. Sequência Flecha-e-Lâmina
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Médio (6m) -> Corporal (1,5m)
- Efeito Ativo : Dispara uma adaga de arremesso ou flecha rápida e encadeia uma investida corporal com espada no mesmo turno. Causa 1d6 (distância) + 1d8 (corporal) + DES .
- Impacto de Postura : -5 PP no alvo.

#### 24. Guarda da Serpente
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, VIG 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Entra em postura de alerta total. Se qualquer inimigo entrar na sua área de ameaça corporal durante a rodada, desencadeia um ataque de oportunidade automático.
- Impacto de Postura : -3 PP se o ataque de oportunidade acertar.

#### 25. Tormenta de Lâminas Duplas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16 (Requer uso de duas armas leve)
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Um vendaval de 4 cortes rápidos alternando as duas mãos. Causa 1d6 + DES por cada ataque acertado.
- Impacto de Postura : -2 PP por acerto (Total máximo: -8 PP) . 🛡 BLOCO 6: Táticas de Campo e Reação Defensiva

#### 26. Postura do Cisne (Recomposição)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)

-  Custo de Ativação : 0 PVig (Consome Ação Bônus)
- Requisito Mínimo : DES 13, VIG 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Ajusta o centro de gravidade e a respiração. Restaura instantaneamente +5 Pontos de Postura (PP) próprios.
- Impacto de Postura : Restaura +5 PP próprios.

#### 27. Reflexo de Gato
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal
- Efeito Ativo : Acionada quando forçado a fazer um Teste de Salvaguarda de Destreza (como evitar uma explosão mágica ou armadilha). Concede Vantagem no teste de salvaguarda.
- Impacto de Postura : N/A.

#### 28. Corte de Recuo de Lâmina
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m) com recuo de 3m
- Efeito Ativo : Desfere um corte horizontal rápido e usa o impulso do golpe para saltar 3 metros para trás. Causa 1d8 + DES de dano.
- Impacto de Postura : -3 PP no alvo.

#### 29. Olho Tático (Análise de Guarda)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🟨 Forma
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 1 Ponto de Vigor (PVig)
- Requisito Mínimo : DES 12, INT 11
- Tipo de Ação : Ação Bônus
- Alcance : Médio (9m)
- Efeito Ativo : Analisa a postura e o estilo de combate de um inimigo. O Mestre revela a barra atual de Postura (PP) do alvo e sua maior vulnerabilidade de atributo.
- Impacto de Postura : N/A.

#### 30. Mestre da Esgrima Supremacia
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Técnica | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)

-  Custo de Ativação : 6 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 17
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : A técnica máxima da disciplina Técnica. Executa uma sequência perfeita de ataque e contra-ataque. Causa 3d8 + DES de dano perfurante/cortante e zera o custo de Vigor do próximo Parry realizado na mesma rodada.
- Impacto de Postura : -9 PP no alvo.

<a id="fonte-4"></a>

## Magia Arcana

Fonte: [Magia Arcana.pdf](<../Rascunhos/Magia Arcana.pdf>)


🎴 FASE 4: CATÁLOGO DAS 180 CARTAS DE DISCIPLINAS PARTE 3: AS 30 CARTAS ARCANAS As Cartas Arcanas representam a manipulação de energias elementais, feitiços de destruição, rituais sagrados/profanos, barreiras protetoras e controle de terreno. Elas exigem predominantemente os atributos Inteligência (INT) ou Fé (FÉ) e consomem Pontos de Mana (PM) como recurso primário de ativação. 🔥 BLOCO 1: Dano Elemental Direto (Fogo, Gelo e Trovão)

#### 1. Lança de Arcana Elemental
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 13
- Tipo de Ação : Ação
- Alcance : Distância (18m)
- Efeito Ativo : Dispara uma lança de energia mágica cristalizada. Causa 2d8 + Modificador de INT de dano mágico elemental de longo alcance.
- Impacto de Postura : -3 PP no alvo.

#### 2. Orbe de Chama Purificadora
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 12
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Lança uma esfera de fogo concêntrica que explode ao impacto. Causa 1d10 + INT de dano de fogo e aplica o status Em Chamas (1d4 por turno durante 2 turnos).
- Impacto de Postura : -3 PP no alvo.

#### 3. Estilhaço de Gelo Profundo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 13
- Tipo de Ação : Ação
- Alcance : Médio (9m)


-  Efeito Ativo : Projeta uma estaca de gelo glacial. Causa 1d8 + INT de dano congelante e reduz o deslocamento do alvo em 3 metros durante o próximo turno dele.
- Impacto de Postura : -4 PP no alvo por enrijecimento articular.

#### 4. Descarga Eletrostática
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 14
- Tipo de Ação : Ação
- Alcance : Médio (9m com ricochete de 3m)
- Efeito Ativo : Dispara um raio de eletricidade que salta do alvo primário para até 1 inimigo adjacente. Causa 2d6 + INT de dano elétrico em ambos.
- Impacto de Postura : -3 PP em cada alvo atingido.

#### 5. Meteoro Concentrado
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Mana (PM)
- Requisito Mínimo : INT 16
- Tipo de Ação : Ação
- Alcance : Distância (18m)
- Efeito Ativo : Invoca uma rocha incandescente do firmamento sobre um ponto. Causa 3d8 + INT de dano contundente/fogo em uma área de 2m de raio.
- Impacto de Postura : -6 PP em todos na área de impacto. ✝ BLOCO 2: Rituais Sacros, Milagres e Cura de Fé

#### 6. Luz da Redenção (Cura Primária)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : FÉ 13
- Tipo de Ação : Ação
- Alcance : Médio (6m) ou Pessoal
- Efeito Ativo : Canaliza graça divina para restaurar a integridade física de um aliado. Recupera 1d8 + Modificador de FÉ em Pontos de Vida (PV).
- Impacto de Postura : Restaura +3 PP no alvo curado.

#### 7. Aura de Purificação Doutrinária
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : FÉ 14
- Tipo de Ação : Ação Bônus

-  Alcance : Área (Raio de 4,5m ao redor)
- Efeito Ativo : Emite uma onda de energia purificadora. Remove 1 condição negativa (como envenenamento, sangramento ou lentidão) do conjurador e de aliados próximos.
- Impacto de Postura : Restaura +2 PP no conjurador e aliados.

#### 8. Julgamento Radiante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : FÉ 14, FOR 11
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Invoca um feixe de luz divina fulminante vindo dos céus. Causa 2d8 + FÉ de dano sagrado. Inimigos mortos-vivos ou profanos sofrem +50% de dano extra .
- Impacto de Postura : -5 PP no alvo.

#### 9. Bênção de Vigor Espiritual
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : FÉ 13, VIG 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal ou Toque
- Efeito Ativo : Abençoa o corpo com resiliência divina durante 2 turnos. O alvo recupera 2 Pontos de Vigor (PVig) adicionais no início de cada um de seus turnos enquanto o efeito durar.
- Impacto de Postura : Restaura +4 PP temporários.

#### 10. Santuário Doutrinário Impenetrável
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Mana (PM)
- Requisito Mínimo : FÉ 16
- Tipo de Ação : Ação
- Alcance : Área (Cúpula estática de 3m de raio)
- Efeito Ativo : Ergue uma cúpula de luz sagrada no chão por 1 turno. Qualquer inimigo que tentar atravessar a barreira deve passar em salvaguarda de FÉ ou ser empurrado 3m para fora.
- Impacto de Postura : -4 PP nos inimigos repelidos. 🛡 BLOCO 3: Barreiras Arcanas e Proteção Eterizada

#### 11. Escudo Arcano de Reação
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Mana (PM)

-  Requisito Mínimo : INT 12
- Tipo de Ação : Ação Extra (Salvaguarda / Reação)
- Alcance : Pessoal
- Efeito Ativo : Ergue uma película de mana instantânea ao ser alvo de um ataque ou feitiço. Concede +4 de bônus temporário na CA ou em Salvaguardas Mágicas até o final do ataque atual.
- Impacto de Postura : Previne até -3 PP de dano de postura.

#### 12. Aegis Cristalina
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 14
- Tipo de Ação : Ação
- Alcance : Pessoal ou Toque
- Efeito Ativo : Envolve o alvo em um invólucro de cristal mágico que absorve os próximos 15 pontos de dano mágico ou físico sofridos. Dura 3 turnos.
- Impacto de Postura : Concede imunidade a dano de postura enquanto o escudo cristalino estiver ativo.

#### 13. Reflexão de Projéteis Eterizados
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 15
- Tipo de Ação : Ação Extra (Reação)
- Alcance : Pessoal
- Efeito Ativo : Ergue um espelho de força arcana. Ao receber o impacto de um projétil mágico ou físico à distância, reflete o projétil de volta ao conjurador/atacante original.
- Impacto de Postura : -4 PP no atacante original se o projétil refletido acertar.

#### 14. Armadura Elemental de Vingança
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 13, FÉ 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Envolve o corpo em chamas ou descarga elétrica por 2 turnos. Sempre que um inimigo acertar um ataque físico corporal no conjurador, sofre 1d6 de dano elemental de retaliação .
- Impacto de Postura : -2 PP no atacante.

#### 15. Muro de Força Cristalina
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma

-  Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Mana (PM)
- Requisito Mínimo : INT 16
- Tipo de Ação : Ação
- Alcance : Médio (9m) — Parede de 6m de largura por 3m de altura
- Efeito Ativo : Conjoura uma parede translúcida sólida no terreno. A parede possui 30 PV e bloqueia passagem física, projéteis e feitiços diretos por 2 turnos.
- Impacto de Postura : N/A. 🕸 BLOCO 4: Controle de Terreno e Imobilização Arcana

#### 16. Teia de Gravidade Arcana
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 13
- Tipo de Ação : Ação
- Alcance : Médio (9m) — Área de 3m de raio
- Efeito Ativo : Altera o peso da gravidade em um ponto do chão. A área torna-se terreno difícil e reduz o deslocamento de todos os inimigos ali presentes pela metade.
- Impacto de Postura : -2 PP por turno na área.

#### 17. Raízes de Gelo Aprisionadoras
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 14
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Cristais de gelo brotam do chão agarrando as pernas do adversário. Causa 1d6 + INT de dano congelante e deixa o alvo Imobilizado por 1 turno (salvaguarda de FOR para quebrar).
- Impacto de Postura : -4 PP no alvo.

#### 18. Vórtice de Atração Arcana
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 15
- Tipo de Ação : Ação
- Alcance : Distância (12m) — Ponto Focal
- Efeito Ativo : Cria um ponto de sucção mágica no ar. Puxa todos os inimigos em um raio de 4,5m em direção ao centro do vórtice, colidindo-os uns contra os outros.
- Impacto de Postura : -4 PP em todos os alvos puxados.

#### 19. Névoa de Desorientação Etérea
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 12
- Tipo de Ação : Ação
- Alcance : Área (Névoa de 6m de raio)
- Efeito Ativo : Conjoura uma névoa densa que bloqueia a visão. Ataques realizados de dentro ou para dentro da névoa sofrem desvantagem severa durante 2 turnos.
- Impacto de Postura : N/A.

#### 20. Explosão Repulsiva de Mana
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 14, FOR 11
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal (Onda expansiva de 3m)
- Efeito Ativo : Libera uma onda de choque arcana a partir do próprio corpo. Empurra todos os inimigos adjacentes 4,5 metros para trás .
- Impacto de Postura : -4 PP nos inimigos atingidos. 👁 BLOCO 5: Dreno Eterizado, Manipulação e Ruptura Mental

#### 21. Dreno Eterizado de Mana
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Mana (PM)
- Requisito Mínimo : INT 13, SOR 12
- Tipo de Ação : Ação
- Alcance : Médio (6m)
- Efeito Ativo : Canaliza um raio vampírico contra um conjurador inimigo. Causa 1d6 + INT de dano mental e rouba 3 Pontos de Mana (PM) do alvo para a reserva do conjurador.
- Impacto de Postura : -3 PP no alvo.

#### 22. Sobrecarga Mental de Ruptura
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 15
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Projeta uma frequência psíquica violenta no cérebro do alvo. Causa 2d6 + INT de dano psíquico diretamente na estabilidade mental.

-  Impacto de Postura : -6 PP no alvo (Dreno direto de postura psíquica).

#### 23. Ilusão de Duplicata Espectral
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 13
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Conjoura uma imagem ilusória idêntica ao lado do personagem. O próximo ataque direto direcionado ao conjurador tem 50% de chance de acertar a duplicata, destruindo-a sem causar dano.
- Impacto de Postura : N/A.

#### 24. Queima de Mana Hostil
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : INT 14, FÉ 13
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Inflama a reserva mágica do oponente. O alvo sofre dano de fogo/psíquico equivalente ao número de Pontos de Mana atuais que ele possui (máximo de 15 de dano).
- Impacto de Postura : -4 PP no alvo.

#### 25. Presença Intimidadora Arcanista
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : INT 14, SOR 12
- Tipo de Ação : Ação Bônus
- Alcance : Área (9m)
- Efeito Ativo : Manifesta o peso da aura mágica no ambiente. Inimigos na área devem passar em teste de salvaguarda de FÉ/INT ou sofrerem o status Amedrontado por 1 turno.
- Impacto de Postura : -3 PP em alvos que falharem na salvaguarda. 🌟 BLOCO 6: Feitiços Supremos e Cataclismos Arcanos

#### 26. Nova de Plasma Elemental
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Mana (PM)
- Requisito Mínimo : INT 16

-  Tipo de Ação : Ação
- Alcance : Pessoal (Explosão radial de 4,5m)
- Efeito Ativo : Desencadeia um cataclismo de energia pura ao redor do conjurador. Causa 3d8 + INT de dano mágico de plasma a todos os inimigos adjacentes.
- Impacto de Postura : -6 PP em todos os inimigos na área.

#### 27. Tempestade de Raios Gravitacionais
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 7 Pontos de Mana (PM)
- Requisito Mínimo : INT 17
- Tipo de Ação : Ação
- Alcance : Distância (18m) — Área de 6m de raio
- Efeito Ativo : Conjoura uma tempestade mágica sobre um ponto do mapa durante 2 turnos. No início de cada turno, descarrega relâmpagos gravitacionais causando 2d10 + INT de dano em quem estiver na área.
- Impacto de Postura : -5 PP por turno atingido.

#### 28. Rúnico da Ruptura Absoluta
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Mana (PM)
- Requisito Mínimo : INT 16, FÉ 14
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Desenha uma runa brilhante de colapso na testa ou peito do alvo. Causa 2d8 de dano arcano e zera instantaneamente 50% da barra atual de Postura (PP) do alvo.
- Impacto de Postura : -50% da Postura Atual do alvo.

#### 29. Cometa Arcano de Caos
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟣 Nexo
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 8 Pontos de Mana (PM)
- Requisito Mínimo : INT 18
- Tipo de Ação : Ação (Exige 1 turno de canalização)
- Alcance : Distância (24m) — Área de 6m de impacto
- Efeito Ativo : Obra máxima da feitiçaria arcana. Invoca um cometa devastador. Causa 4d10 + INT de dano mágico massivo e destrói coberturas e cenários frágeis na área.
- Impacto de Postura : -10 PP em todos na área de impacto.

#### 30. Ressonância Eterizada (Revisão Mágica)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Arcana | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Mana (PM)

-  Requisito Mínimo : INT 15, FÉ 13
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Entra em sincronia com as correntes de mana do ambiente. Concede desconto de -2 PM no custo de ativação da próxima carta Arcana conjurada até o final do próximo turno.
- Impacto de Postura : Restaura +4 PP próprios.

<a id="fonte-5"></a>

## Cartas Sutis

Fonte: [Cartas Sutis.pdf](<../Rascunhos/Cartas Sutis.pdf>)


🎴 FASE 4: CATÁLOGO DAS 180 CARTAS DE DISCIPLINAS PARTE 4: AS 30 CARTAS SUTIS As Cartas Sutis representam a arte da furtividade, emboscadas letais, envenenamento, sangramentos hemorrágicos e a exploração impiedosa de Rupturas de Postura . Elas exigem predominantemente os atributos Destreza (DES) e Sorte (SOR) , consumindo Vigor (PVig) ou Mana (PM) como recurso de ativação. 🗡 BLOCO 1: Furtividade, Emboscada e Ataques Surpresa

#### 1. Golpe das Sombras
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Desfere uma adagada partir de um ângulo cego. Causa 1d8 + Modificador de DES de dano perfurante. Se o conjurador estiver desapercebido ou oculto, adiciona +1d6 de dano de emboscada .
- Impacto de Postura : -4 PP no alvo.

#### 2. Véu de Ocultação
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM) / Vigor (PVig)
- Requisito Mínimo : DES 14, SOR 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Mescla a silhueta às sombras ao redor. Concede o status Invisibilidade Temporária até o final do turno ou até que realize um ataque direto.
- Impacto de Postura : N/A.

#### 3. Estocada nas Costas (Backstab)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)


-  Efeito Ativo : Perfuração profunda nas costas do adversário. Causa 2d8 + DES de dano. Se executado exatamente do arco traseiro do alvo, garante Acerto Crítico automático .
- Impacto de Postura : -5 PP no alvo.

#### 4. Passo Silencioso do Caçador
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 1 Ponto de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal (Deslocamento de 4,5m)
- Efeito Ativo : Desloca-se 4,5 metros sem emitir qualquer ruído. Concede vantagem imediata no próximo teste de Furtividade realizado na rodada.
- Impacto de Postura : N/A.

#### 5. Emboscada Fulminante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16, SOR 13
- Tipo de Ação : Ação
- Alcance : Avanço Furtivo de 6m
- Efeito Ativo : Usada exclusivamente durante o 1º turno de combate ou contra alvos alheios à sua presença. Salta e desfere um corte duplo causando 3d8 + DES + SOR .
- Impacto de Postura : -7 PP no alvo surpreso. 💀 BLOCO 2: Exploração de Ruptura e Finalizações Vulneráveis

#### 6. Punhalada na Jugular
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, SOR 12
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Ataque direcionado ao pescoço. Causa 2d6 + DES . Se o alvo estiver sob o estado de Ruptura de Postura , o dano base é multiplicado por 2 (4d6 + DES x2) .
- Impacto de Postura : -4 PP no alvo.

#### 7. Execução Sombria
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16

-  Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Finalização impiedosa em inimigo caído ou atordoado. Causa 3d10 + DES de dano perfurante. Ignora completamente qualquer valor de Classe de Armadura (CA) da vítima.
- Impacto de Postura : -6 PP no alvo.

#### 8. Sangria de Ruptura
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, SOR 11
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Aplica um rasgo vascular profundo em um inimigo em Ruptura de Postura . Aplica 3 acúmulos de Sangramento de uma só vez (3d4 por turno durante 3 turnos).
- Impacto de Postura : -3 PP no alvo.

#### 9. Golpe de Misericórdia Oportunista
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, SOR 12
- Tipo de Ação : Ação Extra (Reação)
- Alcance : Corporal (1,5m)
- Efeito Ativo : Acionada no exato instante em que um aliado quebra a postura de um inimigo adjacente. Desfere um ataque de reação imediato causando 1d10 + SOR .
- Impacto de Postura : -3 PP no alvo.

#### 10. Colapso de Ruptura (Explosão de Vulnerabilidade)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 17, SOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Consome a Ruptura de Postura do alvo para causar um estouro de trauma físico. Causa 4d8 + DES + SOR de dano e estende o atordoamento do alvo por mais 1 turno.
- Impacto de Postura : Zera a recuperação de postura do alvo durante 1 turno extra.

🧪 BLOCO 3: Venenos, Toxinas e Debuffs Insidiosos

#### 11. Lâmina de Toxina Necrótica
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor / Mana
- Requisito Mínimo : DES 12, INT 11
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal (Imbuição de Arma)
- Efeito Ativo : Cobre a lâmina com veneno necrótico. Os próximos 2 ataques bem-sucedidos causam +1d6 de dano de veneno extra e aplicam Envenenamento (salvaguarda de VIG).
- Impacto de Postura : -2 PP por ataque envenenado.

#### 12. Toxina Paralisante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m) ou Médio (6m com adaga)
- Efeito Ativo : Ataca com lâmina/adaga banhada em neurotoxina. Causa 1d6 + DES e obriga o alvo a um teste de VIG; se falhar, o custo de Vigor para realizar manobras de PER aumenta em +2 pontos por 2 turnos.
- Impacto de Postura : -4 PP no alvo.

#### 13. Dardo de Névoa Miasmática
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟣 Nexo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana (PM)
- Requisito Mínimo : DES 13, INT 12
- Tipo de Ação : Ação
- Alcance : Distância (12m)
- Efeito Ativo : Dispara um dardo cerâmico que explode em névoa venosa. Causa 1d8 de dano de veneno e cria uma nuvem tóxica de 2m que prejudica a visão do alvo.
- Impacto de Postura : -3 PP no alvo na nuvem.

#### 14. Soro Desorientador
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, SOR 12
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)

-  Efeito Ativo : Injeta uma toxina no alvo através de um arranhão rápido. O oponente sofre o status Confusão e ataca o aliado mais próximo no próximo turno se falhar em salvaguarda de INT.
- Impacto de Postura : -3 PP no alvo.

#### 15. Colapso Necrótico (Estouro de Toxina)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor / Mana
- Requisito Mínimo : DES 15, SOR 13
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Catalisa instantaneamente todos os venenos ativos no corpo do alvo. Inflige 2d8 de dano de veneno imediato para cada acúmulo de veneno presente no alvo.
- Impacto de Postura : -5 PP no alvo. 🩸 BLOCO 4: Sangramento, Cortes Vitais e Hemorragia

#### 16. Corte de Sangria Arterial
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpes rítmicos nas artérias do antebraço ou coxa. Causa 1d6 + DES e aplica 1 acúmulo de Sangramento (1d4 de dano por turno durante 3 turnos).
- Impacto de Postura : -3 PP no alvo.

#### 17. Laceração de Movimento
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Um corte profundo no tendão. Causa 1d8 + DES . Se o alvo se mover mais de 3 metros no próximo turno dele, sofre 2d6 de dano de sangramento imediato .
- Impacto de Postura : -4 PP no alvo.

#### 18. Hemorragia Acumulativa
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)

-  Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Ataque rasante que reabre feridas existentes. Causa 2d6 + DES . Se o alvo já estiver sangrando, duplica a taxa de dano de todos os acúmulos de sangramento ativos.
- Impacto de Postura : -5 PP no alvo.

#### 19. Dreno Hemorrágico de Postura
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, VIG 11
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal / Corporal
- Efeito Ativo : Ataca a estabilidade de um alvo sangrando. O alvo perde Pontos de Postura adicionais equivalentes ao dano total de sangramento sofrido no turno.
- Impacto de Postura : -1 PP extra para cada 2 de dano de sangramento sofrido .

#### 20. Exsangriação Total
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 17, SOR 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpe finalizador que drena todo o sangue de cortes prévios. Purga todos os acúmulos de sangramento do alvo causando 3d10 + DES + 5 de dano direto por acúmulo removido .
- Impacto de Postura : -8 PP no alvo. 🃏 BLOCO 5: Truques de Ladino, Distração e Mobilidade Sombria

#### 21. Bomba de Fumaça Evasiva
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação Bônus / Reação
- Alcance : Pessoal (Área de 3m)
- Efeito Ativo : Lança uma esferita de fuligem no chão. Cria uma nuvem de fumaça densa por 1 turno e concede Desengajar automático, permitindo recuar sem sofrer ataques de oportunidade.
- Impacto de Postura : N/A.

#### 22. Leque de Adagas de Arremesso
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Médio (9m em cone de 4,5m)
- Efeito Ativo : Dispara 3 adagas prateadas em leque. Atinge até 3 alvos diferentes no cone, causando 1d6 + DES de dano perfurante em cada um.
- Impacto de Postura : -2 PP por alvo atingido.

#### 23. Truque de Distração (Giratória)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 1 Ponto de Vigor (PVig)
- Requisito Mínimo : DES 12, SOR 12
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Atira areia nos olhos ou estala os dedos no ouvido do oponente. Força o alvo a virar de costas para você até o início do próximo turno dele.
- Impacto de Postura : -3 PP no alvo por perda de guarda.

#### 24. Gancho de Escalonamento Sombrio
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Bônus
- Alcance : Médio (9m)
- Efeito Ativo : Dispara um gancho retrátil em uma superfície elevada ou em um inimigo de tamanho Médio. Puxa o conjurador até a posição ou puxa o inimigo 4,5m em sua direção.
- Impacto de Postura : -3 PP se puxar um inimigo.

#### 25. Troca de Sombra (Substituição)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Mana / Vigor
- Requisito Mínimo : DES 15, INT 12
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Médio (6m)
- Efeito Ativo : Ao ser alvo de um ataque físico direto, troca instantaneamente de lugar com uma sombra ou chamariz em até 6m. O ataque inimigo acerta o espaço vazio.
- Impacto de Postura : N/A.

👑 BLOCO 6: Habilidades Sutis Supremas e Mestria Sombria

#### 26. Dança das Mil Lâminas Venenosas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 17, SOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Sequência vertiginosa de 5 golpes rápidos com lâminas banhadas em veneno. Causa 1d6 + DES por cada acerto e aplica 1 acúmulo de veneno por golpe conectado.
- Impacto de Postura : -2 PP por acerto (Total máximo: -10 PP) .

#### 27. Marca da Morte Inevitável
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 Pontos de Mana / Vigor
- Requisito Mínimo : DES 16, SOR 15
- Tipo de Ação : Ação Bônus
- Alcance : Médio (9m)
- Efeito Ativo : Grava um selo invisível de condenação no peito de um alvo durante 2 turnos. Todo o dano sofrido por esse alvo de qualquer fonte é amplificado em +30% .
- Impacto de Postura : -4 PP imediatos ao aplicar a marca.

#### 28. Lâmina Fantasma (Ignorar Guarda)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Mana (PM)
- Requisito Mínimo : DES 15, INT 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Fasa a lâmina através da matéria física. O ataque ignora completamente escudos, parries e armaduras, atingindo diretamente a barra de Pontos de Vida (PV) do alvo.
- Impacto de Postura : -5 PP no alvo.

#### 29. Execução da Sombra Suprema
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 18, SOR 15
- Tipo de Ação : Ação
- Alcance : Avanço de 9m

-  Efeito Ativo : A arte máxima do assassinato. Desaparece no ar e surge atrás do alvo desferindo um corte limpo. Causa 4d10 + DES + SOR de dano físico/sombra.
- Impacto de Postura : -10 PP no alvo.

#### 30. Saque do Escorpião (Recondicionamento Sombra)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Sutil | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 0 PVig (Consome Ação Bônus)
- Requisito Mínimo : DES 14, SOR 13
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Ativada imediatamente após derrotar um oponente ou causar Ruptura de Postura. Restaura 4 Pontos de Vigor (PVig) e 2 Pontos de Mana (PM) instantaneamente.
- Impacto de Postura : Restaura +4 PP próprios.

<a id="fonte-6"></a>

## Cartas Híbridas

Fonte: [Cartas Híbridas.pdf](<../Rascunhos/Cartas Híbridas.pdf>)


🎴 FASE 4: CATÁLOGO DAS 180 CARTAS DE DISCIPLINAS PARTE 5: AS 30 CARTAS HÍBRIDAS As Cartas Híbridas representam a síntese entre duas ou mais disciplinas. Elas combinam a força bruta, a esgrima tática, a feitiçaria arcana e as artes sombrias para criar efeitos sinérgicos devastadores. Por juntarem múltiplos caminhos, exigem requisitos duplos de atributos e consomem recursos mistos ( Vigor + Mana ). ⚡ BLOCO 1: Marcial + Arcana (Lâmina Elemental & Combate Titânico)

#### 1. Lâmina Trovão
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Arcana) | Polarização : 🟣 Nexo / 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 3 PVig + 3 PM
- Requisito Mínimo : FOR 13, INT 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m) + Cone de 3m atrás do alvo
- Efeito Ativo : Imbui a arma pesada com eletricidade e desfere um corte transversal. Causa 1d10 + FOR de dano físico no alvo principal e 2d6 de dano elétrico em cone nos inimigos atrás dele.
- Impacto de Postura : -5 PP no alvo principal e -2 PP nos alvos secundários.

#### 2. Escudo de Chamas Rúnicas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Arcana) | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig + 2 PM
- Requisito Mínimo : FOR 13, INT 12 / FÉ 12
- Tipo de Ação : Ação Bônus / Reação
- Alcance : Pessoal
- Efeito Ativo : Reveste o escudo ou braço com uma barreira flamejante. Ao bloquear um ataque físico, absorve 50% do dano e projeta uma explosão térmica que causa 1d8 de dano de fogo no atacante.
- Impacto de Postura : -3 PP no atacante.

#### 3. Martelo do Cataclismo Arcano
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Arcana) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 PVig + 4 PM
- Requisito Mínimo : FOR 16, INT 15


-  Tipo de Ação : Ação
- Alcance : Corporal (1,5m) — Impacto radial de 3m
- Efeito Ativo : Ergue a arma e a finca no chão carregada de mana instável. Causa 3d8 + FOR + INT de dano divididos entre físico e arcano, derrubando todos os inimigos na área.
- Impacto de Postura : -7 PP em todos os alvos atingidos.

#### 4. Impacto Glacial Esmagador
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Arcana) | Polarização : 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 3 PVig + 3 PM
- Requisito Mínimo : FOR 14, INT 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpes de arma pesada revestida em gelo glacial. Causa 2d8 + FOR de dano físico e engesa o alvo com espinhos de gelo, aplicando o status Imobilizado por 1 turno.
- Impacto de Postura : -6 PP no alvo.

#### 5. Investida Eterizada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Arcana) | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig + 2 PM
- Requisito Mínimo : FOR 13, INT 12
- Tipo de Ação : Ação
- Alcance : Avanço Mágico de 9m
- Efeito Ativo : Transforma o corpo em pura energia arcana e avança 9m atravessando inimigos até o alvo. Desfere uma ombreira/golpe causando 1d8 + FOR + INT .
- Impacto de Postura : -4 PP no alvo final. 🤺 BLOCO 2: Técnica + Arcana (Esgrima Rúnica & Deflexão Mágica)

#### 6. Parry Eterizado
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Arcana) | Polarização : 🟦 Fluxo / 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig + 2 PM
- Requisito Mínimo : DES 14, INT 13
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Pessoal
- Efeito Ativo : Executa um Parry utilizando a lâmina envolta em um selo mágico. Funciona tanto contra ataques físicos quanto contra projéteis mágicos diretos . Se o teste vencer, cancela o golpe e converte o dano em 2 PM para a sua reserva.
- Impacto de Postura : -4 PP no atacante.

#### 7. Estocada de Cristal Arcano
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Arcana) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig + 2 PM
- Requisito Mínimo : DES 14, INT 12
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Estocada rápida que projeta uma lâmina estendida de luz cristalina. Causa 1d8 + DES + INT de dano perfurante/arcano e ignora a defesa de escudos físicos.
- Impacto de Postura : -4 PP no alvo.

#### 8. Dança de Lâminas Rúnicas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Arcana) | Polarização : 🟦 Fluxo
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 3 PVig + 3 PM
- Requisito Mínimo : DES 15, INT 14
- Tipo de Ação : Ação
- Alcance : Pessoal (Permite mover 4,5m durante a ação)
- Efeito Ativo : Conjoura 3 réplicas arcanas da sua espada que flutuam ao seu redor. Ao realizar ataques de esgrima neste turno, cada réplica desfere um corte simultâneo causando +1d4 de dano mágico por réplica .
- Impacto de Postura : -2 PP por réplica conectada (Total extra: -6 PP) .

#### 9. Desvio de Projétil Sacro
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Arcana) | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 1 PVig + 2 PM
- Requisito Mínimo : DES 13, FÉ 13
- Tipo de Ação : Ação Extra (Reação)
- Alcance : Pessoal
- Efeito Ativo : Reflete um feitiço de área ou projétil sagrado usando a lâmina como para-raios espiritual. O dano mágico sofrido por você e por aliados a 1,5m cai em 75% .
- Impacto de Postura : N/A.

#### 10. Lâmina de Vento Cortante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Arcana) | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig + 2 PM
- Requisito Mínimo : DES 14, INT 12
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Executa um corte no ar tão rápido que canaliza uma lâmina de vácuo impulsionada por mana. Causa 2d6 + DES de dano cortante à distância.
- Impacto de Postura : -4 PP no alvo.

🗡 BLOCO 3: Marcial + Sutil (Execução Bruta & Furtividade Pesada)

#### 11. Guerreiro das Sombras
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PVig
- Requisito Mínimo : FOR 14, DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Ataca a partir das sombras com uma arma de duas mãos. Causa 2d10 + FOR de dano. Se o alvo estiver de costas ou surpreso, adiciona o modificador de DES ao dano e aplica sangramento.
- Impacto de Postura : -6 PP no alvo.

#### 12. Baluarte Furtivo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Sutil) | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig
- Requisito Mínimo : FOR 13, DES 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Mistura o peso da armadura com movimentos amortecidos nas sombras. Permite realizar testes de Furtividade sem sofrer a desvantagem habitual de armaduras pesadas durante 2 turnos.
- Impacto de Postura : Restaura +3 PP próprios.

#### 13. Esmagar Sangrento
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 PVig
- Requisito Mínimo : FOR 15, DES 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Golpe descendente violento focado em artérias expostas. Causa 3d8 + FOR de dano de impacto e aplica instantaneamente 2 acúmulos de Sangramento .
- Impacto de Postura : -6 PP no alvo.

#### 14. Agarre Sombrio com Asfixia
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Sutil) | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PVig
- Requisito Mínimo : FOR 14, DES 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)

-  Efeito Ativo : Surge por trás e prende o pescoço do alvo em uma chave de braço devastadora. O alvo fica Imobilizado e Silenciado (impossibilitado de gritar ou conjurar magias).
- Impacto de Postura : -5 PP no alvo.

#### 15. Execução em Ruptura Massiva
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Marcial + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 PVig
- Requisito Mínimo : FOR 16, DES 15, SOR 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : A técnica suprema de força e precisão. Desfere uma marretada/corte brutal em um inimigo em Ruptura de Postura . Causa 4d10 + FOR + DES de dano crítico.
- Impacto de Postura : -8 PP (Zera qualquer tentativa de recuperação do alvo). 🐍 BLOCO 4: Técnica + Sutil (Dança Venenosa & Precisão Sombria)

#### 16. Lâmina do Escorpião Ágil
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PVig
- Requisito Mínimo : DES 15, SOR 12
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Executa uma estocada rápida e recua 1,5m no mesmo movimento. Causa 1d8 + DES e injeta uma neurotoxina que reduz a taxa de acerto de Parry do oponente por 2 turnos.
- Impacto de Postura : -4 PP no alvo.

#### 17. Finta Sombria com Sangria
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Sutil) | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 PVig
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Bônus
- Alcance : Corporal (1,5m)
- Efeito Ativo : Mostra a lâmina em uma direção para forçar o bloqueio inimigo e corta o antebraço exposto pela lateral. Causa 1d6 + DES de dano e aplica 1 acúmulo de sangramento.
- Impacto de Postura : -3 PP no alvo por quebra de guarda.

#### 18. Passo Fantasma do Duelista
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Sutil) | Polarização : 🟦 Fluxo

-  Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PVig
- Requisito Mínimo : DES 16
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Deslocamento de 3m
- Efeito Ativo : Ao se esquivar de um golpe com sucesso, desaparece por um instante e reaparece nas costas do atacante, desferindo um contragolpe automático de 1d8 + DES .
- Impacto de Postura : -4 PP no atacante.

#### 19. Desarme com Injeção de Toxina
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Sutil) | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PVig
- Requisito Mínimo : DES 15, SOR 13
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Trava a arma do oponente e arranha a mão dele com uma lâmina oculta envenenada. Força o alvo a soltar a arma e aplica o status Envenenado .
- Impacto de Postura : -4 PP no alvo.

#### 20. Estocada Hemorrágica de Precisão
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Técnica + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 PVig
- Requisito Mínimo : DES 17, SOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Perfuração milimétrica na artéria femoral. Causa 2d8 + DES e faz o alvo perder 1d6 de vida adicional a cada ação que ele realizar no turno dele .
- Impacto de Postura : -6 PP no alvo. 🔮 BLOCO 5: Arcana + Sutil (Feitiçaria Sombria & Rituais Insidiosos)

#### 21. Explosão de Toxina Arcana
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Arcana + Sutil) | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 1 PVig + 3 PM
- Requisito Mínimo : INT 14, DES 12
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Detona uma poça tóxica de mana sob os pés do alvo. Causa 2d6 + INT de dano de veneno/arcano e reduz a recuperação de Vigor do alvo pela metade.
- Impacto de Postura : -4 PP no alvo.

#### 22. Lança de Névoa Necrótica
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Arcana + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PM
- Requisito Mínimo : INT 14, SOR 13
- Tipo de Ação : Ação
- Alcance : Distância (15m)
- Efeito Ativo : Dispara um projétil de matéria escura. Causa 1d10 + INT de dano necrótico. Se o projétil for disparado enquanto o conjurador estiver oculto, não revela sua posição.
- Impacto de Postura : -3 PP no alvo.

#### 23. Sombra Aprisionadora
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Arcana + Sutil) | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 PM
- Requisito Mínimo : INT 13, DES 13
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Anula a sombra do alvo no chão e a prende com estacas de força mágica. O alvo fica preso ao local por 1 turno (salvaguarda de INT/DES para escapar).
- Impacto de Postura : -3 PP no alvo.

#### 24. Teleporte de Sombra com Estocada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Arcana + Sutil) | Polarização : 🟦 Fluxo
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 2 PVig + 3 PM
- Requisito Mínimo : INT 15, DES 15
- Tipo de Ação : Ação
- Alcance : Teleporte de 9m + Ataque Corporal
- Efeito Ativo : Dissolve-se em fumaça negra e reaparece instantaneamente atrás de um inimigo a 9m, desferindo uma punhalada de 2d8 + INT + DES .
- Impacto de Postura : -5 PP no alvo.

#### 25. Dreno Espiritual em Ruptura
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida (Arcana + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 PM
- Requisito Mínimo : INT 16, SOR 14
- Tipo de Ação : Ação
- Alcance : Médio (6m)
- Efeito Ativo : Ativada contra um alvo em Ruptura de Postura . Extrai essência espiritual pura da vítima, causando 3d8 + INT de dano necrótico e restaurando 5 PM e 5 PVig para o conjurador.
- Impacto de Postura : N/A (Alvo já em Ruptura).

👑 BLOCO 6: Tri-Sinergias & Mestrias Híbridas Supremas

#### 26. Avatar da Tempestade (Guerra & Feitiço)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida Suprema (Marcial + Arcana + Técnica) | Polarização : 🟣 Nexo
- Custo de Capacidade : 7 Pontos (Custa 4 se polarizado)
- Custo de Ativação : 4 PVig + 4 PM
- Requisito Mínimo : FOR 16, INT 16, DES 14
- Tipo de Ação : Ação
- Alcance : Pessoal (Área de 4,5m)
- Efeito Ativo : Gira a arma pesada envolta em raios enquanto realiza passos de esgrima. Causa 3d8 + FOR de dano físico e 2d6 de dano elétrico em todos ao redor, empurrando-os 3m.
- Impacto de Postura : -8 PP em todos os inimigos atingidos.

#### 27. Lâmina Devoradora de Almas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida Suprema (Arcana + Sutil + Técnica) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 3 PVig + 3 PM
- Requisito Mínimo : DES 16, INT 15, SOR 14
- Tipo de Ação : Ação
- Alcance : Corporal (1,5m)
- Efeito Ativo : Executa uma estocada cirúrgica com lâmina imbuída de magia de drenagem. Causa 2d8 + DES + INT de dano e cura o conjurador em 50% do dano causado.
- Impacto de Postura : -6 PP no alvo.

#### 28. Santuário de Guerra Inabalável
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida Suprema (Marcial + Arcana + Sutil) | Polarização : 🟨 Forma
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 4 PVig + 3 PM
- Requisito Mínimo : FOR 15, FÉ 15, VIG 14
- Tipo de Ação : Ação Bônus
- Alcance : Área (Cúpula de 4,5m)
- Efeito Ativo : Finca a espada/arma no chão gerando um campo sagrado por 2 turnos. Aliados na área recebem +3 de CA, recuperam 2 PVig adicionais no início de cada um de seus turnos e ficam imunes a emboscadas.
- Impacto de Postura : Restaura +4 PP em todos os aliados na área.

#### 29. Corte Dimensional de Ruptura Total
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida Suprema (Técnica + Arcana + Sutil) | Polarização : 🔴 Vórtice
- Custo de Capacidade : 7 Pontos (Custa 4 se polarizado)
- Custo de Ativação : 5 PVig + 4 PM
- Requisito Mínimo : DES 18, INT 17, SOR 15
- Tipo de Ação : Ação
- Alcance : Linha Reta de 12m

-  Efeito Ativo : Desembainha a lâmina cortando o próprio tecido do espaço. Teleporta-se ao final da linha e causa 4d8 + DES + INT em todos os inimigos atravessados.
- Impacto de Postura : -10 PP em todos os alvos na linha.

#### 30. Sincronia Harmônica dos Elementos
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Híbrida Suprema (Mestria de Todas as Disciplinas) | Polarização : 🟣 Nexo
- Custo de Capacidade : 8 Pontos (Custa 4 se polarizado)
- Custo de Ativação : 5 PVig + 5 PM
- Requisito Mínimo : Nível 10+, Requer 3 Atributos acima de 15
- Tipo de Ação : Ação
- Alcance : Pessoal (Área de 6m)
- Efeito Ativo : A arte máxima do sistema de cartas. Libera uma onda de choque elemental, física e de energia sombria simultaneamente. Causa 5d10 de dano verdadeiro (não pode ser reduzido por defesas ou resistências) em área.
- Impacto de Postura : -12 PP em todos os inimigos e causa Ruptura de Postura imediata em alvos normais.

<a id="fonte-7"></a>

## Cartas Balísticas

Fonte: [Cartas Balísticas.pdf](<../Rascunhos/Cartas Balísticas.pdf>)


Você tem toda razão! Peço desculpas pela divergência. Ajustei todo o catálogo das 30 Cartas Balísticas para seguir rigorosamente a mesma estrutura, nomenclatura e padrão de formatação das Cartas Marciais do documento-fonte do seu sistema. Aqui está o modelo oficial padronizado: 🏹 CATÁLOGO DAS 30 CARTAS BALÍSTICAS As Cartas Balísticas são focadas no combate à distância (arcos, bestas, pistolas rúnicas e arremessos), especializadas em perfuração de guarda, precisão cirúrgica, áreas de supressão e controle de distância. Elas utilizam predominantemente Vigor (PVig) como recurso de ativação e exigem Destreza (DES) como requisito central. 🎯 BLOCO 1: Disparos de Precisão e Longo Alcance

#### 1. Flecha do Franco-Atirador
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Extremo (24m)
- Efeito Ativo : Se o personagem não se moveu neste turno, desfere um disparo de extrema precisão. Causa 2d8 + Modificador de DES de dano perfurante e ganha +2 na Margem de Crítico .
- Impacto de Postura : -6 PP no alvo.

#### 2. Disparo Perfurante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação
- Alcance : Longo (18m)
- Efeito Ativo : Um disparo direto projetado para penetrar defesas. Causa 1d8 + DES de dano perfurante que ignora a Classe de Armadura (CA) concedida por armaduras médias.
- Impacto de Postura : -4 PP no alvo.

#### 3. Disparo Desarmante de Precisão
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Longo (15m)


-  Efeito Ativo : Dispara contra a mão ou empunhadura da arma do adversário. Causa 1d6 + DES de dano perfurante e obriga o alvo a passar em teste de DES contra desarme.
- Impacto de Postura : -5 PP no alvo.

#### 4. Tiro no Olho da Agulha
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16
- Tipo de Ação : Ação
- Alcance : Médio (12m)
- Efeito Ativo : Disparo cirúrgico visando pontos vitais expostos. Causa 1d6 + 4 + DES de dano perfurante. Se realizar um Acerto Crítico, cega o alvo por 1 rodada.
- Impacto de Postura : -4 PP no alvo.

#### 5. Disparo Transpassador de Véu
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, INT 13
- Tipo de Ação : Ação
- Alcance : Longo (18m)
- Efeito Ativo : O projétil atravessa paredes, coberturas sólidas ou barreiras físicas sem perder trajetória, atingindo alvos ocultos com 1d8 + 2 + DES de dano arcano/perfurante.
- Impacto de Postura : -4 PP no alvo. 🌧 BLOCO 2: Chuva de Projéteis e Salvas em Área

#### 6. Chuva de Flechas Sacras
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, FÉ 12
- Tipo de Ação : Ação
- Alcance : Área (Raio de 4,5m em até 15m)
- Efeito Ativo : Dispara uma saraivada para o alto que cai como chuva abençoada. Todos os alvos na área sofrem 2d6 + DES de dano físico/sagrado e têm seu deslocamento reduzido pela metade por 1 turno.
- Impacto de Postura : -5 PP em cada alvo na área.

#### 7. Virote Fragmentado de Granada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15

-  Tipo de Ação : Ação
- Alcance : Área (Raio de 3m em até 12m)
- Efeito Ativo : O virote explode ao impacto contra a superfície. Causa 2d8 + DES de dano de estilhaço e aplica o status Sangramento nos alvos que falharem em teste de VIG.
- Impacto de Postura : -6 PP em cada alvo na área.

#### 8. Varredura com Pistolas Duplas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Cone de 6m à frente
- Efeito Ativo : Dispara rajadas rápidas em leque com duas pistolas rúnicas. Todos os inimigos no cone sofrem 1d8 + DES de dano perfurante e são empurrados 1,5m para trás.
- Impacto de Postura : -4 PP nos alvos do cone.

#### 9. Barreira de Flechas Contensoras
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Linha de 6m
- Efeito Ativo : Dispara uma sequência de flechas cravadas no solo formando uma zona de contenção. O terreno torna-se difícil e causa 1d6 de dano perfurante a quem cruzar a linha.
- Impacto de Postura : -4 PP ao cruzar.

#### 10. Névoa de Virotes Tóxicos
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Área (Névoa de 3m em até 9m)
- Efeito Ativo : Dispara uma cápsula alquímica que se rompe em névoa tóxica. Causa 1d4 + DES de dano de veneno a cada turno a qualquer criatura que permanecer na névoa durante 3 turnos.
- Impacto de Postura : -2 PP por turno na névoa.

⚡ BLOCO 3: Manobras de Agilidade, Mobilidade e Reação

#### 11. Disparo em Rolamento (Roll-Shot)
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Pessoal + Disparo de 9m
- Efeito Ativo : Executa um rolamento evasivo de 3m e, simultaneamente, efetua um disparo no ápice do movimento, causando 1d8 + DES de dano perfurante.
- Impacto de Postura : -3 PP no alvo.

#### 12. Tiro à Queima-Roupa de Afastamento
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Curto (1,5m)
- Efeito Ativo : Dispara diretamente no peito de um adversário adjacente. Causa 1d10 + DES de dano perfurante e projeta o personagem 3m para trás sem provocar ataque de oportunidade.
- Impacto de Postura : -6 PP no alvo.

#### 13. Flecha Evasiva de Sombra
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Reação (Ao ser atacado corpo a corpo)
- Efeito Ativo : Reação rápida: Dispara contra a perna do atacante enquanto se projeta 4,5m para trás envolto em sombra, fazendo com que o ataque inimigo erre o alvo.
- Impacto de Postura : -3 PP no atacante.

#### 14. Salva Retaliatória
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação Extra (PER / Reação)
- Alcance : Médio (9m)

-  Efeito Ativo : Ao ver um aliado dentro de 9m ser atacado, dispara imediatamente contra o agressor, causando 1d6 + DES de dano e reduzindo a precisão do ataque inimigo em -2.
- Impacto de Postura : -3 PP no agressor.

#### 15. Recarga Tática e Recuo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 1 Ponto de Vigor (PVig)
- Requisito Mínimo : DES 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Recarrega a arma de projéteis instantaneamente, recua 3m sem provocar oportunidade e concede +2 na CA do personagem até o início do seu próximo turno.
- Impacto de Postura : Restaura +3 PP próprios. 💀 BLOCO 4: Dano Bruto, Ruptura e Execução Balística

#### 16. Disparo de Execução Distante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 5 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 5 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 17
- Tipo de Ação : Ação
- Alcance : Longo (18m)
- Efeito Ativo : Um tiro devastador direcionado a alvos já desestabilizados. Causa 2d10 + 5 + DES de dano perfurante contra inimigos que estejam sob o estado de Ruptura de Postura .
- Impacto de Postura : -10 PP no alvo.

#### 17. Virote da Ruptura Sombria
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Médio (12m)
- Efeito Ativo : Virote pesado com ponta perfuradora de guarda. Causa 1d10 + DES de dano físico. Se o alvo estiver com a Postura acima de 50%, reduz temporariamente a barra máxima de PP dele por 2 turnos.
- Impacto de Postura : -8 PP no alvo.

#### 18. Disparo Repetidor Frenético
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)

-  Custo de Ativação : 6 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 16
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Descarrega uma sequência ininterrupta de 4 projéteis rápidos distribuídos entre alvos visíveis. Cada projétil acerto causa 1d6 + DES de dano.
- Impacto de Postura : -2 PP por disparo atingido (Total: -8 PP) .

#### 19. Flecha do Meteoro Rúnico
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 6 Pontos (Custa 3 se polarizado)
- Custo de Ativação : 6 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 17, FOR 14
- Tipo de Ação : Ação
- Alcance : Extremo (24m)
- Efeito Ativo : Disparo de força colossal com arco de tração pesada. Causa 3d8 + 6 + DES de dano físico e derruba o alvo atingido ( Estado Caído ).
- Impacto de Postura : -12 PP no alvo.

#### 20. Virote da Peste Escarlate
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🔴 Vórtice
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 15
- Tipo de Ação : Ação
- Alcance : Longo (18m)
- Efeito Ativo : Projétil embebido em miasma e necrose. Causa 1d10 + DES de dano de praga e impede qualquer regeneração de PV do alvo durante 2 rodadas.
- Impacto de Postura : -6 PP no alvo. 🔮 BLOCO 5: Projéteis Especiais e Utilitários Arcanos

#### 21. Projétil Encantado por Runa
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, INT 12
- Tipo de Ação : Ação
- Alcance : Longo (18m)
- Efeito Ativo : Converte o projétil em energia mágica pura. Causa 1d8 + DES de dano arcano e ignora coberturas mágicas ou escudos arcanos ativados.
- Impacto de Postura : -4 PP no alvo.

#### 22. Seta Concussiva de Choque
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo

-  Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14
- Tipo de Ação : Ação
- Alcance : Médio (12m)
- Efeito Ativo : O impacto do projétil gera uma onda de pressão sônica. Atordoa o alvo por 1 rodada caso ele falhe num teste de VIG.
- Impacto de Postura : -7 PP no alvo.

#### 23. Aspirador de Vigor Rúnico
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13, INT 12
- Tipo de Ação : Ação
- Alcance : Médio (12m)
- Efeito Ativo : Causa 1d6 + DES de dano arcano. Se o disparo acertar o alvo, drena 2 Pontos de Vigor (PVig) da vítima e transfere instantaneamente para a reserva do personagem.
- Impacto de Postura : -3 PP no alvo.

#### 24. Virote da Luz Inquisitorial
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 4 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 4 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, FÉ 14
- Tipo de Ação : Ação
- Alcance : Longo (18m)
- Efeito Ativo : Causa 1d8 + 4 + DES de dano sagrado. O dano é dobrado contra Abominações de Praga e Horrores Cósmicos do Vazio.
- Impacto de Postura : -8 PP contra alvos profanos.

#### 25. Armadilha Balística de Virote Oculto
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação Bônus
- Alcance : Terreno Adjacente (1,5m)
- Efeito Ativo : Instala um gatilho de pressão mecânico no solo. O primeiro inimigo a pisar na área aciona um disparo automático de virote que causa 2d6 + DES de dano perfurante.
- Impacto de Postura : -5 PP ao acionar.

🏹 BLOCO 6: Táticas de Caça e Artes Supremas Balísticas

#### 26. Estocada de Virote Duplo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 3 Pontos (Custa 2 se polarizado)
- Custo de Ativação : 3 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 13
- Tipo de Ação : Ação
- Alcance : Médio (9m)
- Efeito Ativo : Realiza dois disparos ritmados e consecutivos contra um mesmo adversário. Cada projétil acerto causa 1d6 + DES de dano.
- Impacto de Postura : -3 PP por disparo atingido.

#### 27. Tiro de Marcação de Caçador
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 11
- Tipo de Ação : Ação Bônus
- Alcance : Extremo (24m)
- Efeito Ativo : Dispara um marcador luminoso que causa 1d6 + DES de dano. Marca o alvo durante 2 rodadas: todas as Cartas Balísticas jogadas contra ele têm seu Custo de Ativação reduzido em -1 PVig.
- Impacto de Postura : -2 PP no alvo.

#### 28. Postura Inabalável do Arqueiro
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟨 Forma
- Custo de Capacidade : 2 Pontos (Custa 1 se polarizado)
- Custo de Ativação : 2 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 14, VIG 12
- Tipo de Ação : Ação Bônus
- Alcance : Pessoal
- Efeito Ativo : Finca o corpo e estabiliza a respiração. Enquanto mantida sem deslocamento, ignora penalidades de cobertura parcial, vento ou névoa em todos os disparos.
- Impacto de Postura : Restaura +3 PP próprios por turno ativo.

#### 29. Projétil da Aniquilação Cósmica
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟣 Nexo
- Custo de Capacidade : 7 Pontos (Custa 4 se polarizado)
- Custo de Ativação : 7 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 18, INT 16
- Tipo de Ação : Ação
- Alcance : Longo (18m)

-  Efeito Ativo : Disparo imbuído com pura energia do Vazio. Causa 3d10 + 8 + DES de dano nulo (ignora totalmente a CA de armadura, resistências elementais e escudos temporários).
- Impacto de Postura : -15 PP no alvo.

#### 30. Sinfonia das Mil Flechas
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Balística | Polarização : 🟦 Fluxo
- Custo de Capacidade : 8 Pontos (Custa 4 se polarizado)
- Custo de Ativação : 8 Pontos de Vigor (PVig)
- Requisito Mínimo : DES 18, SOR 15
- Tipo de Ação : Ação
- Alcance : Área Total Visível (30m)
- Efeito Ativo : A arte suprema da balística. Desfere uma tempestade de disparos em cascata atacando todos os inimigos visíveis no campo de batalha. Cada alvo sofre 2d6 + 4 + DES de dano perfurante.
- Impacto de Postura : -6 PP em cada inimigo atingido.

## Cartas Passivas

As Cartas Passivas formam uma linha especial, separada das seis disciplinas ativas. Cada personagem dispõe de **um único slot passivo já previsto**, sem criar outro. A carta equipada impede o uso da Habilidade Inata do arquétipo enquanto permanecer no slot. A habilidade inata e todos os slots do arquétipo continuam existindo; ao remover a carta, a habilidade inata volta a poder ser usada. Atributos, afinidades e estágios de maestria também permanecem.

Todas as cartas abaixo têm Custo de Capacidade 0 no slot passivo, não exigem ação nem custo de ativação e não geram impacto de postura, salvo indicação expressa. “Por rodada” limita o benefício a uma ocorrência por rodada.

### Catálogo de 30 Cartas Passivas

#### 01. Coração Tenaz
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: VIG 10 | Ação: Passiva | Alcance: Pessoal
- Efeito: PV máximos aumentam em 5. | Impacto de Postura: N/A.

#### 02. Fôlego de Ferro
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: VIG 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: PVig máximos aumentam em 2. | Impacto de Postura: N/A.

#### 03. Reserva Interior
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: INT 10 | Ação: Passiva | Alcance: Pessoal
- Efeito: PM máximos aumentam em 2. | Impacto de Postura: N/A.

#### 04. Guarda Enraizada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: FOR 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: PP máximos aumentam em 2. | Impacto de Postura: N/A.

#### 05. Pele de Pedra
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao sofrer dano físico | Requisito: VIG 13 | Ação: Passiva | Alcance: Pessoal
- Efeito: Reduz em 1 o primeiro dano físico recebido na rodada, até o mínimo de 1. | Impacto de Postura: N/A.

#### 06. Passo Leve
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: DES 10 | Ação: Passiva | Alcance: Pessoal
- Efeito: Deslocamento aumenta em 1 m. | Impacto de Postura: N/A.

#### 07. Reflexos Afiados
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: DES 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recebe +1 em testes de iniciativa. | Impacto de Postura: N/A.

#### 08. Mira Paciente
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao atacar à distância | Requisito: DES 13 | Ação: Passiva | Alcance: Arma de projétil
- Efeito: Recebe +1 no teste de ataque se não tiver se deslocado neste turno. | Impacto de Postura: N/A.

#### 09. Mão Firme
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: FOR 11 | Ação: Passiva | Alcance: Arma corpo a corpo
- Efeito: Uma vez por rodada, recebe +1 no teste para resistir a ser desarmado. | Impacto de Postura: N/A.

#### 10. Olho para a Abertura
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao atacar um alvo com postura rompida | Requisito: SOR 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: Causa +2 de dano nesse ataque. | Impacto de Postura: N/A.

#### 11. Quebra-Guarda
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao acertar ataque corpo a corpo | Requisito: FOR 13 | Ação: Passiva | Alcance: Arma corpo a corpo
- Efeito: Causa +1 PP de impacto ao alvo. | Impacto de Postura: -1 PP adicional no alvo.

#### 12. Concentração Serena
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: INT 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recebe +1 em testes para manter concentração durante uma interrupção. | Impacto de Postura: N/A.

#### 13. Fé Inabalável
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: FÉ 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recebe +1 em testes para resistir a medo e efeitos de coerção sobrenatural. | Impacto de Postura: N/A.

#### 14. Instinto de Sobrevivência
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Vórtice | Custo de Capacidade: 0
- Ativação: Uma vez por combate, ao cair abaixo da metade dos PV | Requisito: SOR 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recupera 2 PVig. | Impacto de Postura: N/A.

#### 15. Recuperação Gradual
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Após 10 minutos sem combate | Requisito: VIG 11 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recupera 2 PV. Não ultrapassa o máximo de PV. | Impacto de Postura: N/A.

#### 16. Meditação Rúnica
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Após 10 minutos sem combate | Requisito: INT 11 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recupera 1 PM. Não ultrapassa o máximo de PM. | Impacto de Postura: N/A.

#### 17. Pulso Revigorante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao receber cura de outra fonte | Requisito: FÉ 11 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recupera 1 PV adicional. | Impacto de Postura: N/A.

#### 18. Esquiva Econômica
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Fluxo | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao realizar Esquiva | Requisito: DES 13 | Ação: Passiva | Alcance: Pessoal
- Efeito: Reduz em 1 PVig o custo da manobra, até o mínimo de 1. | Impacto de Postura: N/A.

#### 19. Aparar e Revidar
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, após um Parry bem-sucedido | Requisito: FOR 11 | Ação: Passiva | Alcance: Pessoal
- Efeito: O atacante sofre 1 PP adicional. | Impacto de Postura: -1 PP no atacante.

#### 20. Mira Distante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: DES 12 | Ação: Passiva | Alcance: Arma de projétil
- Efeito: A penalidade de alcance da arma começa 3 m além da distância normal. | Impacto de Postura: N/A.

#### 21. Virote Penetrante
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Vórtice | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao acertar com besta | Requisito: DES 13 | Ação: Passiva | Alcance: Besta
- Efeito: Ignora 1 ponto de redução de dano do alvo. | Impacto de Postura: N/A.

#### 22. Corte Preciso
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao acertar com lâmina | Requisito: DES 13 | Ação: Passiva | Alcance: Arma de lâmina
- Efeito: Causa +1 de dano. | Impacto de Postura: N/A.

#### 23. Peso do Martelo
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao acertar com martelo ou maça | Requisito: FOR 13 | Ação: Passiva | Alcance: Martelo ou maça
- Efeito: Causa +1 PP de impacto ao alvo. | Impacto de Postura: -1 PP adicional no alvo.

#### 24. Proteção Compartilhada
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, quando aliado adjacente sofre dano | Requisito: VIG 12 | Ação: Passiva | Alcance: Aliado adjacente
- Efeito: Reduz em 1 o dano sofrido pelo aliado, até o mínimo de 1. | Impacto de Postura: N/A.

#### 25. Resistência ao Veneno
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Forma | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: VIG 12 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recebe +2 em testes para resistir a venenos e toxinas. | Impacto de Postura: N/A.

#### 26. Âncora Mental
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: INT 13 | Ação: Passiva | Alcance: Pessoal
- Efeito: Recebe +2 em testes para resistir a ilusões e controle mental. | Impacto de Postura: N/A.

#### 27. Caçador de Abominações
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Vórtice | Custo de Capacidade: 0
- Ativação: Uma vez por rodada, ao atacar uma Abominação | Requisito: SOR 11 | Ação: Passiva | Alcance: Pessoal
- Efeito: Causa +2 de dano contra esse alvo. | Impacto de Postura: N/A.

#### 28. Liderança Tranquila
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Nexo | Custo de Capacidade: 0
- Ativação: Contínua | Requisito: FÉ 13 | Ação: Passiva | Alcance: Aliados a 3 m
- Efeito: Aliados na área recebem +1 em testes para resistir a medo enquanto puderem ouvir você. | Impacto de Postura: N/A.

#### 29. Sorte do Deserdado
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Vórtice | Custo de Capacidade: 0
- Ativação: Uma vez por sessão, após falhar em um teste | Requisito: SOR 13 | Ação: Passiva | Alcance: Pessoal
- Efeito: Repita o teste e use o novo resultado. | Impacto de Postura: N/A.

#### 30. Último Recurso
- Raridade: Comum ([R]=0) | Nível: N1
- Categoria: Passiva | Polarização: Vórtice | Custo de Capacidade: 0
- Ativação: Uma vez por combate, quando seus PV chegarem a 0 | Requisito: VIG 14 | Ação: Passiva | Alcance: Pessoal
- Efeito: Quando um dano o reduziria a 0 PV, permanece com 1 PV. Não evita efeitos de morte direta ou dano adicional no mesmo evento. | Impacto de Postura: N/A.