<a style="text-align:center; margin-top: 5%;"><img src="media/logo-ipp.png" alt="ESTG" width="250px" /></a>

<br />

# Instruções

Para testar os ***endpoint's*** criados para as necessidades deste projeto é necessário executar o ficheiro ***basexhttp*** localizado na pasta ***bin** do ***BaseX***.<br />
Após execturar este mesmo ficheiro é necessário validar todos os *paths*[\*](#nota-1), verificando se estão corretamente adequados para o computador em questão, uma vez que estes variam de computador para computador.

<a href="#">
    <img src="media/basex-bin.png" alt="Pasta Bin de BaseX">
</a>
<small><b>Legenda:</b> pasta <b>bin</b> do BaseX</small><br />

Para verificar se o servidor do ***BaseX*** foi iniciado corretamente basta aceder ao **[url predefinido](http://localhost:8984/)**[\*](#nota-2) e, caso tudo esteja devidamente operacional, deverá ser mostrada a ***landing page*** criada para possibilitar aceder aos múltiplos ***endpoint's*** criados.

<a href="#">
    <img src="media/endpoints/landing_page.PNG" alt="Pasta Bin de BaseX">
</a>

<br />

# Endpoint's criados

A partir da ***landing page*** apresentada anteriormente é possível aceder alguns dos *endpoint's* criados com o objetivo de obter uma representação visual (neste caso em HTML). <br />

**Nota:** foi criado um ficheiro XSL para cada loja apenas por forma a colocar uma cor diferente de acordo com a loja. Porém a lógica é a mesma, sendo possível utilizar apenas um ficheiro.


Esses *endpoint's* são os seguintes:

## **EndPoint:** [/fnac](http://localhost:8984/fnac)

+ **Método HTTP:** GET;
+ **Finalidade:** *Return* em HTML os valores armazenados no ficheiro ***fnac.pt.xml*** (localizado na pasta *webapp* do BaseX), para isso foi necessário recorrer a um ficheiro XSL (localizado na pasta *webapp/xslt*).

### Código desenvolvido no BaseX

+ **Nome do Ficheiro:** fnacGet.xqm;
+ **Localização:** pasta ***webapp*** do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare
  %rest:GET
  %output:media-type("text/html")
  %rest:path("/fnac")
    function page:getWorten() {
      (:xslt:transform("Worten.xml", "xslt/worten.xsl"):)
        let $in := doc("fnac.pt.xml")
        let $style := doc("xslt/fnac.xsl")
        return xslt:transform-text($in, $style)
    };
```
<a href="#">
    <img src="media/endpoints/fnac.PNG" alt="FNAC">
</a>

<div style="margin: 20px 0" ></div>

<a href="#">
    <img src="media/endpoints/prices_fnac.PNG" alt="FNAC">
</a>
<small><b>Legenda:</b> Pop-up criado para mostrar toda a informação relacionada com os preços obtidos</small>

<br />

## **EndPoint:** [/worten](http://localhost:8984/worten)

+ **Método HTTP:** GET;
+ **Finalidade:** *Return* em HTML os valores armazenados no ficheiro ***worten.xml*** (localizado na pasta *webapp* do BaseX), para isso foi necessário recorrer a um ficheiro XSL (localizado na pasta *webapp/xslt*).

### Código desenvolvido no BaseX

+ **Nome do Ficheiro:** wortenGet.xqm;
+ **Localização:** pasta ***webapp*** do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare
  %rest:GET
  %output:media-type("text/html")
  %rest:path("/worten")
    function page:getWorten() {
      (:xslt:transform("Worten.xml", "xslt/worten.xsl"):)
        let $in := doc("Worten.xml")
        let $style := doc("xslt/worten.xsl")
        return xslt:transform-text($in, $style)
    };
```
<a href="#">
    <img src="media/endpoints/worten.PNG" alt="FNAC">
</a>

<div style="margin: 20px 0" ></div>

<a href="#">
    <img src="media/endpoints/prices_worten.PNG" alt="FNAC">
</a>
<small><b>Legenda:</b> Pop-up criado para mostrar toda a informação relacionada com os preços obtidos</small>

<br />

## EndPoint's para filtragem por marca

Para filtrar a lista de smartphones obtidos foi necessário criar (para ambas as lojas) um *endpoint* que recebe por parâmetro essa mesma marca.<br />

**Como foi idealizada e desenvolvida esta funcionalidade?**<br />
Para realizar esta funcionalidade foi necessário enviar o parâmetro marca (*$brand*) para o URL do *endpoint*, que por sua vez é remetido para o ficheiro XSL. Dentro do ficheiro XSLT foi apenas validado se o produto pertencia a esta marca ou não.<br />
No caso de pertencer passaria a ser mostrado.

**Condição no ficheiro XSL:**
```xquery
 <xsl:choose>
    <xsl:when test="brand = $paramBrand">
        (...)
    </xsl:when>
</xsl:choose>
```

<br />
O código necessário para a devida excução desta funcionalidade encontra-se apresentado abaixo.

#### Código para a loja FNAC
+ **Nome do Ficheiro:** fnacGetBrand.xqm;
+ **Localização:** pasta *webapp* do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare
  %rest:GET
  %output:media-type("text/html")
  %rest:path("/fnac/{ $brand }")
    function page:getFnac($brand) {
        let $in := doc("fnac.pt.xml")
        let $style := doc("xslt/fnacBrand.xsl")
        return xslt:transform-text($in, $style, map {'paramBrand': $brand})
    };
```
#### Código para a loja Worten
+ **Nome do Ficheiro:** wortenGetBrand.xqm;
+ **Localização:** pasta *webapp* do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare
  %rest:GET
  %output:media-type("text/html")
  %rest:path("/worten/{ $brand }")
    function page:getWorten($brand) {
        let $in := doc("Worten.xml")
        let $style := doc("xslt/wortenBrand.xsl")
        return xslt:transform-text($in, $style, map {'paramBrand': $brand})
    };
```

### **EndPoint:** [/worten/{ $brand }](http://localhost:8984/worten/APPLE)
+ **Método HTTP:** GET

>**Nota:** O exemplo abaixo e a hiperligação  deste endpoint são referentes ao exemplo da marca *Apple*

<a href="#"><img src="media/endpoints/worten_apple.PNG" /></a>
<small><b>Legenda:</b> Filtragem de todos os smartphones pela marca passada por argumento (no caso **Apple**)</small>

### **Endpoint:** [/fnac/{ $brand }](http://localhost:8984/fnac/Samsung)

+ **Método HTTP:** GET

>**Nota:** O exemplo abaixo e a hiperligação  deste endpoint são referentes ao exemplo da marca *Samsung*

<a href="#"><img src="media/endpoints/fnac_samsung.PNG" alt="Filtragem por Marca" /></a>

<br />

Para além dos *endpoints* criados com o foco na representação gráfica, foram ainda desenvolvidos outros *endpoints* para determinadas funcionalidades pedidas.

## **EndPoint:** [/worten/xml](http://localhost:8984/worten/xml)

+ **Método HTTP:** GET;
+ **Finalidade:** *Return* o XML da loja **Worten**;

### Código desenvolvido no BaseX

+ **Nome do Ficheiro:** wortenGetXML.xqm;
+ **Localização:** pasta ***webapp*** do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare
  %rest:GET
  %rest:path("/worten/xml")
    function page:getWorten() {
      doc("Worten.xml")
    };
```

<a href="#">
    <img src="media/endpoints/worten_xml.png">
</a>

## **EndPoint:** [/fnac/xml](http://localhost:8984/fnac/xml)

+ **Método HTTP:** GET;
+ **Finalidade:** *Return* o XML da loja **WoFNACrten**;

### Código desenvolvido no BaseX

+ **Nome do Ficheiro:** fnacGetXML.xqm;
+ **Localização:** pasta ***webapp*** do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare
  %rest:GET
  %rest:path("/fnac.pt/xml")
    function page:getFnac() {
      doc("fnac.pt.xml")
    };
```

<a href="#">
    <img src="media/endpoints/fnac_xml.PNG">
</a>

<br />

Para armazenar todas as informações foi necessário criar dois *endpoint's* para o método HTTP **POST**. <br />
Um destes *endpoint's* tem como objetivo enviar diretamente um XML, caso uma outra loja pretenda armazenar a sua lista de smartphones na aplicação.<br />
Por sua vez, o outro *endpoint* criado serve para enviar um código JSON, sendo este *endpoint* utilizado para enviar os valores obtidos através do HTML da **FNAC** e da **Worten**.

## **EndPoint:** [/shop/post/json](http://localhost:8984/shop/post/json)

+ **Método HTTP:** POST;
+ **Finalidade:**
    + Enviar código JSON através do *body*, que posteriormente, será convertido em XML e armazenado na pasta *webapp* do **BaseX**;
    + Após a conversão de JSON para XML e, antes deste ser inserido em ficheiro, o mesmo é validado través de um ficheiro XSD (armazenado em *webapp/xsd*\*[#nota-3](#nota-3));
    + Caso seja validado é criado um ficheiro com o nome armazenado no elemento `<name>`, sendo também criada uma base de dados.
        + **Exemplo:** no caso da loja **Worten** o elemento `<name>` irá conter o texto **worten**, logo o nome do ficheiro será `worten.xml`.

>**Nota:** O exemplo abaixo é para o caso da loja "Worten"

#### Código produzido para o efeito
+ **Nome do Ficheiro:** postRequest.xqm;
+ **Localização:** pasta *webapp* do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare %updating
   %rest:path("/shop/post/json")
   %rest:POST("{$body}")

   function page:postRequest($body) {

    let $json := json:parse($body)
    let $xml :=
      <shop:shop xmlns:shop='http://www.shop-compare.pt/shop'>
        { $json//name }
        { $json//url }
        { $json//logo }
        <products>
          {
            for $prod in $json//products/_
            return <product>
              { $prod/productID }
              { $prod/title }
              { $prod/description }
              { $prod/link }
              { $prod/brand }
              { $prod/image }

               <history>
                  {
                    for $history in $prod/history/_
                    return <price_history>
                      { $history/dateTime  }
                      { $history/price  }
                    </price_history>
                  }
                </history>
            </product>
          }
        </products>
      </shop:shop>

   (: Write File - TODO - validate xml with xsd :)
   let $path := string-join(["Documents/pei-project/basex/webapp/", $xml//name/text(), ".xml"])
   return file:write($path, $xml),

   (: validate xml with xsd :)
   let $xmlName := json:parse($body)//name/text()
   let $xmlPath := doc(string-join([$xmlName, ".xml"]))
   let $schema := doc("xsd/Main.xsd")
   return validate:xsd($xmlPath, $schema),

   (: Create Database :)
   let $name := json:parse($body)//name/text()
   let $path := string-join(["Documents/pei-project/basex/webapp/", $name, ".xml"])
   return db:create($name, $path, ""),

   update:output("O seu pedido foi realizado com sucesso!")

};
```
<div style="margin: 20px 0"></div>
<a href="#">
    <img src="media/endpoints/post_json.PNG" alt="JSON POST">
</a>

## **EndPoint:** [/shop/post/xml](http://localhost:8984/shop/post/xml)

+ **Método HTTP:** POST;
+ **Finalidade:** Enviar código XML através do *body* do pedido, sendo validado no BaseX, através do ficheiro XSD anteriormente referido. No caso de ser validado com sucesso, será criado um ficheiro com o nome armazenado no elemento `<name>`.

>**Nota:** O exemplo abaixo é para o caso da loja "Worten" e do respetivo xml.

#### Código produzido para o efeito
+ **Nome do Ficheiro:** postRequestXML.xqm;
+ **Localização:** pasta *webapp* do BaseX;

```xquery
module namespace page = 'http://basex.org/examples/web-page';

declare %updating
   %rest:path("/shop/post/xml")
   %rest:POST("{$body}")

   function page:worten($body) {

   (: validate xml with xsd :)
   let $xmlName := $body//name/text()
   let $xmlPath := $body
   let $schema := doc("xsd/Main.xsd")
   return validate:xsd(
    $xmlPath, $schema
  ),

   file:write(
    string-join(
      ["Documents/pei-project/basex/webapp/",$body/shop/name/text(), ".xml"]
    ), $body
  ),

   db:create(
    $body/shop/name/text() , string-join(
      ["Documents/pei-project/basex/webapp/", $body/shop/name/text(), ".xml"]
    ), ""
  ),

  update:output(
    "Successful!"
  )

};
```
<div style="margin: 20px 0"></div>
<a href="#">
    <img src="media/endpoints/worten_post_xml.PNG" alt="XML POST">
</a>

<br />
<hr>

### **Notas & Observações**

#### **Nota 1**
>Paths: caminho(s) para o(s) ficheiro(s)

#### **Nota 2**
>Por defeito, o ***basexhttp*** executa na porta **8984**, porém é possível alterar a mesma. Caso esta tenha sido alterada é necessário trocar no *url* pela porta em utilização.

#### **Nota 3**
>Após várias tentativas, o ficheiro XSD não ficou com o formato pretendido uma vez que dava erro ao ser processado pelo BaseX. A única forma de resolver o problema foi colocar elementos complexos (`<xs:complex-type>`) dentro de outros elementos complexos.