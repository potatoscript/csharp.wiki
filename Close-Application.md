```c#
   System.Diagnostics.Process[] procs = null;
   try
   {
      procs = Process.GetProcessesByName("xampp-control");
      Process msProc = procs[0];
      if(!msProc.HasExited)
      {
          msProc.Kill();
      }
   }
   catch(Exception e){}
   finally
   {
       if(procs != null)
       {
          foreach(Process p in process)
          {
              p.Dispose();
          }
       } 
   }
```






