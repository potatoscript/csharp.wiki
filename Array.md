### Array

* [Two Dimensional Array](#Two-Dimensional-Array)
* Convert comma separated string to int[] array
```c#
  string s = "1,4,5,6,7";
  int[] nums = Array.ConvertAll(s.Split(','), int.Parse);
  int[] nums = s.Split(',').Selected(int.Parse).ToArray();
```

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