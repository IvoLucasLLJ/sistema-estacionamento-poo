# MOVE 2.0 · Documentação definitiva para avaliação acadêmica

**Checkpoint funcional** · [fcbc6f817ae78c8c298d620b75374e13080bd3fe](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/tree/fcbc6f817ae78c8c298d620b75374e13080bd3fe) · branch trabalho-final

A pergunta que orienta esta edição é quem decide se um veículo pode usar uma vaga e quem decide quanto ele deve pagar. O relatório acompanha essas decisões pelo domínio. O atlas permite seguir as chamadas e as associações. O manual dá acesso aos dois cenários para observar os resultados nos portais e no terminal.

## Documentos principais

| Material | Acesso | Finalidade |
|---|---|---|
| Relatório técnico definitivo | [PDF](relatorio-definitivo/MOVE_2_Relatorio_Definitivo.pdf) · [Word](relatorio-definitivo/MOVE_2_Relatorio_Definitivo.docx) · [Markdown](relatorio-definitivo/MOVE_2_Relatorio_Definitivo.md) | 25 páginas sobre os contratos de POO, elegibilidade, cobrança e preservação histórica. |
| Atlas UML | [PDF](atlas/Atlas_MOVE_2.pdf) · [Índice navegável](atlas/index.html) · [Fontes PlantUML](atlas/fontes/) · [SVGs](atlas/svg/) | 28 pranchas. O índice abre o vetor individual e sua fonte editável. |
| Manual definitivo | [PDF](manual-definitivo/MOVE_2_Manual_Definitivo.pdf) · [Word](manual-definitivo/MOVE_2_Manual_Definitivo.docx) · [Markdown](manual-definitivo/MOVE_2_Manual_Definitivo.md) · [Ficha de aceite físico](manual-definitivo/Checklist_de_aceite_fisico.docx) | 33 páginas. Instalação, portais, terminal, depuração e avaliação nos dois cenários. |
| Contribuições adicionais | [PDF](MOVE_2_0_Contribuicoes_Adicionais.pdf) | Três páginas sobre as ampliações do exercício e as evidências de avaliação. |
| Evidências do MOVE 2.0 | [Galeria](evidencias/index.html) · [Trechos de código](evidencias/Trechos.md) · [Índice](evidencias/indice.csv) | Dezesseis capturas e acesso à prancha 18 do Atlas definitivo. |

## Rastreabilidade e auditoria

| Documento | O que permite conferir |
|---|---|
| [Auditoria das afirmações históricas](rastreabilidade/auditoria.md) | Orientações que mudaram, resultados datados, contratos preservados e interpretações que introduziriam erros. |
| [Matriz de requisitos](rastreabilidade/requisitos.csv) | 43 entradas com origem, método de implementação e evidência. Os dois desafios opcionais constam como implementados. |
| [Matriz de testes](rastreabilidade/testes.csv) | 213 métodos, um por linha, com arquivo, classe, permalink e resultado registrado. |
| [Matriz dos dez jobs](rastreabilidade/matriz-ci.csv) | Quantidade e duração por configuração, pip check, ensaio de pacote e acesso ao respectivo job do GitHub Actions. |
| [Caderno de conceitos de POO](rastreabilidade/conceitos-poo.md) | Classes, operações, relações e perguntas verificáveis em Python e JavaScript. |
| [Inventário das fontes](rastreabilidade/fontes.csv) | Arquivos de entrada, origem, marco de aplicação e SHA-256. |
| [Cronologia dos checkpoints](rastreabilidade/cronologia.md) | Histórico dos marcos que separam a configuração original, o autosserviço e a ampliação para 200 vagas. |
| [Revisão das 28 pranchas](rastreabilidade/revisao-das-pranchas.csv) · [Leitura dos 23 slides históricos](rastreabilidade/leitura-dos-23-slides.csv) | Decisão individual de preservação, atualização ou complemento. |

## Como interpretar os números

A demonstração padrão recém-criada tem **197 livres, nenhuma reservada e três ocupadas**. A inteligente recém-criada tem **194 livres, três reservadas e três ocupadas**. A estadia 22 de Lia Vale pertence à fixture histórica identificada no relatório. Sua cobrança de **613 centavos** demonstra dois despachos polimórficos e o arredondamento final. O ID não é garantido para uma nova demonstração.

O [run de integração contínua](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178) executou os mesmos 213 métodos nas dez configurações. A edição utilizou os logs desse checkpoint. O ensaio local de criação e reabertura do módulo inteligente, as execuções de objetos Python e as capturas do navegador identificadas no índice foram feitos durante a revisão documental. A cobertura e a mutação da campanha 10A.5 conservam sua referência histórica.

## Leitura das pranchas

A [prancha 03](atlas/index.html#p03) mostra as referências de ContextoAcesso à identidade principal e à identidade pessoal autorizada. A [prancha 18](atlas/index.html#p18) apresenta as 116 instâncias diretas de Vaga, as 60 vagas elétricas e as quatro especializações que atendem às 24 vagas protegidas. A [prancha 19](atlas/index.html#p19) distingue os estados operacionais livre, reservado e ocupado. A página 1 do PDF contém o índice e a página 2 abre a prancha 01.

As figuras incorporadas ao relatório conservam a edição aprovada. Para projetar a hierarquia atualizada, abra o [vetor da prancha 18](atlas/svg/18-especializacoes.svg). A galeria usa esse mesmo arquivo.

## Edições de origem

| Material anterior | Referência funcional ou marco |
|---|---|
| [Relatório original, atlas de 17 pranchas, matriz e caderno](../10B1/LEIA-ME.md) | fa323dca437853cdd6cd64c1f1c682298dd88ecb. Consolidação documental em f7ad22a78d00ad80e113557e8f17cc733218f541. |
| [Apresentação acadêmica de 23 slides](../apresentacao/MOVE_POO_23_Slides_Final.pptx) | fa323dc. O material suplementar foi produzido à parte. |
| Manual de execução de nove páginas consultado na pasta Downloads | 3fd8f589d02e5e16bb26c6a70226e16e647cbfe1. O inventário identifica a cópia consultada pelo hash do PDF. |
| [Evolução do portal Cliente](../evolucao-portal-cliente/relatorio.md) | Marco de autosserviço, com 202 testes na etapa intermediária. |
| [Adendo funcional das 200 vagas](../../docs/move-2/ADENDO.md) | Implementação em 5522349ba47c202a6b31f4cbcbfab46cb46a1b1a; consolidação da documentação em 994efae11b277dfd31367aebe2f9dd6105e99efb. |
