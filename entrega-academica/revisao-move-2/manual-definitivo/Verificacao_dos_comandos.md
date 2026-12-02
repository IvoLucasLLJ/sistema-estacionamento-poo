# Registro de verificação dos comandos e da edição

**MOVE 2.0 · 26 de novembro de 2026.** Branch trabalho-final, checkpoint fcbc6f817ae78c8c298d620b75374e13080bd3fe. Este registro acompanha o Manual Definitivo de Instalação, Execução e Avaliação. As operações locais utilizaram dados fictícios em diretórios temporários independentes.

## Origem da distribuição

O ZIP oficial foi identificado pelo comentário Git com o hash completo. A leitura integral do ZIP passou na conferência de integridade e o arquivo continha os quatro inicializadores. A configuração pessoal .vscode/launch.json ficou fora do ZIP. A comparação usou também a configuração existente na máquina do acadêmico. O modelo copiável do manual usa a seleção do interpretador do editor e acrescenta destinos equivalentes para Windows.

SHA-256 da cópia do ZIP examinada: aaebb5e4d75fd82c1ae40b173236b278aca255c4955e8be823afacb57f4a8afc. O identificador permanente da versão é o hash do commit. [Download do checkpoint](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/archive/fcbc6f817ae78c8c298d620b75374e13080bd3fe.zip).

## O que foi executado e em que ambiente

| Procedimento do manual | Natureza da evidência | Resultado e alcance |
|---|---|---|
| Cap. 2. Baixar e extrair antes de executar | ZIP oficial inspecionado e extraído para uma nova árvore local | Índice do arquivo e integridade conferidos. Cópia sem dados operacionais usada para o ensaio de inicialização. |
| Cap. 3 a 5. Inicializador Linux com --help | Execução nativa · Ubuntu 26.04.1 LTS x86-64 · Python 3.14.4 | Venv criada, dependências instaladas e ajuda do servidor exibida. O pip check da venv foi executado com sucesso. |
| Cap. 4. macOS Intel e Apple Silicon | Teste histórico em executores macOS + revisão do script | O workflow chamou diretamente o .command extraído, preparou a venv e exerceu o pacote. Finder, Gatekeeper e computador do professor não foram ensaiados nesta revisão. |
| Cap. 5. Comandos de diretório, permissão e seleção de Python | Revisão de sintaxe e de INICIAR_MOVE_LINUX.sh | O lançador também foi executado diretamente. Mudar permissão é necessário somente quando perdida na extração. |
| Cap. 6. Windows CMD e PowerShell | Execução histórica do .cmd em Windows Server 2025, revisão dos exemplos de shell | O workflow utilizou a venv nativa e pip check. Duplo clique no Explorador e computadores particulares Windows 10/11 são itens da ficha física. |
| Cap. 7. pkg, termux-setup-storage, unzip e sh INICIAR_MOVE_ANDROID.sh | Código de pré-requisitos, documentação Termux e metadados reais do repositório de pacotes aarch64 | python, python-pip, python-ensurepip-wheels, clang, termux-tools e unzip identificados. Os comandos pertencem ao Termux. Instalação de pacotes e toque em Android não foram repetidos no Ubuntu. |
| Cap. 8 e 19. Inicializador Linux, porta 5000, --sem-navegador e reabertura | Execução nativa com terminal interativo, duas aberturas | Provisionamento com senhas fictícias ocultas na primeira abertura. Em ambas, GET /entrar respondeu 200, com campo CSRF presente. Ctrl+C encerrou normalmente. Relatório textual confirmou 197 livres, zero reservadas, três ocupadas e R$ 40,00. |
| Cap. 9. Python da venv, web.cenario_inteligente --help, criação com --novo e reabertura sem --novo | Execução em Linux extraído do ZIP, porta 5012, destino temporário | Provisionamento das três contas, HTTP 200 nas duas aberturas, Ctrl+C normal. Relatório textual com 194 livres, três reservadas, três ocupadas e R$ 40,00. Os demais blocos de plataforma foram conferidos com o mesmo parser e os caminhos correspondentes. |
| Cap. 10 a 13. Master, alternância e roteiro | Execução de Chrome 158.0.8127.36 por Playwright em Linux, em uma segunda instância de dados fictícios | Gestão e Cliente na mesma aba. Reserva protegida 177 de EV200, troca da placa para HB200 oferecendo somente 120 e retorno ao EV200. Entrada com presença, cobrança de 1,225 h, confirmação, permanência na vaga, saída e comprovante pessoal de R$ 6,13. Cancelamento da 016, cadastro de AULA21/AULA22, compra VIP → Mensalista de R$ 250,00 e relatório final de R$ 46,13. A nova estadia recebeu o ID 38. |
| Cap. 14. Python da venv com -B main.py e MOVE_HISTORICO | Execução no Linux sobre os dois cenários parados | Foram exercidas as opções 3 (relatório), 8 com setor 9 (consulta), e 4 (salvamento e saída). O restante das vinte opções foi conferido no menu e nos manipuladores reais. CMD e PowerShell são adaptações revisadas da atribuição de variável. |
| Cap. 15. VS Code, Run and Debug, F5 e pontos de parada | Configuração local e linhas do código inspecionadas. O acadêmico forneceu evidência de inicialização, navegador, login na Gestão e breakpoint configurado | A variante de launch.json do manual foi lida por um parser JSON e teve módulo, argumentos e destinos verificados. A execução dos dois caminhos por F5 e o percurso completo de inspeção de objetos em cada plataforma não foram ensaiados nesta edição. |
| Cap. 16. Suíte completa e verificação de pacotes | Resultado já publicado da CI, confirmado pela execução 45880813178 e seus logs | Dez jobs da revisão efetivamente aprovaram 213 métodos de teste por job. O ensaio de pacote consta do workflow. Nos dois jobs macOS com Python 3.12 há etapas de navegador. |
| Cap. 16. Regressão local selecionada | Execução nesta edição, após a extração do ZIP | 11 de 11 métodos de test_vagas_inteligentes.py passaram em 1,376 s. Esse subconjunto já é parte dos 213. |
| Cap. 17. --rede-privada e porta alternativa | Parser, regras de IP e modo de serviço inspecionados | Parâmetro da demonstração padrão, IPv4 privado específico. No inteligente a interface é fixa em loopback. A edição não anunciou serviço na rede nem testou conexão aparelho a aparelho. |
| Cap. 18 e 19. Integridade na reabertura | Comparação local de hashes antes/depois | historico.json, contas.json e sessao.key permaneceram byte a byte iguais após reabrir cada cenário sem transações adicionais. |
| Cap. 20 e 21. Recuperação, uso offline e aceite físico | Procedimentos confrontados com código e manuais das plataformas | A ficha acompanha a edição em branco. Reinicialização normal foi executada no Ubuntu. Interrupções destrutivas, restauração em dados reais e desconexão física de rede não fizeram parte deste ensaio documental. |

