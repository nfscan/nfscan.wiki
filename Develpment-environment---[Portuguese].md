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
