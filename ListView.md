# ListView

* [Sorting ListView Item](#Sorting)

[home](#ListView)
# Sorting
- Step 1: Handling the ColumnClick Event and trigger to sort descending and ascending
```c#
   private int sortColumn = -1;
   private void ListView1_ColumnClick(object sender, System.Windows.Forms.ColumnClickEventArgs e)
   {
      if(e.Column != sortColumn)
      {
          sortColumn = e.Column;
          ListView1.Sorting = SortOrder.Descending;
      }
      else
      {
         if(ListView1.Sorting == SortOrder.Descending)
         {
             ListView1.Sorting = SortOrder.Ascending;
         }
         else
         {
            ListView1.Sorting = SortOrder.Descending;
         }
      }
      ListView1.Sort();
      this.ListView1.ListViewItemSorter = new ListViewItemComparer(e.Column, ListView1.Sorting);
   }
```
- Step 2 : Connect the event handling method to the ListView control\
  by adding code to the constructor of the form
```c#
   this.ListView1.ColumnClick += new System.Windows.Forms.ColumnClickEventHandler(this.ListView1.ColumnClick);
```
- Step 3 : Creating the ListViewItemComparer Class
```c#
   class ListViewItemComparer : IComparer
   {
      private int col;
      private SortOrder order;
      public ListViewItemComparer()
      {
         col = 0;
         order = SortOrder.Ascending;
      }
      public ListViewItemComparer(int column, SortOrder order)
      {
          col = column;
          this.order = order;
      }
      public int Compare(object x, object y)
      {
         int returnVal = -1;
         returnVal = String.Compare(((ListViewItem)x).SubItems[col].Text, ((ListViewItem)y).SubItems[col].Text);
         
         if(order==SortOrder.Descending)
         {
             returnVal *= -1;
         }
         return returnVal;
      }
   }
```
















