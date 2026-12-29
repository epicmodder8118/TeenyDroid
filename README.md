TeenyDroid
Teeny Titans 1 e 2 no Linux, com a ajuda do Waydroid. (uau, super útil)

TeenyDroid é um projeto baseado no Waydroid, especializado em preparar o ambiente e facilitar a instalação e a execução de dois jogos Android no Linux:
- Teeny Titans (2016) — Teeny Titans: Collect 'Em All! (com.turner.ttgfigures)
- Teen Titans GO! Figure (2018) (com.turner.ttgfigures2)
O objetivo é simples: automatizar o que normalmente exigiria várias etapas manuais — preparar o Waydroid, integrar a tradução ARM, instalar os jogos fornecidos pelo usuário e configurar os controles e a orientação de tela.
Estado do projeto: versão 1.0.0 Experimental. Os dois jogos foram instalados e iniciados no ambiente de desenvolvimento, com Libhoudini, Fake Touch e Landscape configurados. Ainda não foi concluída uma validação prolongada de gameplay; veja Limitações e estado experimental.

O que o TeenyDroid faz?
A versão 1.0.0 Experimental automatiza quatro partes principais:
1. Waydroid e ambiente Android: verifica se o Waydroid já existe e prepara o ambiente Android necessário quando aplicável. A instalação experimental utiliza uma imagem Android mínima compatível com a configuração testada.
2. Libhoudini: prepara a camada de tradução necessária para executar bibliotecas ARM em um host x86_64. A integração validada utiliza a variante HPE-14 no ambiente Android 13/API 33.
3. Instalação dos jogos: solicita os APKs e OBBs locais dos dois jogos, verifica os arquivos e instala cada título no Waydroid.
4. Configurações dos jogos: ativa Fake Touch e aplica Landscape individualmente aos dois pacotes, sem deixar a orientação global do desktop Linux girada.
O TeenyDroid não é um novo emulador nem uma implementação própria do Android. O Waydroid continua sendo a base responsável por executar o Android; o TeenyDroid automatiza a configuração especializada para esses dois jogos.
Requisitos e compatibilidade
Ambiente validado
A versão 1.0.0 Experimental foi desenvolvida e testada neste ambiente de referência:
- Linux x86_64;
- CachyOS / base Arch Linux;
- Waydroid 1.6.3;
- Android 13 (API 33);
- sessão Linux com systemd.
O instalador foi preparado para reconhecer uma instalação existente do Waydroid ou instalar os componentes necessários quando eles estiverem ausentes. A compatibilidade com outras distribuições, versões do Android, arquiteturas ou ambientes gráficos não deve ser presumida: ainda precisa ser testada.
Arquivos dos jogos
O usuário precisa fornecer cópias próprias dos arquivos de instalação:
- APK do Teeny Titans (2016) e seu OBB correspondente;
- APK do Teen Titans GO! Figure (2018) e seu OBB correspondente.
Os APKs e OBBs dos jogos não são fornecidos pelo TeenyDroid e não fazem parte deste repositório. O instalador verifica os pacotes nos APKs; os identificadores acima são referências confirmadas durante o desenvolvimento, mas a validação do arquivo selecionado é feita no momento da instalação.
Instalação
A forma recomendada de instalação é utilizar o pacote de distribuição da versão desejada, disponível na seção Releases deste repositório, quando publicado.

O pacote de instalação do TeenyDroid contém dois itens na raiz:
TeenyDroid 1.0.0 Experimental/
├── NÃO TOQUE/
└── Instalar TeenyDroid.sh
(tá torto aaaa)
- NÃO TOQUE/ contém os arquivos e componentes necessários ao funcionamento do TeenyDroid. Não renomeie, mova ou edite essa pasta separadamente.
- Instalar TeenyDroid.sh é o instalador que deve ser executado.
Mantenha os dois itens juntos, dentro da mesma pasta. O instalador localiza NÃO TOQUE/ automaticamente.
Como executar
1. Baixe e extraia o pacote de distribuição.
2. Abra um terminal dentro da pasta extraída.
3. Execute:
   bash "Instalar TeenyDroid.sh"
