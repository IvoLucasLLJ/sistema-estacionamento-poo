# MOVE 2.0

Sistema Inteligente de Estacionamento

Relatório técnico de programação orientada a objetos

Da elegibilidade à cobrança

Ivo Lucas de Lima Júnior

Análise e Desenvolvimento de Sistemas · Programação Orientada a Objetos · 2026/2

# Folha de rosto

Ivo Lucas de Lima Júnior

**Sistema Inteligente de Estacionamento MOVE 2.0**

Relatório técnico apresentado como parte do trabalho final da disciplina de Programação Orientada a Objetos do curso de Análise e Desenvolvimento de Sistemas, semestre 2026/2.

O trabalho examina como representar um estacionamento em objetos que decidem a utilização de uma vaga, o preço de uma estadia e os efeitos de sua conclusão. A avaliação relaciona o problema proposto, as decisões de projeto, o código Python e JavaScript e os resultados observados no terminal e nos dois portais web.

**Versão examinada** · branch trabalho-final

fcbc6f817ae78c8c298d620b75374e13080bd3fe

[Árvore do código avaliado](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/tree/fcbc6f817ae78c8c298d620b75374e13080bd3fe) · [Execução multiplataforma correspondente](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178)

# Resumo

Este trabalho investiga como distribuir entre objetos as decisões de um estacionamento que admite reservas, condições de acessibilidade, veículos recarregáveis e benefícios comerciais. A distribuição padrão do MOVE 2.0 contém 200 vagas. O estacionamento coordena invariantes que abrangem toda a frota, enquanto cada vaga controla sua ocupação e verifica se o contexto permite seu uso. A entrada identificada associa veículo, cliente e vaga em uma estadia. No momento da cobrança, o veículo calcula a tarifa-base e o cliente associado à entrada determina o valor devido. Uma mudança comercial posterior permite observar a diferença entre a identidade cadastral, preservada pelo UUID, e a instância de cliente conservada pela estadia. O estudo confronta enunciado, código-fonte, registros de teste e capturas de execução. A fixture histórica da estadia 22 demonstra o arredondamento único para 613 centavos. A seleção de uma vaga protegida evidencia outro despacho polimórfico, independente do preço. O serviço e o repositório sustentam consultas e gravações em JSON. Na apresentação, objetos Python organizam os dados e objetos JavaScript controlam tema e submissão. A suíte de 213 métodos passou nas dez configurações da integração contínua do checkpoint. A avaliação abrange uma aplicação acadêmica local, com equipamentos, conferências e pagamentos simulados.

**Palavras-chave** · programação orientada a objetos, polimorfismo, composição, máquinas de estados, persistência JSON, aplicações web.

# Sumário

