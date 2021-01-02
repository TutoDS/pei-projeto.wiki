<a style="text-align:center; margin-top: 5%;"><img src="./media/logo-ipp.png" alt="ESTG" width="250px" /></a>

<br />

# Objetivos
Através das ferramentas lecionadas durante a unidade curricular, bem como as linguagens abordadas, este projeto tem como objetivo conseguir recolher informação dos sites da **Worten** e da **FNAC**, procendendo de seguida à sua estruturação.<br />
Após a extração e estruturação de toda a informação é esperado que o resultado seja um católogo de produtos de ambas as lojas, conseguindo também visualizar um histórico de preços de cada produto, neste caso, de cada smartphone.

# Observações
De todos os objetivos que foram pedidos pelos docentes, a única não implementada foi a comparação de preços entre as duas lojas, uma vez que em algumas situações não era possível.<br />
Quanto a esta questão foram tidos em consideração vários fatores, bem como idealizadas algumas formas de conseguir realizar esta funcionalidade.<br />
Inicialmente, foi ponderado estabelecer uma comparação por forma a encontrar algo em comum entre as duas lojas, algum código, id ou outro atributo, porém não teve sucesso. Outra forma seria comparar "pedaços" de informação, ou seja, comparar marca, modelo, memória RAM, cor e memória interna, mas novamente, existiram situações em que não era possível. Além disso, ambas as lojas usam formas diferentes de representar o mesmo smartphone, por exemplo:
+ **Worten:** Smartphone SAMSUNG Galaxy A50 (4GB - 64GB - Preto);
+ **FNAC:** Smartphone Samsung Galaxy A50 - A505F - Preto;

Assim sendo, optamos por realizar histórico de preços por loja, ou seja, registar em vários momentos o preço para determinado smartphone e esta funcionalidade foi implementada com sucesso, conseguindo gerar um gráfico para estas alterações de preço. Na imagem abaixo é possível visualizar um exemplo desta funcionalidade.

<br />

<a href="#">
    <img src="media/endpoints/prices_fnac.PNG">
</a>
<small><b>Legenda:</b> histórico de preços de um terminado smartphone na loja <b>FNAC</b></small>
<br />

Outro problema detectado está relacionado com os gráficos que, por vezes, não renderizam, sendo necessário clicar no botão **Ver Gráfico** e dar *refresh* na página para este carregar devidamente, porém não encontramos nenhuma forma de resolver este problema.

# .gitignore
Este é um ponto que achamos importante referir, uma vez que implica algumas alterações na estrutura do nosso repositório.<br />
Inicialmente o repositório não continha nenhum ficheiro `.gitignore`, contudo foi encontrada a necessidade de criar este ficheiro e adicionar todos os ficheiros do **BaseX**, exceto a pasta *webapp*.<br />
O problema consistia essencialmente nos ficheiros de configuração do **BaseX** que armazenam o *path* onde o programa foi executado, logo ao correr noutro computador existiam alguns erros por causa destes ficheiros.<br />
A solução encontrada passa por adicionar todos os ficheiros do **BaseX** (exceto a pasta *webapp*) ao `.gitignore`, sendo necessário extrair os restantes ficheiros.

#### Ficheiro `.gitignore` existente no repositório

Para além dos ficheiros referidos anteriormente, o ficheiro `.gitignore` contém também ficheiros ocultos dos editores utilizados, bem como ficheiros adicionados pelo sistema **macOS** (`.DS_STORE`, ...).

```gitignore
# General
.DS_Store
.AppleDouble
.LSOverride

# Icon must end with two \r
Icon

# Thumbnails
._*

# Files that might appear in the root of a volume
.DocumentRevisions-V100
.fseventsd
.Spotlight-V100
.TemporaryItems
.Trashes
.VolumeIcon.icns
.com.apple.timemachine.donotpresent

# Directories potentially created on remote AFP share
.AppleDB
.AppleDesktop
Network Trash Folder
Temporary Items
.apdisk

# oXygenXMLEditor
/**/out/

# VisualStudioCode
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json

# VisualStudioCode Patch
.history

# BaseX
basex/CHANGELOG
basex/LICENSE
basex/readme.txt
basex/BaseX.jar
basex/.basexhome
basex/.basexgui
basex/src
basex/repo
basex/lib
basex/etc
basex/data
basex/bin
basex/webapp/.xml
basex/.basex
```

<br />
<hr>

**Nota:** para facilitar o uso do repositório foi adicionado o ficheiro *.zip* com os ficheiros originais do **BaseX**, sendo para tal necessário apenas extrair este ficheiro e copiar todos os restantes ficheiros, exceto a pasta *webapp*,