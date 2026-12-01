# DreadBorn — Guia de Progressão e Consumíveis

> Referência de raridade, aprimoramento de cartas e equipamentos, efeitos limitados e poções.

**Projeto:** DreadBorn  
**Estado:** versão de playtest 0.1.

## Navegação

- [Princípios de progressão](#principios-de-progressao)
- [Tabela de raridade e níveis](#tabela-de-raridade-e-niveis)
- [Aplicação a cartas](#aplicacao-a-cartas)
- [Aplicação a equipamentos](#aplicacao-a-equipamentos)
- [Recuperação por equipamento](#recuperacao-por-equipamento)
- [Poções e consumíveis](#pocoes-e-consumiveis)
- [Pendências para o playtest](#pendencias-para-o-playtest)

## Princípios de progressão

Raridade e nível são dimensões diferentes: a raridade representa a qualidade e o orçamento de poder do item; o nível representa quanto ele foi aprimorado. Uma carta ou equipamento pode ter qualquer combinação válida de raridade e nível. A raridade não muda automaticamente quando o nível aumenta.

Cartas e equipamentos usam progressões separadas. A raridade tem os mesmos nomes e valores de referência, mas **não** aplica o mesmo bônus numérico aos dois tipos de item: cartas usam o índice próprio abaixo; em equipamentos, a raridade define o espaço para efeitos e o nível aprimora apenas um foco declarado.

## Tabela de raridade e níveis

| Raridade | `[R]` | Diretriz de potência para equipamentos |
|---|---:|---|
| Comum | 0 | Perfil-base; não exige passivo especial. |
| Incomum | 1 | Pode receber um passivo menor, situacional ou utilitário. |
| Raro | 2 | Pode receber um passivo relevante ou uma recuperação limitada, como uma vez por combate. |
| Épico | 3 | Pode receber um efeito forte e especializado, com condição ou limite explícito. |
| Lendário | 4 | Pode receber um efeito de assinatura, excepcional e claramente limitado. |
| Divino | 5 | Efeito extraordinário, único e definido com o Mestre para a campanha. |

Estas são diretrizes de orçamento, não bônus automáticos. Um item de raridade maior não recebe `+[R]` em dano, CA ou recursos máximos. Quando a raridade de um item é elevada, registre uma mudança percebida no item: substituir ou aprimorar seu passivo, ou adicionar um efeito se o orçamento permitir. Efeitos de raridades anteriores não se acumulam automaticamente; o Mestre registra a progressão concedida. Um item que já tenha bons atributos, sinergias ou vários benefícios deve receber passivos mais modestos ou nenhum passivo adicional, podendo expressar o novo grau por uma melhoria do efeito que já possui.

### Progressão de nível

O nível `[N]` vai de N1 a N6. A tabela mostra o acréscimo por nível usado pelas fórmulas separadas de cartas e equipamentos.

| Nível `[N]` | `piso(N/2)` | Aumento por aprimoramento |
|---|---:|---:|
| N1 | 0 | 0 |
| N2 | 1 | 1 |
| N3 | 1 | 1 |
| N4 | 2 | 2 |
| N5 | 2 | 2 |
| N6 | 3 | 3 |

N6 é o limite; **N6+** significa que o item chegou ao máximo, não que existam níveis adicionais.

### Índice de aprimoramento de cartas

Para cartas, `[R]` é o valor numérico da raridade. Calcule **`I_carta = [R] + piso(N/2)`** e aplique-o somente aos campos de escalonamento declarados no Compêndio de Cartas.

## Aplicação a cartas

Siga o escalonamento definido no [Compêndio de Cartas](07-Compendio-de-Cartas-e-Disciplinas.md): cada carta indica quais valores recebem `+I`; cartas ofensivas também podem escalar Custo de Capacidade, custo de ativação e requisito principal conforme a regra padrão do compêndio. Cartas utilitárias não aumentam custos sem justificativa pelo benefício. Efeitos sobre terceiros e números que apenas descrevem áreas ou condições não escalam automaticamente; uma exceção expressa na ficha prevalece.

A polarização é aplicada ao Custo de Capacidade depois do escalonamento: compatível reduz o total à metade, arredondada para cima; incompatível dobra o total. A polarização não altera o custo de ativação. Consulte o [Compêndio de Cartas](07-Compendio-de-Cartas-e-Disciplinas.md) para o layout e as regras completas.

## Aplicação a equipamentos

Os perfis do [Catálogo de Equipamentos](04-Catalogo-de-Equipamentos.md) são bases de item, não versões automaticamente melhoradas por raridade. Cada item encontrado ou concedido deve registrar raridade e nível. Na ausência dessas informações, trate-o como **Comum N1**.

Para equipamentos, a raridade define o orçamento e o teto qualitativo do passivo; **não entra como soma numérica**. O nível aprimora um único **Foco de Aprimoramento**. Calcule **`I_equipamento = piso(N/2)`** e some esse valor somente ao foco indicado. Os marcos N2, N4 e N6 aumentam o foco em 1; N3 e N5 consolidam o grau sem outro aumento numérico. Assim, raridade maior pode mudar o tipo ou a relevância do efeito, enquanto os marcos de nível fazem esse efeito crescer gradualmente.

Não aumente ao mesmo tempo dano, atributo, CA, recurso máximo, quantidade recuperada e frequência. Valores sem escalonamento ficam iguais. Gatilhos, frequência e limites de uso não melhoram automaticamente; para alterá-los, a ficha precisa dizer como. O nível N6 é o limite para equipamentos também.

Sugestão de ficha:

```text
Raridade: Incomum ([R]=1) | Nível: N1
Passivo: Uma vez por combate, ao acertar um ataque físico básico, recupere 1 PVig.
Foco de Aprimoramento: PVig recuperado (+I_equipamento).
```

Neste exemplo, o passivo é opcional para a raridade Incomum; em Incomum N1 recupera 1 PVig, em N2–N3 recupera 2, em N4–N5 recupera 3 e em N6 recupera 4. A frequência permanece uma vez por combate em todos os níveis. O exemplo não atribui esse passivo a todos os itens incomuns.

### Espaço de adaptação do Mestre

O campo **Efeito Passivo Livre** do catálogo é um espaço opcional de personalização, não uma habilidade que todo item obrigatoriamente recebe. O Mestre pode deixá-lo vazio, preencher uma propriedade narrativa ou criar, substituir ou ajustar um efeito para a campanha. Há efeitos predefinidos com limites ou condições: a sinergia do conjunto Asceta Resiliente, por exemplo, recupera +2 PP por turno enquanto o PVig estiver abaixo da metade, até o máximo de PP; a Besta Rúnica de Cristal permite canalizar uma Estela Arcana pelo virote uma vez por combate. Esses efeitos fazem parte dos perfis-base; o campo passivo livre é separado e pode ser mantido vazio ou adaptado. Para um efeito mecânico personalizado, registre gatilho, quantidade, duração, limite de uso e foco de aprimoramento; compare o conjunto de benefícios com a diretriz da raridade e evite acrescentar um benefício forte a um item que já concentra várias vantagens.

Uma ficha concedida pelo Mestre deve preservar a identidade e os requisitos do equipamento, salvo decisão deliberada em contrário. O Mestre pode modificar efeitos para os jogadores, mas deve registrar a versão e seus limites para que a mesma regra seja aplicada consistentemente.

## Recuperação por equipamento

Uma recuperação de recurso concedida por equipamento precisa especificar:

- **Recurso e quantidade:** PV, PVig, PM ou PP e quanto é restaurado, sem ultrapassar o máximo.
- **Gatilho:** quando o efeito pode ser usado ou ativado.
- **Limite:** por turno, por combate, por descanso ou outro intervalo definido na ficha.
- **Escalonamento:** se o aprimoramento altera a quantidade, o limite ou outro valor.

Não há um limite global de recuperações por personagem. Cada efeito tem seu próprio controle e pode ser usado junto de outros efeitos se os respectivos limites permitirem. Efeitos diferentes podem se acumular; efeitos idênticos não se acumulam, a menos que a ficha ou o Mestre autorize expressamente. Recuperações “uma vez por combate” são renovadas quando o encontro termina de fato; uma pausa ou mudança de fase de um mesmo combate não renova usos.

Não se presume regeneração contínua de PVig ou PM por possuir um equipamento. Se um efeito recuperar recurso no início de cada turno, essa frequência deve estar escrita na ficha e ser considerada parte importante do poder do item.

## Poções e consumíveis

As quantidades abaixo são uma **proposta inicial de playtest** para dar referências simples e ajustar após algumas sessões:

| Consumível | Efeito proposto | Uso |
|---|---|---|
| Poção de Cura | Recupera `2d4 + 2` PV. | Uma Ação. |
| Tônico de Vigor | Recupera 3 PVig. | Uma Ação. |
| Elixir de Mana | Recupera 2 PM. | Uma Ação. |

Uma recuperação não pode ultrapassar o máximo do personagem. Um personagem pode usar mais de um consumível no mesmo turno se tiver ações disponíveis para cada uso; cada consumível exige sua própria ação, exceto quando um efeito permitir usá-lo como Ação Bônus. A Bolsa de Poções do Alquimista Tático permite esse uso rápido, mas não cria ações adicionais. Consumíveis são gastos ao usar e podem ser carregados em quantidade limitada pelo inventário, bolsa ou regras da campanha.

Preços, disponibilidade, fabricação e duração de efeitos precisam ser definidos. As regras de descanso estão no [Livro do Jogador](01-Livro-do-Jogador.md); interações entre descanso e efeitos de recuperação devem ser observadas no playtest. Poções não recarregam usos de equipamentos; cada fonte segue seu próprio limite.

## Pendências para o playtest

- Ajustar as quantidades das poções à vida, aos recursos máximos e à duração média dos encontros.
- Definir preços e disponibilidade quando a conversão de moedas estiver consolidada.
- Definir materiais, custos e tempo necessários para aprimorar ou mudar a raridade de cartas e equipamentos.
- Durante o one-shot de playtest, observar se ataques múltiplos, Ações Extras, recuperação limitada e progressão de equipamento mantêm escolhas táticas sem criar ciclos ou remover o custo das decisões.

“Místico” pode ser usado como descrição narrativa de um item, mas não é uma categoria adicional de raridade nesta tabela.
