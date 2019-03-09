![](http://i64.tinypic.com/xdwldu.jpg)
***
    <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" 
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
    <html xmlns="http://www.w3.org/1999/xhtml">
    <head>
    <title>mostrar oculta capas</title> 
    <meta http-equiv="content-type" content="text/html; charset=utf-8" />
    <style type="text/css">
    /*<![CDATA[*/
    p{
    font-weight: bold;
    font-size: 11pt;
    width: 180px;
    cursor: pointer;
    font-family: arial, serif;
    padding: 5px;
    border: dotted 1px #554F9D;
    margin-bottom: 2px;
    margin-top: 3px;
    background-color:white;
    }
    #Uno,#Dos,#Tres{
    display: none;
    width: 180px;
    font-family: arial, serif;
    padding: 15px 5px;
    border: dotted 1px #554F9D;
    background-color:#A3AD76;
    font-size: 10pt;
    margin-top: 3px;
    margin-bottom:20px;
    }
    /*]]>*/
    </style>
    <script type="text/javascript">
    //<![CDATA[
    function contenido(cual){
    var capas = new Array("Uno", "Dos", "Tres");
    for(var i in capas){
    var e = document.getElementById(capas[i]);
    capas[i] == cual?e.style.display='block':e.style.display='none';        
    }
    }
    //]]>
    </script>
    </head>
    <body>
    <p onclick="contenido('Uno')" >uno</p>
    <div id="Uno">Texto uno</div>
    <p onclick="contenido('Dos')" >dos</p>
    <div id="Dos">Texto dos</div>
    <p onclick="contenido('Tres')" >tres</p>
    <div id="Tres">Texto tres</div>
    </body>
    </html>