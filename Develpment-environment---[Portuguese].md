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

1. Faça o login no AWS Management Console e abra o console do Amazon S3 em https://console.aws.amazon.com/s3.
2. Clique em Create Bucket.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-1.png)

3. Na caixa de diálogo Create a Bucket, na caixa Bucket Name, insira um nome de bucket. **Guarde bem o nome do bucket que você vai precisar usá-lo na configuração do servidor mais adiante**

## Criando filas no Amazon SQS

Nessa etapa nós vamos criar duas filas para envio de mensagens para o [serviço](https://github.com/nfscan/ocr-process-service) que processa os cupons fiscais. Siga esse procedimento para as filas: ```DES-NFSCAN-OCR-PROCESS-IN```, ```DES-NFSCAN-OCR-PROCESS-OUT```

1. Faça o login no AWS Management Console e abra o console do Amazon SQS em https://console.aws.amazon.com/sqs.
2. Clique em Create New Queue.
3. Preencha o nome da fila ( mencionado acima )

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-2.png)

4. Clique em Create Queue