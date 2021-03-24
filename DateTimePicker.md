- To set the custom format for the date you need to comment up `//Application.EnableVisualStyles();` in Program.cs
```c#
private void Form1_Load(object sender, EventArgs e)
{
   inputDate.Format = DateTimePickerFormat.Custom;
   inputDate.CustomFormat = "yyyy-MM-dd";
   inputdate.Text = DateTime.Now.AddDays(0).ToString(); // output => today date
   inputdate.Text = DateTime.Now.AddDays(1).ToString(); // output => tomorrow date
}
```