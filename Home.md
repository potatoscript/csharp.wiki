# C# Cheat Sheets List:
| Title    | Remark  |
| --------------| -----|
| [Array](https://github.com/potatoscript/csharp/wiki/Array)|  |
| Break line|`\n`,`\r`,`Environment.NewLine`  |
| [Build Library File .DLL](https://github.com/potatoscript/csharp/wiki/Build-DLL)|  |
| [Chart](https://github.com/potatoscript/csharp/wiki/Chart)| Create Chart Object  |
| [Close Other Application](https://github.com/potatoscript/csharp/wiki/Close-Application)|   |
| [Color](https://github.com/potatoscript/csharp/wiki/Color)|  |
| [ComboBox](https://github.com/potatoscript/csharp/wiki/ComboBox)|   |
| [Connect to PostgreSQL](https://github.com/potatoscript/csharp/wiki/Connect-to-PostgreSQL)|  |
| [Date](https://github.com/potatoscript/csharp/wiki/Date)|  |
| [Enumeration](https://github.com/potatoscript/csharp/wiki/Enumeration)|  |
| [Exception Handling](https://github.com/potatoscript/csharp/wiki/Exception-Handling)|  |
| [Export to Excel with closedXML](https://github.com/potatoscript/csharp/wiki/Export-To-Excel-closedXML)|  |
| [Export GridView DataSet to Excel](https://github.com/potatoscript/csharp/wiki/Export-GridView-DataSet-To-Excel)|  |
| [Files Handling](https://github.com/potatoscript/csharp/wiki/File-Handling)|  |
| [Form](https://github.com/potatoscript/csharp/wiki/Form)|  |
| [GridView](https://github.com/potatoscript/csharp/wiki/GridView)|  |
| [Image](https://github.com/potatoscript/csharp/wiki/Image)|   |
| [ListView](https://github.com/potatoscript/csharp/wiki/ListView)|   |
| [Loading Form](https://github.com/potatoscript/csharp/wiki/Loading-Form)|   |
| [Number](https://github.com/potatoscript/csharp/wiki/Number)|   |
| Open Browser|`System.Diagnostics.Process.Start("http://github.com/potatoscript");`|
| Passing Object | `Index _ = (Index)Application.OpenForms[parent];`|
| [Passing Value](https://github.com/potatoscript/csharp/wiki/Passing-Value) | Passing Value to parent's parent form|
| [Popup Window](https://github.com/potatoscript/csharp/wiki/Popup-Window)|   |
| [User Info](https://github.com/potatoscript/csharp/wiki/User-Info)| Ip address and Machine Name of User  |
| [Send Email](https://github.com/potatoscript/csharp/wiki/Send-Email)|`MailMessage mail = new MailMessage();`   |
| [String](https://github.com/potatoscript/csharp/wiki/String)|   |
| [Structs](https://github.com/potatoscript/csharp/wiki/Structs)|   |
| [TabPage](https://github.com/potatoscript/csharp/wiki/TabPage)|   |
| [TextBox](https://github.com/potatoscript/csharp/wiki/TextBox)|   |

### Restarting Application:
```c#
ProcessStartInfo Info = new ProcessStartInfo();
Info.Arguments = "/C ping 10.57.10.210 -n 2 && \"" + Application.ExecutablePath + "\"";
InfoWindowStyle = ProcessWindowStyle.Hidden;
Info.CreateNoWindow = true;
Info.FileName = "pims.exe";
Process.Start(Info);
Application.Exit();
```






