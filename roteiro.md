# Boas práticas de Kubernetes • roteiro individual

Use a fala como referência para explicar com suas palavras. As indicações em itálico e as fontes são para consulta. Os 15 minutos incluem as pausas e a leitura visual dos diagramas.

### 00:00–00:25 • Slide 1 — Apresentação e objetivo

*Olhe para a câmera. Ao terminar o objetivo, avance para o exemplo.*

Olá, professor Fernando. Eu sou o Christiano Henrique Carrilho Lopes da Silva.

Conforme proposto na atividade final da disciplina, vou apresentar e justificar algumas boas práticas para a utilização do Kubernetes, considerando três momentos distintos — o desenho, a instalação e a manutenção de um ambiente em nuvem pública.

*[Trabalho escrito · Seção 1.1 · p. 6](proposta.pdf#page=7)*

*Fontes para consulta (1, 2, 3)*

### 00:25–01:30 • Slide 2 — Triagem de petições já apresentadas

Pra facilitar essa explicação, resolvi trazer um exemplo próximo da minha realidade profissional.

Atualmente, trabalho na Procuradoria-Geral do Estado de Mato Grosso do Sul, a PGE/MS, onde existe a perspectiva de desenvolvimento de uma solução voltada ao processamento de petições jurídicas. Aproveitando esse contexto, imaginei o seguinte cenário.

*Acompanhe com o cursor cada caixa, da esquerda para a direita.*

O sistema recebe uma petição em formato PDF e gera um protocolo de recebimento. Em seguida, um serviço de reconhecimento óptico de caracteres, conhecido como OCR, extrai o conteúdo textual desse documento e o encaminha para um modelo de inteligência artificial, que faz uma sugestão de classificação da petição, posteriormente submetida à revisão humana.

*Volte à caixa “Protocolo emitido”.*

Agora, imagine que, logo após a emissão do protocolo, o serviço de OCR fique indisponível. Será que eu ainda consigo consultar o protocolo dessa petição?

*Faça uma breve pausa e avance para o slide 3.*

*[Trabalho escrito · Seção 1.2 · Figura 1 · p. 7](proposta.pdf#page=8)*

*Fontes para consulta (1, 2, 3)*

### 01:30–02:25 • Slide 3 — Por que escolher a nuvem pública gerenciada?

*Retome a pergunta do slide 2. Ao explicar as responsabilidades, indique primeiro o provedor e depois a equipe.*

Bom, essa é uma das questões que vamos responder ao longo da apresentação, à medida que formos discutindo as boas práticas escolhidas.

Mas, antes de entrar nessas práticas, precisamos definir em que tipo de ambiente elas serão aplicadas. E essa foi a primeira decisão da minha proposta.

Escolhi um serviço gerenciado de Kubernetes em nuvem pública. Imagine uma equipe pequena e um volume de petições que varia bastante. A nuvem permite ajustar a capacidade à demanda. E, embora o Kubernetes seja de código aberto, posso contratar o provedor pra operar o plano de controle.

A equipe continua responsável pelos acessos e pela proteção dos documentos. Isso pressupõe autorização pra processá-los na nuvem. Se precisassem ficar na instituição, eu avaliaria um modelo híbrido.

*[Trabalho escrito · Seção 2.1 · p. 8](proposta.pdf#page=9)*

*Fontes para consulta (3, 9, 10, 11, 34)*

### 02:25–03:15 • Slide 4 — Como verificar a decisão

*Percorra as três fases e indique a seta de retorno.*

Mesmo com o provedor operando o plano de controle, como eu verifico se a consulta funciona? Aqui entra o estado desejado que vimos em aula. Se eu peço três réplicas e uma delas cai, o controlador tenta repor a que faltou. Agora, eu posso ter as três de volta e a consulta continuar falhando.

Por isso organizei o trabalho em três fases. No Dia 0, eu decido que a consulta precisa funcionar mesmo com o OCR parado. No Dia 1, em homologação, paro o OCR e tento consultar o protocolo. No Dia 2, repito esse teste depois de uma mudança. Se falhar, volto ao desenho. Que dependência ficou ali?

*[Trabalho escrito · Seção 2.2 · p. 8](proposta.pdf#page=9)*

*Fontes para consulta (2, 3, 4, 13, 14)*

### 03:15–04:20 • Slide 5 — Dois caminhos para a mesma petição

*Mostre primeiro a linha superior. Só depois passe à fila.*

Aqui dá pra ver a primeira escolha do desenho. Na linha de cima, a petição chega pelo Gateway. A API guarda o PDF num repositório privado, registra o protocolo no banco e devolve o número ao usuário.

Agora, olhando a linha de baixo, o que entra na fila é uma referência ao arquivo. O OCR pode buscar esse documento depois. É por isso que a consulta consegue funcionar mesmo enquanto a classificação está atrasada.

Dessa separação saem duas decisões. Na rede, uso NetworkPolicy pra limitar quem conversa com quem e TLS pra proteger os dados durante a transmissão. No armazenamento, preservo o PDF original. Já as imagens temporárias do OCR podem ser recriadas. Mesmo assim, elas precisam de proteção, porque também mostram o conteúdo da petição.

*[Trabalho escrito · Seções 3.1 e 3.2 · Figura 1 na p. 7 · p. 10](proposta.pdf#page=11)*

*Fontes para consulta (5, 6, 18, 19, 20, 21, 22, 23, 24, 25, 26)*

### 04:20–05:25 • Slide 6 — Falha de zona e PDF malicioso

*Indique as zonas. Na tabela, compare Baseline e Restricted.*

Aqui eu coloquei uma réplica da API em cada zona. Se uma zona cair, as outras duas precisam dar conta das consultas. Agora, se alguém apagar o PDF original, as três réplicas podem estar funcionando e nenhuma conseguir abrir o arquivo. Daí a importância de uma cópia cifrada e isolada.

E aqui entra aquela discussão da aula de Segurança sobre executar como root. Dos três perfis, o Privileged é o mais permissivo. O Baseline já bloqueia o modo privilegiado, mas ainda admite root. Como o OCR consegue trabalhar com um usuário comum, escolhi o Restricted.

E se um PDF malicioso explorar uma falha no OCR? Mesmo sem root, o processo ainda tem os acessos da conta. Por isso essa conta também fica sem permissão pra decifrar os backups.

*[Trabalho escrito · Seções 3.3 e 3.4 · Quadro 1 na p. 9 · p. 11](proposta.pdf#page=12)*

*Fontes para consulta (3, 6, 15, 16, 17, 27, 28, 29)*

### 05:25–06:30 • Slide 7 — O que precisa ser reproduzível

*Use o percurso do protocolo para separar espera e execução.*

Agora, como eu garanto que a versão que passou pelos testes é a mesma que vai entrar em produção? Uso o Helm pra organizar a configuração e identifico a imagem pelo digest, que funciona como uma impressão digital do conteúdo. O endereço do banco pode mudar de um ambiente pro outro. A senha fica fora do pacote.

Pra fechar o desenho, imagine que uma petição levou dez minutos pra ser classificada. O OCR gastou os dez minutos? Ou o documento ficou nove minutos na fila e só um em processamento?

Pra conseguir responder, eu registro esses tempos separadamente e acompanho a tarefa por um identificador. Assim dá pra localizar o atraso sem colocar o texto da petição nos logs. Agora vamos testar essas escolhas.

*[Trabalho escrito · Seções 3.5 e 3.6 · p. 12](proposta.pdf#page=13)*

*Fontes para consulta (4, 7, 12, 22, 30, 31, 32, 33, 34)*

### 06:30–07:35 • Slide 8 — O que cada teste comprova

*Compare as duas origens. Faça uma pausa antes do teste de armazenamento.*

No Dia 1, eu começo com duas chamadas pra mesma API. A primeira passa pelo Gateway e precisa funcionar. A segunda parte de um pod sem autorização. Aqui, o resultado que eu quero é justamente a recusa.

Tem um detalhe nesse teste. Se eu errar o endereço, a segunda chamada também vai falhar. Então confiro a resolução do nome e verifico se foi a política que bloqueou o acesso. Também testo se o Gateway recusa um certificado inválido da API.

No armazenamento, substituo o pod do OCR e tento recuperar o PDF pelo protocolo. Se eu conseguir abrir o arquivo, demonstrei que ele sobreviveu à troca. E a criptografia? Essa eu preciso conferir separadamente, na configuração do armazenamento e do backup no provedor.

*[Trabalho escrito · Seções 4.1 e 4.2 · p. 13](proposta.pdf#page=14)*

*Fontes para consulta (5, 19, 20, 21, 24, 25, 26, 28)*

### 07:35–08:40 • Slide 9 — Quando esperar e quando reiniciar

*Use as linhas como três situações independentes. Evite ler as colunas.*

Uma dúvida que aparece na instalação é quando vale a pena reiniciar um contêiner. Pense no classificador carregando o modelo de inteligência artificial. Se eu reiniciar toda vez que ele demorar a responder, talvez ele nunca termine de carregar.

A startupProbe dá tempo pra essa inicialização. Depois, a readinessProbe indica se a réplica consegue receber tráfego. E, se o processo realmente travar, a livenessProbe pode levar ao reinício.

Nas permissões, eu volto à escolha do Restricted. Tento criar um pod configurado pra executar como root e verifico se o controle de admissão recusou o pedido pelo motivo esperado. Depois faço o teste complementar. O OCR consegue ler a petição e gravar os temporários como usuário comum? É tão importante confirmar esse acesso quanto bloquear o indevido.

*[Trabalho escrito · Seções 4.3 e 4.4 · p. 14](proposta.pdf#page=15)*

*Fontes para consulta (4, 6, 15, 16, 17, 28, 29, 32, 35, 36)*

### 08:40–09:45 • Slide 10 — A primeira troca de versão

*Aponte a quarta réplica no centro e a primeira substituição à direita.*

Eu queria chamar a atenção pra essa quarta réplica aqui no meio. Se a aplicação precisa de três, por que reservar espaço pra quatro?

É que eu quero testar a versão nova antes de retirar a primeira réplica antiga. Se a nova não ficar pronta, as três anteriores continuam atendendo. Quando ela estiver pronta, aí sim começa a substituição. No fim, faço uma consulta completa pelo canal protegido.

Também aproveito a homologação pra testar o alerta. Uso um PDF fictício com uma frase fácil de reconhecer e provoco um erro de leitura. O responsável precisa receber a identificação da tarefa. Se aquela frase aparecer na notificação ou nos logs, descobri que o tratamento do erro está expondo o documento. E isso precisa ser corrigido antes da publicação.

*[Trabalho escrito · Seções 4.5 e 4.6 · Figura 2 · p. 15](proposta.pdf#page=16)*

*Fontes para consulta (4, 7, 21, 22, 32, 33, 35, 37)*

### 09:45–10:50 • Slide 11 — Duas metas e um único incidente

*Marque os quatro horários. Dê tempo para comparar 10 com 15 e 90 com 60.*

No Dia 2, uma mudança aparentemente simples pode afetar a recuperação. Depois de renovar um certificado, eu verifico se os backups continuam chegando. E depois de trocar uma chave, tento restaurar uma cópia feita com a chave anterior.

Vamos supor que a última cópia utilizável seja das nove e cinquenta. Às dez, o serviço cai. Quanto eu posso ter perdido? Dez minutos de dados. Como o limite, o RPO, era de quinze, essa meta foi atendida.

Agora, olha o horário de retorno. A meta era voltar até as onze. O serviço só voltou às onze e meia. Então a recuperação levou noventa minutos e passou em meia hora do RTO. Eu investigaria qual etapa consumiu mais tempo e repetiria o ensaio.

*[Trabalho escrito · Seções 5.1 e 5.2 · p. 16](proposta.pdf#page=17)*

*Fontes para consulta (5, 19, 21, 22, 28, 29, 38)*

### 10:50–11:55 • Slide 12 — Por que limitar o OCR a seis réplicas

*Mostre a fileira de oito e espere um instante antes de revelar o limite do banco.*

E se, em vez de uma queda, o problema for uma fila que só cresce? Aqui eu tenho quarenta tarefas e quero, em média, cinco por réplica. Um adaptador leva essa métrica ao HPA, que ajusta a quantidade de réplicas. Pela primeira conta, eu precisaria de oito.

Só que tem a segunda linha. O banco reservou vinte e quatro conexões pro OCR. Se cada réplica puder usar até quatro, seis já consomem toda a reserva. Então eu limito a seis e acompanho a espera na fila. Se ela continuar crescendo, preciso rever a capacidade do banco.

Também aproveito as revisões de acesso pra conferir quem usou as chaves e se alguma exceção ao Restricted ficou ativa além do prazo.

*[Trabalho escrito · Seções 5.3 e 5.4 · p. 17](proposta.pdf#page=18)*

*Fontes para consulta (6, 8, 17, 22, 28, 29, 39, 40, 41, 42, 43)*

### 11:55–13:00 • Slide 13 — Manutenção sem interromper a consulta

*Indique o nó em manutenção e as duas réplicas que continuam disponíveis.*

Aqui eu vou tirar o nó A de serviço pra fazer uma manutenção. Os nós B e C continuam atendendo. Será que já posso começar a manutenção do B?

Com o mínimo de duas réplicas disponíveis que defini no PodDisruptionBudget, eu espero a terceira voltar. Enquanto isso, consulto um protocolo e confiro se os logs continuam chegando sem expor o texto da petição.

Se a mudança for na aplicação, uso o histórico do Git pra reverter a versão e confiro se os certificados e as credenciais continuam válidos. E tem uma consequência que vale lembrar. Se o classificador sugeriu categorias erradas, voltar a versão deixa aquelas sugestões gravadas. Preciso localizar as petições afetadas e encaminhá-las pra revisão humana.

*[Trabalho escrito · Seções 5.5 e 5.6 · p. 18](proposta.pdf#page=19)*

*Fontes para consulta (4, 7, 21, 22, 32, 37, 44, 45)*

### 13:00–14:00 • Slide 14 — Como ler a matriz

*Acompanhe a linha de permissões da esquerda para a direita. Depois indique armazenamento.*

Essa tabela reúne os seis assuntos pedidos no trabalho. Pra mostrar como as três fases se ligam, vou pegar a linha de permissões.

Na coluna do Dia 0, eu escolhi o Restricted porque o OCR dispensa root. Na segunda, mostrei como verificar se o cluster recusa um pod que pede esse privilégio. E na terceira, meses depois, ainda preciso conferir se alguém abriu uma exceção e esqueceu de retirar.

Em armazenamento, dá pra fazer a mesma leitura. Eu planejo uma cópia cifrada, verifico se ela foi criada e, depois de uma troca de chave, tento restaurá-la. É esse último teste que me diz se ainda consigo usar a cópia.

*[Trabalho escrito · Seção 6 · Quadro 2 · p. 19](proposta.pdf#page=20)*

*Fontes para consulta (3, 4, 5, 6, 7, 8, 15, 16, 17, 22, 26, 28, 29)*

### 14:00–14:30 • Slide 15 — Resposta à pergunta inicial

*Volte à câmera e deixe uma pequena pausa antes da resposta.*

Então, professor, se o OCR parar, eu ainda consigo consultar o protocolo? Sim. Nesse desenho, a API consulta o banco sem depender do OCR. Pra confirmar isso, eu teria que interromper o OCR em teste e fazer a consulta. Essa é a ideia central do trabalho. Pra cada prática, saber qual problema ela resolve e como verificar o resultado.

*[Trabalho escrito · Seção 7 · Retomada da seção 1.2 · p. 20](proposta.pdf#page=21)*

*Fontes para consulta (4, 5, 21, 22, 28)*

### 14:30–15:00 • Slide 16 — Fontes e encerramento

*Mencione as fontes por grupo e encerre olhando para a câmera.*

A base das minhas escolhas foram as aulas da disciplina, especialmente a discussão sobre os perfis de segurança. Pra conferir o comportamento dos recursos, consultei a bibliografia e a documentação do Kubernetes. E, pra proteção dos registros e dos backups, usei os guias da OWASP e da CISA. As referências completas estão no trabalho escrito. Obrigado, professor.

*[Trabalho escrito · Referências · p. 21–24](proposta.pdf#page=22)*

*Fontes para consulta (1, 2, 3, 4, 5, 6, 7, 8, 11, 12, 13, 21, 22, 26, 28, 29, 32)*
