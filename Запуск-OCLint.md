Для проверки работ, состоящих из одиночных C/C++ файлов можно использовать OCLint напрямую.

С помощью флага --rule можно выбрать критерии, на которые OCLint будет проверять исходный код. 

```bash
oclint --rule=ShortVariableName --rule=TooLongIfSequence examples/ex1/main.c
```

*Стоит заметить*, что без файла _compile_commands.json_ OCLint не будет знать аргументы, передаваемые компилятору во время сборки работы, т.е. OCLint будет проверять файл с исходным кодом вне какого-либо "контекста", который, возможно, подразумевался студентом.

Поэтому следует использовать tester.py.
```bash
python3 tester.py directory/to/coursework/or/lab/src/
```
Например:
``` bash
python3 tester.py pr-2023-3384/Ivanov_Ivan_cw/src
```