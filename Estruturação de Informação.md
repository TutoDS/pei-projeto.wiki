<a style="text-align:center; margin-top: 5%;"><img src="./media/logo-ipp.png" alt="ESTG" width="250px" /></a>

<br />

Para a realização deste projeto foi necessário idealizar previamente a estrutura de toda a informação, tanto a nível do objeto JSON (no **Postman**), como do XML onde ficará armazenada toda a informação.

# JSON
A estrutura idealizada para o objeto JSON foi a seguinte:
>**Nota:** os dados abaixo são meramente para representar a estrutura
```json
{
    name: "Worten",
    url: "https://worten.pt",
    logo: "https://worten.pt/img/w-logo-worten.svg",
    products: [
        {
            productID: "1058907417"
            title: "Smartphone SAMSUNG Galaxy A70 (6.7'' - 6 GB - 128 GB - Preto)"
            description: "6.7'' - 6 GB - 128 GB - Preto"
            link: "https://worten.pt/..."
            brand: "SAMSUNG"
            image: "https://worten.pt/i/..."
            history: [
                {
                    dateTime: "11/1/2020 9:45"
                    price: "375.99"
                }
            ]
        }
    ]
}
```

# XML
O XML armazenado pode ser enviado de duas formas: através do método **POST** em que o *body* contém diretamente código XML; ou então, através do envio de um JSON, sendo convertido posteriormente no BaseX.
<br />
Apesar do método utilizado, a estrutura será:

>**Nota:** os dados abaixo são meramente para representar a estrutura

```xml
<shop>
    <name>Worten</name>
    <url>https://www.worten.pt</url>
    <logo>https://www.worten.pt/img/w-logo-worten.svg</logo>
    <products>
        <product>
            <productID>1064019776</productID>
            <title>iPhone 11 APPLE</title>
            <description>6.1'' - 64 GB - Branco</description>
            <link>https://worten.pt/...</link>
            <brand>APPLE</brand>
            <image>https://worten.pt/i/...</image>
            <graph>https://quickchart.io/...</graph>
            <history>
                <price_history>
                    <dateTime>15/1/2020 10:45</dateTime>
                    <price>792.99</price>
                </price_history>
            </history>
        </product>
    </products>
</shop>
```