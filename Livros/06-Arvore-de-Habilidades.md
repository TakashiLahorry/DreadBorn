# DreadBorn — Árvore de Habilidades

> Estrutura de nós, seis ramos, custos e especializações de arquétipo.

## Navegação

- [Como funciona a árvore](#como-funciona-a-arvore)
- [Regras gerais](#regras-gerais)
- [Grafo circular](#grafo-circular)
- [Ramo Marcial](#ramo-marcial)
- [Ramo Técnico](#ramo-técnico)
- [Ramo Balístico](#ramo-balístico)
- [Ramo Arcano](#ramo-arcano)
- [Ramo Sutil](#ramo-sutil)
- [Ramo Híbrido](#ramo-híbrido)
- [Contagem final](#contagem-final)
- [Referência de origem](#referencia-de-origem)
- [Dúvidas frequentes](../Duvidas/06-Arvore-de-Habilidades.md)

## Como funciona a árvore

A árvore é uma forma de desenvolver seu personagem por meio de Pontos de Habilidade (PH). Escolha nós nos ramos disponíveis e pague o custo indicado. Cada nó é comprado individualmente; leia seu efeito antes de gastar PH.

## Regras gerais

A árvore contém seis ramos: **Marcial, Técnico, Balístico, Arcano, Sutil e Híbrido**. Cada ramo possui 49 nós:

Os nós de atributo aumentam o valor do atributo indicado em +1, respeitando o limite máximo 20. O custo em PH do nó permanece o mesmo; ele não substitui os Pontos de Atributo (PA) gastos ao elevar atributos fora da árvore. PH compram exclusivamente nós da árvore; não aumentam o nível de perícias, que usam Pontos de Treinamento (PT) conforme o [Livro do Jogador](01-Livro-do-Jogador.md).

| Tipo de nó | Quantidade por ramo | Custo em PH | Função |
|---|---:|---:|---|
| Comuns | 20 | 1 PH | Atributos e benefícios secundários |
| Conexão | 10 | 2 PH | Pontes entre ramos e eficiência |
| Desbloqueio | 10 | 3 PH | Slots ativos/passivos e capacidade |
| Keystones | 9 | 4–5 PH | Especializações e identidade de arquétipo |

Cada ramo tem nove Keystones, uma para cada **outro** arquétipo. A Keystone do arquétipo associado ao próprio ramo não existe: por exemplo, o ramo Balístico não contém uma Keystone do Magistrado Balístico. O mesmo princípio vale para Cruzador/Marcial, Duelista/Técnico, Feiticeiro Rúnico/Arcano, Algoz da Sombra/Sutil e Inquisidor Sacro/Híbrido.

Os títulos das variações seguem **Arquétipo + ramo**. Por exemplo, a Keystone de Cruzador no ramo Arcano concede o título **Cruzador Arcano**. O título identifica uma especialização; não substitui nem cria um arquétipo-base. A Keystone também concede o efeito listado abaixo.

### Progresso de maestria do arquétipo

Os PH investidos pela primeira vez em nós do ramo principal do arquétipo também contam para sua maestria, nos marcos de 5, 10, 15, 20 e 25 PH. A associação de cada arquétipo a um ramo e as regras para redefinir nós estão em [Livro de Arquétipos](05-Livro-de-Arquetipos.md). A árvore continua permitindo que o personagem invista nos demais ramos para criar builds híbridas; esses investimentos não avançam a maestria do arquétipo.

### Distribuição comum de nós

Em todos os ramos, os nós de Desbloqueio têm a mesma distribuição: quatro expansões de slot ativo (cada uma concede +1 slot daquele ramo, até o limite 6), três expansões de slot passivo (+1 cada) e três expansões de capacidade (+3 pontos de Teto de Capacidade cada).

### Identificação dos nós

Cada grupo abaixo representa nós individuais: comprar um deles não concede os efeitos dos demais nós do grupo. Os identificadores são locais a cada ramo; a ordem das categorias listadas na descrição do ramo determina a numeração dentro da faixa.

| Identificadores | Tipo e distribuição |
|---|---|
| C01–C10 | Dez nós de atributo principal, conforme o ramo. |
| C11–C15 | Cinco nós de recurso ou defesa, conforme o ramo. |
| C16–C20 | Cinco nós de benefício temático, conforme o ramo. |
| X01–X05 | Cinco nós de Conexão, um para cada ramo vizinho ou transversal listado. |
| X06–X10 | Cinco nós de eficiência do ramo. |
| D01–D04 | Quatro nós de Desbloqueio de slot ativo. |
| D05–D07 | Três nós de Desbloqueio de slot passivo. |
| D08–D10 | Três nós de Desbloqueio de capacidade. |
| K01–K09 | As nove Keystones de transição para outros arquétipos. |

## Grafo circular

As conexões diretas percorrem os seis ramos em círculo. Pontes transversais adicionais permitem atalhos entre ramos não adjacentes.

```mermaid
graph LR
  Marcial <--> Técnico
  Técnico <--> Balístico
  Balístico <--> Arcano
  Arcano <--> Sutil
  Sutil <--> Híbrido
  Híbrido <--> Marcial
  Marcial <--> Balístico
  Técnico <--> Arcano
  Balístico <--> Sutil
  Arcano <--> Híbrido
```

O diagrama representa conexões possíveis por nós de Conexão; não concede nós nem seus benefícios automaticamente.

## Ramo Marcial

**Foco:** força, retenção corporal, quebra de guarda e dreno de postura.

- **20 Comuns:** 10 nós de atributo (+1 FOR cada), 5 de vitalidade (+5 PV cada), 5 de postura (+2 PP máximo cada).
- **10 de Conexão:** 5 pontes para Técnico, Balístico, Arcano, Sutil e Híbrido; 5 nós de eficiência, cada qual reduz em 1 PVig o custo de Cartas Marciais de Forma ou Vórtice.
- **10 de Desbloqueio:** distribuição padrão de slots e capacidade.
- **9 Keystones:**
  - **Magistrado Balístico Marcial — Arremesso Ruptor:** permite arremessar escudos ou detritos pesados a 12 m, com bônus de dreno de PP.
  - **Duelista Marcial — Parry Inabalável:** uma vez por rodada, um Parry bem-sucedido com arma pesada restaura 1 PVig.
  - **Feiticeiro Rúnico Marcial — Conversão Eterizada:** converte o dano físico das Cartas Marciais em dano mágico elétrico ou de fogo, escalonado com INT.
  - **Inquisidor Sacro Marcial — Pancada Sagrada:** golpes marciais causam +1d6 de dano sagrado e curam 2 PP de aliados próximos.
  - **Algoz da Sombra Marcial — Impacto Oportunista:** golpes pelas costas causam +100% de dano de postura em alvos desestabilizados.
  - **Lorde da Guerra Marcial — Comando de Vanguarda:** aplicar Ruptura a um inimigo concede +2 m de deslocamento e +2 PP a todo o grupo.
  - **Artífice de Ferro Marcial — Armadura de Concreção:** converte bônus de CA dos equipamentos em absorção direta de dano físico.
  - **Arauto do Vazio Marcial — Pacto de Sangue e Ferro:** sacrifica 5 PV para causar dano de Ruptura diretamente à barra máxima de PP do alvo.
  - **Baluarte de Sangue Marcial — Oportunista Sangrento:** causar Ruptura aplica 2 acúmulos de Sangramento a inimigos a até 3 m.

## Ramo Técnico

**Foco:** esgrima, Parry, esquiva, agilidade e precisão crítica.

- **20 Comuns:** 10 nós de atributo (+1 DES cada), 5 de agilidade (+1,5 m de deslocamento cada), 5 de vigor (+3 PVig máximo cada).
- **10 de Conexão:** 5 pontes para Marcial, Balístico, Arcano, Sutil e Híbrido; 5 nós de eficiência, cada qual reduz em 1 PVig o custo de Cartas Técnicas de Fluxo.
- **10 de Desbloqueio:** distribuição padrão de slots e capacidade.
- **9 Keystones:**
  - **Cruzador Técnico — Parry com Escudo:** permite aparar com escudos pesados sem penalidade de peso.
  - **Magistrado Balístico Técnico — Foco de Olho de Águia:** uma Esquiva aumenta em +2 a margem de crítico do próximo disparo balístico.
  - **Feiticeiro Rúnico Técnico — Lâmina do Tear:** Esquivas bem-sucedidas geram 2 PM.
  - **Inquisidor Sacro Técnico — Guarda da Purificação:** Parrys bem-sucedidos emitem uma onda de luz que cura 3 PV de aliados a até 3 m.
  - **Algoz da Sombra Técnico — Passo Etéreo:** uma Esquiva permite entrar em Furtividade temporária por 1 rodada.
  - **Lorde da Guerra Técnico — Dança de Comando:** um Parry concede a um aliado adjacente um ataque de oportunidade gratuito.
  - **Artífice de Ferro Técnico — Engrenagem Vorpal:** Esquivas bem-sucedidas recarregam um uso de item utilitário ou armadilha.
  - **Arauto do Vazio Técnico — Corte Anômalo:** ataques técnicos drenam a postura diretamente como dano de Vazio.
  - **Baluarte de Sangue Técnico — Riposta Frenética:** abaixo de 50% dos PV, Parrys causam o dobro do dano de retaliação.

## Ramo Balístico

**Foco:** arcos, bestas, projéteis de longo alcance, supressão e armadilhas.

- **20 Comuns:** 10 nós de atributo (+1 DES cada), 5 de alcance (+3 m de alcance base cada), 5 de postura (+2 PP máximo cada).
- **10 de Conexão:** 5 pontes para Marcial, Técnico, Arcano, Sutil e Híbrido; 5 nós de eficiência que reduzem o tempo de recarga e o custo de disparos em 1 PVig.
- **10 de Desbloqueio:** distribuição padrão de slots e capacidade.
- **9 Keystones:**
  - **Cruzador Balístico — Baluarte de Disparo:** permite disparar bestas pesadas mantendo a postura de escudo ativada.
  - **Duelista Balístico — Riposta Balística:** um Parry bem-sucedido permite disparar um virote de reação com a mão secundária.
  - **Feiticeiro Rúnico Balístico — Virote Infundido pelo Tear:** converte dano balístico em dano arcano e drena 10% do dano para PM.
  - **Inquisidor Sacro Balístico — Seta do Juízo Divino:** disparos causam dano sagrado e queimam mana de alvos profanos.
  - **Algoz da Sombra Balístico — Gatilho Fantasma:** disparar em Furtividade não revela sua posição se o alvo for eliminado.
  - **Lorde da Guerra Balístico — Salva de Comando:** disparar contra um alvo marcado permite que um aliado avance 3 m sem provocar oportunidade.
  - **Artífice de Ferro Balístico — Projeção de Torretas:** projeta cápsulas mecânicas que atuam como armadilhas e disparos automáticos.
  - **Arauto do Vazio Balístico — Virote de Sangue Proibido:** permite gastar PV em vez de Vigor para disparar virotes de dano do Vazio.
  - **Baluarte de Sangue Balístico — Frenesi de Disparos:** quanto menores os PV, maior a velocidade de recarga e a chance crítica dos disparos.

## Ramo Arcano

**Foco:** magia rúnica, canalização do Tear, dano elemental e gestão de mana.

- **20 Comuns:** 10 nós de atributo (+1 INT cada), 5 de essência (+3 PM máximo cada), 5 de resistência (+2 resistência elemental cada).
- **10 de Conexão:** 5 pontes para Marcial, Técnico, Balístico, Sutil e Híbrido; 5 nós de eficiência, cada qual reduz em 1 PM o custo de Cartas Arcanas de Nexo.
- **10 de Desbloqueio:** distribuição padrão de slots e capacidade.
- **9 Keystones:**
  - **Cruzador Arcano — Escudo Rúnico de Vigor:** conjurar feitiços gera escudo temporário de PP igual ao custo em PM.
  - **Magistrado Balístico Arcano — Flecha Guia Arcana:** encanta disparos de aliados com rastreamento arcano automático.
  - **Duelista Arcano — Lâmina Eterizada:** ataques corporais causam dano arcano adicional escalonado com INT.
  - **Inquisidor Sacro Arcano — Luz Inquisitorial:** transforma feitiços arcanos em feitiços de dano sagrado e purificação.
  - **Algoz da Sombra Arcano — Ilusão Sombria:** conjurar um feitiço cria uma cópia ilusória que atrai ataques.
  - **Lorde da Guerra Arcano — Aura de Mana Tática:** feitiços concedem +2 de dano mágico a aliados na área.
  - **Artífice de Ferro Arcano — Catalisador Forjado:** itens utilitários mágicos ganham +50% de raio e duração.
  - **Arauto do Vazio Arcano — Pacto Sanguíneo:** permite sacrificar PV em vez de PM para conjurar Cartas Arcanas, ignorando o limite de mana.
  - **Baluarte de Sangue Arcano — Maelstrom de Sangue Arcano:** sofrer dano massivo libera uma onda arcana que drena PP de todos a até 3 m.

## Ramo Sutil

**Foco:** Furtividade, venenos, emboscadas e acertos críticos.

- **20 Comuns:** 10 nós de atributo (+1 SOR ou DES cada), 5 de sombra (+2 em Furtividade cada), 5 de crítico (+1 à margem de crítico cada).
- **10 de Conexão:** 5 pontes para Marcial, Técnico, Balístico, Arcano e Híbrido; 5 nós de eficiência para aplicação rápida de venenos e bônus de Esquiva.
- **10 de Desbloqueio:** distribuição padrão de slots e capacidade.
- **9 Keystones:**
  - **Cruzador Sutil — Emboscada Pesada:** o ataque inicial furtivo com arma pesada causa Ruptura automática em inimigos comuns.
  - **Magistrado Balístico Sutil — Sombra do Caçador:** Furtividade concede +6 m de alcance e crítico automático no primeiro disparo.
  - **Duelista Sutil — Lâmina Oculta:** uma Esquiva bem-sucedida permite realizar um ataque sutil pelas costas no próximo turno.
  - **Feiticeiro Rúnico Sutil — Feitiço Silencioso:** conjurar em Furtividade não quebra a ocultação se o alvo falhar em Percepção.
  - **Inquisidor Sacro Sutil — Veneno da Redenção:** toxinas aplicadas reduzem em 50% o dano causado pelo alvo.
  - **Lorde da Guerra Sutil — Infiltração Tática:** entrar em Furtividade permite marcar simultaneamente 3 alvos para o grupo.
  - **Artífice de Ferro Sutil — Mecanismo Oculto:** armadilhas montadas em Furtividade causam o dobro de dano de estilhaço.
  - **Arauto do Vazio Sutil — Lâmina do Abismo:** venenos causam dano tóxico/de Vazio diretamente à barra de PP.
  - **Baluarte de Sangue Sutil — Lâmina Sedenta:** eliminar um alvo com golpe sutil restaura todo o Vigor.

## Ramo Híbrido

**Foco:** milagres, auras de suporte, flexibilidade e confluência rúnica.

- **20 Comuns:** 10 nós de atributo (+1 FÉ cada), 5 de suporte (+2 em eficiência de cura/escudo cada), 5 de postura (+2 PP máximo cada).
- **10 de Conexão:** 5 pontes para Marcial, Técnico, Balístico, Arcano e Sutil; 5 nós de eficiência que reduzem custos de equipar cartas no Arnês Rúnico.
- **10 de Desbloqueio:** distribuição padrão de slots e capacidade.
- **9 Keystones:**
  - **Cruzador Híbrido — Baluarte Sagrado:** milagres de cura concedem escudos temporários de PP iguais ao valor curado.
  - **Magistrado Balístico Híbrido — Virote da Confluência:** projéteis híbridos curam o aliado mais próximo em 50% do dano causado.
  - **Duelista Híbrido — Dança Sacra:** usar um milagre reduz a 0 PVig o custo do próximo Parry.
  - **Feiticeiro Rúnico Híbrido — Elo Disciplinar:** uma carta de suporte reduz em 2 PM o custo do próximo feitiço arcano.
  - **Algoz da Sombra Híbrido — Sombra Inquisitorial:** transforma milagres de suporte em maldições de debuff em área.
  - **Lorde da Guerra Híbrido — Bênção de Vanguarda:** concede ao grupo +2 à margem de crítico por 2 rodadas.
  - **Artífice de Ferro Híbrido — Relíquia Automatizada:** permite imbuir itens com milagres que são ativados em momentos críticos.
  - **Arauto do Vazio Híbrido — Milagre Proibido:** transforma dano sofrido em pulsos de cura em área para o grupo.
  - **Baluarte de Sangue Híbrido — Mártir de Sangue:** sacrifica a própria vida para ressuscitar um aliado ou restaurar totalmente sua postura.

## Contagem final

| Ramo | Comuns | Conexão | Desbloqueio | Keystones | Total |
|---|---:|---:|---:|---:|---:|
| Marcial | 20 | 10 | 10 | 9 | 49 |
| Técnico | 20 | 10 | 10 | 9 | 49 |
| Balístico | 20 | 10 | 10 | 9 | 49 |
| Arcano | 20 | 10 | 10 | 9 | 49 |
| Sutil | 20 | 10 | 10 | 9 | 49 |
| Híbrido | 20 | 10 | 10 | 9 | 49 |
| **Total** | **120** | **60** | **60** | **54** | **294** |

## Referência de origem

> As regras gerais de combate, recursos e progressão do [Livro do Jogador](01-Livro-do-Jogador.md) prevalecem sobre eventuais instruções divergentes nas referências de origem.

Estrutura e efeitos adaptados de [Árvore de Habilidades.pdf](<../Rascunhos/Árvore de Habilidades.pdf>). A primeira versão do PDF não é normativa; esta edição incorpora as decisões de contagem, nomenclatura, disciplina Balística e ausência de auto-transições.
