1. Перейти в каталог в котором находится запущенный скрипт и вернуться обратно:
    ```bat 
    pushD %~dp0
    ...
    popD
    ```
----------

2. Выполнить `CheckOut` файла, переданного в параметре:
    ```bat 
    set tf="%ProgramFiles(x86)%\Microsoft Visual Studio 12.0\Common7\IDE\TF.exe"
    %tf% checkout %1
    ```
----------

3. 


