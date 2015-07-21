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
## Fiddler
Открываем меню **Rules -> Customize Rules...**

В конце функции **OnBeforeRequest** дописываем
```
if ( oSession.HostnameIs('<адрес основного сервера>') && oSession.uriContains('<название модуля интерфейса латиницей>') ) {
    oSession.host = '<адрес локального стенда>';
}

if ( oSession.HostnameIs('<адрес локального стенда>') && oSession.uriContains('<название модуля интерфейса латиницей>') ) {
    var oRegEx1 = /\.v.+\.module/,
        oRegEx2 = /\.v.+\./,
        oRegEx3 = /\/debug\//,
        oUri = oSession.url;
    
    oUri = oUri.replace(oRegEx1, '.module');
    oUri = oUri.replace(oRegEx2, '.');
    oUri = oUri.replace(oRegEx3, '/');
    FiddlerObject.log(oUri);
    oSession.url = oUri;
}
```
###
Живой пример
```
        if ( oSession.HostnameIs("test-inside.tensor.ru") && oSession.uriContains('Aktivnye_prodaji') ) {
            oSession.host = 'r02-yakovlev:1001';
        }
        
        if ( oSession.HostnameIs("r02-yakovlev:1001") && oSession.uriContains('Aktivnye_prodaji') ) {
            var oRegEx1 = /\.v.+\.module/,
                oRegEx2 = /\.v.+\./,
                oRegEx3 = /\/debug\//,
                oUri = oSession.url;
            
            oUri = oUri.replace(oRegEx1, '.module');
            oUri = oUri.replace(oRegEx2, '.');
            oUri = oUri.replace(oRegEx3, '/');
            FiddlerObject.log(oUri);
            oSession.url = oUri;
        }
```

## JS
Чтобы зарегистрировать новый файл на клиенте необходимо перед попыткой его загрузки (например в начале файла модуля использующего новый компонент) выполнить
`$ws._const.jsModules['<Название.Компонента>'] = $ws._const.ResourcePath + '<название модуля интерфейса латиницей>/<путь до компонента латиницей>/<Название.Компонента>.module.js';`

## Браузеры
После введения HSTS браузеры стали фиксироваться на https протоколе если единажды им удавалось таковвым воспользоваться. Протокол https делает невозможной работу через fiddler.
* Чтобы очистить "память" HSTS в Chrome https://kamaradski.com/2856/chrome-clear-hsts-state-http-strict-transport-security
* Чтобы очистить "память" HSTS в Firefox https://support.mozilla.org/ru/questions/919498