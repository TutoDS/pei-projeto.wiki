<a style="text-align:center; margin-top: 5%;"><img src="media/logo-ipp.png" alt="ESTG" width="250px" /></a>

<br />

Para a extração da informação foi utilizada a ferramenta **Postman** em conjunto com o **Cheerio**.
<br />
Para conseguir extrair devidamente toda a informação foi realizado o seguinte código:

## Código gerado

>**Nota:** para testar e visualizar o código apresentado abaixo é possível importar o ficheiro `colection.json` disponível no repositório.

### Funções criadas:
Para auxiliar na extração foram criadas duas funções genéricas que são utilizadas em ambos os ficheiros, sendo elas:

#### formatedDate:
Esta função tem como objetivo receber a data e hora no seguinte formato `Horas:minutos dia/Mês/ano`. Foi criada essencialmente para manter o restante código mais organizado, sendo apenas chamada a função (`formatedDate()`) quando necessário.

```javascript
function formatedDate() {
    let currentDateTime = new Date()

    var time = [currentDateTime.getHours(), currentDateTime.getMinutes()].join(":")s
    var date = [currentDateTime.getDate(), currentDateTime.getMonth() + 1, currentDateTime.getFullYear()].join("/")

    return [date,time].join(' ')
}
```

#### isEmpty:
Para validar se o objeto criado para armazenar toda a informação na extração está ou não vazio, foi criada a função `isEmpty`, que indica `TRUE` no caso  de estar vazio e `FALSE` no caso de conter elementos.
```javascript
function isEmpty(obj) {
    for(var key in obj) {
        if(obj.hasOwnProperty(key))
            return false;
    }
    return true;
}
```

### Código para extração de dados no site da **FNAC**
```javascript
pm.test("get FNAC price history", () => {
    var fnacHistory = pm.environment.get("fnacHistory");

    if (fnacHistory == null || fnacHistory.length == 0) {
        var data = {}
    } else {
        var data = JSON.parse(fnacHistory)
    }

    var fnacLogo = html.find('link[rel="apple-touch-icon"]').get(0).attribs.href
    fnacLogo = fnacLogo.split("?")
    fnacLogo = fnacLogo[0]

    // If data = {}, add all shop info
    if (isEmpty(data)) {
        data.name = html.find("span.Header__logo-title").get(0).children[0].data
        data.url = html.find("a.Header__logo").get(0).attribs.href
        data.logo = fnacLogo
        data.products = []
    }

    var result = html.find("div.Article-mosaicItem")

    for (i = 0; i < result.length; i++) {

        // Get Details
        var getDetails = result.find("a.thumbnail-titleLink").get(i).children[0].data
        getDetails = getDetails.split(" - ")
        getDetails = getDetails.splice(1)
        getDetails = getDetails.join(" - ")

        // Remove Smartphone in Title
        var cleanTitle = result.find("a.thumbnail-titleLink").get(i).children[0].data

        // Remove Smartphone word in Title
        if (cleanTitle.includes("Smartphone")) {
            cleanTitle = cleanTitle.split("Smartphone ")[1]
        }

        // Remove hardware specifications in title
        cleanTitle = cleanTitle.split(" -")[0]

        var productPrice

        if (result.find("div.js-ProductBuy").get(i).children[1] == undefined) {
            productPrice = null
        } else {
            productPrice = (result.find("a.js-ProductBuy-add").get(i).attribs["data-tracking-price-adh"].length > 0) ? result.find("a.js-ProductBuy-add").get(i).attribs["data-tracking-price-adh"] : result.find("a.js-ProductBuy-add").get(i).attribs["data-tracking-price-mp"]

            productPrice = productPrice.split(',')
            productPrice = (productPrice[1] != null) ? [productPrice[0], productPrice[1]].join('.') : [productPrice[0], '00'].join('.')
        }

        var productFields = {
            productID: result.find("article.thumbnail-content").get(i).attribs["data-product-id"],
            title: cleanTitle,
            description: getDetails,
            link: result.find("a.thumbnail-titleLink").get(i).attribs.href,
            brand: result.find("div.thumbnail-sub").get(i).children[3].children[0].children[0].data,

            image: (result.find("img.thumbnail-imgContent").get(i).attribs["data-lazyimage"] == undefined) ? result.find("img.thumbnail-imgContent").get(i).attribs["src"] : result.find("img.thumbnail-imgContent").get(i).attribs["data-lazyimage"],

            graph:"https://quickchart.io/chart?c={type:'line',data:{labels:['" + formatedDate() + "'],datasets:[{label:'Preço', data:["+(result.get(i).attribs['data-price'])+"], fill:false,borderColor:'blue',backgroundColor:'white'}]}}",

            history: [{
                dateTime: formatedDate(),
                price: productPrice
            }]
        }

        var historyFields = {
            dateTime: formatedDate(),
            price: productPrice
        }

        if (data.products.length == 0) {
            data.products.push(productFields)
        } else {

            // Variable to validate if the ID is found or not
            var idFound = false

            for (k = 0; k < data.products.length; k++) {
                if (data.products[k].productID == result.find("article.thumbnail-content").get(i).attribs["data-product-id"]) {
                    // ID equals, only add history
                    data.products[k].history.push(historyFields)

                    // Array with all history dates
                    var graphDates=[]
                    // Array with all history dates
                    var graphPrices=[]
                    //Complete te array
                    for(l =0; l < data.products[k].history.length;l++ ){
                        graphDates.push(data.products[k].history[l].dateTime)
                        graphPrices.push(data.products[k].history[l].price)
                    }
                    //update the graphic to display
                    data.products[k].graph= "https://quickchart.io/chart?c={type:'line',data:{labels:['"+(graphDates.join("','"))+"'],datasets:[{label:'Preço', data: ["+graphPrices.join(",")+"], fill:false,borderColor:'blue',backgroundColor:'white'}]}}"

                    idFound = true
                }
            }

            // ID not found, add all product fields
            if (idFound == false) { data.products.push(productFields) }
        }
    }

    pm.environment.set("fnacHistory", JSON.stringify(data))
    console.log(JSON.parse(pm.environment.get("fnacHistory")))
})
```

