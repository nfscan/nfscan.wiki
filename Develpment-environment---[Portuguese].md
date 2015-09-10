# Preparando o ambiente de desenvolvimento

## Pré requisitos
* Você precisa ter [uma conta na AWS](https://aws.amazon.com/)
* Você precisa ter acesso a uma IDE Java que suporte projetos em Maven (usarei o [IntelliJ](https://www.jetbrains.com/idea/) neste exemplo)
* [JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/index.html) ou superior

## Configuração de recursos na AWS

Para montar o ambiente de desenvolvimento vamos utilizar os seguintes serviços.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-0.png)

## Criando um bucket Amazon S3

Nessa etapa nós vamos criar um bucket para receber e armazenar as notas fiscais em um local seguro e durável.

+ Faça o login no AWS Management Console e abra o console do Amazon S3 em https://console.aws.amazon.com/s3.
+ Clique em Create Bucket.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-1.png)

+ Na caixa de diálogo Create a Bucket, na caixa Bucket Name, insira um nome de bucket. **Guarde bem o nome do bucket que você vai precisar usá-lo na configuração do servidor mais adiante**

## Criando filas no Amazon SQS

Nessa etapa nós vamos criar duas filas para envio de mensagens para o [serviço](https://github.com/nfscan/ocr-process-service) que processa os cupons fiscais. Siga esse procedimento para as filas: ```DES-NFSCAN-OCR-PROCESS-IN```, ```DES-NFSCAN-OCR-PROCESS-OUT```

+ Faça o login no AWS Management Console e abra o console do Amazon SQS em https://console.aws.amazon.com/sqs.
+ Clique em Create New Queue.
+ Preencha o nome da fila ( mencionado acima )

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-2.png)

+ Clique em Create Queue

## Criando tables no Amazon DynamoDB

Nessa etapa nós vamos criar algumas necessárias para o funcionamento do nfscan.

+ Faça o login no AWS Management Console e abra o console do Amazon DynamoDB em https://console.aws.amazon.com/dynamodb.

### Tabela OCR transaction
+ Clique em Create Table.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-3.png)

+ Preencha os dados como na imagem abaixo:

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-4.png)

+ Clique em continue em todos os steps até o último passo.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-5.png)

### Tabela Tax Receipt
+ Clique em Create Table.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-3.png)

+ Preencha os dados como na imagem abaixo:

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-6.png)

+ Clique em continue em todos os steps até o último passo.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-7.png)

### Tabela Tax Receipt Archive
+ Clique em Create Table.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-3.png)

+ Preencha os dados como na imagem abaixo:

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-8.png)

+ Clique em continue em todos os steps até o último passo.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-9.png)

## Criando um usuário no Amazon IAM

Nessa etapa nós vamos criar uma policy para permitir acessos ao recursos que acabamos de criar e um usuário do qual vamos associar esta policy.  

Para isso você precisará saber duas coisas:
+ region - Vou utilizar ```sa-east-1``` para o AWS Region de São paulo. Caso esta não seja a região em que você vai colocar o nfscan verifique o [código da sua região](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html).
+ account id - Vou utilizar o número 000000000000 como meu account id, para saber o seu visite https://console.aws.amazon.com/billing/home#/account

Para criar a policy siga os seguintes passos:

+ Faça o login no AWS Management Console e abra o console do Amazon IAM em https://console.aws.amazon.com/iam/home.
+ Clique em Policies.

<img src="https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-12.png" width="200px"/>

+ Clique em Create Policy.
+ Clique em em Select na seção de Create Your Own Policy.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-13.png)

+ Preencha os campos conforme a figura abaixo. O conteúdo do Policy Document pode ser encontrado [aqui](https://github.com/nfscan/nfscan/blob/master/04-Infrastructure/01-IAM/01-Development/nfscan_development_policy.json). **Não se esqueça de substituir o account id e o region de acordo com suas configurações**.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-14.png)

+ Clique em Create Policy.

Agora que temos tudo em mãos, vamos criar o usuário de desenvolvimento.

+ Faça o login no AWS Management Console e abra o console do Amazon IAM em https://console.aws.amazon.com/iam/home#users.
+ Clique em Create New Users.
+ Crie um usuário chamado ```nfscan_development``` e **marque a opção** Generate an access key for each user.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-10.png)

+ No final do processo, isso irá gerar uma access key e uma secret key. Copie isso em algum lugar que você tem certeza que não vai perder.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-11.png)

Agora temos que associar a policy que criamos a esse usuários:

+ Abra o console do Amazon IAM em https://console.aws.amazon.com/iam/home#users.
+ Clique usuário ```nfscan_development```.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-15.png)

+ Clique no botão Attach Policy

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-16.png)

+ Marque a policy de nome ```nfscan_development_policy``` e clique em Attach Policy

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-17.png)

## Executando o servidor localmente. 

Nessa etapa vamos utilizar as chaves de acesso do usuário que criamos e o nome do bucket criado no começo do tutorial. Após isso, estaremos prontos para executar o servidor localmente.

+ Importe o projeto maven na IDE.
+ Edite o arquivo com as variáveis obtidos nos passos anteriores.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-18.png)

+ Crie uma configuração Maven com os seguintes parâmetros.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-19.png)

+ Clique em Run.

Se você seguiu os passos corretamente você deve visualizar algo bem similar a isso:

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-20.png)

Agora que você já configurou o servidor web o nfscan é hora de configurar o ocr-process-service. Este serviço é o que recebe as notas enviadas pelo web server e diz os dados que ele encontrou. As instruções podem ser [encontradas aqui](https://github.com/nfscan/ocr-process-service).

Pronto. :+1: 