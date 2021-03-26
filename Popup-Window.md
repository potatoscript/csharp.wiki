### Popup

|||
|---|---|
| ■ [Confirmation MessageBox](#Confirmation-MessageBox)||
| ■ [KeyBoard](#KeyBoard)||

[home](#Popup)
### KeyBoard
- get textbox Name on select
```c#
   private void MyTextBox_Click(object sender, EventArg e)
   {
      KeyBoard board = new KeyBoard(this.MyTextBox.Name);
      board.Owner = this;
      board.StartPosition = FormStartPosition.Manual;
      board.SetDesktopLocation(Cursor.Position.X-50, Cursor.Position.Y+15);
      board.ShowDialog();
   }
```
- KeyBoard.cs
```c#
   public string target{ get; set; }
   public KeyBoard(string target)
   {
      InitializeComponent();
      this.target = target;
   }
   private void btn1_Click(object sender, EventArgs e)
   {
      Form1 frm = (Form1)this.Owner;
      if(frm.Controls[target].Text == "0")
      {
          frm.Controls[target].Text = "1";
      }
   }
```


[home](#Popup)
### Confirmation-MessageBox
```c#
   DialogResult dr = MessageBox.Show("Delete", "Do you want to delete it?", MessageBoxButtons.YesNo, MessageBoxIcon.Information);
   if(dr == DialogResult.Yes)
   {
      // code blocks
   }
   else if(dr == DialogResult.No)
   {
      // code blocks
   }
```