A porta usada no ensaio de navegador foi alocada na instância temporária da fixture. Os testes de inicialização nas portas 5000 e 5012 foram independentes dessa jornada. As contagens intermediárias da tabela do professor decorrem das transições de uma vaga por operação. As confirmações de tela do ensaio abrangem as reservas por placa, o pagamento, a vaga ainda ocupada, a saída, o comprovante, o cancelamento, as novas placas, a compra e o faturamento final.

O histórico de homologação física anterior corresponde ao tablet Android 16, Python 3.13.13 e Edge, no estado do produto então relatado. A verificação de pacotes desta edição consultou o [índice aarch64 do espelho Termux](https://mirror.mwt.me/termux/main/dists/stable/main/binary-aarch64/Packages.gz). Esse catálogo demonstra a existência dos nomes, não conclui um teste nativo da distribuição do MOVE. [Regras e fontes do pacote](https://github.com/termux/termux-packages).

## Matriz de origem

| Executor | Python 3.12 | Python 3.14 |
|---|---|---|
| ubuntu-24.04 | 213, OK | 213, OK |
| ubuntu-24.04-arm | 213, OK | 213, OK |
| windows-2025 | 213, OK | 213, OK |
| macos-15-intel | 213, OK | 213, OK |
| macos-15 | 213, OK | 213, OK |

As contagens foram lidas dos dez logs de nível de job. As conclusões success e os hashes foram conferidos no registro dos jobs da revisão. A campanha histórica de mutação, cobertura e desempenho não foi reexecutada. [GitHub Actions da revisão](https://github.com/IvoLucasLLJ/sistema-estacionamento-poo/actions/runs/45880813178).

## Fontes primárias inspecionadas

- README.md, docs/inicializacao-10a2.md, docs/android-termux.md, docs/compatibilidade-10a1.md e docs/move-2/ADENDO.md. Os documentos antigos serviram para a cronologia. Os comandos da edição foram reconciliados com o checkpoint.
- Manual_de_execucao.md da revisão MOVE 2.0 e Relatório Técnico Definitivo aprovado, com 25 páginas, texto do PDF e fonte Markdown.
- iniciar_move.py, requirements.txt, INICIAR_MOVE_MAC.command, INICIAR_MOVE_LINUX.sh, INICIAR_MOVE_WINDOWS.cmd e INICIAR_MOVE_ANDROID.sh.
- web/__main__.py, web/demonstracao.py e web/cenario_inteligente.py, além de web/config.py, web/contas.py, regras de caminhos e ambiente do Termux.
- main.py, view/ui_texto.py, view/operacoes_vagas.py, modelos de vaga, veículo, cliente, estadia e estacionamento. Apresentação em web/apresentacao.py e web/consultas_pessoais.py.
- Configuração pessoal .vscode/launch.json da instalação Ubuntu, .github/workflows/compatibilidade.yml e teste de pacote tests/ensaio_pacote.py.
- Evidências da seleção acadêmica anterior e capturas novas identificadas no [índice das figuras](Indice_das_figuras.md).

## Verificação editorial

- O PDF principal foi renderizado em A4 e inspecionado página a página. Os 22 capítulos têm navegação interna e a paginação impressa no sumário foi comparada com os destinos do PDF. O índice de solução de problemas contém três destinos internos.
- O texto dos blocos de comandos foi conferido nas três representações, inclusive pontuação, opções, caminhos e os argumentos de criação/reabertura do depurador. Os parágrafos e células de tabela do Word foram cotejados com a fonte Markdown e com a extração de texto do PDF.
- O QR foi decodificado no PNG e na página renderizada do PDF. O resultado em ambos corresponde à URL do ZIP por hash. Os 34 endereços HTTPS distintos do manual responderam HTTP 200. Nos links permanentes para linhas de código foi conferida a existência da linha no checkpoint.
- A ficha física editável foi conferida em A4, com uma página. Os sete recortes de interface provêm da aplicação real. O QR é a oitava figura. A seleção final contém somente documentos e figuras.


O PDF principal contém 33 páginas A4. As 613 unidades de texto conferidas (parágrafos e células, incluindo comandos) coincidem entre Markdown e Word e estão presentes na extração do PDF. As oito figuras tiveram suas descrições e arquivos conferidos. Os 22 destinos do sumário e suas páginas impressas corresponderam às posições reais.
