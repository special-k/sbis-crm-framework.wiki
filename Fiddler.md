#Цель
Настроить проброску локальных js и xhtml файлов в браузер при заходе на основные сервера (боевой, dev, test...).

#Мотивация
* исправление ошибок в рамках _настоящего_ окружения;
* использоваение основных стендов (а не локальных) для разработки.

#Требования
* Fiddler
* FidlerScript
* Локальный стенд для открытия локальных файлов (т.е. от стенда нужен только веб-сервер).

#Настройка
Открываем меню **Rules -> Customize Rules...**

В конце функции **OnBeforeRequest** дописываем
```
if ( oSession.HostnameIs('<адрес основного сервера>') && oSession.uriContains('<название модуля интерфейса латиницей>') ) {
    oSession.host = '<адрес локального стенда>';
}

if ( oSession.HostnameIs('<адрес локального стенда>') && oSession.uriContains('<название модуля интерфейса латиницей>') ) {
    var oRegEx1 = /\.v.+\.module/,
        oRegEx2 = /\.v.+\./,
        oUri = oSession.url;
    
    oUri = oUri.replace(oRegEx1, '.module');
    oUri = oUri.replace(oRegEx2, '.');
    FiddlerObject.log(oUri);
    oSession.url = oUri;
}
```