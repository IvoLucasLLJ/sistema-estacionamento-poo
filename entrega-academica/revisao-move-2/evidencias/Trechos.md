# Trechos de código para apresentação

Referência funcional fcbc6f817ae78c8c298d620b75374e13080bd3fe. Cada bloco é uma transcrição literal com as linhas correspondentes. Leia 08 → 09 → 10 para acompanhar construção, despacho e efeito. Compare 05/06 → 12 para a diferença entre comprar categoria e calcular o preço da utilização aberta. As telas e as execuções em terminal usam cenários fictícios independentes. Os números de eventos não são chaves de ligação entre sessões. A imagem 14 mostra um registro de execução anterior; 15 é um diagrama UML.

### construir_vagas

[model/vaga.py, linhas 176–181](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L176-L181)

~~~python
def construir_vagas(distribuicao):
    vagas = []
    for quantidade, classe in distribuicao:
        for _ in range(quantidade):
            vagas.append(classe(len(vagas) + 1))
    return vagas
~~~

### ReservaVaga

[model/vaga.py, linhas 7–13](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L7-L13)

~~~python
@dataclass(frozen=True)
class ReservaVaga:
    identificador: int
    cliente_id: str
    placa: str
    vip: bool = False
    autorizacao_id: int | None = None
~~~

### Vaga.validar_uso

[model/vaga.py, linhas 65–68](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L65-L68)

~~~python
    def validar_uso(self, contexto):
        motivo = self.restricao(contexto)
        if motivo:
            raise ValueError(motivo)
~~~

### Vaga.ocupar

[model/vaga.py, linhas 88–104](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L88-L104)

~~~python
    def ocupar(self, veiculo, *, estadia=None, contexto=None):
        if not isinstance(veiculo, Veiculo):
            raise ValueError("Informe um veículo válido.")
        if self.ocupada:
            raise ValueError(f"A vaga {self.numero} já está ocupada.")
        if self.reserva and (veiculo.placa != self.reserva.placa or estadia is None
                             or estadia.cliente.identificador != self.reserva.cliente_id):
            raise ValueError("Esta vaga está reservada para outro veículo.")
        if contexto and contexto.veiculo is not veiculo:
            raise ValueError("Contexto incompatível com o veículo.")
        if self.reserva and self.reserva.vip and not (contexto and contexto.vip):
            raise ValueError("Revalide o benefício desta reserva.")
        self.validar_uso(contexto)
        self._vip_em_uso = bool(self.reserva and self.reserva.vip)
        self._reserva = None
        self._veiculo = veiculo
        self._estadia = estadia
~~~

### VagaEletrica

[model/vaga.py, linhas 118–137](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L118-L137)

~~~python
class VagaEletrica(Vaga):
    classificacao = 'eletrica'

    def __init__(self, numero):
        super().__init__(numero)
        self._carregador = Carregador()

    @property
    def carregador(self):
        return self._carregador

    def restricao(self, contexto):
        motivo = super().restricao(contexto)
        if motivo:
            return motivo
        if not self.carregador.disponivel:
            return 'Carregador indisponível.'
        if not contexto or contexto.veiculo.motorizacao not in ('eletrica', 'plugin'):
            return 'A recarga exige motorização elétrica ou híbrida plug-in cadastrada.'
        return None
~~~

### VagaProtegida

[model/vaga.py, linhas 140–147](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L140-L147)

~~~python
class VagaProtegida(Vaga):
    def restricao(self, contexto):
        motivo = super().restricao(contexto)
        if motivo:
            return motivo
        if not contexto or not contexto.autorizacao(self.grupos):
            return 'É necessária conferência administrativa válida para este beneficiário e veículo.'
        return None
~~~

### VagaPCD

[model/vaga.py, linhas 150–152](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L150-L152)

~~~python
class VagaPCD(VagaProtegida):
    classificacao = 'pcd'
    grupos = ('pcd',)
~~~

