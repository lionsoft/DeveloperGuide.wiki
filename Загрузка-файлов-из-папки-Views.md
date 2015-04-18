По умолчанию из папки **`~/Views`** и её подпапок нельзя загружать скрипты и стили, чтобы это исправить необходимо в файле **`web.config`**, который лежит в папке **`~/Views`** перед строчкой  

    <add name="BlockViewHandler" path="*" verb="*" preCondition="integratedMode" type="System.Web.HttpNotFoundHandler" />
   
добавить строки

    <add name="JavaScript" path="*.js" verb="GET,HEAD" type="System.Web.StaticFileHandler" />
    <add name="TypeScriptScript" path="*.ts" verb="GET,HEAD" type="System.Web.StaticFileHandler" />
    <add name="TypeScriptMap" path="*.js.map" verb="GET,HEAD" type="System.Web.StaticFileHandler" />
    <add name="CSS" path="*.css" verb="GET,HEAD" type="System.Web.StaticFileHandler" />

[Подробнее на SO](http://stackoverflow.com/questions/604883/where-to-put-view-specific-javascript-files-in-an-asp-net-mvc-application).
