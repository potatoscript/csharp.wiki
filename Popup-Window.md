# Popup

* [Confirmation MessageBox](#Confirmation-MessageBox)

[home](#Popup)
# Confirmation-MessageBox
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