### Código para extração de dados no site da **Worten**
```javascript
pm.test("get Worten price history", () => {
    // Validate if my variable are empty or not
    if (pm.environment.get("wortenHistory") == null || pm.environment.get("wortenHistory").length == 0) {
        var data = {}
    } else {
        var data = JSON.parse(pm.environment.get("wortenHistory"))
    }

    // Get array of products
    var result = html.find("div.w-product")

    // Get base url
    var wortenUrl = html.find('meta[property="og:url"]').get(0).attribs.content // return current page url
    wortenUrl = wortenUrl.split("/")
    wortenUrl = ["https://", wortenUrl[2]].join("") // only want https://www.worten.pt

    // Get Logo and add base url
    var wortenLogo = html.find(".header__logo").get(0).children[1].children[0].attribs.src
    wortenLogo = [wortenUrl, wortenLogo].join("")


    // If data = {}, add all shop info
    if (isEmpty(data)) {
        data.name = html.find(".header__logo").get(0).children[1].children[0].attribs.alt
        data.url = wortenUrl
        data.logo = wortenLogo
        data.products = []

    }

    for (i = 0; i < result.length; i++) {

        var historyFields = {
            dateTime: formatedDate(),
            price:result.get(i).attribs['data-price']
        }

        var getDetails = result.find('h3.w-product__title').get(i).children[0].data
        // For special cases where there's no description
        if(!getDetails.includes("(")){
            getDetails = "Missing"
        }else{
            getDetails = getDetails.split("(")
            getDetails = getDetails[1].split(")")[0]
        }

        var getTitle = result.find('h3.w-product__title').get(i).children[0].data
        if(getTitle.includes("Smartphone")){
            getTitle = getTitle.replace("Smartphone ","")

        }
        if(getTitle.includes("(")){
            getTitle = getTitle.split(" (")[0]
        }

        var productFields = {
            productID: result.get(i).attribs["data-id"],
            title: getTitle,
            description: getDetails,
            link: "https://worten.pt" + result.find('a.w-product__url').get(i).attribs.href,
            brand: result.get(i).attribs['data-brand'],
            image: "https://worten.pt" + result.find("figure.w-product__image").find("img").get(i).attribs["data-src"],

            graph:"https://quickchart.io/chart?c={type:'line',data:{labels:['" + formatedDate() + "'],datasets:[{label:'Preço', data:["+(result.get(i).attribs['data-price'])+"], fill:false,borderColor:'blue',backgroundColor:'white'}]}}",

            history: [{
                dateTime: formatedDate(),
                price: result.get(i).attribs['data-price']
            }]
        }

        if (data.products.length == 0) {
            data.products.push(productFields)
        } else {
            // Variable to validate if the ID is found or not
            var idFound = false

            for (k = 0; k < data.products.length; k++) {
                if (data.products[k].productID == result.get(i).attribs["data-id"]) {
                    // ID found, only add history
                    data.products[k].history.push(historyFields)

                    // Array with all history dates
                    var graphDates=[]
                    // Array with all history prices
                    var graphPrices=[]

                    //Complete te array
                    for(l =0; l < data.products[k].history.length;l++ ){
                        graphDates.push(data.products[k].history[l].dateTime)
                        graphPrices.push(data.products[k].history[l].price)
                    }

                    //update the graphic to display
                    data.products[k].graph= "https://quickchart.io/chart?c={type:'line',data:{labels:['"+(graphDates.join("','"))+"'],datasets:[{label:'Preço', data: ["+graphPrices.join(",")+"], fill:false,borderColor:'blue',backgroundColor:'white'}]}}"

                    idFound = true
                }
            }

            if (!idFound) {
                // ID not found, add all fields
                data.products.push(productFields)
            }
        }
    }

    pm.environment.set("wortenHistory", JSON.stringify(data))
    console.log(JSON.parse(pm.environment.get("wortenHistory")))
})
```