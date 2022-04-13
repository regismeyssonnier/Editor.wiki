## 1. Find some text 📖 

This is the **function** who search the text you want. 🧑‍💻 

It's a very complicated function 👨‍💻 . 

It's the job to the _**function**_ `TForm1.FindText` (under)

```pascal
    function TForm1.FindText( const SearchStr: string;
                   StartPos, FindLength : LongInt; Options: TSearchTypes;
                   SearchDown : Boolean = TRUE ): Integer;
        var
        Find: TFindText;
        Flags: Word;
    
    begin
    with Find do
       begin
       chrg.cpMin := StartPos;
       chrg.cpMax := StartPos + FindLength;
       lpstrText := PChar(SearchStr);
       end;
    
    Flags := 0;
    
    if stWholeWord in Options then
       Flags := Flags or FT_WHOLEWORD
    else
       Flags := Flags and not FT_WHOLEWORD;
    
    if stMatchCase in Options then
       Flags := Flags or FT_MATCHCASE
    else
       Flags := Flags and not FT_MATCHCASE;
    
    if SearchDown then
       Flags := Flags OR $01
    else
       begin
       Flags := Flags AND not $01;
       end;
    
    Result := -1;
    
    if SearchDown then
       Result := SendMessage(RichEdit1.Handle, EM_FINDTEXT, Flags, LongInt(@Find))
    else
    
       while (StartPos > -1) and (result = -1) do
          begin
          Result := SendMessage(RichEdit1.Handle, EM_FINDTEXT, Flags, LongInt(@Find));
          Dec(StartPos);
          Find.chrg.cpMin := StartPos;
          end;
    end;
```

## 2. Select the flag option

First, we select the **flag option** to know if we search The **whole word** (_**FT_WHOLEWORD**_)  or not. 

After that, we want to know if we search the text **case sensitive** (**_FT_MATCHCASE_**) or not.

Finally we want to know if we search from _**top to bottom**_ or the inverse.

```pascal
     if stWholeWord in Options then
       Flags := Flags or FT_WHOLEWORD
    else
       Flags := Flags and not FT_WHOLEWORD;
    
    if stMatchCase in Options then
       Flags := Flags or FT_MATCHCASE
    else
       Flags := Flags and not FT_MATCHCASE;
    
    if SearchDown then
       Flags := Flags OR $01
    else
       begin
       Flags := Flags AND not $01;
       end;
```

## 3. Search from top or bottom

Now, we want to _**search**_ either to the **top**, or to the **bottom**.

The function `SendMessage` send the **message** to the _**window system**_ to _**retrieve**_ the text we want, if it exists.

```pascal
    if SearchDown then
       Result := SendMessage(RichEdit1.Handle, EM_FINDTEXT, Flags, LongInt(@Find))
    else
    
       while (StartPos > -1) and (result = -1) do
          begin
          Result := SendMessage(RichEdit1.Handle, EM_FINDTEXT, Flags, LongInt(@Find));
          Dec(StartPos);
          Find.chrg.cpMin := StartPos;
          end;
    end;
```

That's all. 🏁 