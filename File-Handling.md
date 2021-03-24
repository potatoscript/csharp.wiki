```c#
   namespace FileHandlingArticleApp
   {
      class Program
      {
          static void Main(String[] args)
          {
               if(File.Exists("myFile.txt"))
               {
                   // Write to File
                   string content = File.ReadAllText("myFile.txt");
                   Console.WriteLine("Current content of file");
                   Console.WriteLine(content);
               
                   Console.WriteLine("Please ener new content for the file");
                   string newContent = Console.ReadLine();
                   File.WriteAllText("myFile.txt", newContent);

                  // Read from File
                  using(StreamWriter sw = new StreamWriter("myFile.txt"))
                  {
                     string newContent = Console.ReadLine();
                     While(newContent != "end")
                     {
                         sw.Write(newContent + Environment.NewLine);
                         newContent = Console.ReadLine();
                     }
                  }
              } // end of file exist checking
          }
      }   
   }
```






