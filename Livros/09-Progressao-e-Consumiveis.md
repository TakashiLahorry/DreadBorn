# DreadBorn — Guia de Progressão e Consumíveis

> Referência de raridade, aprimoramento de cartas e equipamentos, efeitos limitados e poções.

**Projeto:** DreadBorn  

## Navegação

- [Como usar este guia](#como-usar-este-guia)
- [Princípios de progressão](#principios-de-progressao)
- [Tabela de raridade e níveis](#tabela-de-raridade-e-niveis)
- [Aplicação a cartas](#aplicacao-a-cartas)
- [Aplicação a equipamentos](#aplicacao-a-equipamentos)
- [Recuperação por equipamento](#recuperacao-por-equipamento)
- [Poções e consumíveis](#pocoes-e-consumiveis)
- [Dúvidas frequentes](../Duvidas/09-Progressao-e-Consumiveis.md)

## Como usar este guia

Consulte este livro quando uma Arte ou equipamento for aprimorado. Raridade e nível são coisas diferentes: a raridade orienta os efeitos possíveis, enquanto o nível mostra o quanto o item avançou. A própria ficha deve indicar quais valores melhoram.

## Princípios de progressão

Raridade representa a qualidade e o espaço para efeitos especiais; nível representa quanto o item foi aprimorado. Uma carta ou equipamento pode combinar diferentes raridades e níveis. Melhorar o nível não aumenta a raridade automaticamente.

Cartas e equipamentos usam progressões separadas. A raridade tem os mesmos nomes e valores de referência, mas **não** aplica o mesmo bônus numérico aos dois tipos de item: cartas usam o índice próprio abaixo; em equipamentos, a raridade define o espaço para efeitos e o nível aprimora apenas um foco declarado.

## Tabela de raridade e níveis

| Raridade | Valor | Diretriz de potência para equipamentos |
|---|---:|---|
| Comum | 0 | Perfil-base; não exige passivo especial. |
| Incomum | 1 | Pode receber um passivo menor, situacional ou utilitário. |
| Raro | 2 | Pode receber um passivo relevante ou uma recuperação limitada, como uma vez por combate. |
| Épico | 3 | Pode receber um efeito forte e especializado, com condição ou limite explícito. |
| Lendário | 4 | Pode receber um efeito de assinatura, excepcional e claramente limitado. |
| Divino | 5 | Efeito extraordinário, único e definido com o Mestre para a campanha. |

Estes valores orientam os efeitos possíveis; não são bônus automáticos. Aumentar a raridade não soma esse valor ao dano, à defesa ou aos recursos máximos. Registre a melhoria concedida no item. Efeitos antigos não se acumulam automaticamente; um item que já tenha vários benefícios pode receber uma melhoria mais modesta ou nenhuma nova habilidade.

### Progressão de nível

O nível vai de N1 a N6. Use o valor desta tabela nos aprimoramentos; não é necessário calcular uma fórmula.

| Nível | Bônus do nível |
|---|---:|---:|
| N1 | 0 |
| N2 | 1 |
| N3 | 1 |
| N4 | 2 |
| N5 | 2 |
| N6 | 3 |

N6 é o limite; **N6+** significa que o item chegou ao máximo, não que existam níveis adicionais.

### Bônus de aprimoramento de cartas

Para uma carta, some o valor de sua raridade ao bônus do nível indicado na tabela. Esse total é o bônus de aprimoramento da carta, representado por **I** nas fichas. Aplique-o somente aos campos de escalonamento descritos no Compêndio.

**Exemplo:** uma carta Rara tem valor de raridade 2. No nível N3, o bônus do nível é 1; portanto, o bônus total de aprimoramento é 3.

## Aplicação a cartas

Siga apenas o escalonamento indicado na ficha da Arte. Valores sem indicação permanecem iguais; custos, requisitos, efeitos sobre terceiros e números que apenas descrevem áreas ou condições não aumentam automaticamente. Se a carta tiver uma exceção escrita, siga o que ela diz.

A polarização é aplicada ao Custo de Capacidade depois do escalonamento: compatível reduz o total à metade, arredondada para cima; incompatível dobra o total. A polarização não altera o custo de ativação. Consulte o [Compêndio de Cartas](07-Compendio-de-Cartas-e-Disciplinas.md) para o layout e as regras completas.

## Aplicação a equipamentos

Os perfis do [Catálogo de Equipamentos](04-Catalogo-de-Equipamentos.md) são bases de item, não versões automaticamente melhoradas por raridade. Cada item encontrado ou concedido deve registrar raridade e nível. Na ausência dessas informações, trate-o como **Comum N1**.

Para equipamentos, a raridade orienta os efeitos possíveis, mas não é somada aos valores do item. O nível melhora um único **Foco de Aprimoramento**: some a esse foco o bônus do nível indicado na tabela. Assim, o foco aumenta em N2, N4 e N6; N3 e N5 não acrescentam outro ponto.

Não aumente ao mesmo tempo dano, atributo, CA, recurso máximo, quantidade recuperada e frequência. Valores sem escalonamento ficam iguais. Gatilhos, frequência e limites de uso não melhoram automaticamente; para alterá-los, a ficha precisa dizer como. O nível N6 é o limite para equipamentos também.

Sugestão de ficha:

```text
Raridade: Incomum ([R]=1) | Nível: N1
Passivo: Uma vez por combate, ao acertar um ataque físico básico, recupere 1 PVig.
Foco de Aprimoramento: PVig recuperado.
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

Use estas referências para recuperar recursos:

| Consumível | Efeito | Uso |
|---|---|---|
| Poção de Cura | Role dois dados de quatro lados e some 2; recupere essa quantidade de PV. | Uma Ação. |
| Tônico de Vigor | Recupera 3 PVig. | Uma Ação. |
| Elixir de Mana | Recupera 2 PM. | Uma Ação. |

Uma recuperação não pode ultrapassar o máximo do personagem. Um personagem pode usar mais de um consumível no mesmo turno se tiver ações disponíveis para cada uso; cada consumível exige sua própria ação, exceto quando um efeito permitir usá-lo como Ação Bônus. A Bolsa de Poções do Alquimista Tático permite esse uso rápido, mas não cria ações adicionais. Consumíveis são gastos ao usar e podem ser carregados em quantidade limitada pelo inventário, bolsa ou regras da campanha.

O Mestre define o preço e a disponibilidade dos consumíveis na campanha. Poções não recarregam usos de equipamentos; cada fonte segue seu próprio limite.

“Místico” pode ser usado como descrição narrativa de um item, mas não é uma categoria adicional de raridade nesta tabela. Os efeitos e a disponibilidade dos consumíveis dependem da campanha; alinhe-os com o Mestre.
