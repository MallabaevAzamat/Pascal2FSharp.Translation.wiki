# Словарик Pascal2FSharp
_Перевод с Pascal на F# основных конструкций языка_

_Вероятно это делалось не мной одним, но на поиски времени нет_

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