### home
|||
|---|---|
| ■ [Day of Week](#DayOfWeek)||
| ■ [Get Date](#GetDate)||

[home](#home)
### DayOfWeek
```c#
   var thisDay = (DateTime.Now.AddDays(-2).ToString("dd")).ToString();
   var thisMonth = (DateTime.Now.AddMonths(0).ToString("MM")).ToString();
   var thisYear = (DateTime.Now.AddYears(0).ToString("yyyy")).ToString();
   
   DayOfWeek day = DateTime.Now.AddDays(-2).DayOfWeek;
   if(day==DayOfWeek.Sunday)
   {
      // code block
   }
```

[home](#home)
### GetDate
- Example
```c#
  input_date = DateTime.Now.AddDays(0).ToSring("yyyy-MM-dd");
  DateTime date = DateTime.Now;
  var fDay = new DateTime(date.Year, date.Month, 1); // get the first day of the month
  var lDay = fDay.AddMonths(1).AddDays(-1); // get the last day of the month
```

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