## Perguntas frequentes

**O que é o nfscan?**<br/>
O nfscan é um software que analisa a foto de um cupom fiscal e automaticamente reconhece os dados necessários para fazer sua doação (CNPJ, número do cupom, data e valor).

**O nfscan é um software livre?**<br/>
Sim. Todo o conjunto de projetos disponíveis nesse repositório são de código aberto. Você pode usar e editar para fins não comerciais. [Veja nossa licença Creative Commmons aqui](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt).

**Não estou achando o app na App Store ou Google Play**<br/>
O nfscan em si não é um app para celular. O nfscan é a tecnologia permite que um app ou site faça o reconhecimento dos cupons fiscais.

**Gostaria de cadastrar minha ONG para receber os benefícios**<br/>
 Para receber os benefícios é necessário que sua ONG crie um app próprio usando nossa tecnologia. Veja mais abaixo.

**Sou de uma ONG e gostaria de utilizar o nfscan. O que é preciso fazer?**<br/>
Você precisa ter [uma conta na AWS](https://aws.amazon.com/) e configurar sua conta de acordo com a [arquitetura proposta](https://github.com/nfscan/nfscan/tree/master/01-Architecture) e criar seu app customizando os modelos disponíveis nesse repositório. Veja mais abaixo.

**Onde encontro as instruções de instalação na minha conta AWS?**<br/>
Estamos trabalhando para desenvolver um tutorial passo-a-passo para que outras pessoas possam configurar uma conta AWS com o mínimo de conhecimento em tecnologia possível. Caso queria ficar em dia com nossos avanços técnicos e de documentanção clique em watch no [nosso repositório](https://github.com/nfscan/nfscan) no github.

**Tenho o nfscan instalado na minha conta AWS. Onde eu encontro o aplicativo para enviar os cupons fiscais para o servidor?**<br/>
* Você pode utilizar nosso [aplicativo modelo]((https://github.com/nfscan/ios-receipt-scan-example)), também conhecido como white label. Esse aplicativo contém todas as chamadas que o servidor do nfscan espera receber. Você precisa apenas configurar o endereço do seu servidor no arquivo [Constants.m](https://github.com/nfscan/ios-receipt-scan-example/blob/master/ios-receipt-scan-example/Constants.m#L52).
* Você pode desenvolver outro aplicativo que faça as chamadas que o servidor do nfscan espera receber.

**Como os cupons doados usando o nfscan são registrados no programa Nota Fiscal Paulista**<br/>
 O painel de administração do nfscan gera uma planilha com todas as doações para a ONG subir diretamente no site do Governo usando sua própria senha.

**Só funciona no Estado de São Paulo? **<br/>
O software foi criado com base no programa da Nota Fiscal Paulista. Em breve vamos analisar a sua aplicação em outros Estados. Se tiver mais informações sobre como adaptar o software para o seu Estado, use o painel de [issues do Github](https://github.com/nfscan/nfscan/issues).

**Sou um programador e gostaria de contribuir, como faço?**<br/>
Ótimo! Toda ajuda é muito bem vinda. Nesse caso faça um fork do repositório e trabalhe em cima dele. Assim que você terminar suas melhorias tudo que você tem que fazer é nos enviar um pull request. Nós vamos avaliar e discutir juntos e se tudo estiver correto a gente adiciona suas melhorias no código do repositório ajudando assim todas as outras pessoas/ONGs que utilizam o nfscan.

**Tenho dúvidas e/ou encontrei algum erro. Como eu entro em contato com vocês?**<br/>
Pedimos que toda comunicação seja feita através das [issues do Github](https://github.com/nfscan/nfscan/issues). Dessa maneira todas elas ficarão centralizadas e outras pessoas com a mesma dúvida poderão encontrar possíveis respostas lá.