### VagaIdoso

[model/vaga.py, linhas 155–157](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L155-L157)

~~~python
class VagaIdoso(VagaProtegida):
    classificacao = 'idoso'
    grupos = ('idoso',)
~~~

### VagaAdicional

[model/vaga.py, linhas 160–162](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L160-L162)

~~~python
class VagaAdicional(VagaProtegida):
    classificacao = 'adicional'
    grupos = ('pcd', 'obesa')
~~~

### VagaFamilia

[model/vaga.py, linhas 165–167](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py#L165-L167)

~~~python
class VagaFamilia(VagaProtegida):
    classificacao = 'familia'
    grupos = ('gestante', 'colo')
~~~

### BeneficiarioFicticio

[model/uso_vaga.py, linhas 18–25](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L18-L25)

~~~python
@dataclass(frozen=True)
class BeneficiarioFicticio:
    titular: str
    numero: int

    def __post_init__(self):
        if type(self.numero) is not int or not 1 <= self.numero <= 999:
            raise ValueError('Use um número fictício de beneficiário entre 1 e 999.')
~~~

### AutorizacaoUso

[model/uso_vaga.py, linhas 28–47](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L28-L47)

~~~python
@dataclass(frozen=True)
class AutorizacaoUso:
    """Conferência fictícia da Gestão para o beneficiário transportado neste contexto."""
    identificador: int
    cliente_id: str
    placa: str
    grupo: str
    beneficiario: str
    conferencia: str
    validade: date
    pessoa: BeneficiarioFicticio

    def __post_init__(self):
        if self.grupo not in GRUPOS or self.beneficiario not in ('condutor', 'passageiro'):
            raise ValueError('Informe o grupo e a condição do beneficiário.')
        if self.grupo == 'colo' and self.beneficiario != 'passageiro':
            raise ValueError('A criança precisa estar presente como passageira.')
        meios = ('fisica', 'digital') if self.grupo in ('pcd', 'idoso') else ('administrativa',)
        if self.conferencia not in meios:
            raise ValueError('Confira a credencial física ou digital para PcD/idoso; nos demais grupos use conferência administrativa.')
~~~

### ContextoUso

[model/uso_vaga.py, linhas 50–61](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L50-L61)

~~~python
@dataclass(frozen=True)
class ContextoUso:
    cliente_id: str | None
    categoria: str | None
    veiculo: "Veiculo"
    dia: date
    autorizacoes: tuple = ()
    vip: bool = False

    def autorizacao(self, grupos):
        return next((a for a in self.autorizacoes if a.cliente_id == self.cliente_id
                     and a.placa == self.veiculo.placa and a.grupo in grupos and a.validade >= self.dia), None)
~~~

### Carregador

[model/uso_vaga.py, linhas 64–75](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/uso_vaga.py#L64-L75)

~~~python
class Carregador:
    def __init__(self):
        self._disponivel = True

    @property
    def disponivel(self):
        return self._disponivel

    def definir_disponibilidade(self, disponivel):
        if type(disponivel) is not bool or disponivel == self.disponivel:
            raise ValueError('Informe uma mudança válida de disponibilidade do carregador.')
        self._disponivel = disponivel
~~~

### Estacionamento.mudar_categoria

[model/estacionamento.py, linhas 100–109](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L100-L109)

~~~python
    def mudar_categoria(self, cliente_id, origem, destino):
        atual = self.buscar_cliente(cliente_id)
        if atual.categoria != origem:
            raise ValueError("Sua categoria mudou. Confira o valor antes de confirmar.")
        valor = preco_da_mudanca(origem, destino)
        # A estadia aberta conserva a instância que recebeu na entrada.
        novo = classe_da_categoria(destino)(atual.nome, identificador=atual.identificador)
        self._clientes[novo.identificador] = novo
        self._historico.append(dict(acao="mudanca_categoria", cliente_id=novo.identificador,
                                    origem=origem, categoria=destino, valor_centavos=valor))
~~~

### Estadia.__post_init__

[model/estadia.py, linhas 44–45](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L44-L45)

~~~python
    def __post_init__(self):
        self.categoria = self.cliente.categoria
~~~

### Estadia.consultar_cobranca

[model/estadia.py, linhas 47–65](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L47-L65)

~~~python
    def consultar_cobranca(self, horas):
        if isinstance(horas, bool) or not isinstance(horas, (int, float, Decimal)):
            raise ValueError("Informe horas numéricas.")
        horas = Decimal(str(horas)) if isinstance(horas, float) else Decimal(horas)
        if not horas.is_finite() or not 0 <= horas <= Decimal.from_float(float_info.max):
            raise ValueError("Horas fora do intervalo finito e não negativo.")
        if self.pagamento is not None and horas != self.pagamento.horas:
            raise ValueError("As horas já foram confirmadas no pagamento desta estadia.")
        if horas.is_zero():
            horas = Decimal(0)
        # Reserva dígitos para tarifa, metade, centavos e transporte do arredondamento.
        precisao = max(len(horas.as_tuple().digits), horas.adjusted(), 1) + 8
        with localcontext(Context(prec=precisao, Emin=MIN_EMIN, Emax=MAX_EMAX)):
            base = self.veiculo.calcular_tarifa(horas)
            devido = Decimal(self.cliente.calcular_cobranca(base))
            desconto = base - devido
            arredondado = devido.quantize(Decimal('0.01'), rounding=ROUND_HALF_UP)
            centavos = int(arredondado.scaleb(2))
        return Cobranca(self.identificador, self.veiculo.placa, horas, base, desconto, centavos)
~~~

### PaginaVagas

[web/apresentacao.py, linhas 50–81](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py#L50-L81)

~~~python
@dataclass(frozen=True)
class PaginaVagas:
    vagas: list
    quantidade: int
    pagina: int
    paginas: int
    setores: tuple

    @classmethod
    def filtrar(cls, vagas, filtros):
        from model.vaga import VAGAS_POR_SETOR
        setores = tuple(sorted({v['setor'] for v in vagas}))
        resultados = []
        for v in vagas:
            if any(filtros.get(k) and str(v[k]) != filtros[k] for k in ('setor', 'classificacao', 'estado')):
                continue
            if filtros.get('numero') and filtros['numero'].lstrip('0') != str(v['numero']):
                continue
            equipamento = filtros.get('equipamento')
            if equipamento and v['carregador'] is not (equipamento == 'disponivel'):
                continue
            if filtros.get('destinacao') == 'vip' and not v['vip']:
                continue
            resultados.append(v)
        try:
            numero = int(filtros.get('pagina', 1))
        except ValueError:
            numero = 1
        paginas = max(1, (len(resultados) + VAGAS_POR_SETOR - 1) // VAGAS_POR_SETOR)
        numero = min(max(1, numero), paginas)
        inicio = (numero - 1) * VAGAS_POR_SETOR
        return cls(resultados[inicio:inicio + VAGAS_POR_SETOR], len(resultados), numero, paginas, setores)
~~~

### OcupacaoViewModel

[web/apresentacao.py, linhas 23–47](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py#L23-L47)

~~~python
@dataclass(frozen=True)
class OcupacaoViewModel:
    livres: int
    ocupadas: int
    total: int

    @classmethod
    def da_consulta(cls, dados):
        return cls(dados['livres'], dados['ocupadas'], dados['total'])

    @property
    def percentual(self):
        return self._porcentagem(self.ocupadas)

    @property
    def percentual_indisponivel(self):
        return self._porcentagem(self.total - self.livres)

    def _porcentagem(self, quantidade):
        valor = round(100 * quantidade / self.total, 1) if self.total else 0.0
        return int(valor) if valor.is_integer() else valor

    @property
    def reservadas(self):
        return self.total - self.ocupadas - self.livres
~~~
