```c#
public partial class PopupFrm : Form
{
   private Loading _waitForm;
   protected void ShowWaitForm()
   {
      if(_waitForm != null && !_waitForm.IsDisposed) // !IsDisposed -> prevent displaying more than one form at a time
      {
         return;
      }
      _waitForm = new Loading();
      _waitForm.TopMost = true;
      _waitForm.StartPosition = FormStartPosition.CenterScreen;
      _waitForm.Show();
      _waitForm.Refresh();
      System.Threading.Thread.Sleep(500); // Force the wait form to display for at least 500ms so it doesn't just flash on the screen.
   } 
   private void PopupFrm_Load(object sender, EventArgs e)
   {
      ShowWaitForm();
      _waitForm.Close();
   }
}
```