4. Siga as instruções exibidas pelo instalador.
5. Quando solicitado, selecione o APK e o OBB de cada jogo.
6. Aguarde a verificação e a configuração do ambiente.
O pacote da versão 1.0.0 Experimental foi preparado para realizar a instalação de forma offline, utilizando os componentes incluídos na distribuição e os arquivos dos jogos selecionados localmente. Não é necessário configurar manualmente uma conexão ADB, informar um endereço IP do Android ou executar comandos ADB por conta própria.

O instalador pode solicitar autenticação do sistema para operações que exigem privilégios administrativos. Execute o instalador como seu usuário normal; não é necessário abrir o script inteiro como root.
Antes de executar
- Extraia o pacote completo; não execute o script de dentro de um arquivo compactado.
- Não separe o arquivo .sh da pasta NÃO TOQUE/.
- Não renomeie os arquivos ou a pasta do pacote.
- Tenha os APKs e OBBs correspondentes disponíveis no computador.
- Não interrompa uma etapa de instalação ou configuração em andamento.
O instalador verifica componentes existentes para evitar reinstalações desnecessárias. Se o Waydroid ou algum jogo já estiver instalado, ele deve verificar o estado existente antes de prosseguir. Não remova manualmente os dados do Waydroid para executar o instalador.
Depois da instalação
O TeenyDroid prepara os dois jogos no Waydroid:
Jogo	Identificador de inicialização	Pacote Android
Teeny Titans (2016)	teenytitans1	com.turner.ttgfigures
Teen Titans GO! Figure (2018)	teenytitans2	com.turner.ttgfigures2
Nas versões que disponibilizam a interface de linha de comando do TeenyDroid, os comandos principais são:
teenydroid status
teenydroid launch teenytitans1
teenydroid launch teenytitans2
- status mostra o estado conhecido do ambiente e dos jogos.
- launch teenytitans1 inicia Teeny Titans (2016).
- launch teenytitans2 inicia Teen Titans GO! Figure (2018).
O instalador e a versão distribuída devem ser consultados caso algum comando ainda não esteja disponível no pacote utilizado.
Fake Touch e Landscape
Fake Touch
O Fake Touch permite que eventos do mouse sejam interpretados como entradas de toque nos jogos selecionados. Na versão 1.0.0 Experimental, ele é configurado para os dois pacotes dos jogos, não como uma configuração indiscriminada para todos os aplicativos Android.
Landscape
Landscape faz com que cada jogo seja apresentado em orientação horizontal. A política é aplicada individualmente aos pacotes dos jogos. A implementação aprovada não deve girar o monitor Linux nem deixar o display inteiro do Android permanentemente rotacionado.

Ao fechar os jogos, o estado global de orientação do ambiente deve permanecer como estava antes da execução.

Na versão Experimental, Fake Touch e Landscape são ativados automaticamente. A ideia de oferecer essas configurações como opções selecionáveis poderá ser considerada em uma versão futura; isso não faz parte da 1.0.0 Experimental.
Resolução de problemas
O instalador não encontra NÃO TOQUE/
Confirme que você extraiu o pacote completo e que NÃO TOQUE/ está no mesmo diretório que Instalar TeenyDroid.sh. Não renomeie nenhum dos dois itens.
O instalador não reconhece um APK ou OBB
Confirme se o arquivo pertence ao jogo selecionado e se o OBB é o correspondente àquele pacote e àquela versão. Não renomeie o OBB para tentar contornar uma validação.
O Waydroid já estava instalado
O instalador deve detectar e aproveitar a instalação existente quando ela for compatível. Não execute waydroid init -f, não apague os dados do Waydroid e não remova os jogos para tentar corrigir uma falha.
Um jogo não inicia
Anote qual jogo apresentou o problema e a mensagem de erro. Verifique o estado com teenydroid status, quando disponível. Não reinstale o Android nem apague os dados do jogo antes de registrar o erro.
Preciso de ajuda
Ao abrir uma issue, informe:
- distribuição e versão do Linux;
- arquitetura do computador (x86_64, por exemplo);
- versão do Waydroid e versão/API do Android;
- qual etapa do instalador falhou;
- qual dos jogos foi afetado;
- mensagem de erro e logs relevantes, removendo dados pessoais.
Não publique APKs, OBBs, credenciais, endereços privados ou informações pessoais em issues.
Estado experimental e limitações
A versão 1.0.0 Experimental representa a primeira distribuição instalável do projeto. Os testes realizados durante o desenvolvimento confirmaram:
- inicialização do Waydroid com Android 13/API 33;
- inicialização do Native Bridge/Houdini HPE-14;
- instalação dos APKs e cópia dos OBBs dos dois jogos;
- verificação dos hashes dos OBBs copiados;
- configuração de Fake Touch para os dois pacotes;
- abertura dos dois jogos em apresentação horizontal;
- eventos de clique/toque reconhecidos durante os testes;
- preservação da orientação global do ambiente após os testes.
Esses resultados confirmam os testes descritos, mas não equivalem a uma certificação de compatibilidade nem a uma validação prolongada de todas as fases dos jogos. Podem existir falhas, incompatibilidades específicas de hardware ou problemas ainda não descobertos.