- [1 Introdução, objetivos e metodologia](#cap01) · 5
- [2 Requisitos e evolução do escopo](#cap02) · 5
- [3 Fundamentos de Programação Orientada a Objetos](#cap03) · 6
- [4 Arquitetura e responsabilidades](#cap04) · 7
- [5 Hierarquia de veículos](#cap05) · 8
- [6 Hierarquia de clientes](#cap06) · 9
- [7 Hierarquia e composição das vagas](#cap07) · 9
- [8 Elegibilidade e regras de utilização](#cap08) · 10
- [9 Reservas e transições de estado](#cap09) · 11
- [10 Carregadores e destinação VIP](#cap10) · 12
- [11 Cooperação polimórfica](#cap11) · 13
- [12 Precisão financeira e estadia 22](#cap12) · 14
- [13 Identidade e preservação histórica](#cap13) · 15
- [14 Persistência e integridade](#cap14) · 16
- [15 Interface terminal](#cap15) · 17
- [16 POO na aplicação web](#cap16) · 18
- [17 Autenticação e segurança](#cap17) · 19
- [18 Experiência de uso e responsividade](#cap18) · 20
- [19 Qualidade e testes automatizados](#cap19) · 21
- [20 Portabilidade e distribuição](#cap20) · 22
- [21 Evolução do desenvolvimento](#cap21) · 23
- [22 Autoria e assistência por IA](#cap22) · 23
- [23 Limitações e considerações finais](#cap23) · 24
- [Referências](#referencias) · 25

<a id="cap01"></a>

# 1 Introdução, objetivos e metodologia

Um carro elétrico chega com uma passageira para a qual a Gestão conferiu uma autorização fictícia. Há uma vaga protegida livre, uma vaga com carregador indisponível e uma reserva VIP feita para outro veículo da mesma cliente. A pergunta “onde este carro pode estacionar?” exige consultar informações diferentes da pergunta “quanto custará a utilização?”. Confundir as duas decisões permitiria, por exemplo, que uma compra de categoria funcionasse como credencial de acessibilidade.

O objetivo geral é demonstrar como classes, objetos e contratos mantêm coerentes essas decisões do terminal ao navegador. Três objetivos específicos orientam a investigação. O primeiro é localizar a informação necessária para cada regra. O segundo é observar quem pode mudar o estado da vaga ou da estadia. O terceiro é verificar o que permanece verdadeiro após encerrar o processo, reconstruir os objetos e consultar novamente a mesma utilização.

O método é o estudo do sistema em um checkpoint identificado. A análise parte dos quatro anexos do exercício, segue as chamadas entre classes e compara suas consequências com testes e registros de utilização. Uma assinatura demonstra a existência de um contrato. Uma execução pode demonstrar a seleção de determinada implementação. Um teste de reabertura acrescenta evidência de que aquela decisão sobrevive à persistência. Esses níveis respondem a perguntas distintas.

Dois exemplos acompanham o texto. A reserva da vaga 177, no cenário inteligente, explica elegibilidade, estados e titularidade. A estadia 22, em uma fixture financeira anterior, explica preço e arredondamento. Os exemplos têm origens diferentes. A numeração de eventos de uma demonstração depende das operações que a prepararam. [Enunciado e anexos](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/tree/fcbc6f817ae78c8c298d620b75374e13080bd3fe/_Enunciado) · [preparar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/cenario_inteligente.py#L14) · [preparar_p0](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/cenario_gestao.py#L10).

<a id="cap02"></a>

# 2 Requisitos e evolução do escopo

O exercício pede cadastro de veículos, controle de vagas, preço conforme o tipo de veículo e histórico de entradas e saídas. Enumera seis classes pelo nome. Exige herança, polimorfismo em calcular_tarifa, encapsulamento, composição de vagas, exceção na tentativa de ocupação duplicada e persistência JSON. Também pede interação textual. Os anexos detalham os preços horários, a retirada por placa e a consulta de relatório. O esquema preliminar ilustra operações sem indicar todos os argumentos. No código, calcular_tarifa recebe a duração para produzir o preço.

A hierarquia dos clientes e as ampliações de autosserviço são atribuídas à orientação posterior relatada pelo acadêmico. Após o cadastro público, o portal permite registrar mais de um veículo próprio. O titular consulta e cancela reservas e pode confirmar uma mudança comercial simulada. A origem dessa orientação é importante para a avaliação. O texto escrito do exercício original não especifica o Master Demo, o número de carregadores ou os preços dos upgrades.

| Origem | Resultado avaliável |
|---|---|
| Enunciado e anexos | Classes do núcleo, tarifas por veículo, estacionamento, retirada, histórico JSON, terminal e relatório. |
| Desafios opcionais | Ambos implementados. Vagas especiais incluem vagas protegidas, elétricas e destinação VIP sob demanda. Há relatórios de ocupação e faturamento. |
| Ampliação docente relatada | Clientes Comum, VIP e Mensalista, cadastro e vínculo, múltiplos veículos, reservas e mudança de categoria simulada. |
| Extensões do projeto | Portais com autorização, configuração de 200 posições, gestão simulada de equipamentos, conferência fictícia e distribuição multiplataforma. |

Na edição histórica de 25 páginas todas as dez vagas eram comuns. A avaliação daquele checkpoint registrava um dos desafios opcionais como pendente. O atendimento atual pode ser demonstrado com uma escolha concreta no mapa, a consulta do motivo de restrição e a recusa da mesma operação no domínio. [_Enunciado/regrasDeNegocio.txt](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/_Enunciado/regrasDeNegocio.txt) · [_Enunciado/casosDeUso.txt](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/_Enunciado/casosDeUso.txt) · [Evolução do portal Cliente](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/entrega-academica/evolucao-portal-cliente/relatorio.md) · [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md).

<a id="cap03"></a>

# 3 Fundamentos de Programação Orientada a Objetos

### Da classe à operação

Uma **classe** define uma estrutura e os comportamentos de suas instâncias. **Objeto** é uma instância concreta, com identidade e estado em determinado momento. A fábrica percorre a distribuição e executa a chamada abaixo. Ao passar pela faixa PcD, a variável classe referencia VagaPCD. A primeira chamada dessa faixa constrói a posição 177 e a seguinte, a 178. Os dois objetos respondem ao mesmo método, mas a reserva feita em um deles deixa o outro livre. Esse processo exemplifica **instanciação** e a função do inicializador da classe.

**Código 1.** [model/vaga.py, linhas 176–181](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L176-L181)

```python
def construir_vagas(distribuicao):
    vagas = []
    for quantidade, classe in distribuicao:
        for _ in range(quantidade):
            vagas.append(classe(len(vagas) + 1))
    return vagas
```

Um **atributo** guarda um valor ou uma referência. Em Vaga, _numero identifica a posição e _veiculo mantém a referência que indica presença física. Um **método** associa comportamento ao objeto. ocupar examina as condições e, se forem válidas, altera a posição. A propriedade ocupada deriva de _veiculo. Não são necessários dois campos mutáveis que poderiam divergir sobre a presença de um automóvel.

A **abstração** explicita a pergunta que interessa ao consumidor. A estadia precisa obter a base tarifária do veículo e pode fazê-lo por calcular_tarifa(horas). O **encapsulamento** concentra a leitura e as mudanças válidas. Em Python, o sublinhado sinaliza uso interno por convenção. A proteção efetiva vem de propriedades de leitura, operações validadas e coordenação pelo agregado. Uma **exceção** encerra uma tentativa incompatível antes de substituir o ocupante. [Vaga.ocupar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L88) · [Veiculo.calcular_tarifa](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/veiculo.py#L39).

### O significado das relações

| Relação ou elemento | Critério de leitura | Exemplo no MOVE |
|---|---|---|
| Atributo | Valor ou referência guardado no estado. | A motorização é um valor textual validado, guardado em _motorizacao. |
| Associação | Um objeto mantém ligação com outro para cumprir seu papel. | Estadia referencia cliente, veículo e vaga. Esses cadastros e posições continuam existindo após a saída. |
| Composição UML | Relação todo–parte com responsabilidade sobre a criação e o ciclo da parte no modelo. | Estacionamento cria suas vagas. Cada VagaEletrica constrói seu próprio Carregador. |
| Agregação compartilhada UML | Relação todo–parte mais fraca, com partes independentes e sem propriedade exclusiva pelo todo. | Agrupar veículos para uma consulta não basta para justificar o losango vazio. A frota consultada resulta de vínculos cadastrais. |
| Dependência | Um elemento usa outro durante uma operação. | VagaProtegida recebe ContextoUso em restricao, consulta a autorização e devolve o resultado. |

Uma referência guardada por um atributo pode implementar uma associação. Descrever o campo responde como o programa armazena a ligação. Escolher a relação UML exige perguntar quem cria o objeto, por quanto tempo ele existe e quem mais o utiliza. ConsultasPessoais recebe o serviço já existente por parâmetro e guarda o identificador do titular. A construção desse objeto de consulta é independente do ciclo de vida de EstacionamentoService. [`ConsultasPessoais.__init__`](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/consultas_pessoais.py#L6) · [`VagaEletrica.__init__`](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L121).

**Herança** permite a uma subclasse reutilizar ou especializar o contrato de outra. **Sobrescrita** ocorre quando ela fornece sua própria implementação de um método herdado. **Polimorfismo** é observável quando o mesmo ponto de chamada alcança implementações diferentes conforme o objeto recebido. Um teste que apenas inspeciona o nome de uma classe demonstraria sua identidade de tipo. Comparar os resultados das nove combinações e o estado reconstruído demonstra o comportamento dos objetos cooperando.

<a id="cap04"></a>

# 4 Arquitetura e responsabilidades

A arquitetura mantém o núcleo em Python, uma interface de texto e dois portais na mesma aplicação Flask. No percurso MVC, as classes de modelo aplicam as regras de estacionamento. O Controller expõe operações do exercício e coordena a relação com o repositório. A View textual lê entradas e apresenta resultados. Na web, uma rota adapta a requisição HTTP às operações do serviço e entrega dados ao template. O Jinja renderiza o HTML que o navegador recebe.

O serviço delimita a unidade de trabalho. Sob o bloqueio associado ao caminho do histórico, abre um Controller atualizado, executa a operação solicitada e, quando há escrita, chama a persistência. O Repository lê e publica o histórico e guarda a versão observada. O agregado Estacionamento reconstrói relações e executa as decisões de domínio. Essa separação permite que as interfaces exibam o resultado do domínio sem reproduzir a fórmula em uma rota.

Uma consulta de saída exemplifica as fronteiras. A rota identifica a estadia original. O serviço chega ao Controller e ao agregado. A estadia calcula o resultado, a camada de serviço o transforma em dados de consulta e a apresentação formata os valores em reais. Só uma operação posterior de confirmação grava o pagamento. Um erro de leitura segue para o tratamento de indisponibilidade. Retornar uma lista vazia nessa situação faria o operador interpretar uma falha como estacionamento sem veículos.

O termo **agregado de domínio** designa aqui o objeto que coordena um conjunto de invariantes. É nesse sentido que Estacionamento é chamado de agregado. A classificação UML de cada relação interna depende das responsabilidades descritas no capítulo anterior. [EstacionamentoService._executar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/service/estacionamento_service.py#L50) · [EstacionamentoRepository.carregar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/repository/estacionamento_repository.py#L20) · [Controller.consultar_cobranca](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/controller/controller.py#L40) · [saida](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/gestao.py#L281).

<a id="cap05"></a>

# 5 Hierarquia de veículos

Veiculo é uma classe base abstrata. Seu construtor normaliza a placa, valida o modelo e verifica se a motorização consta no catálogo aceito. A propriedade placa expõe a forma usada como chave cadastral. Letras em caixa diferente, espaços e hífens não criam por si sós veículos diferentes. A regra efetiva aceita um identificador alfanumérico após a normalização, o que também permite placas fictícias curtas como AV1.

Carro, Moto e Caminhao herdam esse preparo e implementam calcular_tarifa. As respectivas constantes TARIFA_POR_HORA valem 10, 5 e 20 reais. O trecho abaixo mostra toda a contribuição necessária de Carro. A classe abstrata permite que o restante do sistema trabalhe com qualquer uma das três especializações. O catálogo de tarifas consulta as mesmas definições.

**Código 2.** [model/carro.py, linhas 4–8](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/carro.py#L4-L8)

```python
class Carro(Veiculo):
    TARIFA_POR_HORA = 10

    def calcular_tarifa(self, horas):
        return self.TARIFA_POR_HORA * horas
```

A motorização é um **atributo do veículo**, representado por texto. Os valores aceitos descrevem motorização convencional, elétrica recarregável, híbrida plug-in ou desconhecida. O último valor preserva a ausência de informação no cadastro antigo. Um Carro elétrico e um Carro convencional continuam pertencendo à mesma classe tarifária. A diferença produz efeito quando uma VagaEletrica avalia o uso. Criar uma subclasse para cada combinação de tarifa e motor aumentaria o número de tipos sem acrescentar decisão tarifária. [`Veiculo.__init__`](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/veiculo.py#L8) · [MOTORES](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L9) · [EstacionamentoService.consultar_tarifas](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/service/estacionamento_service.py#L147).

<a id="cap06"></a>

# 6 Hierarquia de clientes

Cliente define nome, identificador e o contrato abstrato calcular_cobranca(tarifa_base). Um cliente novo recebe um UUID. A reconstrução recebe explicitamente o UUID registrado, permitindo reconstituir a mesma identidade lógica em outro processo. Duas pessoas fictícias chamadas Lia Vale podem coexistir. A consulta por nome serve para localizar candidatos e a operação posterior usa o identificador correto.

As subclasses reutilizam a validação da base e especializam o valor devolvido. ClienteComum devolve a base, ClienteVIP devolve a metade, e ClienteMensalista devolve zero por utilização. Em todos os casos, a entrada precisa ser admissível. Isentar um mensalista não torna válida uma base negativa ou não finita. Um teste do contrato precisa verificar tanto o resultado de uma base válida quanto a recusa dos dados incompatíveis.

**Código 3.** [model/cliente_vip.py, linhas 4–9](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/cliente_vip.py#L4-L9)

```python
class ClienteVIP(Cliente):
    CATEGORIA = "vip"

    def calcular_cobranca(self, tarifa_base):
        self._validar_tarifa_base(tarifa_base)
        return tarifa_base / 2
```

A associação de um veículo ao titular é registrada por placa e UUID. A pessoa pode ter várias placas, cada uma com seu estado operacional e sua reserva. O servidor parte do titular autenticado quando cadastra um veículo pessoal e preserva o vínculo de uma placa já cadastrada. O papel de acesso, Gestão ou Cliente, pertence à identidade da conta. Uma pessoa com categoria VIP pode receber um desconto sem ter permissão de conferir autorizações ou concluir saídas. [Cliente](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/cliente.py#L10) · [Estacionamento.vincular_veiculo](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L82) · [Identidade](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L32).

<a id="cap07"></a>

# 7 Hierarquia e composição das vagas

Vaga continua concreta. A fábrica a instancia diretamente para posições comuns. VagaEletrica especializa o uso com recarga. VagaProtegida reúne a conferência compartilhada e suas quatro subclasses configuram os grupos aceitos. Essa terceira hierarquia resolve uma pergunta anterior àquela que as classes Veiculo e Cliente respondem na cobrança.

| Faixa | Classe usada na construção | Quantidade |
|---|---|---:|
| 001–116 | Vaga | 116 |
| 117–176 | VagaEletrica | 60 |
| 177–180 | VagaPCD | 4 |
| 181–190 | VagaIdoso | 10 |
| 191–194 | VagaAdicional | 4 |
| 195–200 | VagaFamilia | 6 |

O Estacionamento cria a coleção segundo a distribuição recebida. No produto, a distribuição padrão contém 200 posições e a interface as organiza em dez setores de vinte. A apresentação com três dígitos conserva o inteiro do domínio. O evento antigo que registra vaga 2 continua apontando para a posição apresentada como 002. A distribuição histórica explícita constrói dez objetos Vaga e permite reproduzir as evidências financeiras anteriores.

![Hierarquia de especializações e associação opcional da reserva](figuras/18-especializacoes.svg)

*Figura 1. A ponta triangular indica herança. Vaga também tem instâncias diretas. Cada posição pode referenciar até uma ReservaVaga. Atlas MOVE 2.0, prancha 18, código fcbc6f8.* [Vaga](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L16).

Há duas garantias de exclusão diferentes. **Cada vaga admite no máximo um veículo por vez.** Vaga.ocupar recusa a tentativa quando a posição já guarda um ocupante. **Um veículo não pode ocupar duas vagas simultaneamente no mesmo estacionamento.** Estacionamento._estacionar procura a placa em todas as posições ocupadas antes de realizar a nova entrada. A vaga isolada conhece seu próprio ocupante. O agregado tem a informação necessária para impedir a duplicidade entre duas posições distintas.

**Código 4.** [model/estacionamento.py, linhas 244–246](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L244-L246)

```python
vaga = self._buscar_vaga(num_vaga)
if any(v.ocupada and v.veiculo.placa == veiculo.placa for v in self.vagas):
    raise ValueError(f"O veículo {veiculo.placa} já está estacionado.")
```

O invariante geral é **livres + reservadas + ocupadas = quantidade de vagas construídas**. O resultado é **200 na distribuição padrão** e **10 na configuração histórica**. Também se deve conservar a unicidade dos números e a distribuição das classes. A destinação VIP de uma vaga comum pode variar sem que uma vaga nova seja criada. [DISTRIBUICAO](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L170) · [VagasInteligentesTests.test_distribuicao_numeracao_limites_e_lotacao_integral](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_vagas_inteligentes.py#L56).

<a id="cap08"></a>

# 8 Elegibilidade e regras de utilização

Estar vazia, estar disponível e ser adequada para alguém são respostas a perguntas diferentes. A primeira se refere à presença física de um veículo segundo o estado registrado no sistema. A segunda considera a ocupação e a reserva. A terceira depende de quem solicita, da placa, do tipo da vaga, da data e, no caso elétrico, da disponibilidade do equipamento. O MOVE não mede presença por sensores. Ele representa as entradas e saídas que foram registradas.

Uma vaga reservada está fisicamente desocupada enquanto aguarda o veículo. Ela já saiu do conjunto de livres para novas reservas. Uma vaga elétrica livre com carregador em falha continua fisicamente vazia e no conjunto das livres por estado, mas não pode prometer recarga. Uma vaga protegida livre pode servir a um titular e ser recusada a outro. Essa distinção explica por que a contagem geral do painel pode exceder a quantidade de opções apresentadas depois de selecionar uma placa.

### Conferência por pessoa e contexto

Na Gestão, a conferência fictícia produz AutorizacaoUso. O registro reúne identificador da autorização, UUID do titular, placa, grupo, condição de condutor ou passageiro, meio de conferência, validade e beneficiário fictício. BeneficiarioFicticio combina o titular e um número interno. Pessoas diferentes podem viajar em veículos do mesmo titular. O vínculo com o carro neste registro é contextual. Ele não declara uma característica permanente da placa.

Ao reservar, o agregado constrói ContextoUso com o veículo, o dia, o titular, sua categoria vigente, as autorizações candidatas e a opção VIP. Vaga.validar_uso chama restricao nesse objeto de vaga. VagaProtegida consulta se há autorização da pessoa no contexto, com titular, placa, grupo e data admissíveis. Para PcD e idoso a conferência aceita os meios físico ou digital. Os demais grupos usam a conferência administrativa acadêmica. A criança de colo deve constar como passageira. O portal pessoal não concede nem revoga essas autorizações.

**Código 5.** [model/vaga.py, linhas 65–68](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L65-L68)

```python
def validar_uso(self, contexto):
    motivo = self.restricao(contexto)
    if motivo:
        raise ValueError(motivo)
```

VagaAdicional aceita os grupos PcD e pessoa obesa. VagaFamilia admite gestante ou criança de colo. Um ClienteComum pode satisfazer a condição protegida e um ClienteVIP pode falhar na mesma consulta. No exemplo da vaga 177, EV200 transporta beneficiário com conferência PcD. A gestão revalida a autorização da reserva e exige presença na entrada. Alterar a placa no formulário aciona outra consulta de opções. A confirmação no servidor verifica novamente as condições, inclusive a revisão apresentada pelo operador. [AutorizacaoUso](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L29) · [ContextoUso.autorizacao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L59) · [Estacionamento.conferir_autorizacao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L111) · [EstacionamentoService.iniciar_estadia](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/service/estacionamento_service.py#L193).

O adendo do projeto reúne a fundamentação federal, estadual e municipal considerada em Porto Alegre. A configuração diferencia as posições protegidas, a ampliação de acessibilidade e a regra comercial de uso VIP. A escolha de equipar 30% das vagas com carregadores é do projeto. O processo apresentado é fictício e dispensa dados médicos e integração governamental. [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md).

<a id="cap09"></a>

# 9 Reservas e transições de estado

Uma reserva relaciona titular, placa e número de vaga. O objeto imutável ReservaVaga mantém também o identificador próprio, a destinação VIP e, quando pertinente, a referência à autorização utilizada. A operação valida o vínculo, verifica se o veículo já está estacionado ou reservado e pede à vaga que aceite a reserva. O agregado registra o evento. Um segundo veículo da mesma pessoa precisa de sua própria reserva.

Na confirmação de entrada, a Gestão indica titular, veículo e posição. Se já havia reserva, o uso deve corresponder àquela placa e ao titular da estadia. Uma reserva para outra posição também impede a entrada conflitante. O serviço pode confrontar os dados atuais com a expectativa de classificação, destinação, reserva e conferência que o operador revisou. Assim uma opção vista no navegador não garante que a posição estará disponível quando o formulário chegar ao servidor.

![Transições de estado da vaga](figuras/19-estado-vaga.svg)

*Figura 2. O cancelamento devolve a vaga reservada ao estado livre. Na estadia identificada, o pagamento confirmado conserva o estado ocupado. Atlas MOVE 2.0, prancha 19, fcbc6f8.* [Vaga.estado](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L54).

Cancelar exige o titular e o identificador da reserva vigente. Um formulário antigo não deve cancelar uma reserva posterior da mesma posição. O sistema admite uma reserva ativa por placa até a entrada ou o cancelamento. A autorização de uso pode vencer ou ser revogada durante a espera. A revalidação impedirá a entrada, e o titular poderá cancelar a reserva. O modelo não impõe um prazo comercial de expiração automática.

Em uma disputa simultânea, duas consultas podem apresentar a mesma vaga livre. O bloqueio de operação e a leitura atualizada fazem a segunda escrita avaliar o estado posterior à primeira. A regressão verifica a disputa e distingue duas placas do mesmo titular. O resultado acadêmico é verificar um invariante em condições concorrentes, além de observar uma opção desaparecer na tela. [Estacionamento._reservar_vaga](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L161) · [Vaga.cancelar_reserva](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L82) · [VagasInteligentesTests.test_disputa_vip_nao_confunde_placas_do_mesmo_titular](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_vagas_inteligentes.py#L157).

<a id="cap10"></a>

# 10 Carregadores e destinação VIP

Cada VagaEletrica cria um objeto Carregador no próprio construtor. O equipamento possui estado disponível ou indisponível e um método que valida uma mudança efetiva desse estado. Uma posição pode estar livre e ter um carregador indisponível. Na reserva ou entrada para recarga, a política requer equipamento disponível e motor elétrico ou híbrido plug-in. O valor desconhecido preserva o registro antigo e não autoriza a promessa de recarga.

A sobrescrita em VagaEletrica consulta primeiro a política da superclasse. Essa ordem impede aplicar destinação VIP a uma posição que tem classificação permanente elétrica, mesmo quando o motor é compatível. Depois verifica o equipamento e a motorização. Abaixo, o retorno de um motivo interrompe a avaliação e permite comunicar a restrição ao operador.

**Código 6.** [model/vaga.py, linhas 129–137](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L129-L137)

```python
def restricao(self, contexto):
    motivo = super().restricao(contexto)
    if motivo:
        return motivo
    if not self.carregador.disponivel:
        return 'Carregador indisponível.'
    if not contexto or contexto.veiculo.motorizacao not in ('eletrica', 'plugin'):
        return 'A recarga exige motorização elétrica ou híbrida plug-in cadastrada.'
    return None
```

No cenário inteligente inicial existem 60 posições equipadas. A 120 está reservada para HB200 e o equipamento da 176 está indisponível. Restam 58 posições livres com equipamento disponível para oferta. Uma falha após uma entrada válida impede uma nova promessa, mas o titular ainda pode pagar e concluir a saída. A simulação não mede energia, potência, conectores ou preço de kWh. [Carregador.definir_disponibilidade](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L72) · [VagaEletrica.restricao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L129) · [VagasInteligentesTests.test_recarga_falha_antes_e_durante_uso_preserva_saida_e_tarifa](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_vagas_inteligentes.py#L119).

A destinação VIP tem outro ciclo de vida. Um titular VIP ou Mensalista solicita o benefício para uma vaga comum livre. Enquanto aguarda, o indicador vem da reserva. Na entrada elegível, a vaga registra o benefício em _vip_em_uso e consome a reserva. Na saída, liberar limpa o indicador. Se houver cancelamento antes da ocupação, desaparece a destinação que vinha da reserva. Em todos os casos a classe do objeto e sua classificação permanente continuam sendo Vaga e comum.

Há uma fronteira temporal importante. Uma redução comercial antes da entrada pode tirar o direito de consumir uma reserva VIP. Uma mudança depois da entrada conserva as condições daquela utilização. Uma vaga comum destinada a VIP continua sendo uma das 116 comuns. Seu uso não reduz a quantidade de vagas protegidas e não aumenta a capacidade do pátio. [Vaga.vip](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L50) · [Vaga.liberar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L106) · [VagasInteligentesTests.test_vip_downgrade_antes_e_depois_da_entrada](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_vagas_inteligentes.py#L138).

<a id="cap11"></a>

# 11 Cooperação polimórfica

Na entrada há um ponto de despacho de elegibilidade. A mesma chamada a restricao executa a implementação apropriada à posição comum, elétrica ou protegida. VagaPCD e VagaIdoso reutilizam o método da classe intermediária e fornecem grupos diferentes como dados da classe. O método pode, portanto, ser herdado por várias classes concretas sem duplicar sua implementação.

Na consulta financeira há dois outros pontos de despacho. Estadia pede ao veículo a base para as horas informadas e passa esse resultado ao cliente associado à entrada. O código não precisa enumerar pares como Moto com ClienteVIP ou Caminhao com ClienteMensalista. A especialização da vaga decidiu a admissão. O preço por utilização provém das duas hierarquias financeiras.

**Código 7.** [model/estadia.py, linhas 60–64](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L60-L64)

```python
base = self.veiculo.calcular_tarifa(horas)
devido = Decimal(self.cliente.calcular_cobranca(base))
desconto = base - devido
arredondado = devido.quantize(Decimal('0.01'), rounding=ROUND_HALF_UP)
centavos = int(arredondado.scaleb(2))
```

**Tabela 1. Valores definitivos para duas horas, em reais**

| Tipo de veículo | Base por hora | Comum | VIP | Mensalista |
|---|---:|---:|---:|---:|
| Carro | 10,00 | 20,00 | 10,00 | 0,00 |
| Moto | 5,00 | 10,00 | 5,00 | 0,00 |
| Caminhão | 20,00 | 40,00 | 20,00 | 0,00 |

A regressão percorre as nove combinações. Para cada par, inicia uma utilização identificada, consulta o resultado e exercita o fluxo de saída e reabertura. Na linha de Moto, por exemplo, duas horas geram uma base de R$ 10,00. A classe VIP devolve R$ 5,00. Na mesma moto e duração, a classe Mensalista devolve zero, permitindo a conclusão isenta. A isenção também pode ocorrer por duração zero ou por arredondamento do devido. O requisito operacional é o valor definitivo igual a zero. [EstadiasTests.test_nove_combinacoes_com_saida_e_recarga](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_estadias.py#L66) · [Estadia.situacao_para_saida](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L76).

<a id="cap12"></a>

# 12 Precisão financeira e estadia 22

A fixture preparar_p0 da campanha encerrada em **fa323dca437853cdd6cd64c1f1c682298dd88ecb** prepara uma sequência específica de eventos. Uma saída legada de moto contribui com 0,005 real. Uma saída identificada de caminhão contribui com R$ 40,00. A entrada de Lia Vale com o carro Atlas de placa AV1 ocupa a vaga 2 e recebe o identificador 22. A moto AM2 permanece em outra estadia da mesma titular. O ensaio de Gestão reproduz esses estados em uma distribuição histórica explícita de dez vagas. [Fixture no checkpoint original](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fa323dca437853cdd6cd64c1f1c682298dd88ecb/tests/cenario_gestao.py#L10) · [GestaoTests.test_ciclo_financeiro_figma_e_reabertura](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_gestao.py#L93).

Entram no cálculo 1,225 hora e R$ 10,00 por hora de carro. A base exata é R$ 12,25. A regra VIP mantém a metade, deixando 6,125 reais de desconto e 6,125 reais devidos antes de arredondar. Estadia usa Decimal, ajusta a precisão ao tamanho da duração e aplica ROUND_HALF_UP ao devido na escala de centavos. O resultado definitivo é **R$ 6,13**, representado por **613 centavos inteiros**. A interface mostra dinheiro com duas casas. Subtrair o desconto já formatado da base já formatada produziria R$ 6,12 e mudaria a regra por efeito da apresentação.

**Tabela 2. Estados registrados na fixture de dez vagas**

| Etapa | Ocupadas | Livres | Pagas em aberto | Receita exata (R$) |
|---|---:|---:|---:|---:|
| P0 · Cotação | 3 | 7 | 0 | 40,005 |
| P1 · Pagamento | 3 | 7 | 1 | 40,005 |
| P2 · Saída | 2 | 8 | 0 | 46,135 |

A cotação reúne identificador da estadia, placa, duração, base, desconto e valor definitivo. A confirmação simulada confronta a expectativa revisada com uma consulta nova. Na P1, AV1 continua presente na posição. A saída posterior exige que a cobrança corresponda ao pagamento daquela utilização. Na P2, a receita passa a incluir os R$ 6,13, e o comprovante pessoal mantém os valores da utilização. Uma nova entrada da mesma placa teria outro identificador. A consulta para recuperação de resultado usa o ID da operação original.

Os três decimais da coluna de receita documentam o valor interno do histórico. Perder a fração de centavo antes da soma alteraria a auditoria dos registros antigos. A projeção monetária se ocupa da legibilidade. O domínio conserva a precisão autorizada pelo evento. [Cobranca](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L16) · [Estacionamento._faturamento](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L361) · [dinheiro](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/view/formatacao.py#L4).

<a id="cap13"></a>

# 13 Identidade e preservação histórica

É possível ter o mesmo UUID e dois objetos Python diferentes que representem o cliente em momentos distintos. No upgrade simulado, o agregado confere a categoria de origem, calcula o diferencial, cria uma instância da classe de destino com o mesmo nome e UUID e troca a referência no cadastro. O veículo continua vinculado à mesma identidade lógica. Uma Estadia aberta conserva o objeto de cliente recebido na entrada e o rótulo histórico registrado em sua inicialização.

**Código 8.** [model/estacionamento.py, linhas 104–109](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L104-L109)

```python
valor = preco_da_mudanca(origem, destino)
# A estadia aberta conserva a instância que recebeu na entrada.
novo = classe_da_categoria(destino)(atual.nome, identificador=atual.identificador)
self._clientes[novo.identificador] = novo
self._historico.append(dict(acao="mudanca_categoria", cliente_id=novo.identificador,
                            origem=origem, categoria=destino, valor_centavos=valor))
```

No exemplo da prancha 26, o cliente inicia a primeira utilização como Comum e depois passa a VIP. Uma hora de carro na primeira estadia vale R$ 10,00. A segunda estadia, aberta depois da mudança, associa a nova instância e custa R$ 5,00 para a mesma duração. O histórico reproduz as operações em ordem, de forma que a substituição do cadastro não altera a referência histórica utilizada para liquidar a primeira estadia.

![Objetos anterior e atual do cliente sob o mesmo UUID](figuras/26-categoria-historica.svg)

*Figura 3. As setas ligam cada Estadia ao cliente que ela recebeu. O cadastro passa a referenciar o objeto VIP. O símbolo u representa o mesmo UUID. Atlas MOVE 2.0, prancha 26, fcbc6f8.* [Estacionamento.mudar_categoria](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L100).

O preço do upgrade corresponde à diferença positiva entre os níveis. De Comum para VIP são R$ 250,00, de VIP para Mensalista outros R$ 250,00 e de Comum diretamente para Mensalista R$ 500,00. A redução é gratuita e não gera reembolso. A mudança produz um recibo próprio. O faturamento das saídas e as compras simuladas são apurados por eventos distintos. No terminal de demonstração, a troca de Lia para Mensalista deixa a cobrança de AV1 em 613 centavos. Esse segundo exemplo verifica o mesmo princípio temporal da prancha. [preco_da_mudanca](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/categorias_cliente.py#L13) · [AutosservicoTests.test_categorias_progressivas_preservam_estadias_e_identidade](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/test_autosservico.py#L85).

![Execução Python da mudança comercial e consulta de AV1](figuras/categoria-em-execucao.png)

*Figura 4. Recorte da execução real. A consulta cadastral devolve mensalista, a estadia anterior devolve 613 e a compra registra 25000 centavos. Cenário inteligente isolado, fcbc6f8. O ID de AV1 nesta execução não é usado para identificar a fixture histórica 22.* [Captura integral](../evidencias/imagens/12-execucao-categoria-historica.png).

<a id="cap14"></a>

# 14 Persistência e integridade

Persistir o estado significa torná-lo recuperável por outro processo. Neste projeto, o JSON guarda eventos identificáveis e ordenados. Ao iniciar, o Controller recebe do EstacionamentoRepository o agregado reconstruído. O repositório guarda os bytes do histórico lido para compará-los antes de salvar. A reconstrução refaz cadastros, vínculos, mudanças de categoria, reservas, entradas, pagamentos e saídas. Os objetos reconstituídos recebem novas identidades de memória. Seus UUIDs, placas, números de vagas, identificadores de eventos e condições históricas recompõem as relações lógicas.

A leitura atualizada e a publicação têm fronteiras complementares. Dentro do processo, uma trava associada ao caminho serializa operações do serviço. Entre processos, um arquivo auxiliar estável impede escritores incompatíveis sobre o mesmo histórico. Ao salvar, a persistência verifica a versão observada e usa um arquivo temporário no diretório de destino antes da substituição. O auxiliar de trava permanece distinto do JSON que recebe a troca. Apagar uma trava para liberar o arquivo comprometeria a exclusividade.

Uma falha reconhecida antes da substituição conserva o estado anterior. Se uma exceção acontece em ponto incerto, o serviço tenta reler sob o bloqueio. Ele pode reconhecer a versão antiga, encontrar o histórico esperado ou identificar divergência ou impossibilidade de leitura. A aplicação trata o resultado incerto mediante consulta ao estado original. Repetir automaticamente um pagamento ou uma saída poderia duplicar a intenção do usuário ou atuar em outra estadia. Um arquivo corrompido precisa gerar indisponibilidade identificável. Zerá-lo faria desaparecer registros sem esclarecer a falha. [salvar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/persistence/historico_json.py#L40) · [EstacionamentoService._persistir](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/service/estacionamento_service.py#L64) · [EstacionamentoRepository.salvar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/repository/estacionamento_repository.py#L27).

### Leitura do legado

O ensaio de migração documentado no adendo abriu um histórico de vinte eventos produzido em 3fd8f58. A troca de distribuição elevou as livres de sete para 197 com as mesmas três ocupações. Os bytes do arquivo, os titulares e os valores foram conservados. Um veículo antigo sem motorização aparece como não informado. Uma saída legada sem titular na entrada não passa para o histórico pessoal de quem tenha hoje a mesma placa.

A comparação temporal também exige interpretação. Uma entrada antiga podia trazer hora civil sem fuso e a saída nova, um instante com deslocamento explícito. A reconstrução passou a conservar as representações e a recusar inversões cronológicas demonstráveis. Quando os formatos são mistos, o código testa a possibilidade da sequência sem atribuir um fuso arbitrário ao registro antigo. A duração cobrada vem do contrato da operação. A saída é validada antes de liberar a vaga. [_saida_legada_anterior](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L22) · [Estacionamento.reconstruir](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L459) · [docs/qualidade-09.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/qualidade-09.md).

<a id="cap15"></a>

# 15 Interface terminal

O terminal é a primeira vista do projeto e conserva o problema de partida do exercício. No menu textual, as opções 1 e 2 aceitam a entrada rápida e a retirada por vaga, a opção 3 emite o relatório e a opção 4 encerra com salvamento. As opções 5 a 7 separam o cadastro de veículo do estacionamento e permitem a retirada por placa. A separação importa para o modelo. Um veículo cadastrado pode permanecer fora do estacionamento. O catálogo da frota e o conjunto de ocupantes têm significados diferentes. [menu](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/view/ui_texto.py#L8) · [Controller](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/controller/controller.py#L9).

Na retirada legada, a placa ou a posição identifica o veículo estacionado e o tipo do veículo fornece a tarifa. Na estadia identificada, a saída conserva também o cliente e sua regra de cobrança. A opção legada não deve liquidar pela tarifa integral uma utilização aberta com benefício comercial.

A ampliação acrescentou as opções 8 a 20. O operador consulta o setor, cadastra um cliente, informa a motorização, vincula o veículo, confere ou revoga uma autorização fictícia e reserva ou cancela. A entrada identificada pede o contexto que permite ao domínio conferir o uso da posição. A opção 17 altera a condição simulada do carregador. A opção 18 separa a consulta da cobrança, a confirmação do pagamento e a conclusão da saída. A opção 20 trata da mudança comercial. As perguntas pertencem à vista. A autorização para ocupar, o valor da tarifa e o momento de liberar a vaga pertencem aos objetos que aplicam as regras. [operacao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/view/operacoes_vagas.py#L7).

Um teste didático consiste em tentar usar o caminho rápido para estacionar em vaga protegida. A operação legada não dispõe das informações para demonstrar o direito de uso. O domínio recusa essa ocupação e conserva o estado. O caminho identificado permite registrar a intenção completa. Na abertura, o processo do terminal disputa a mesma exclusividade do servidor quando os dois apontam para o mesmo histórico. Isso permite manter a experiência original de salvar na saída e a persistência imediata das operações de serviço sem dois escritores independentes. [main.py](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/main.py) · [EscritorLocal](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/persistence/exclusividade.py#L63) · [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md).

<a id="cap16"></a>

# 16 POO na aplicação web

### Do serviço ao HTML

A fábrica Flask reúne os objetos da aplicação e registra grupos de rotas. Na Gestão, a consulta de ocupação devolve contagens. O método de classe da_consulta constrói um OcupacaoViewModel a partir desse resultado. Suas propriedades apresentam o percentual físico, o indisponível e a quantidade reservada. A representação é uma dataclass congelada. Atualizar a página significa consultar novamente a fonte e construir outra projeção. Uma alteração do percentual exibido não constitui uma operação válida para mudar um ocupante. [create_app](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/__init__.py#L22) · [OcupacaoViewModel.da_consulta](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py#L30).

PaginaVagas também prepara dados para uma vista. O método filtrar recebe vagas e critérios, seleciona as correspondentes, corrige o número da página para o intervalo existente e devolve as linhas daquela página junto do total de resultados e dos setores. A rota pode aceitar “001” como busca pela posição 1. A representação com três dígitos não modifica a identidade dos eventos financeiros ou da vaga. [PaginaVagas.filtrar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py#L59).

No portal Cliente, ConsultasPessoais recebe no construtor um serviço já existente e o identificador do titular validado no servidor. veiculos delega a consulta com esse identificador. ativas seleciona as estadias próprias. historico percorre eventos identificados e reúne as etapas de cada estadia pelo ID original. A referência armazenada em _servico expressa colaboração por associação. O objeto de consulta não cria nem controla a vida do serviço e _titular guarda um valor identificador. Esses dois atributos não fundamentam uma composição UML. [ConsultasPessoais](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/consultas_pessoais.py#L5) · [ConsultasPessoais.historico](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/consultas_pessoais.py#L16).

### Objetos no navegador

O arquivo controles.js instancia ControleTema e conecta o objeto ao documento. O valor persistido representa uma preferência. No modo Sistema, a consulta de mídia do navegador informa a aparência efetiva, que pode mudar enquanto a página está aberta. O método privado de aplicação atualiza o atributo de tema do documento, a seleção e o nome acessível do controle. Dois valores internos têm finalidades diferentes. A preferência pode continuar “sistema” enquanto a aparência aplicada passa de clara para escura. [ControleTema e sua instanciação](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/static/js/controles.js#L3-L76).

Cada formulário conectado recebe uma instância de ControleSubmissao. O campo privado #enviando começa falso. No evento submit, passa a verdadeiro, o formulário recebe aria-busy e o botão é desabilitado. Uma segunda tentativa é interrompida enquanto o estado estiver ativo. Ao reapresentar a página, pageshow reinicializa esse estado. O comportamento evita um clique repetido naquele formulário. O servidor continua responsável por validar sessão, revisão e condição atual da operação.

**Código 9.** [web/static/js/controles.js, linhas 60–66](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/static/js/controles.js#L60-L66)

```javascript
if (this.#enviando) {
  evento.preventDefault();
  return;
}
this.#enviando = true;
formulario.setAttribute('aria-busy', 'true');
botao.disabled = true;
```

![Inspeção dos campos do formulário durante o envio](figuras/submissao-em-execucao.png)

*Figura 5. No painel Watch, o depurador mostra o campo privado verdadeiro, o botão desabilitado e o estado ocupado do formulário durante o evento. Recorte de captura real do checkpoint histórico fa323dc. O trecho correspondente permanece no checkpoint estudado.* [Captura integral preservada](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/f7ad22a78d00ad80e113557e8f17cc733218f541/entrega-academica/codigo-em-execucao-front/capturas/07-front-submissao-durante.png).

Os templates Jinja combinam layouts, inclusões e macros para emitir HTML sem duplicar campos e menus. O HTML dá ao controle um nome e uma relação com o formulário. O JavaScript encapsula o comportamento durante a interação. Os objetos Python representam o domínio e preparam a resposta. Chamar uma macro reutilizável de classe apagaria a distinção entre essas três responsabilidades. [web/templates/components/ui.html](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/templates/components/ui.html) · [web/static/js/controles.js](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/static/js/controles.js).

<a id="cap17"></a>

# 17 Autenticação e segurança

Uma categoria comercial responde quanto o cliente deve pela utilização. Um papel de acesso define a área em que uma identidade autenticada pode agir. Uma compra de VIP preserva o papel Cliente. Do outro lado, uma conta de Gestão não recebe automaticamente um cliente associado. ContaUsuario guarda identidade e verificador da senha. O repositório controla unicidade e persistência e AutenticacaoService confere as credenciais. A criação utiliza scrypt com sal. O formulário e o HTML não recebem o hash. [ContaUsuario.criar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L66) · [AutenticacaoService.provisionar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L189).

O cadastro público materializa a distinção. O serviço instancia ClienteComum com novo UUID e associa uma conta exclusivamente pessoal. Guarda a conta pendente, confirma o cadastro com o identificador original e então ativa a conta. Se uma gravação falhar depois da anterior, a retomada pode concluir o cadastro pendente com as credenciais corretas e o mesmo UUID. O protocolo coordena os dois arquivos, cada qual com sua gravação, sem prometer uma substituição atômica conjunta. Informar um nome de homônimo ou uma placa já conhecida não transfere titularidade. [AutenticacaoService.cadastrar_pessoal](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L202) · [AutenticacaoService._concluir_cadastro](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L217).

O contexto de acesso reúne a identidade principal e, quando autorizado, o vínculo pessoal. Na demonstração isolada, master.demo utiliza o vínculo previsto com cliente.demo e com o UUID fictício de Lia. A escolha de ambiente passa pelo servidor. No contexto pessoal as guardas administrativas recusam operações de Gestão. A decisão de liberar um comprovante pessoal considera o titular da entrada original. Ocultar um botão no navegador, isoladamente, não impediria um acesso direto à rota. [AutenticacaoService.contexto](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L174) · [estadia_do_titular](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/seguranca.py#L133).

Cada operação de alteração exige o token CSRF. Ao entrar, o servidor limpa a sessão anterior e registra a geração ativa com vencimento, de trinta minutos por padrão. Na troca de portal, substitui essa geração, invalida as revisões incompatíveis e conserva a identidade principal. No logout, encerra aquela geração. Outra sessão da mesma pessoa pode permanecer ativa. O registro privado permite verificar o estado após reiniciar o servidor. As revisões de formulário em memória, por sua vez, podem exigir nova preparação. Cookies com HttpOnly, política SameSite e respostas privadas complementam as verificações no servidor. A configuração de HTTPS deve corresponder ao meio efetivamente usado. [selecionar_ambiente](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/seguranca.py#L105) · [SessoesAtivas.substituir](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/sessoes.py#L35) · [configurar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/config.py#L30).

<a id="cap18"></a>

# 18 Experiência de uso e responsividade

O aumento de dez para 200 posições mudou a pergunta que o mapa precisa responder. No celular, percorrer duzentos cartões para localizar um único ponto dificultaria uma reserva. No MOVE Gestão, o mapa aceita número, setor, classificação, estado, equipamento e destinação e pagina os resultados por grupos de até vinte. No Cliente, a consulta parte de um veículo próprio e apresenta opções compatíveis com o contexto conferido. Ao mudar a placa, importa atualizar as opções daquele veículo. Na confirmação, a disponibilidade e a elegibilidade são avaliadas novamente. [PaginaVagas.filtrar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py#L59) · [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md).

![Consulta de vagas no portal Cliente com o veículo EV200](figuras/filtro-vaga-protegida.png)

*Figura 6. O portal Cliente retorna uma posição compatível para EV200 na busca pela vaga 177. O resultado identifica a classificação “Exclusiva PcD” e oferece a reserva. As mensagens acima do cartão resumem restrições encontradas na consulta. Captura real do cenário inteligente, fcbc6f8.* [Índice de evidências](../evidencias/index.html).

Na prototipação, o Figma descreveu 27 modelos de interface para Gestão, Cliente e estados compartilhados. As variantes orientaram a repetição consistente de botões, nomes e mensagens. No produto, é possível observar separadamente o elemento renderizado, o evento que ele emite e o método que aceita ou recusa a operação. Essa distinção evita usar a aparência de um componente como prova de encapsulamento no código. [docs/web-08a.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/web-08a.md) · [docs/web-08b.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/web-08b.md) · [docs/web-08c.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/web-08c.md).

No login, a composição ampla admite apresentação institucional e formulário. A revisão posterior ampliou seu uso em tablets com tela sensível ao toque. A escolha de aparência acompanha o sistema ou conserva a preferência explícita ao navegar entre portais. Na operação financeira, os nomes das ações distinguem consultar cobrança, confirmar pagamento simulado e concluir saída. Essa sequência torna observável a ocupação que persiste após o pagamento, inclusive para uma pessoa que navegue apenas com o teclado.

O ensaio publicado da ampliação percorreu desktop, tablet em duas orientações e smartphone em duas orientações, nos dois temas. No mapa e na reserva, oito verificações com axe não registraram violações nas regras executadas. O conjunto incluiu nomes acessíveis, foco pelo teclado e inspeção de rolagem horizontal. A observação descreve aquelas amostras e viewports emulados. Conforto em hardware físico, leitura com tecnologias assistivas variadas e conformidade integral pedem avaliações adicionais. [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md) · [Revisão do layout de tablet](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/commit/b3b27af81e5c450879321ffa95e0906adaf3b36d).

<a id="cap19"></a>

# 19 Qualidade e testes automatizados

O número de métodos de teste delimita a suíte reproduzível. Ele não mede, sozinho, cobertura de código, variedade de dados ou correção de todos os percursos. Para a POO, é importante variar o tipo concreto por trás da mesma chamada, testar o objeto antes e depois de uma transição e verificar se a reconstrução preserva as relações originais. Um teste de uma resposta HTTP acrescenta a passagem pelas guardas e pela apresentação. Um ensaio de navegador cobre ainda o DOM, os eventos JavaScript e a navegação.

| Marco | Métodos | Alcance da evidência |
|---|---|---|
| Campanha 10A.5 · fa323dc | 193 | Suíte intensiva consolidada. Oito regressões acrescentadas à base de 185. |
| Evolução de acesso · 3fd8f58 | 196 | Três testes adicionais na evolução da escolha e alternância de ambientes. |
| Autosserviço · etapa local | 202 | Seis regressões de veículos próprios, reservas e mudança comercial. Marco intermediário documentado. |
| Vagas inteligentes · fcbc6f8 | 213 | Onze regressões da ampliação. Suíte aprovada em cada uma das dez configurações da matriz. |

Os 213 métodos são os mesmos nas dez combinações de plataforma e Python. Na ampliação, testes exercitam a distribuição, a elegibilidade na reserva e na entrada, os limites do mapa, o carregador indisponível e a reabertura do histórico. A preservação da categoria original e as nove combinações financeiras verificam que introduzir uma terceira hierarquia não altera os contratos das duas anteriores. Os ensaios de instalação e navegador constituem camadas adicionais de evidência. [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md) · [Matriz de integração contínua de fcbc6f8](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178).

### Defeitos que mudaram o projeto

| Defeito observado | Correção e evidência |
|---|---|
| Entrada legada sem fuso e saída com fuso impediam reabrir o histórico. | O domínio passou a tratar a ambiguidade temporal. Uma regressão percorre terminal, arquivo reaberto e consulta web. |
| Uma retirada com cronologia impossível podia liberar a vaga antes da validação. | A validação antecede a alteração da ocupação e o acréscimo do evento. |
| A soma de valores legados equivalentes a 0,10 e 0,20 produzia resíduo binário. | O acumulador preserva a precisão registrada. A regressão verifica 30 centavos e a conservação dos milésimos da fixture histórica. |
| Faltava autoridade no servidor para recusar uma geração de sessão já substituída. | Registro privado, troca sob trava e revogação da geração. Outras sessões permanecem independentes. |
| O nome acessível omitia parte do número visível ou da placa no mapa. | A macro passa a derivar o nome do conteúdo. O ensaio verifica o texto anunciado e as imagens antes e depois coincidiram no recorte avaliado. |

Os dois primeiros defeitos estão documentados na Etapa 09. Os três seguintes pertencem à campanha 10A.5 do checkpoint fa323dc. A cobertura histórica foi de 2.195 das 2.521 instruções medidas (87,07%) e 550 dos 732 ramos (75,14%). Os testes detectaram os 19 mutantes selecionados. Houve ainda 840 passos de máquina de estados e 230 respostas na matriz HTTP. Cada quantidade tem unidade e denominador próprios. Somá-las produziria uma contagem sem interpretação. [docs/qualidade-09.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/qualidade-09.md) · [Relatório da campanha no checkpoint medido](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fa323dca437853cdd6cd64c1f1c682298dd88ecb/docs/qualidade-10a5.md).

Naquela campanha, a mediana de reconstrução e consulta com cinco mil eventos fictícios foi de 36,500 ms. O custo de reconstruir o agregado aumenta com o volume e ajuda a explicar a escolha de um escritor local. O valor depende da máquina, da fixture e da instrumentação da época. Esta revisão documental recupera a medição identificada. A cobertura, a mutação e o desempenho do código ampliado precisariam de medições próprias para admitir comparação quantitativa.

<a id="cap20"></a>

# 20 Portabilidade e distribuição

Os quatro inicializadores de Linux, macOS, Windows e Android encaminham a preparação à implementação Python compartilhada. Cada instalação cria ou reutiliza uma venv nativa. No Windows, o interpretador fica em .venv\Scripts\python.exe. Em sistemas Unix, fica em .venv/bin/python. A escolha evita copiar bibliotecas binárias de um sistema para outro. No Android, o Termux executa Python no aparelho e mantém o projeto, as contas, a chave e as travas em armazenamento interno privado. Recursos visuais locais permitem utilizar a aplicação sem acesso externo após a instalação. [iniciar_move.py](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/iniciar_move.py) · [requirements.txt](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/requirements.txt).

O cenário padrão e o cenário inteligente usam a mesma distribuição de 200 posições. No início, o padrão tem 197 livres, nenhuma reservada e três ocupadas. O inteligente tem 194 livres, três reservadas e três ocupadas. Na preparação inteligente, o módulo acrescenta veículos fictícios e conferências, marca o carregador 176 como indisponível e cria reservas comum, elétrica e VIP. Esses números iniciais dependem dos eventos da fixture. Uma nova consulta a uma demonstração já utilizada pode legitimamente apresentar outro resultado.

**Criação e reabertura.** A criação explícita pelo módulo web.cenario_inteligente usa a opção --novo. Só nesse procedimento exige-se que o diretório de destino ainda não exista. O diretório pai precisa existir para a montagem temporária. O cenário preparado é publicado mediante renomeação. Para reabrir, informa-se a mesma pasta existente e omite-se --novo. O código valida o ambiente e seu manifesto, preserva contas e histórico, usa a porta 5012 por padrão e recusa 5000 nesse modo. O inicializador padrão possui seu próprio fluxo de reutilização. [preparar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/cenario_inteligente.py#L14) · [abrir](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/cenario_inteligente.py#L41) · [main](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/cenario_inteligente.py#L52).

Na matriz final, Ubuntu x64, Ubuntu ARM64, Windows Server 2025, macOS Intel e macOS Apple Silicon executaram a suíte com Python 3.12 e 3.14. Cada configuração verificou dependências, integridade do pacote, duas aberturas e autenticações. Nas configurações macOS com Python 3.12 houve também ensaio em Chrome e WebKit. O acadêmico relatou anteriormente o uso de um tablet físico Android 16 com Termux, Python 3.13.13 e Edge. Esse relato situa a experiência do aparelho naquela versão. O teste ARM64 do Ubuntu e a emulação de viewport não comprovam a presente versão em todo aparelho Android, iPhone ou iPad. [Resultados por executor](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178) · [Manual da revisão MOVE 2.0](../manual-definitivo/MOVE_2_Manual_Definitivo.md).

<a id="cap21"></a>

# 21 Evolução do desenvolvimento

O histórico do projeto mostra o efeito de acrescentar uma responsabilidade por vez. Em setembro, o programa inicial e a revisão MVC organizaram a execução textual e suas validações. Em outubro, o cadastro e o encapsulamento precederam a extração do Repository. Em novembro, a hierarquia comercial introduziu uma segunda decisão polimórfica na cobrança. A introdução de UUID resolveu o problema dos homônimos. A criação da Estadia passou a vincular a utilização concreta a um veículo e ao cliente identificado na entrada. [MVC e validações](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/commit/e611be2756bff80720de519b2464bd0f0e47a214) · [Repository](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/commit/040792d08c60e823345e2b5e12a79904328efc61) · [Integração polimórfica](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/commit/355cfac7728a26fbe56ec3a6c44ad7eb7479a5a9).

O contrato de serviço permitiu construir a aplicação web conservando o terminal. As etapas 08A, 08B e 08C introduziram, respectivamente, o acesso autenticado, a operação da Gestão e a visão do titular. A campanha seguinte expôs fragilidades na reconstrução de datas legadas. A portabilidade levou à separação entre trava e arquivo substituído e a correções específicas do Windows. As revisões de demonstração abordaram seleção de ambiente e uso de telas sensíveis ao toque. [docs/web-08a.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/web-08a.md) · [docs/web-08b.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/web-08b.md) · [docs/web-08c.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/web-08c.md) · [docs/qualidade-09.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/qualidade-09.md).

A expansão de dez para 200 vagas deu à hierarquia das vagas um comportamento próprio. Era preciso explicar, para um veículo e beneficiário determinados, por que aquela posição podia ser utilizada. A resposta passou a acompanhar a classe da vaga e o contexto. O commit 5522349 reuniu a ampliação funcional. Duas correções posteriores dos ensaios acompanharam o encerramento de processos Windows e a espera do menu móvel. O checkpoint fcbc6f8 registra o estado avaliado. Isso explica por que os relatórios anteriores descrevem corretamente seus resultados com dez vagas e por que o leitor deve atribuir cada evidência à sua versão. [Ampliação funcional](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/commit/5522349ba47c202a6b31f4cbcbfab46cb46a1b1a) · [Cronologia documental](../rastreabilidade/cronologia.md).

<a id="cap22"></a>

# 22 Autoria e assistência por IA

Ivo Lucas de Lima Júnior definiu o projeto acadêmico a partir do enunciado e da orientação docente relatada, conduziu as decisões de escopo e identidade do MOVE e avaliou as versões apresentadas. A decisão sobre cobrar a diferença de R$ 250,00 de VIP para Mensalista é um exemplo rastreável de regra esclarecida durante o desenvolvimento. O aceite visual e a utilização do sistema no tablet pertencem à avaliação realizada pelo acadêmico.

O processo utilizou ChatGPT e Codex como assistência para análise, implementação, investigação de falhas, testes e preparação dos materiais. A orientação para recuperar a profundidade conceitual veio da leitura crítica da edição de treze páginas. A revisão atual relaciona afirmações ao código versionado, confronta os exemplos com as fixtures e identifica a origem das figuras. Um diagrama produzido com auxílio de IA exige o mesmo confronto com atributos e métodos que qualquer outro diagrama. Um registro de commit permite identificar uma versão e o conteúdo entregue, mas não determina quem digitou cada linha ou quem compreendeu determinado conceito.

Na apresentação, a demonstração de domínio do assunto cabe ao acadêmico. Explicar por que dois objetos Cliente de classes diferentes podem ter o mesmo UUID e, ainda assim, preservar duas responsabilidades temporais é uma evidência de compreensão mais informativa do que apenas nomear “herança”. A reflexão sobre autoria da edição original fornece o registro contemporâneo desse modo de trabalho. [Relatório técnico original, edição 10B.1](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/f7ad22a78d00ad80e113557e8f17cc733218f541/entrega-academica/10B1/MOVE_Relatorio_Tecnico.md).

<a id="cap23"></a>

# 23 Limitações e considerações finais

A aplicação foi concebida para operação acadêmica local. O JSON, o histórico ordenado e a exclusividade entre processos tornam a reconstrução inspecionável. Também limitam o volume e a concorrência atendíveis sem outra arquitetura. A simulação de carregadores expressa disponibilidade do equipamento. Não mede energia, potência, conectores ou faturamento elétrico. A conferência de beneficiários é fictícia e não emite credencial oficial. As vagas numeradas e agrupadas em setores descrevem uma distribuição lógica e não certificam sinalização, dimensões, implantação física ou acessibilidade de um empreendimento.

A correção de uma regra pode ser explicada acompanhando seu objeto responsável. A Vaga conserva no máximo um ocupante. O Estacionamento impede que a mesma placa ocupe duas posições. Uma ReservaVaga vincula a intenção ao titular e ao veículo. A Estadia conserva o cliente da entrada e reúne as duas decisões de preço. O comprovante depende da titularidade histórica e do registro de uma saída. O uso combinado dessas regras permite pagar sem liberar a vaga, trocar de categoria sem reprecificar o passado e indicar uma vaga protegida sem conferir poderes administrativos a quem a solicita.

O resultado acadêmico reside nessa distribuição das decisões. A terceira hierarquia ampliou a elegibilidade mantendo os contratos tarifários originais. As duas interfaces usam os mesmos objetos de negócio. As relações entre objetos podem ser verificadas na entrada, no estado persistido e na apresentação dos seus efeitos. A matriz de testes, os trechos de código e as figuras indicam até onde essas conclusões foram observadas. Uma nova campanha seria necessária para atribuir ao sistema ampliado métricas atuais de cobertura e desempenho ou para ampliar a evidência de utilização física.

<a id="referencias"></a>

# Referências

### Fontes do projeto e evidências versionadas

LIMA JÚNIOR, Ivo Lucas de. **MOVE 2.0 — Sistema Inteligente de Estacionamento**. Código-fonte do checkpoint fcbc6f817ae78c8c298d620b75374e13080bd3fe, 2026. [Versão avaliada](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/tree/fcbc6f817ae78c8c298d620b75374e13080bd3fe) · [_Enunciado/enunciado.txt](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/_Enunciado/enunciado.txt) · [_Enunciado/regrasDeNegocio.txt](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/_Enunciado/regrasDeNegocio.txt) · [_Enunciado/casosDeUso.txt](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/_Enunciado/casosDeUso.txt).

MOVE. **Relatório técnico original e edição funcional MOVE 2.0**. A primeira edição documenta o checkpoint fa323dc. A edição de treze páginas organiza a atualização para fcbc6f8. [Relatório original versionado](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/f7ad22a78d00ad80e113557e8f17cc733218f541/entrega-academica/10B1/MOVE_Relatorio_Tecnico.md) · [Edição de treze páginas](../rastreabilidade/auditoria.md).

MOVE. **Atlas UML, evidências e rastreabilidade**. Revisão MOVE 2.0 baseada em fcbc6f8. [Índice do atlas](../atlas/index.html) · [Inventário das evidências](../evidencias/indice.csv) · [Matriz de requisitos](../rastreabilidade/requisitos.csv).

MOVE. **Qualidade, evolução financeira e validação multiplataforma**. [Fixture original da estadia 22](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fa323dca437853cdd6cd64c1f1c682298dd88ecb/tests/cenario_gestao.py) · [Campanha de qualidade 10A.5](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fa323dca437853cdd6cd64c1f1c682298dd88ecb/docs/qualidade-10a5.md) · [docs/move-2/ADENDO.md](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md) · [Execução da suíte de 213 testes](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178).

### Referências conceituais e técnicas

OBJECT MANAGEMENT GROUP. **Unified Modeling Language**, versão 2.5.1, 2017. Seções sobre propriedades, associações e máquinas de estados. [Especificação da UML](https://www.omg.org/spec/UML/2.5.1/).

PYTHON SOFTWARE FOUNDATION. **The Python Tutorial** e **The Python Standard Library**, versão 3.14. [Classes e herança](https://docs.python.org/3.14/tutorial/classes.html) · [Aritmética decimal](https://docs.python.org/3.14/library/decimal.html).

HIEATT, Edward e MEE, Rob. **Repository**. Catálogo de Martin Fowler, Patterns of Enterprise Application Architecture. [Catálogo do padrão](https://martinfowler.com/eaaCatalog/repository.html).

DENERO, John. **Composing Programs**, seção 2.5, Object-Oriented Programming. [Classes, objetos e métodos](https://www.composingprograms.com/pages/25-object-oriented-programming.html).
