По умолчанию в **VS2013** **`TypeScript`**-файлы неправильно компилируются в **`.js`** при **СОХРАНЕНИИ** в студии (не при билде). В частности члены **`enum`**'ов, описанные в **`.d.ts`** файле, подставляются как есть, а не в виде чисел.
   Чтобы это исправить, необходимо заменить файл **`<ProgramFilesx86>\Microsoft Visual Studio 12.0\Common7\IDE\CommonExtensions\Microsoft\TypeScript\typescriptServices.js`** на [этот](https://github.com/lionsoft/DeveloperGuide/blob/master/files/TypeScript/typescriptServices.js).

[Подробнее здесь](https://github.com/Microsoft/TypeScript/issues/1812#issuecomment-71576781).
