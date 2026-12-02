# MOVE 2.0

Manual de instalação, execução e avaliação

Sistema Inteligente de Estacionamento

Guia do professor e do estudante

Ivo Lucas de Lima Júnior

Análise e Desenvolvimento de Sistemas · Programação Orientada a Objetos

Semestre 2026/2 · Edição para avaliação acadêmica

Branch trabalho-final · Checkpoint fcbc6f817ae78c8c298d620b75374e13080bd3fe

# Sumário

- [1. Apresentação do MOVE](#cap01) · 3
- [2. Download e identificação da versão](#cap02) · 4
- [3. Requisitos de instalação](#cap03) · 5
- [4. Execução no macOS](#cap04) · 6
- [5. Execução no Ubuntu e demais ambientes Linux compatíveis](#cap05) · 7
- [6. Execução no Windows](#cap06) · 8
- [7. Execução no Android com Termux](#cap07) · 9
- [8. Demonstração padrão](#cap08) · 10
- [9. Cenário inteligente de avaliação](#cap09) · 11
- [10. Contas demonstrativas e autenticação](#cap10) · 12
- [11. Portal MOVE Gestão](#cap11) · 13
- [12. Portal MOVE Cliente](#cap12) · 15
- [13. Roteiro integrado para o professor](#cap13) · 17
- [14. Interface terminal](#cap14) · 19
- [15. Execução e inspeção pelo VS Code](#cap15) · 21
- [16. Testes automatizados](#cap16) · 25
- [17. Acesso pela rede privada](#cap17) · 26
- [18. Persistência, segurança e preservação dos dados](#cap18) · 27
- [19. Encerramento e reabertura](#cap19) · 28
- [20. Solução de problemas](#cap20) · 29
- [21. Compatibilidade e limitações](#cap21) · 32
- [22. Referências técnicas](#cap22) · 33

<a id="cap01"></a>

# 1. Apresentação do MOVE

O MOVE registra quem utiliza uma vaga, qual veículo está nela e quanto a estadia custou. O operador trabalha no portal Gestão. O titular acompanha veículos, reservas e comprovantes no portal Cliente. Os dois portais consultam os mesmos registros quando estão na mesma instância.

**Para o professor.** Baixe e extraia a versão indicada no capítulo 2. No Mac, siga o capítulo 4 para preparar o Python. Se o objetivo for avaliar os desafios do trabalho, prepare diretamente o cenário inteligente do capítulo 9 e siga o roteiro do capítulo 13. A demonstração padrão também permite experimentar o sistema desde a primeira abertura.

**Como a aplicação chega ao navegador.** O inicializador prepara um ambiente Python isolado, chamado venv, e abre um servidor local. Flask é o componente que recebe os pedidos do navegador e entrega as páginas. Mantenha o terminal do servidor aberto enquanto navega. Uma nova aba no mesmo endereço acessa a mesma instalação.

| O que quero observar | Onde começar | Resultado reconhecível |
|---|---|---|
| Operação cotidiana | Capítulos 4 a 8 | Login e três veículos estacionados. |
| Reservas, acessibilidade e recarga | Capítulos 9 e 13 | Mapa com 194 vagas livres e três reservas iniciais. |
| Código decidindo o valor | Capítulo 15 | Depurador interrompe a consulta antes do cálculo da tarifa. |
| Verificação automatizada | Capítulo 16 | Quantidade de métodos executados e resultado no terminal. |
| Erro durante a aula | Capítulo 20 | Diagnóstico por sintoma e procedimento de retomada. |

Os exemplos usam clientes fictícios, conferências administrativas simuladas e pagamentos sem movimentação de dinheiro. Use dados inventados também durante exercícios próprios.

<a id="cap02"></a>

# 2. Download e identificação da versão

Abra o [ZIP oficial deste checkpoint](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/archive/fcbc6f817ae78c8c298d620b75374e13080bd3fe.zip) ou leia o código abaixo. O mesmo arquivo atende a todos os sistemas. Ele inclui o código Python, os recursos da interface, os testes e quatro inicializadores.

![QR Code para baixar o ZIP identificado pelo hash completo](figuras/01-zip.png)

*Figura 1. Download direto da revisão avaliada. O QR contém o mesmo endereço do hiperlink.*

1. Salve o arquivo no dispositivo. Em um computador, escolha **Extrair tudo**, **Extrair aqui** ou abra o ZIP no Finder para criar a pasta descompactada.
2. Abra a pasta interna que contém README.md, iniciar_move.py e os quatro arquivos INICIAR_MOVE. O nome dessa pasta normalmente inclui o nome do repositório e o hash. Você pode movê-la inteira para uma área privada e gravável antes da primeira execução.
3. No Android, mantenha o ZIP em Downloads e faça a extração pelo procedimento do capítulo 7. A pasta de execução precisa ficar no armazenamento interno do Termux.
4. Confira a revisão no [registro permanente do commit](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/commit/fcbc6f817ae78c8c298d620b75374e13080bd3fe). O ZIP por hash continua identificando o mesmo conteúdo mesmo que a branch avance.

**Referência para a avaliação.** [Repositório MOVE](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo) · [Resultado da integração contínua desta versão](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178). O ZIP proveniente do GitHub pode ser usado sem instalar o Git.

<a id="cap03"></a>

# 3. Requisitos de instalação

Use uma instalação nativa de Python na arquitetura do dispositivo. O inicializador aceita as séries **3.11 a 3.14**, inclusive. A matriz do checkpoint exercitou **3.12 e 3.14**. As versões de referência já testadas localmente são 3.12.3 e 3.14.4. Os ramos 3.11 e 3.13 têm alcance de validação distinto. Há um relato físico anterior com 3.13 no Android, descrito no capítulo 21.

| Componente | Por que é necessário |
|---|---|
| Python com venv, pip e scrypt | Cria a instalação privada de bibliotecas e verifica senhas. O sistema usa travas nativas para proteger os arquivos. |
| Pasta privada e gravável | Guarda a venv, as contas e os dados. No Windows use NTFS. No Android use o diretório pessoal do Termux. |
| Internet na primeira preparação | Permite baixar as versões fixadas, salvo se todas já estiverem disponíveis em fonte local adequada. |
| Navegador | Use preferencialmente Google Chrome. A matriz também exercitou WebKit em perfis emulados. O Edge apareceu na experiência anterior do tablet. |

**Dependências da aplicação.** A venv recebe Flask 3.1.3, Werkzeug 3.1.9, Jinja2 3.1.6, itsdangerous 2.2.0, click 8.5.1, blinker 1.9.0 e MarkupSafe 3.0.4. O Windows acrescenta pywin32 311 para os controles de acesso do sistema de arquivos. O inicializador confere as versões, executa pip check e testa as importações. O Android compila MarkupSafe para o ambiente nativo.

**Depois da instalação.** As páginas usam fontes, ícones, estilos e scripts locais. O servidor do próprio aparelho pode funcionar sem internet com a venv completa. Playwright e as ferramentas de medição são usados na avaliação técnica. Para utilizar o estacionamento bastam a aplicação preparada e um navegador. Os registros ficam em arquivos JSON, sem instalação de um servidor de banco de dados.

<a id="cap04"></a>

# 4. Execução no macOS

### Primeira abertura pelo Finder

1. Extraia o ZIP e leve a pasta completa para uma pasta privada gravável, por exemplo, dentro de sua pasta pessoal. Abra o Terminal pelo Spotlight. Confira o Python instalado.
```sh
python3 --version
python3 -c "import platform; print(platform.machine())"
```
2. Em um Mac Intel, espere uma instalação x86_64. Em Apple Silicon, execute o Terminal e o Python nativamente em arm64. Se faltar Python adequado, use o [instalador oficial para macOS](https://www.python.org/downloads/macos/), preferencialmente da série 3.14 ou 3.12. Abra outro Terminal e repita a conferência. O inicializador rejeita Python traduzido pelo Rosetta.
3. No Finder, dê dois cliques em **INICIAR_MOVE_MAC.command**. O terminal cria a pasta oculta .venv, instala as bibliotecas e pede as senhas da demonstração padrão. Digite e confirme uma senha própria para cada nome indicado. A digitação é invisível.
4. Aguarde a mensagem de disponibilidade. O inicializador tenta abrir o Chrome ou o navegador padrão. Também é possível abrir [o login padrão](http://127.0.0.1:5000/entrar) manualmente no mesmo Mac. Para encerrar, volte ao terminal e pressione Ctrl+C. Para reabrir, execute o mesmo arquivo na mesma pasta.

### Alternativa no Terminal

Digite **cd** seguido de um espaço, arraste do Finder a pasta que contém o inicializador e pressione Return. O comando muda para essa pasta. Se faltar permissão de execução no arquivo extraído, use as duas primeiras linhas abaixo. A terceira é uma alternativa para abrir em outra porta, após encerrar o servidor.

```sh
chmod u+x INICIAR_MOVE_MAC.command
./INICIAR_MOVE_MAC.command
```
```sh
sh ./INICIAR_MOVE_MAC.command --porta 5001
```

Se houver uma advertência do macOS, confira a origem e a revisão do arquivo. Para um item de procedência confirmada que o sistema reteve, siga a orientação da Apple para permitir **apenas aquele item** em Ajustes do Sistema → Privacidade e Segurança, se a opção estiver disponível. Em um Mac administrado, consulte o responsável. [Orientação oficial da Apple](https://support.apple.com/pt-br/102445).

**Para iniciar direto na avaliação.** No mesmo Terminal, use o bloco **macOS** do capítulo 9. A opção --help do inicializador prepara a venv sem iniciar a demonstração padrão.

<a id="cap05"></a>

# 5. Execução no Ubuntu e demais ambientes Linux compatíveis

1. Extraia o ZIP na sua pasta pessoal. Entre na pasta que contém README.md e use a opção do gerenciador de arquivos para abrir um terminal nessa pasta. Confirme que está no lugar correto.
```sh
pwd
ls INICIAR_MOVE_LINUX.sh
python3 --version
```
2. Se precisar instalar o Python, utilize o gerenciador de pacotes da sua distribuição ou peça ao administrador uma instalação nativa 3.12 ou 3.14 com venv e pip. No Ubuntu, se o módulo de criação da venv estiver ausente, confira o pacote python3-venv correspondente à instalação escolhida.
3. Se o arquivo perdeu a permissão de execução durante a extração, execute a primeira linha. Inicie pela segunda.
```sh
chmod u+x INICIAR_MOVE_LINUX.sh
./INICIAR_MOVE_LINUX.sh
```
4. Espere a preparação e crie as senhas solicitadas. Use o endereço exibido. Para encerrar, volte à janela e pressione Ctrl+C. Na próxima vez, volte à mesma pasta e use novamente ./INICIAR_MOVE_LINUX.sh. Os dados e senhas serão reutilizados.

**Porta alternativa.** Se a porta 5000 já estiver ocupada, escolha outra explicitamente. O exemplo usa a porta 5001 e permite abrir o navegador manualmente.
```sh
./INICIAR_MOVE_LINUX.sh --porta 5001 --sem-navegador
```
Abra [o endereço alternativo](http://127.0.0.1:5001/entrar). Uma porta diferente altera o endereço de acesso. Para ter outro conjunto de dados, crie um cenário independente conforme o capítulo 9.

**Escolha de interpretador.** Se existirem várias versões, obtenha o caminho do Python desejado e defina MOVE_PYTHON na chamada inicial. Exemplo para um python3.12 já instalado:
```sh
MOVE_PYTHON="$(command -v python3.12)" sh ./INICIAR_MOVE_LINUX.sh
```
A preparação confere a venv existente. Se a instalação tiver sido movida ou copiada de outro sistema, preserve a pasta antiga e utilize a recuperação do capítulo 20.

<a id="cap06"></a>

# 6. Execução no Windows

1. Instale Python nativo 3.12 ou 3.14 a partir do [distribuidor oficial](https://www.python.org/downloads/windows/). Abra um Prompt de Comando novo e confira **py -3.14 --version** ou **py -3.12 --version**, conforme a instalação. Se usar o executável python diretamente, confira **python --version**.
2. No Explorador de Arquivos, clique com o botão direito no ZIP, selecione **Extrair tudo** e escolha uma pasta privada local em NTFS. Uma pasta própria sob %LOCALAPPDATA% é uma opção. Abra a pasta interna onde aparece INICIAR_MOVE_WINDOWS.cmd.
3. Dê dois cliques no arquivo .cmd. Para manter as mensagens à vista, também pode digitar **cmd** na barra de endereço dessa pasta, pressionar Enter e executar o primeiro bloco. No PowerShell, use o segundo.
```bat
INICIAR_MOVE_WINDOWS.cmd
```
```powershell
.\INICIAR_MOVE_WINDOWS.cmd
```
4. O inicializador prioriza MOVE_PYTHON quando definido. Em seguida, procura a venv existente, py -3.14, py -3.12 e o comando python. Cria .venv\Scripts\python.exe e instala as dependências do Windows. Escolha as senhas e abra a URL mostrada. Ctrl+C no terminal encerra o servidor. Para reabrir, execute o mesmo .cmd.

**Selecionar um Python já instalado.** Exemplo em PowerShell, na primeira preparação. Use a série disponível.
```powershell
$env:MOVE_PYTHON = py -3.12 -c "import sys; print(sys.executable)"
.\INICIAR_MOVE_WINDOWS.cmd --help
```
**Porta alternativa pelo CMD.**
```bat
INICIAR_MOVE_WINDOWS.cmd --porta 5001
```
Um aviso de acesso negado exige conferir se sua conta pode usar a pasta privada e suas permissões NTFS. Uma unidade FAT/exFAT ou compartilhada pode não oferecer as listas de controle de acesso necessárias. Guarde os dados originais e siga o diagnóstico do capítulo 20. A matriz usou Windows Server 2025 x64. A ficha do capítulo 21 registra ensaios particulares em Windows 10 ou 11.

<a id="cap07"></a>

# 7. Execução no Android com Termux

O Termux oferece um terminal e um Python que executam no próprio Android. O mesmo código do MOVE inicia o servidor no aparelho e o navegador abre a interface local. Este procedimento destina-se a Android 15 ou superior. Dispensa root, distribuição intermediária e criação de um aplicativo APK do MOVE.

1. Instale o Termux por um dos [canais indicados pelo projeto Termux](https://github.com/termux/termux-app#installation), por exemplo F-Droid. Use uma única origem para o aplicativo e eventuais complementos. Abra o Termux, atualize a lista dos pacotes, revise a atualização e instale os pré-requisitos.
```sh
pkg update
pkg upgrade
pkg install python python-pip python-ensurepip-wheels
pkg install clang termux-tools unzip
python --version
```
Python executa o programa. pip instala suas bibliotecas. O pacote de wheels do ensurepip fornece material para preparar o pip da venv. O clang permite compilar MarkupSafe para a ABI do Android. termux-tools fornece utilitários de integração, inclusive abertura de URL quando disponível. unzip extrai o arquivo.
2. Baixe o ZIP do capítulo 2 e, no aplicativo Arquivos, dê a ele o nome **MOVE-2.zip** na pasta Downloads. No Termux, solicite acesso ao armazenamento e autorize o pedido do Android.
```sh
termux-setup-storage
ls "$HOME/storage/downloads/MOVE-2.zip"
```
3. Na primeira extração, escolha um nome de pasta novo. O comando abaixo só extrai se conseguir criar essa pasta. Entre na única pasta interna que corresponde ao arquivo oficial e inicie.
```sh
destino="$HOME/move-aula"
arquivo="$HOME/storage/downloads/MOVE-2.zip"
mkdir "$destino" && unzip "$arquivo" -d "$destino"
cd "$HOME"/move-aula/sistema-estacionamento-poo-*
sh INICIAR_MOVE_ANDROID.sh
```
O armazenamento compartilhado serve para transferir o ZIP. A venv, as permissões privadas, os executáveis e os arquivos de trava dependem do sistema de arquivos interno do Termux. Mantenha o projeto extraído sob $HOME.
4. Crie as senhas no Termux. Se o aplicativo oferecer escolha de navegador, selecione Chrome, ou cole nele o endereço indicado. Mantenha o Termux em execução. Para encerrar, volte a ele e use a tecla **CTRL** da barra extra seguida de **c**. Para reabrir, repita apenas as duas últimas linhas do bloco anterior.
5. **Tablet:** em paisagem, confira a área disponível para filtros e tabela. Em retrato, use o menu responsivo e role até a ação de confirmação. **Smartphone:** em retrato, selecione a placa e os filtros por toque. Se o teclado cobrir um botão, recolha-o e role o formulário. Ao girar para paisagem, confira novamente a seleção antes de confirmar. Alterne entre navegador e Termux pelo seletor de aplicativos do Android. Se o sistema interromper o processo em segundo plano, reabra o mesmo cenário.

<a id="cap08"></a>

# 8. Demonstração padrão

Os quatro inicializadores preparam a mesma demonstração. Ao iniciar pela primeira vez, a tela Gestão mostra **200 vagas, 197 livres, zero reservadas e três ocupadas**. Há um carro AV1 na vaga 002, uma moto AM2 na 005 e uma moto NM4 na 001. Lia Vale, cliente VIP, é titular de AV1 e AM2. O histórico contém saídas anteriores, que somam R$ 40,00 de faturamento inicial.

Abra [http://127.0.0.1:5000/entrar](http://127.0.0.1:5000/entrar) no equipamento que executa o MOVE. O endereço 127.0.0.1, chamado loopback, sempre aponta para o próprio aparelho. 5000 identifica a porta do servidor e /entrar é a página de acesso. Para acessar o servidor desse computador a partir de um celular, use o procedimento do capítulo 17.

| Instância | Pasta que guarda os dados | Primeira abertura |
|---|---|---|
| Demonstração padrão · 5000 | .move-demonstracao na pasta extraída | Um dos quatro inicializadores gera o histórico inicial e as contas. |
| Avaliação inteligente · 5012 | MOVE-avaliacao-200 no local indicado no capítulo 9 | O módulo cria as três reservas e as autorizações fictícias. |
| Depuração · 5013 | MOVE-depuracao-200 no local configurado no capítulo 15 | Mesmo gerador inteligente em uma pasta própria para o depurador. |

O faturamento muda ao concluir saídas. Reservar, entrar e sair também modificam as contagens. Se elas forem diferentes numa reabertura, consulte as reservas e o histórico antes de interpretar o resultado. Um segundo uso conserva as operações da sessão anterior.

<a id="cap09"></a>

# 9. Cenário inteligente de avaliação

Use este cenário para demonstrar vagas protegidas, motorização, carregadores e benefício VIP. Na primeira abertura, confirme **194 livres, três reservadas e três ocupadas**. HB200 é híbrido plug-in com reserva elétrica na 120. CM200 tem reserva VIP na 016. CB3 tem reserva comum na 015. EV200 é elétrico, possui autorização fictícia para passageiro PcD e está disponível para o exercício na 177. O carregador 176 encontra-se indisponível.

### Primeira criação

Abra um terminal na pasta do projeto extraído. Execute o bloco do seu sistema. A primeira linha prepara a venv. O diretório pai dos dados deve existir e ser gravável. O último componente **MOVE-avaliacao-200 deve estar ausente** na criação com --novo. O módulo preserva um destino já existente e informa o conflito. Use uma pasta nova para repetir a aula desde o começo.

**macOS · Intel ou Apple Silicon**
```sh
sh ./INICIAR_MOVE_MAC.command --help
pasta="$HOME/MOVE-avaliacao-200"
./.venv/bin/python -B -m web.cenario_inteligente "$pasta" --novo --porta 5012
```
**Ubuntu e Linux**
```sh
sh ./INICIAR_MOVE_LINUX.sh --help
pasta="$HOME/MOVE-avaliacao-200"
./.venv/bin/python -B -m web.cenario_inteligente "$pasta" --novo --porta 5012
```
**Windows · PowerShell**
```powershell
.\INICIAR_MOVE_WINDOWS.cmd --help
$pasta = Join-Path $env:LOCALAPPDATA 'MOVE-avaliacao-200'
$py = '.\.venv\Scripts\python.exe'
& $py -B -m web.cenario_inteligente $pasta --novo --porta 5012
```
**Android · Termux, a partir da pasta privada extraída**
```sh
sh INICIAR_MOVE_ANDROID.sh --help
pasta="$HOME/MOVE-avaliacao-200"
./.venv/bin/python -B -m web.cenario_inteligente "$pasta" --novo --porta 5012
```
Ao receber a solicitação, escolha as senhas para as três contas desta pasta. O módulo informa a URL. Abra [o login na porta 5012](http://127.0.0.1:5012/entrar) no navegador do mesmo aparelho. Nesse modo a abertura do navegador é manual.

### Reabertura do cenário inteligente

Encerre com Ctrl+C. Na próxima utilização, abra a mesma pasta de código e use o mesmo destino de dados. Omita --novo. Estes comandos funcionam em um terminal novo.

**macOS, Linux ou Termux**
```sh
pasta="$HOME/MOVE-avaliacao-200"
./.venv/bin/python -B -m web.cenario_inteligente "$pasta" --porta 5012
```
**Windows · PowerShell**
```powershell
$pasta = Join-Path $env:LOCALAPPDATA 'MOVE-avaliacao-200'
& '.\.venv\Scripts\python.exe' -B -m web.cenario_inteligente $pasta --porta 5012
```
O módulo aceita a pasta, --novo e --porta. Usa loopback e recusa 5000. Escolha uma porta livre entre 1 e 65535. As autorizações fictícias valem 365 dias a partir da criação.

<a id="cap10"></a>

# 10. Contas demonstrativas e autenticação

O terminal informa o nome da conta antes de cada senha. Escolha uma senha exclusiva de **12 a 256 caracteres**, digite-a e repita. Nem os caracteres nem os asteriscos precisam aparecer durante a digitação. A senha de uma conta vale para a pasta de dados em que ela foi criada. Guarde-a de modo privado.

| Nome de usuário | Como usar |
|---|---|
| master.demo | Selecione Gestão ou Cliente no login. Depois de entrar, abra o seletor de ambiente no cabeçalho para alternar na mesma aba. Em Cliente, o titular é Lia Vale. |
| gestao.demo | Abre a área administrativa. Nesta demonstração o provisionamento também concede vínculo explícito ao portal pessoal de Lia. |
| cliente.demo | Acessa exclusivamente o portal pessoal de Lia, com veículos, reservas e histórico próprios. |

![Controle de escolha de ambiente na página real de login, com Gestão selecionada](figuras/02-login.png)

*Figura 2. Escolha inicial na página de login. A Gestão está selecionada para a apresentação. O servidor confere se a conta pode acessar esse ambiente.*

Com a Master, use o controle no cabeçalho para acessar **MOVE Cliente** ou **MOVE Gestão** na mesma aba. O papel de acesso autoriza ações no servidor. A categoria comercial determina tarifas e benefícios. Ao terminar, selecione **Sair**.

<a id="cap11"></a>

# 11. Portal MOVE Gestão

**Visão geral e mapa.** Observe a capacidade, as vagas livres, as reservas, as ocupações, os pagamentos aguardando saída e o faturamento. Ocupação física conta vagas com veículo. Indisponibilidade para uma nova utilização conta ocupadas mais reservadas. Na distribuição desta edição, livres + reservadas + ocupadas = 200. Um carregador fora de serviço restringe a recarga mesmo quando a vaga está fisicamente vazia.

![Mapa real da Gestão com filtros e cartões de vaga](figuras/08-mapa.png)

*Figura 3. Mapa da Gestão filtrado pelo setor 09. A busca, os filtros e a quantidade de resultados permitem localizar uma vaga sem percorrer as 200 posições.*

O mapa organiza dez setores de vinte. Consulte um número ou combine setor, classificação, estado, carregador e destinação. Selecione o cartão para abrir o detalhe. As faixas permanentes são 001–116 comuns, 117–176 elétricas, 177–180 exclusivas PcD, 181–190 para idosos, 191–194 de acessibilidade adicional e 195–200 para gestantes ou pessoas com crianças de colo. Uma destinação VIP utiliza temporariamente uma vaga comum.

**Carregadores.** Busque 176. No detalhe, leia a situação do equipamento. A Gestão pode alterar a disponibilidade simulada. Para reproduzir o roteiro, preserve o estado inicial. Uma falha durante uma estadia permite concluir a utilização regularmente.

![Detalhe real da vaga elétrica 176 e situação do equipamento](figuras/03-carregador-176.png)

*Figura 4. O estado da vaga e o do carregador aparecem separadamente no detalhe da Gestão.*

### Cadastros, entrada e saída

| Tarefa | Percurso na Gestão | Conferência antes de confirmar |
|---|---|---|
| Cadastrar cliente | Clientes → formulário de cadastro → nome e categoria → confirmar. Abra a ficha. | Use o UUID para distinguir homônimos. |
| Registrar e vincular veículo | Veículos → cadastrar tipo, placa, modelo e motorização. Vincule na ficha do cliente ou do veículo elegível. | Confira placa e UUID. Registros antigos podem indicar motorização desconhecida. |
| Conferir ou revogar autorização | Na ficha do cliente, identifique veículo, grupo, beneficiário, forma de conferência e validade. Para revogar, selecione o registro correspondente. | Use dados fictícios. Uma autorização revogada pode exigir cancelamento e nova reserva. |
| Inspecionar reserva e registrar entrada | No mapa, abra a vaga. Em Registrar entrada, selecione titular e placa, escolha a vaga, revise e confirme. | A reserva precisa corresponder àquela placa. Em vaga protegida confirme a presença do beneficiário. |
| Cobrar e concluir saída | Estadias ativas → preparar saída → duração → consultar cobrança → revisar → confirmar pagamento simulado → concluir saída. | Use o ID original. O pagamento mantém a ocupação. Com valor definitivo zero, conclua a saída isenta. |
| Conferir resultado | Histórico → selecionar estadia. Relatórios → verificar saídas, ocupação e faturamento. | A receita da estadia entra no faturamento após a conclusão da saída. |

<a id="cap12"></a>

# 12. Portal MOVE Cliente

**Começar com cadastro próprio.** Na página de login, escolha **Criar conta**. Informe nome fictício, usuário, senha e confirmação. O cadastro cria um titular próprio da categoria Comum. Entre no portal e abra **Veículos**. Cadastre tipo, placa, modelo e motorização. Repita com outra placa para vincular mais de um veículo à mesma pessoa. Uma conta recém-criada começa com seus próprios dados. Para usar os veículos já preparados de Lia, entre com uma das contas autorizadas do capítulo 10.

**Fazer uma reserva.** Em **Disponibilidade**, escolha o veículo antes da vaga. Use os filtros ou o número e clique em consultar. Leia o cartão, abra-o e confirme a reserva. Para cancelar, localize a reserva correta na lista e confira placa e número. O cancelamento libera a posição.

| Desejo | Condições e exemplo |
|---|---|
| Reserva comum | Use um veículo próprio disponível e uma vaga comum livre. |
| Recarga | Escolha um elétrico ou híbrido plug-in e equipamento operacional. A reserva existente da HB200 na 120 ilustra o resultado. |
| Vaga protegida | É necessária conferência fictícia vigente para aquele contexto de uso. EV200 pode reservar a 177 no cenário inteligente. A Gestão ainda verificará a presença na entrada. |
| Benefício VIP | Com categoria VIP ou Mensalista, marque a solicitação de destinação VIP em vaga comum. A destinação acompanha a reserva e a entrada, terminando ao cancelar ou sair. |

![Seleção real de EV200 e resultado da consulta da vaga 177](figuras/04-reserva-177.png)

*Figura 5. O portal Cliente apresenta a vaga 177 para o contexto escolhido. Leia o resultado da busca e as condições antes de confirmar.*

### Utilizações, comprovantes e categoria

Em **Estadias** acompanhe entradas próprias e pagamentos confirmados. Em **Meu histórico**, abra a estadia concluída e seu comprovante acadêmico. A impressão usa o diálogo do navegador. A autorização do portal limita a leitura ao titular da entrada original.

Em **Tarifas e benefícios**, escolha a mudança de categoria, revise o destino e o valor e, se desejar, confirme a compra simulada. O efeito comercial começa nas próximas entradas. A categoria histórica de uma estadia em andamento continua a mesma mesmo que a pessoa mude de categoria.

| Transição | Valor da operação |
|---|---|
| Adesão à categoria Comum | R$ 0,00. A estadia utiliza a tarifa integral por hora. |
| Comum → VIP | R$ 250,00. Próximas estadias têm desconto de 50%. |
| VIP → Mensalista | R$ 250,00 de diferença. Próximas estadias ficam isentas por utilização. |
| Comum → Mensalista | R$ 500,00. |
| Redução de categoria | Gratuita, sem reembolso da diferença. |

![Revisão real da compra simulada da categoria Mensalista](figuras/07-compra.png)

*Figura 6. A revisão exibe a origem, o destino e o preço da mudança. A operação é simulada e avulsa, sem movimentação bancária ou renovação automática.*

<a id="cap13"></a>

# 13. Roteiro integrado para o professor

Comece em um cenário inteligente recém-criado. Preserve a categoria VIP de Lia até a etapa 19. Para cada operação, observe quem pode executá-la, qual objeto muda de estado e o que continua registrado no outro portal.

| Passo | Ação | Resultado esperado |
|---|---|---|
| 01 | Na porta 5012, entre como master.demo e escolha Gestão. | A visão administrativa abre na mesma instância que o Cliente utilizará. |
| 02 | Abra Mapa de vagas e consulte os setores. | 200 posições, dez setores, 194 livres, três reservadas e três ocupadas. |
| 03 | Busque a vaga 176 e abra seu detalhe. | O carregador está indisponível. A existência do equipamento independe da ocupação. |
| 04 | No cabeçalho, alterne para MOVE Cliente. | Abre o portal pessoal de Lia Vale na mesma aba. |
| 05 | Em Disponibilidade, selecione EV200 e procure 177. | A placa tem conferência fictícia vigente para passageiro PcD. A posição aparece como reservável. |
| 06 | Abra o cartão da vaga e confirme a reserva. | EV200 → 177 aparece nas reservas próprias. Há 193 livres, quatro reservadas e três ocupadas. |
| 07 | Volte à Gestão e abra Registrar entrada. Selecione Lia pelo cadastro. | O operador pode consultar os veículos vinculados ao UUID da titular. |
| 08 | Selecione EV200, depois HB200 e volte a EV200. | EV200 oferece a reserva 177. HB200 oferece a 120. Duas placas da mesma titular conservam reservas distintas. |
| 09 | Escolha 177, revise e marque a presença do beneficiário. | O contexto da entrada inclui a conferência de presença para o mesmo veículo. |
| 10 | Confirme a entrada. Anote o ID mostrado. | 177 passa a ocupada. Há 193 livres, três reservadas e quatro ocupadas. |

![Conferência da presença no formulário real de entrada](figuras/05-presenca.png)

*Figura 7. A confirmação de presença integra a revisão da entrada. A placa e a autorização são revalidadas no servidor.*

### Da tarifa ao comprovante

| Passo | Ação | Resultado esperado |
|---|---|---|
| 11 | Na estadia recém-aberta, escolha Preparar saída. Informe 1,225 hora e consulte. | Carro aplica R$ 10,00/h, gerando R$ 12,25 de tarifa-base. |
| 12 | Confira a categoria VIP e abra Revisar pagamento. | A metade exata é R$ 6,125. A cobrança definitiva arredondada é R$ 6,13, ou 613 centavos. Os valores da tela usam duas casas. |
| 13 | Confirme o pagamento simulado. | A confirmação pertence ao ID anotado. A permanência continua aberta. |
| 14 | Confira o detalhe e a fila de pagamentos. | EV200 continua na 177. Ocupação e faturamento permanecem iguais aos da entrada. |
| 15 | Conclua a saída paga. | A vaga volta a livre. Há 194 livres, três reservadas e três ocupadas. A receita de estadias passa de R$ 40,00 a R$ 46,13. |
| 16 | Alterne para Cliente → Meu histórico → estadia do EV200 → comprovante. | O recibo acadêmico registra a utilização VIP e o total de R$ 6,13. |
| 17 | Em Disponibilidade, localize CM200 na 016 e cancele a reserva. | A vaga comum perde a destinação VIP. Há 195 livres, duas reservadas e três ocupadas. |
| 18 | Em Veículos, cadastre duas placas novas, por exemplo AULA21 e AULA22, com tipo, modelo e motor. | As duas aparecem vinculadas a Lia. |
| 19 | Em Tarifas e benefícios, revise e confirme VIP → Mensalista. | Compra avulsa simulada de R$ 250,00. A categoria dos registros anteriores permanece VIP. |
| 20 | Volte à Gestão → Relatórios. | O faturamento das saídas continua em R$ 46,13. A compra comercial e a receita das estadias são registros distintos. |

![Resumo financeiro do comprovante pessoal do EV200](figuras/06-comprovante.png)

*Figura 8. Resultado da consulta real no portal pessoal. O ID atribuído neste percurso foi 38. A estadia 22 é outra utilização, conhecida pela fixture histórica.*

**POO observável.** A vaga protegida decide a elegibilidade a partir do contexto. A reserva associa placa e titular. A Estadia delega a tarifa ao veículo e o valor ao cliente da entrada. O comprovante apresenta esse resultado persistido.

<a id="cap14"></a>

# 14. Interface terminal

O terminal oferece um menu textual local. Na raiz do projeto, com a venv ativa, use o comando abaixo. Sem configuração explícita, o caminho padrão do histórico é historico.json na raiz do projeto. Para examinar a mesma demonstração usada na web, encerre seu servidor com Ctrl+C e aponte para o histórico existente como nos exemplos desta seção.

```sh
python -B main.py
```

| Opção | Ação e informação solicitada |
|---|---|
| 1 | Cadastro e entrada rápida de compatibilidade. Informe tipo, placa, modelo e vaga comum apta ao fluxo. |
| 2 | Retirar por vaga no fluxo de compatibilidade. Informe número e horas. |
| 3 | Exibir o relatório com ocupação, reservas, capacidade e faturamento. |
| 4 | Salvar o histórico e sair do menu. Use esta opção para o encerramento normal. |
| 5 | Cadastrar veículo por tipo, placa e modelo. |
| 6 | Estacionar veículo já cadastrado por placa e número de vaga. |
| 7 | Retirar por placa no fluxo de compatibilidade, informando as horas. |
| 8 | Consultar um setor de 1 a 10, com a situação de até vinte vagas. |
| 9 | Cadastrar cliente fictício e obter o UUID, seu identificador único. |
| 10 | Cadastrar veículo com motorização. |
| 11 | Vincular placa cadastrada ao UUID de cliente. |
| 12 | Conferir autorização fictícia para um titular, veículo, beneficiário e validade. |
| 13 | Revogar a autorização pelo UUID e número da autorização. |
| 14 | Reservar por titular, placa e vaga. Indicar se solicita destinação VIP. |
| 15 | Cancelar por titular, número da vaga e identificador da reserva. |
| 16 | Registrar entrada identificada por placa, número e UUID. Informar presença do beneficiário quando pertinente. |
| 17 | Atualizar o estado operacional do carregador de uma vaga elétrica. |
| 18 | Consultar cobrança por placa e duração decimal. Escolher p para pagamento simulado, s para saída ou voltar. |
| 19 | Consultar clientes, frota e reservas. Use para obter identificadores antes de operar. |
| 20 | Simular mudança de categoria por UUID, escolher destino, conferir preço e confirmar. |

### Compartilhar o histórico com segurança

Use um terminal dedicado. Verifique se historico.json já existe no destino desejado. A variável MOVE_HISTORICO aponta para o arquivo, incluindo seu nome. Para a demonstração padrão, substitua o caminho pela pasta .move-demonstracao da cópia utilizada. A trava impede abrir simultaneamente servidor e terminal sobre o mesmo histórico.

**Bash · Linux, macOS ou Termux**
```sh
pasta="$HOME/MOVE-avaliacao-200"
MOVE_HISTORICO="$pasta/historico.json" ./.venv/bin/python -B main.py
```
**Windows · Prompt de Comando (CMD)**
```bat
set "MOVE_HISTORICO=%LOCALAPPDATA%\MOVE-avaliacao-200\historico.json"
.venv\Scripts\python.exe -B main.py
set "MOVE_HISTORICO="
```
**Windows · PowerShell**
```powershell
$anterior = $env:MOVE_HISTORICO
try {
    $pasta = Join-Path $env:LOCALAPPDATA 'MOVE-avaliacao-200'
    $env:MOVE_HISTORICO = Join-Path $pasta 'historico.json'
    & '.\.venv\Scripts\python.exe' -B main.py
} finally {
    $env:MOVE_HISTORICO = $anterior
}
```
Para uma observação sem operações comerciais, digite **3** para o relatório, **8** e depois **9** para listar o setor que contém a 176 e **4** para salvar e sair. Em uma entrada protegida, use a opção 16. Para uma estadia identificada, use a opção 18 e acompanhe separadamente o pagamento e a conclusão da saída.

<a id="cap15"></a>

# 15. Execução e inspeção pelo VS Code

Um depurador permite pausar uma operação em uma linha do programa e observar os objetos em memória. Para a aula, use uma terceira pasta de dados, **MOVE-depuracao-200**, e a porta **5013**. O procedimento a seguir usa o VS Code para computador.

1. Instale o [Visual Studio Code](https://code.visualstudio.com/download). Abra **File → Open Folder** e selecione a pasta que contém main.py. Confira a origem do download antes de conceder confiança ao workspace para executar o projeto.
2. Em **Extensions**, instale **Python** e **Python Debugger**, ambas publicadas pela Microsoft. Em **View → Command Palette**, escolha **Python: Select Interpreter**. Se necessário indique .venv/bin/python no macOS/Linux ou .venv\Scripts\python.exe no Windows. Prepare antes a venv pelo inicializador com --help.
3. Abra **Terminal → New Terminal**. Confira o executável, a versão e a instalação do Flask. Se o caminho não apontar para esta cópia, selecione novamente o interpretador e abra um novo terminal integrado, ou execute a linha com o caminho explícito da venv.
```sh
python -c "import sys, flask; print(sys.executable); print(sys.version)"
```
4. Abra **Run and Debug** e escolha a configuração no seletor superior. Na máquina Ubuntu do acadêmico já existem duas opções no arquivo .vscode/launch.json. Preserve essa configuração. Para uma pasta recém-extraída, use o modelo da página seguinte quando o arquivo estiver ausente.
5. Em **MOVE 2.0 - Criar cenário de depuração**, pressione F5 uma vez, com destino novo. Defina as três senhas no terminal integrado e abra [o login de depuração](http://127.0.0.1:5013/entrar). Entre na Gestão. Encerre com Ctrl+C no terminal ou com o botão de parada do depurador.
6. Para continuar nos mesmos dados, selecione **MOVE 2.0 - Depurar** e pressione F5. Use a porta 5013 no navegador. Se também estiver usando a avaliação 5012 no mesmo computador, feche uma sessão antes de abrir a outra ou use perfis de navegador independentes. Os dois cenários inteligentes usam o mesmo nome de cookie no mesmo host.

### Configuração para uma cópia nova

O ZIP do checkpoint inclui os fontes, mas o launch.json da instalação do acadêmico é um recurso local. Na pasta extraída use Run and Debug → criar launch.json, ou crie a pasta .vscode e o arquivo launch.json. Copie este JSON em uma configuração nova. Ele utiliza o interpretador selecionado no editor. As substituições do Windows apontam para uma pasta privada no perfil do usuário.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "MOVE 2.0 - Criar cenário de depuração",
      "type": "debugpy", "request": "launch",
      "module": "web.cenario_inteligente", "cwd": "${workspaceFolder}",
      "console": "integratedTerminal", "justMyCode": true,
      "args": ["${env:HOME}/MOVE-depuracao-200", "--novo", "--porta", "5013"],
      "windows": {
        "args": ["${env:USERPROFILE}/MOVE-depuracao-200",
                 "--novo", "--porta", "5013"]
      }
    },
    {
      "name": "MOVE 2.0 - Depurar",
      "type": "debugpy", "request": "launch",
      "module": "web.cenario_inteligente", "cwd": "${workspaceFolder}",
      "console": "integratedTerminal", "justMyCode": true,
      "args": ["${env:HOME}/MOVE-depuracao-200", "--porta", "5013"],
      "windows": {
        "args": ["${env:USERPROFILE}/MOVE-depuracao-200",
                 "--porta", "5013"]
      }
    }
  ]
}
```
No macOS e no Linux, HOME é a pasta pessoal. No Windows, USERPROFILE indica o perfil da conta. A pasta de depuração deste exemplo no Windows é diferente da pasta de avaliação em LOCALAPPDATA. Guarde o arquivo de configuração local sem senhas ou caminhos pessoais absolutos.

### Demonstração ao vivo da cobrança

1. Abra [model/estadia.py na linha 60](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L60). Clique à esquerda do número ou pressione **F9** para instalar o ponto de interrupção. A linha é **base = self.veiculo.calcular_tarifa(horas)**.
2. Na porta 5013, repita a reserva e a entrada de EV200 do capítulo 13. Peça a cobrança de 1,225 hora. Para restringir a parada a esse carro, use um breakpoint condicional com a expressão abaixo. Em reconstruções de histórico, métodos do domínio também podem ser chamados em outras requisições.
```python
self.veiculo.placa == "EV200"
```
3. A seta de execução indica a **próxima linha**. Antes da linha 60, use **Variables** para expandir self, veiculo e cliente. Em **Watch**, adicione horas, self.veiculo.placa e self.cliente.categoria. Em **Call Stack**, selecione os quadros para ver quem solicitou o cálculo. Um valor local como base só existe após executar sua atribuição.
4. Use **F11** na linha 60 para entrar no método de Carro. **Shift+F11** retorna ao chamador. **F10** avança sem entrar na chamada. Após executar a linha 61, compare base e devido. Após a 64, inspecione centavos. O resultado esperado para EV200 VIP é 613. **F5** retoma a execução e permite que o navegador receba a página.
5. **F9** remove o breakpoint na linha selecionada. Pare a sessão pelo botão de parada ou encerre o servidor no terminal. Em teclados multimídia do Mac, pode ser necessário segurar **fn** junto à tecla de função.

### Pontos de parada no domínio e na apresentação

Escolha o trecho que corresponde à ação da aula. Ative um ponto por vez para acompanhar a chamada com clareza. As linhas a seguir referem-se à revisão do capítulo 2.

| Observar | Arquivo e linha executável no checkpoint | Ação que chega ao trecho |
|---|---|---|
| Construção e composição | model/vaga.py, 180 e 123 | Inicializar ou reconstruir. A fábrica cria a vaga e a vaga elétrica cria o carregador. |
| Ocupação encapsulada | model/vaga.py, 91 | Registrar entrada. Inspecione o estado antes de ocupar. |
| Despacho de elegibilidade | model/vaga.py, 66, 133 e 145 | Validar o uso. Entre em restricao para ver o método da classe concreta. |
| Reserva e cancelamento | model/vaga.py, 80 e 86 | Confirmar uma reserva e depois cancelá-la. Observe a referência interna antes e depois. |
| Motorização | model/veiculo.py, 14 | Cadastrar ou reconstruir um veículo. Observe o atributo de motorização. |
| Tarifa, categoria e centavos | model/carro.py, 8 · model/cliente_vip.py, 9 · model/estadia.py, 60–65 | Consultar cobrança. O tipo de veículo calcula a base, depois a categoria comercial calcula o devido. |
| Categoria histórica | model/estacionamento.py, 258 e 106–107 | Abrir uma estadia e depois mudar a categoria. A estadia mantém o cliente que recebeu na entrada. |
| Reconstrução do JSON | model/estacionamento.py, 461, 465 e 468 | Reabrir ou consultar. Veja o evento lido e o agregado sendo reconstruído. |
| Objetos de apresentação | web/apresentacao.py, 31 e 61 (PaginaVagas.filtrar) · web/consultas_pessoais.py, 19 (historico) | Abrir o painel, filtrar o mapa e consultar histórico pessoal. Veja as projeções que os templates recebem. |

O depurador Python inspeciona o lado do servidor. Para observar ControleTema e ControleSubmissao, abra as ferramentas de desenvolvimento do navegador em **Sources/Fontes**, localize web/static/js/controles.js e marque uma linha executável antes de interagir com a página. Os templates Jinja produzem o HTML que o navegador recebe. O relato do acadêmico confirma a inicialização do cenário de depuração, a abertura do navegador, o login na Gestão e a configuração do breakpoint. A inspeção integral dos objetos no VS Code permanece como exercício de aula.

<a id="cap16"></a>

# 16. Testes automatizados

Depois de preparar a venv, abra um terminal na pasta que contém tests. O primeiro comando descobre os métodos de teste e escreve seus resultados. O segundo procura incompatibilidades entre as bibliotecas instaladas. Estes comandos usam o nome python quando ele já aponta para a venv.
```sh
python -B -m unittest discover -s tests -v
python -m pip check
```
Para selecionar o interpretador sem ativação, no Linux, macOS ou Termux use:
```sh
./.venv/bin/python -B -m unittest discover -s tests -v
./.venv/bin/python -m pip check
```
No Windows, estes comandos funcionam no CMD e no PowerShell:
```bat
.\.venv\Scripts\python.exe -B -m unittest discover -s tests -v
.\.venv\Scripts\python.exe -m pip check
```
Ao final, procure **Ran 213 tests** e **OK**. Para as dependências, espere **No broken requirements found**. Em caso de falha, registre o nome do método, o interpretador e a primeira mensagem de erro correspondente.

| Ambiente do GitHub Actions | Python 3.12 | Python 3.14 |
|---|---|---|
| Ubuntu x64 | 213/213 | 213/213 |
| Ubuntu ARM64 | 213/213 | 213/213 |
| Windows Server 2025 x64 | 213/213 | 213/213 |
| macOS Intel | 213/213 | 213/213 |
| macOS Apple Silicon | 213/213 | 213/213 |

São os mesmos 213 métodos em dez configurações. A matriz também prepara o ambiente a partir de um arquivo extraído e ensaia a distribuição. Os dois jobs macOS com Python 3.12 incluem testes no Chrome e perfis móveis pelo WebKit. Mutação, cobertura e desempenho da campanha histórica têm escopo e checkpoint próprios. Os indicadores dessa campanha não medem automaticamente o código desta edição. [Execução da matriz](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178).

<a id="cap17"></a>

# 17. Acesso pela rede privada

**Executar no aparelho** significa que seu Python e seu navegador usam a mesma instalação. No Android, por exemplo, Termux e Chrome se comunicam por 127.0.0.1, sem outro computador. **Acessar pela rede** significa que apenas o computador hospedeiro executa o servidor. O telefone ou tablet usa seu navegador e os dados da instância do hospedeiro.

Para uma demonstração padrão em uma rede privada confiável, obtenha nas configurações de Wi-Fi ou Ethernet o IPv4 atribuído ao hospedeiro. Os endereços aceitos pertencem às faixas 10.x.x.x, 172.16.x.x a 172.31.x.x e 192.168.x.x. Os exemplos usam **192.168.1.23** apenas para mostrar a sintaxe. Substitua-o pelo endereço real de uma interface desse computador. Encerre a execução anterior antes de reusar seus dados.

```sh
./INICIAR_MOVE_LINUX.sh --rede-privada 192.168.1.23 --porta 5001
```
```sh
sh ./INICIAR_MOVE_MAC.command --rede-privada 192.168.1.23 --porta 5001
```
```bat
.\INICIAR_MOVE_WINDOWS.cmd --rede-privada 192.168.1.23 --porta 5001
```

Mantenha o terminal visível. No segundo dispositivo, conectado à mesma rede, abra a URL impressa, por exemplo http://192.168.1.23:5001/entrar. O fluxo ocorre por HTTP sem criptografia. Utilize exclusivamente contas e dados fictícios, em rede controlada. Ao terminar, pressione Ctrl+C no hospedeiro.

A ativação por --rede-privada pertence à demonstração padrão. O módulo inteligente e a configuração de depuração aqui descrita só escutam em 127.0.0.1. Se a instituição isolar os dispositivos da rede, conduza a avaliação no próprio hospedeiro ou execute o MOVE nativamente no tablet. Mantenha as proteções da rede. Esta edição não ensaiou conectividade entre aparelhos por Wi-Fi.

<a id="cap18"></a>

# 18. Persistência, segurança e preservação dos dados

| Local ou arquivo | Conteúdo e cuidado |
|---|---|
| .venv na pasta extraída | Interpretador isolado e dependências locais. Recrie no sistema de destino quando necessário. |
| .move-demonstracao | Dados da demonstração padrão. O manifesto cenario.json identifica a pasta preparada. |
| MOVE-avaliacao-200 e MOVE-depuracao-200 | Pastas independentes com manifesto inteligente.json. O nome e a localização vêm do comando ou do depurador. |
| historico.json | Eventos operacionais usados para reconstruir veículos, estadias, reservas, pagamentos e alterações comerciais. Preserve os identificadores e a ordem. |
| contas.json | Identidades e hashes de senha scrypt. O hash verifica uma senha informada. Trate este arquivo como privado. |
| sessao.key e sessoes.json | Chave local para a sessão e registros usados no controle de sessões. Proteja esses arquivos junto com o restante da pasta. |
| Arquivos .lock | Permitem que processos coordenem o acesso. A simples presença do arquivo pode continuar após a execução. |
| Modo operacional avançado | Por padrão usa historico.json na raiz e a pasta instance para os arquivos web. MOVE_HISTORICO, MOVE_DADOS e MOVE_CONTAS configuram caminhos conforme a aplicação. Os inicializadores didáticos apontam para as demonstrações. |

**Fazer uma cópia consistente.** Encerre servidor e terminal que utilizem a pasta. Faça uma cópia privada da pasta de dados completa, inclusive seu manifesto, para outro local protegido. Identifique o cenário e a data. Evite incluir essas pastas, a .venv ou arquivos de sessão em distribuições do código. No Windows use armazenamento privado NTFS. No Termux mantenha os dados de trabalho no armazenamento interno.

**Integridade.** O MOVE substitui arquivos de forma atômica por arquivo e usa travas entre processos. Uma operação envolvendo mais de um arquivo tem seu próprio procedimento de recuperação, como o cadastro público. Após uma resposta perdida, confira a estadia pelo ID e observe seu estado antes de tentar outra operação. Use o histórico e o comprovante como fontes de verificação. Evite duplicar um pagamento ou uma saída após uma interrupção.

<a id="cap19"></a>

# 19. Encerramento e reabertura

1. Termine ou cancele a revisão de formulário aberta. Se enviou uma operação e o resultado ficou incerto, consulte o estado da estadia original.
2. Faça logout no portal. Volte ao terminal que iniciou o servidor e pressione Ctrl+C. A conclusão é indicada pelo retorno ao prompt. Fechar só a aba do navegador deixa o processo servidor em execução.
3. No menu textual, utilize a opção 4 para salvar e sair. Aguarde a confirmação do salvamento antes de iniciar o servidor sobre o mesmo arquivo.
4. Reabra pelo mesmo inicializador, pelo comando inteligente sem --novo ou pela configuração **MOVE 2.0 - Depurar**, conforme a pasta de dados desejada. Abra a URL correspondente e autentique-se novamente quando solicitado.
5. Confira uma operação conhecida, por exemplo a reserva cancelada ou o comprovante da placa EV200. Uma nova sessão pode exigir novo login e nova revisão de um formulário. Os registros já confirmados podem ser consultados depois de reabrir.

**Teste de preservação feito nesta edição.** Em cópia limpa do ZIP, o cenário padrão respondeu na porta 5000 e o inteligente na 5012. Após Ctrl+C, ambos voltaram a responder com HTTP 200 em /entrar. Os conteúdos de historico.json, contas.json e sessao.key de cada cenário conservaram seus hashes nessa sequência de encerramento e reabertura sem operações de alteração.

<a id="cap20"></a>

# 20. Solução de problemas

**Índice por sintoma.** [Instalação, permissões e arquivos](#problemasinstalacao) · [Servidor, dados e login](#problemasdados) · [Depuração e navegador em espera](#problemasdepuracao).

<a id="problemasinstalacao"></a>

### Instalação, permissões e arquivos

| Sintoma | Causa provável | Como verificar | Solução segura |
|---|---|---|---|
| Python não encontrado | Interpretador ausente ou terminal antigo. | Confira python3 --version, py -3.12 --version ou python --version, conforme o sistema. | Instale Python nativo e abra outro terminal. Confira MOVE_PYTHON, se definido. |
| Versão incompatível | Série fora da faixa ou Rosetta no Mac. | Leia a versão e a arquitetura impressas. | Selecione Python nativo 3.12 ou 3.14. |
| Dependências não instalam | Conexão, fonte de pacotes ou compilador ausente. | Leia o primeiro erro do instalador. No Termux, confira clang e os pacotes do capítulo 7. | Corrija a origem dos pacotes ou instale o requisito faltante. Rode o inicializador novamente. |
| Venv rejeitada | A pasta foi movida ou veio de outro sistema, ou a instalação ficou incompleta. | Confira .venv/pyvenv.cfg e o executável correspondente ao seu sistema. | Com o MOVE encerrado, renomeie apenas .venv para um nome novo de backup e reabra. Preserve as pastas de dados. |
| Inicializador sem permissão | Bit executável perdido, pasta sem escrita ou bloqueio do sistema. | Confira o arquivo extraído e a origem do ZIP. | Em Unix use chmod u+x no inicializador ou sh conforme o capítulo da plataforma. No Windows confira as permissões da pasta. |
| Termux não acessa Downloads | Permissão pendente ou nome do ZIP diferente. | Use ls no caminho da etapa 7. | Execute termux-setup-storage, autorize e confira o nome do arquivo. |
| Termux recusa a pasta | O projeto está no armazenamento compartilhado ou em um link para ele. | Confira o diretório real com pwd -P. | Extraia o código em uma nova pasta sob $HOME e deixe os dados privados na área do aplicativo. |

<a id="problemasdados"></a>

### Servidor, dados e login

| Sintoma | Causa provável | Como verificar | Solução segura |
|---|---|---|---|
| Porta ocupada | Outra instância ou serviço como o Receptor AirPlay. | Leia a porta e os terminais de servidores que você abriu. | Encerre a sua instância ou escolha --porta 5001 no padrão. No inteligente escolha porta livre diferente de 5000. |
| Destino já existe | --novo recebeu uma pasta existente. | Confira o caminho e o manifesto do cenário. | Reabra o inteligente sem --novo ou escolha um destino novo para outro exercício. |
| Erro de autenticação | Usuário ou senha corresponde a outro cenário. | Confira a URL, a porta, a conta indicada e a área selecionada. | Digite a senha daquela instalação. Para um novo exercício independente, provisione outro cenário com suas próprias senhas. |
| Histórico bloqueado | Terminal ou servidor ainda possui o arquivo. | Localize o processo que você iniciou e confira a pasta. | Encerre normalmente o processo proprietário. Deixe os arquivos de trava no lugar. |
| Histórico inválido | JSON ilegível, incompatível ou pasta incorreta. | Leia a mensagem e confira o caminho e o manifesto. | Pare, guarde cópia privada integral e investigue em duplicata. Para recuperação, use um backup íntegro conhecido. |
| Servidor interrompido | Terminal encerrado, interrupção ou suspensão pelo Android. | Confira o prompt, a URL e o último registro confirmado. | Reabra o mesmo cenário. Consulte o estado antes de repetir qualquer operação. |
| Navegador sem resposta | URL de outra instância ou navegador não aberto automaticamente. | Confira a mensagem de disponibilidade e a porta. | Digite a URL impressa no próprio equipamento. Para rede privada, consulte o capítulo 17. |
| Sessão expirada | Tempo de sessão atingido ou sessão anterior encerrada. | A página solicita nova autenticação. | Entre novamente na instância correta e abra o recurso original. |
| Formulário pede nova revisão | A revisão venceu, foi usada, mudou o contexto ou o servidor reiniciou. | Consulte o estado atual do recurso pelo ID. | Faça nova consulta e revise os valores antes de confirmar. |

<a id="problemasdepuracao"></a>

### Depuração e navegador em espera

| Sintoma | Causa provável | Como verificar | Solução segura |
|---|---|---|---|
| Restricted Mode no VS Code | Pasta aberta sem confiança para execução. | Verifique a faixa de confiança e a origem da pasta. | Somente para a cópia que você conferiu, abra Workspace Trust e conceda confiança à pasta. |
| Extensão Python indisponível | Extensão ausente ou desativada para o workspace. | Em Extensions, confira os editores Microsoft e os nomes Python e Python Debugger. | Instale ou habilite as extensões oficiais e reabra Run and Debug. |
| Interpretador incorreto | VS Code usa Python global ou de outra instalação. | Leia sys.executable no terminal integrado e a seleção do editor. | Selecione a venv da pasta atual, abra um novo terminal e reinicie a depuração. |
| Breakpoint não atingido | Outra porta, outro código, condição falsa ou linha não executável. | Confira 5013, o caminho do arquivo e se o marcador é ativo. | Use a linha 60 de model/estadia.py na mesma cópia. Inicie a consulta da placa correta. |
| Navegador aguarda durante a consulta | O depurador pausou a resposta no servidor. | Veja a seta amarela e o Call Stack do VS Code. | Inspecione os valores e pressione F5 para continuar. Aguarde a resposta da operação. |

<a id="cap21"></a>

# 21. Compatibilidade e limitações

| Ambiente | O que a evidência permite afirmar |
|---|---|
| Linux x64 | Instalação limpa, dois cenários, terminal e jornada integrada executados nesta revisão no Ubuntu. A CI também exercitou Linux x64 e ARM64. |
| Mac Intel e Apple Silicon | Inicializador nativo, suíte e ensaio de pacote em executores macOS. Chrome e WebKit foram exercitados nos jobs de Python 3.12. Falta o aceite de uso no computador do professor. |
| Windows | Matriz real em executor Windows Server 2025 x64. O procedimento de desktop Windows 10/11 está preparado para a ficha física. |
| Android 15+ no Termux | Código e pacotes nativos examinados. Há relato físico anterior de inicialização em tablet Android 16, Python 3.13.13, Edge e alternância de tema. O aceite completo deste checkpoint em tablet e smartphone está pendente. |
| iOS, iPadOS e ChromeOS | Podem acessar a interface pelo navegador em rede privada apropriada. Perfis móveis emulados verificam comportamentos de interface. O ensaio de cada sistema e equipamento tem registro próprio. |

### Ficha de aceite por equipamento

Duplique a ficha editável que acompanha o manual para cada aparelho e sistema. Registre a versão do checkpoint e a porta utilizada. Em cada item use **aprovado**, **falhou** ou **não executado** e, quando útil, anote como reproduzir. Deixe em branco até observar o resultado.

| Identificação a preencher | Registro |
|---|---|
| Sistema operacional e versão · modelo do equipamento · arquitetura | __________________ |
| Versão do Python · navegador e versão · data | __________________ |
| Instalação · inicialização · login · Master Demo | __________________ |
| Gestão · Cliente · responsividade (retrato/paisagem quando aplicável) | __________________ |
| Reserva · cobrança · persistência · reabertura | __________________ |
| Execução offline após instalação · testes automatizados, se realizados | __________________ |
| Resultado geral · observações · referência às evidências | __________________ |

No teste offline, primeiro conclua a preparação online. Em um cenário executado no próprio dispositivo, encerre o MOVE, desconecte a internet, reabra o mesmo cenário e consulte um registro conhecido pelo loopback. Registre navegador, versão do Python e resultado observado. Use apenas dados fictícios. Carregadores, conferências de beneficiários e pagamentos são simulações de software.

<a id="cap22"></a>

# 22. Referências técnicas

**Versão e evidência pública.** [Árvore do checkpoint](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/tree/fcbc6f817ae78c8c298d620b75374e13080bd3fe) · [ZIP fixado pela revisão](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/archive/fcbc6f817ae78c8c298d620b75374e13080bd3fe.zip) · [Dez ambientes da execução 45880813178](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178).

**Instalação e cenários.** Consulte no checkpoint o [README](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/README.md), o [preparador compartilhado](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/iniciar_move.py), as [versões das dependências](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/requirements.txt), o [servidor](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/__main__.py), a [demonstração padrão](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/demonstracao.py), a [demonstração inteligente](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/cenario_inteligente.py) e o [workflow da matriz](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/.github/workflows/compatibilidade.yml).

**Domínio e interface.** [Especializações de vaga](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/vaga.py) · [cálculo da estadia](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estadia.py#L60-L65) · [reconstrução dos eventos](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/model/estacionamento.py#L459) · [menu textual](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/view/ui_texto.py) · [operações textuais ampliadas](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/view/operacoes_vagas.py) · [objetos de apresentação](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/apresentacao.py) · [consultas pessoais](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/web/consultas_pessoais.py).

**Evolução do projeto.** [Preparação local 10A.2](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/inicializacao-10a2.md) · [Termux](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/android-termux.md) · [histórico da portabilidade](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/compatibilidade-10a1.md) · [adendo das 200 vagas](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/blob/fcbc6f817ae78c8c298d620b75374e13080bd3fe/docs/move-2/ADENDO.md). A edição independente consultou também o Manual de execução e o Relatório técnico definitivo locais da revisão MOVE 2.0. O registro de verificação desta entrega identifica as fontes locais e os ensaios reproduzidos.

**Documentação dos fornecedores.** [Python para macOS](https://www.python.org/downloads/macos/) · [Python para Windows](https://www.python.org/downloads/windows/) · [App Termux e canais de instalação](https://github.com/termux/termux-app#installation) · [sistema de arquivos do Termux](https://github.com/termux/termux-packages/wiki/Termux-file-system-layout) · [segurança ao abrir apps no Mac](https://support.apple.com/pt-br/102445) · [depuração Python no VS Code](https://code.visualstudio.com/docs/python/debugging) · [confiança no workspace](https://code.visualstudio.com/docs/editing/workspaces/workspace-trust) · [extensão Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) · [Python Debugger](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy).
