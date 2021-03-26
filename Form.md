### Form

|||
|---|---|
| ■ [On Form Closing Event](#OnFormClosing)| `FormClosingEventArgs` |

[home](#Form)
# OnFormClosing
- Index.Designer.cs
```c#
   private void InitializeComponent()
   {
      this.FormClosing += Index_FormClosing;
   }
```
- Index.cs 
```c#
   private void Index_FormClosing(Object sender, FormClosingEventArgs e)
   {
      // code block after form closing
   }
```








