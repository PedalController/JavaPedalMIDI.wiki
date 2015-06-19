# Arquitetura

A arquitetura da biblioteca é simples. Esta é dividida em 3 camadas:

## Domain

Na camada de domínio, são represtadas a a abstração da pedaleira (Multistomp) - como seus bancos de efeitos (patchs), os efeitos (effect) e os parâmetros (param) de cada efeito - e a abstração de ChangeMessage.

### domain.multistomp

Toda a abstração pertinente à pedaleira é representada nesta camada. Teremos:

* Multistomp - Abstração da pedaleira
* Patch - Bancos de efeitos que a pedaleira possui
* Effects - Efeitos inseridos em determinado patch
* Param - Determinado parâmetro de um efeito

### domain.message

A comunicação é feita entre as camadas do sistema basicamente através ChangeMessage<?>. Este especifica qual fora a mudança e sob qual objeto esta deverá persistir o efeito.

Sua implementação é baseada em Lista encadeada (Linked List), onde a raiz é sempre uma ChangeMessage<Multistomp>. Caso a mudança tenha sido feita no nível superior (ou seja, em algum Patch deste Multistomp), ChangeMessage.nextMessage() apontará para um ChangeMessage<Patch>, assim suscetivamente até que a causa (ChangeMessage.cause()) seja diferente de CommonCause.SUPER.

## Controller

Todo o serviço disponibilizado nesta biblioteca encontra-se a partir da classe PedalController. Este é o ponto principal que vincula a aplicação que utiliza esta biblioteca com todo o sistema interno. Ou seja, PedalController serve como uma Façade do sistema.

### Funções de PedalController

* PedalController recebe requisições (chamada de métodos) da aplicação que utiliza esta biblioteca para alterar alguma configuração de Multistomp;
* PedalController é notificado (por observar Multistomp) por Multistomp quando alguma mudança é ocorrida neste;
* PedalController notifica MidiConnection (através de um ChangeMessage) que houve uma mudança em Multistomp (para assim atualizar a pedaleira física);
* PedalController é notificado por MidiConnection (através de um ChangeMessage) quando alguém altera alguma configuração diretamente da pedaleira física;
* PedalController pede para MultistompChanger traduzir a notificação (o ChangeMessage que recebe) de MidiConnection.

## Connection

Toda a parte que define como se deve a conexão entre a pedaleira e a biblioteca fica nesta camada. Esta é subdividida nas camadas:

### Interface

MidiConnection recebe as requisições de PedalController, manda encodificar e depois pede para Sender enviar à pedaleira física;
MidiConnection recebe as requisições da pedaleira física, manda decodificar e depois notifica PedalController para que este atualize a Multistomp;

### Codification

Composta pelas classes:

* MessageEncoder: Recebe uma ChangeMessage e transforma para MidiMessage
* MessageDecoder: Recebe uma MidiMessage e transforma-a em ChangeMessage

### Transport:

Responsável pela implementação da conexão com a pedaleira física. A conversa se dá através de MidiMessage's.

* Sender: Envia uma MidiMessage á pedaleira física;
* Receiver: Recebe uma MidiMessage da pedaleira física.