O Libhoudini é um componente de terceiros e pode estar sujeito a termos e exigências de licença próprios. A presença de um instalador ou de arquivos no pacote não significa que o TeenyDroid seja titular desses direitos. Consulte os avisos e termos aplicáveis aos componentes incluídos na distribuição.
Código-fonte, transparência e participação de IA
O TeenyDroid é um projeto desenvolvido e mantido por seu autor, com auxílio de ferramentas de inteligência artificial em atividades como pesquisa técnica, brainstorming, revisão, depuração, organização de tarefas e documentação.

A participação da IA é reconhecida abertamente, mas seria incorreto dizer que o projeto foi criado de forma puramente autônoma por uma IA. A direção do projeto, as decisões sobre o que deveria ser construído, a integração no ambiente, a supervisão do trabalho e a validação dos resultados fazem parte do desenvolvimento conduzido pelo mantenedor humano.

O código publicado neste repositório é disponibilizado para que outras pessoas possam estudar como o projeto funciona, relatar problemas e contribuir. Antes de reutilizar ou redistribuir qualquer parte, consulte a licença do TeenyDroid e as licenças individuais dos componentes de terceiros.
Componentes de terceiros
O TeenyDroid utiliza ou integra projetos e componentes externos, incluindo:
- Waydroid — projeto de código aberto que fornece a base Android em container. Repositório oficial.
- Libhoudini — componente de tradução ARM de terceiros. Sua licença e suas condições de uso/redistribuição são independentes das do TeenyDroid.
- Imagem Android — componentes do sistema Android possuem seus próprios avisos e licenças.
Os créditos e avisos específicos devem acompanhar os componentes correspondentes na distribuição. A licença do código do TeenyDroid não substitui nem altera as licenças de terceiros.
Créditos e agradecimentos
- Waydroid: pela base técnica que torna possível executar o ambiente Android no Linux.
- TheTeenyRecomp: pela inspiração e pelo trabalho de preservação relacionado a Teeny Titans no PC. É um projeto independente de fãs.
- Grumpyface Studios: pelo desenvolvimento dos jogos Teeny Titans e Teen Titans GO! Figure, que motivaram este projeto.
TeenyDroid é um projeto independente, feito por fãs. Não é afiliado, patrocinado, aprovado ou endossado pela Grumpyface Studios, Cartoon Network, Warner Bros. Discovery ou DC. Teeny Titans, Teen Titans GO! Figure, seus personagens, marcas, músicas, imagens e demais conteúdos pertencem aos respectivos titulares.
Aviso legal
TeenyDroid não distribui os jogos e não fornece APKs, OBBs, assets, músicas ou outros conteúdos proprietários dos títulos. O usuário deve fornecer seus próprios arquivos e é responsável por garantir que seu uso esteja de acordo com as leis e os termos aplicáveis em sua região.

Nomes de jogos e marcas são mencionados apenas para identificar a compatibilidade pretendida. Todos os direitos sobre essas propriedades permanecem com seus respectivos titulares.
Histórico de versões
1.0.0 Experimental
- Primeira versão experimental instalável.
- Preparação do Waydroid e do ambiente Android compatível.
- Integração do Libhoudini HPE-14 para tradução ARM.
- Instalação dos dois jogos a partir de arquivos locais fornecidos pelo usuário.
- Configuração automática de Fake Touch para os dois jogos.
- Landscape aplicado individualmente aos dois jogos.
Consulte a aba Releases para obter os pacotes publicados e as notas específicas de cada versão.
TeenyDroid — o projeto mais doido que ja criei....
