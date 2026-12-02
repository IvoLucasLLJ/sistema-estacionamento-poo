# Caderno de conceitos de POO do MOVE 2.0

Referência fcbc6f817ae78c8c298d620b75374e13080bd3fe. Use os IDs na [matriz de requisitos](requisitos.csv) para localizar o teste testemunha e o permalink da implementação. A [matriz de testes](testes.csv) discrimina os métodos da suíte. Os números de prancha remetem ao [atlas](../atlas/index.html).

## Classe

Vaga estabelece o contrato de uma posição. Uma instância direta representa uma vaga comum. A mesma classe define as propriedades e os métodos herdados pelas demais vagas.

[Vaga](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L16) · Requisitos X11 · Atlas 18.

## Objeto

A posição 177 criada pela fábrica é um objeto VagaPCD distinto da posição 178, embora ambas tenham a mesma classe. Cada uma mantém número, reserva e ocupação próprios.

[construir_vagas](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L176) · Requisitos O05 · Atlas 18.

## Atributo e propriedade

A motorização pertence ao veículo e pode ser desconhecida nos registros antigos. A leitura pela propriedade motorizacao orienta a recarga sem alterar a classificação tarifária.

[Veiculo.motorizacao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/veiculo.py#L35) · Requisitos X14 · Atlas 24.

## Método

definir_disponibilidade aceita uma mudança booleana efetiva. A vaga equipada expõe o carregador e delega ao objeto o estado do equipamento.

[Carregador.definir_disponibilidade](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L72) · Requisitos X14 · Atlas 24.

## Construção

O construtor de VagaEletrica chama o construtor herdado e cria seu próprio Carregador. O equipamento disponível passa a pertencer à posição durante sua vida no agregado.

[VagaEletrica.__init__](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L121) · Requisitos X11 · Atlas 24.

## Instanciação

A distribuição fornece pares de quantidade e classe. A fábrica chama a classe recebida com o próximo número, de 1 a 200. Na demonstração, 60 instâncias são VagaEletrica.

[construir_vagas](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L176) · Requisitos X11 · Atlas 18.

## Estado e invariante

Uma reserva retira a vaga do conjunto livre. Registrar a entrada a torna ocupada e consome a reserva. A propriedade estado lê a combinação dos atributos. Confirmar o pagamento conserva a ocupação.

[Vaga.estado](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L54) · Requisitos X18 · Atlas 19.

## Encapsulamento

ocupar examina a ocupação e a reserva e valida a elegibilidade antes de alterar os campos internos. A rota solicita a operação ao domínio e apresenta a recusa.

[Vaga.ocupar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L88) · Requisitos O04, O06 · Atlas 22.

## Abstração

O cliente de Vaga.validar_uso só precisa fornecer um contexto. O método transforma o motivo devolvido pelo contrato restricao em recusa de uso.

[Vaga.validar_uso](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L65) · Requisitos O09 · Atlas 18, 27.

## Classe abstrata

Veiculo e Cliente requerem, respectivamente, calcular_tarifa e calcular_cobranca. Vaga possui implementação utilizável diretamente. O auxílio ao professor está em identificar quais comportamentos são obrigatórios nas subclasses.

[Veiculo.calcular_tarifa](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/veiculo.py#L39) · Requisitos O02, A01 · Atlas 01.

## Herança

VagaPCD, VagaIdoso, VagaAdicional e VagaFamilia herdam a conferência de VagaProtegida e fornecem grupos próprios. As quatro especializações distinguem políticas sem multiplicar as classes comerciais.

[VagaProtegida](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L140) · Requisitos X12 · Atlas 18.

## Sobrescrita

VagaEletrica.restricao consulta super para manter a regra geral e depois examina motor e equipamento. VagaProtegida especializa o mesmo nome para exigir conferência.

[VagaEletrica.restricao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L129) · Requisitos X12, X14 · Atlas 21, 24.

## Polimorfismo

Na entrada, o tipo real da vaga define a restrição. Na saída, as chamadas feitas pela Estadia selecionam a tarifa do veículo e o comportamento do cliente. A conta de AV1 resulta em 613 centavos.

[Estadia.consultar_cobranca](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L47) · Requisitos O03, A06, O09 · Atlas 10, 27.

## Composição

O estacionamento constrói a coleção de vagas da configuração. Uma vaga elétrica cria seu equipamento. A reconstrução de um estacionamento novo reconstrói também suas partes.

[Estacionamento.__init__](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L36) · Requisitos O05, X11 · Atlas 01, 24.

## Associação

Estadia mantém referências a cliente, veículo e vaga. Uma compra cria outra instância comercial sob o mesmo UUID. A associação de uma estadia anterior preserva a instância da entrada.

[Estacionamento.mudar_categoria](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L100) · Requisitos A06, A09 · Atlas 26.

## Imutabilidade

ReservaVaga fixa titular, placa, identificador, opção VIP e ID da autorização. A substituição ou consumo da reserva é uma operação da vaga. Cobranca também é um valor congelado para revisão e confirmação.

[ReservaVaga](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L8) · Requisitos X01, X16 · Atlas 18, 20.

## Exceção

Uma vaga protegida consultada sem autorização devolve um motivo e validar_uso lança ValueError. O serviço adapta falhas segundo seus contratos antes de a interface apresentar uma mensagem.

[Vaga.validar_uso](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L65) · Requisitos O06, X12 · Atlas 21.

## Responsabilidade

A conferência administrativa associa uma pessoa fictícia ao titular e ao contexto de transporte. A consulta de autorização considera a data e a placa. Categoria comercial permanece responsabilidade de Cliente.

[ContextoUso.autorizacao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L59) · Requisitos X12, X13 · Atlas 21.

## Identidade e tempo

BeneficiarioFicticio combina titular e número fictício. A autorização inclui o contexto de transporte e a validade. Na reserva fica o ID da autorização, o que impede substituição silenciosa para legitimar uma entrada.

[BeneficiarioFicticio](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L19) · Requisitos X12, X13 · Atlas 21, 22.

## Abstração da apresentação

PaginaVagas.filtrar cria uma página a partir de uma consulta. OcupacaoViewModel calcula reservas e percentuais a partir de contagens do serviço. No cenário inteligente, 1,5% das vagas estão ocupadas e 3% indisponíveis.

[PaginaVagas.filtrar](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py#L59) · Requisitos X17, X18 · Atlas 28.

## Composição com serviços

ConsultasPessoais recebe o serviço e o UUID autenticado. A projeção do histórico pessoal respeita o titular registrado na entrada. Uma placa atual não autoriza acesso a um evento histórico de terceiro.

[ConsultasPessoais.historico](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/consultas_pessoais.py#L16) · Requisitos X04 · Atlas 03.

## Autorização de contexto

ContextoAcesso relaciona a identidade principal à identidade pessoal vinculada da demonstração. A escolha do portal usa as permissões da conta autenticada.

[ContextoAcesso.identidade_para](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/contas.py#L51) · Requisitos X05 · Atlas 15.

## Encapsulamento e eventos do navegador

ControleTema mantém #preferencia, observa a preferência do sistema e aplica o tema ao documento. ControleSubmissao é instanciado para o formulário e, no evento de envio, muda #enviando e desabilita o controle correspondente. O servidor valida autorização, CSRF e revisão independentemente do estado do botão. Os templates compõem macros e fragmentos que ligam o DOM aos controles. Uma macro Jinja2 é uma unidade reutilizável de renderização.

[ControleTema](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/static/js/controles.js#L3) · [ControleSubmissao](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/static/js/controles.js#L54) · [Ensaio funcional](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/tests/navegador_ui_10a4_1.py#L28) · X08 · Atlas 04.

## Leitura em aula

Abra a figura 08 para ver as especializações instanciadas. Na 09, explique a escolha dinâmica do método. Compare a 10 com a tela 02 para ligar a transição da vaga à reserva que o titular vê. Na 12, peça à turma para prever quanto custará a estadia já aberta após o upgrade. A instância associada à entrada explica o resultado. [Galeria com as figuras](../evidencias/index.html).
