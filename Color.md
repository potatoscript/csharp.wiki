- Change textBox BackColor with HTML color code
```c#
   Textbox1.BackColor = System.Drawing.ColorTrnslator.FromHtml("#F2F0E1");
```

- How to convert Hexadecimal #FFFFFF to System.Drawing.Color
```c#
string hex = "#ffffff";
Color _color = Color.FromArgb(int.Parse(hex.Replace("#", ""), System.Globalization.NumberStyles.AllowHexSpecifier));

//use System.Drawing.Color in XLColor
worksheet.Cell(currentRow, m).Style.Fill.BackgroundColor = XLColor.FromColor(_color);
```