# Preparando o ambiente de desenvolvimento

## Pré requisitos
* Você precisa ter [uma conta na AWS](https://aws.amazon.com/)
* Você precisa ter acesso a uma IDE Java que suporte projetos em Maven (usarei o [IntelliJ](https://www.jetbrains.com/idea/) neste exemplo)
* [JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/index.html) ou superior

## Configuração de recursos na AWS

Nesse primeiro momento vamos utilizar os seguintes serviços.

![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-0.png)

## Criando um bucket Amazon S3

1. Faça o login no AWS Management Console e abra o console do Amazon S3 em https://console.aws.amazon.com/s3.
2. Clique em Create Bucket.
![](https://github.com/nfscan/nfscan/blob/master/03-Documentation/02-DocAssets/wiki-dev-env-1.png)
3. Na caixa de diálogo Create a Bucket, na caixa Bucket Name, insira um nome de bucket.