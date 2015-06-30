## Chamadas da API pública no nfscan

Esta wiki foi criada para documentar as chamadas que o servidor do nfscan espera receber e quais respostas ele devolve para cada caso. Os métodos estão em ordem de chamada para facilitar o entendimento.

### POST /fe/taxreceipts/process/auth.action

Gera uma senha e um identificador de transação que deverá ser processado e guardado para as próximas requisições durante uma doação. Caso você esteja no ambiente de desenvolvimento a senha gerada será sempre ```PASS``` e qualquer valor que você enviar como contra senha (nas próximas requisições) ele aceitará prontamente, porém para ambiente de produção se faz necessário que você implemente um padrão de geração de senhas e contra senhas que somente seu servidor e app mobile sabem como entender/validar/processar alterando o este arquivo [aqui](https://github.com/nfscan/nfscan/blob/master/02-Sourcecode/nfscan-server/src/main/java/cc/nfscan/server/utils/SignatureUtils.java).

**Retorno**

```JSON
{
    "transactionId": "xxxxxxxxxxxxxxxxxx",
    "signature": "PASS"
}
```

Mais informações sobre esta requisição consulte o [javadoc](http://www.nfscan.cc/docs/nfscan/apidocs/cc/nfscan/server/controller/fe/TaxReceiptMobileController.html#auth())

### POST /fe/taxreceipts/process/start.action

Inicia o processo extração de dados de um cupom fiscal. Este processo envia a requisição de processamento para uma fila que será processada posteriormente pelo serviço [ocr-process-service](https://github.com/nfscan/ocr-processing-service).

**Parâmetros**

Nome | Descrição | Obrigatório
--- | --- | ---
base64Image | Imagem codificada em Base64. Recomendamos que esta seja um JPEG com qualidade .90 por questões de tamanho, porém o [ocr-process-service](https://github.com/nfscan/ocr-processing-service) suporta outros tipos de imagem como gif, png, jpeg, tiff | Sim
transactionId | Identificador de transação obtido na requisição auth | Sim
counterSignature | Contra senha gerada a partir da senha obtida na requisição auth. Se você estiver no ambiente de desenvolvimento qualquer valor informado aqui será aceito. | Sim

**Retorno**

```JSON
{
    "success": true
}
```

Mais informações sobre esta requisição consulte o [javadoc](http://www.nfscan.cc/docs/nfscan/apidocs/cc/nfscan/server/controller/fe/TaxReceiptMobileController.html#start(java.lang.String,%20java.lang.String,%20java.lang.String)) 

### POST /fe/taxreceipts/process/check.action

Verifica se o pedido de extração de dados já foi concluído pelo serviço [ocr-process-service](https://github.com/nfscan/ocr-processing-service). Você pode chamar este serviço indefinida vezes, porém recomendamos que faça com um limite de tentativas para situações em que houve algum erro ao processar tal cupom fiscal. Ex.: Chamadas de 3 em 3 segundos com o limite máximo de chamadas de 10. a.k.a. 30 segundos de timeout antes de informar o usuário que houve algum erro. 

**Parâmetros**

Nome | Descrição | Obrigatório
--- | --- | ---
transactionId | Identificador de transação obtido na requisição auth | Sim
counterSignature | Contra senha gerada a partir da senha obtida na requisição auth. Se você estiver no ambiente de desenvolvimento qualquer valor informado aqui será aceito. | Sim

**Retorno**

Caso o cupom fiscal já tenha sido processado a propriedade ```processed``` será igual a ```true``` e os campos ```cnpj,date,coo,total``` serão retornados.

Os campos ```cnpj,date,coo,total``` são nullable, isso significa que eles poder ser igual a ```null``` caso não seja possível reconhecer algum valor no processo de extração de dados.

```JSON
{
    "success" : true,
    "ocrTransaction" : {
        "processed": true,
        "cnpj": "01234567891234",
        "date": "30/06/2015",
        "coo": "012345",
        "total": 5.67
    }
}
```

Caso o cupom fiscal não foi processado ainda.

```JSON
{
    "success" : true,
    "ocrTransaction" : {
        "processed": false
    }
}
```

Caso houve algum erro por parte do servidor e/ou dos parâmetros informados.

```JSON
{
    "success" : false
}
```

Mais informações sobre esta requisição consulte o [javadoc](http://www.nfscan.cc/docs/nfscan/apidocs/cc/nfscan/server/controller/fe/TaxReceiptMobileController.html#check(java.lang.String,%20java.lang.String)) 

### POST /fe/taxreceipts/process/donate.action

Finaliza o processo de doação de um cupom fiscal. Os dados doados vão para uma interface de administração onde poderão ser visualizadas todas as doações feitas através dos aplicativos que utilizam o nfscan.

**Parâmetros**

Nome | Descrição | Obrigatório
--- | --- | ---
cnpj | CNPJ do cupom fiscal | Sim
date | Data do cupom fiscal | Sim
coo | Contador de Ordem de Operação do cupom fiscal | Sim
total | Valor total do cupom fiscal | Sim
transactionId | Identificador de transação obtido na requisição auth | Sim

**Retorno**

```JSON
{
    "success": true
}
```

Caso houve algum erro por parte do servidor e/ou dos parâmetros informados.

```JSON
{
    "success" : false
}
```

Mais informações sobre esta requisição consulte o [javadoc](http://www.nfscan.cc/docs/nfscan/apidocs/cc/nfscan/server/controller/fe/TaxReceiptMobileController.html#donate(java.lang.String,%20java.util.Date,%20java.lang.String,%20double,%20java.lang.String)) 