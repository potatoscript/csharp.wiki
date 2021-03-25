### Array

* [Two Dimensional Array](#Two-Dimensional-Array)

[home](#Array)
### Two-Dimensional-Array
```c#
   public List<List<string>> data { get; set;}
   data = new List<List<string>>();
   for(var k=0;k<10;k++)
   {
      data.Add(new List<string>());
      for(var i=0;i<10;i++)
      {
         data[k].Add(k);
      }
   }
```