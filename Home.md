# Словарик Pascal2FSharp
_Перевод с Pascal на F# основных конструкций языка_

_Disclaimer: Вероятно это делалось не мной одним, но на поиски времени нет_

_Более подробную информацию смотрите в спецификации [F#](http://fsharp.org/specs/language-spec/3.0/FSharpSpec-3.0-final.pdf) и [Pascal](http://www.textfiles.com/bitsavers/pdf/univOfCalSanDiego/UCSD_PASCAL_II.0_Manual_Mar79.pdf)_

## Переменные
_То что в языке Паскаль выглядит `var a: integer;`_

В F#: `let mutable a:int`

## Присваивание
Pascal: `a := 10;`

F#:     `a <- 10`

## Операции +, -, *, /
как в языке Паскаль

## Функции
Pascal:
```
function a(b: integer): integer;
begin
  Result := 42 * b;
end;
```

F#:
`let a b:int = 42 * b`

## Процедуры
Pascal:
```
procedure a(b: integer);
begin
  writeln (b);
end;
```

F#:
`let a b:int = do println b`