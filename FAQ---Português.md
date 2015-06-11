## Perguntas frequentes

**O que é o nfscan?**<br/>
O nfscan é um conjunto de projetos server-side de código aberto que possibilitam o recebimento de um cupom fiscal através de aplicativos mobile ( iOS, Android ).

**Trabalho em uma ONG e gostaria de utilizar o nfscan. O que é preciso fazer?**<br/>
Você precisa ter [uma conta na AWS](https://aws.amazon.com/) e configurar sua conta de acordo com a [arquitetura proposta](https://github.com/nfscan/nfscan/tree/master/01-Architecture). Nesse momento estamos disponibilizando a tecnologia para que cada ONG, através de uma produtora ou programador parceiro, crie seu próprio app para coletar e enviar cupons fiscais para serem analisados e doados através do nfscan.

**Onde encontro as instruções de instalação na minha conta AWS?**<br/>
Estamos trabalhando para desenvolver um tutorial passo-a-passo para que outras pessoas possam configurar uma conta AWS com o mínimo de conhecimento em tecnologia possível. Caso queria ficar em dia com nossos avanços técnicos e de documentanção clique em watch no [nosso repositório](https://github.com/nfscan/nfscan) no github.

**Tenho o nfscan instalado na minha conta AWS. Onde eu encontro o aplicativo iOS para enviar os cupons fiscais para o servidor?**<br/>
Você tem as seguintes opções:
* Você pode utilizar nosso [aplicativo modelo]((https://github.com/nfscan/ios-receipt-scan-example)), também conhecido como white label. Esse aplicativo contém todas as chamadas que o servidor do nfscan espera receber. Você precisa apenas configurar o endereço do seu servidor no arquivo [Constants.m](https://github.com/nfscan/ios-receipt-scan-example/blob/master/ios-receipt-scan-example/Constants.m#L52).
* Você pode desenvolver outro aplicativo que faça as chamadas que o servidor do nfscan espera receber.

**Sou um programador e gostaria de contribuir, como faço?**<br/>
Ótimo! Toda ajuda é muito bem vinda. Nesse caso faça um fork do repositório e trabalhe em cima dele. Assim que você terminar suas melhorias tudo que você tem que fazer é nos enviar um pull request. Nós vamos avaliar e discutir juntos e se tudo estiver correto a gente adiciona suas melhorias no código do repositório ajudando assim todas as outras pessoas/ONGs que utilizam o nfscan.

**Tenho dúvidas e/ou encontrei algum erro. Como eu entro em contato com vocês?**<br/>
Pedimos que toda comunicação seja feita através das [issues do Github](https://github.com/nfscan/nfscan/issues). Dessa maneira todas elas ficarão centralizadas e outras pessoas com a mesma dúvida poderão encontrar possíveis respostas lá.