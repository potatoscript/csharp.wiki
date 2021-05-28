1. Install package 'closedXML.dll'

2. Write the code below
```c#
public IActionResult Excel(String StartDate, String EndDate)
        {
            CultureInfo culture = new CultureInfo("ja");

            DateTime startdate, enddate;

            char[] sp = { '-' };
            var sdate = StartDate.Split(sp, StringSplitOptions.RemoveEmptyEntries);
            var edate = EndDate.Split(sp, StringSplitOptions.RemoveEmptyEntries);

            var _start = sdate[2] + sdate[1] + sdate[0];
            var _end = edate[2] + edate[1] + edate[0];

            startdate = Convert.ToDateTime(sdate[2] + "/" + sdate[1] + "/" + sdate[0] + " 12:10:15 PM", culture);
            enddate = Convert.ToDateTime(edate[2] + "/" + edate[1] + "/" + edate[0] + " 12:10:15 PM", culture);

            var nDay = (enddate - startdate).Days;

            var today_ = DateTime.Now.AddDays(0).ToString("yyyyMMdd");

            using (var workbook =  new XLWorkbook())
            {
                var worksheet = workbook.Worksheets.Add("TMS Data");

                var currentRow = 1;
                String[] title = { "ID", "Task Name", "Peron InCharge", "Group", "Email", "Due Date", "Status", "Remark" };
                for (var i = 1; i <9 ; i++)
                {
                    worksheet.Cell(currentRow, i).Value = title[i-1];
                    worksheet.Cell(currentRow, i).Style.Border.TopBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, i).Style.Border.BottomBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, i).Style.Border.RightBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, i).Style.Border.LeftBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, i).Style.Fill.BackgroundColor = XLColor.AliceBlue;
                    worksheet.Cell(currentRow, i).Style.Alignment.SetHorizontal(XLAlignmentHorizontalValues.Center);
                    worksheet.Cell(currentRow, i).Style.Alignment.SetVertical(XLAlignmentVerticalValues.Center);

                }

                var n = 9;
                for (var i = 0; i <= nDay; i++)
                {
                    worksheet.Cell(currentRow, n).Value = startdate.AddDays(i).ToString("dd_MM");
                    worksheet.Cell(currentRow, n).Style.Border.TopBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, n).Style.Border.BottomBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, n).Style.Border.RightBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, n).Style.Border.LeftBorder = XLBorderStyleValues.Thin;
                    worksheet.Cell(currentRow, n).Style.Fill.BackgroundColor = XLColor.AliceBlue;
                    worksheet.Cell(currentRow, n).Style.Alignment.SetHorizontal(XLAlignmentHorizontalValues.Center);
                    worksheet.Cell(currentRow, n).Style.Alignment.SetVertical(XLAlignmentVerticalValues.Center);
                    n++;
                }


                List<DataModel> model = ReadProcess(StartDate, EndDate, null);


                Constant d = new Constant();
                string sql = "SELECT " +
                    d.id + "," +
                    d.name + "," +
                    d.pic + "," +
                    d.spec + "," +
                    d.email + "," +
                    d.duedate + "," +
                    d.status + "," +
                    d.remark + " " +
                    " FROM " + d.table;
                sql += " ORDER BY " + d.name + " ";

                Database db = new Database(sql, _server);
                if (db.data.HasRows)
                {
                    while (db.data.Read())
                    {
                        var _d = db.data[5].ToString().Split(sp, StringSplitOptions.RemoveEmptyEntries);
                        var _due = _d[2] + _d[1] + _d[0];

                        currentRow++;
                        for (var i = 1; i < 9; i++)
                        {
                            worksheet.Cell(currentRow, i).Value = db.data[i-1];
                            worksheet.Cell(currentRow, i).Style.Border.TopBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, i).Style.Border.BottomBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, i).Style.Border.RightBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, i).Style.Border.LeftBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, i).Style.Alignment.SetHorizontal(XLAlignmentHorizontalValues.Center);
                            worksheet.Cell(currentRow, i).Style.Alignment.SetVertical(XLAlignmentVerticalValues.Center);

                            if (
                                i == 7 &&
                                int.Parse(today_) >= int.Parse(_due) &&
                                db.data[6].ToString().Trim() != d.final_process)
                            {
                                worksheet.Cell(currentRow, 7).Value = "overdue";
                                worksheet.Cell(currentRow, 7).Style.Font.FontColor = XLColor.Red;
                                worksheet.Cell(currentRow, 7).Style.Fill.BackgroundColor = XLColor.Yellow;
                            }
                        }
                        var m = 9;
                        for (var i = 0; i <= nDay; i++)
                        {


                            String PContent = "";
                            foreach (var process in model)
                            {
                                if (
                                    process.process_td_tms_id == db.data[0].ToString() &&
                                    process.process_date == startdate.AddDays(i).ToString("yyyyMMdd")
                                )
                                {
                                    if (PContent != "") PContent += Environment.NewLine;
                                    PContent += process.process_content;
                                    string hex = process.process_colour;
                                    Color _color = Color.FromArgb(int.Parse(hex.Replace("#", ""), System.Globalization.NumberStyles.AllowHexSpecifier));
                                    worksheet.Cell(currentRow, m).Style.Fill.BackgroundColor = XLColor.FromColor(_color);
                                }
                            }
                            if(startdate.AddDays(i).ToString("yyyyMMdd") == _due)
                            {
                                PContent += "[Due Date]";
                                worksheet.Cell(currentRow, m).Style.Font.FontColor = XLColor.Red;
                                worksheet.Cell(currentRow, m).Style.Fill.BackgroundColor = XLColor.Yellow;
                            }

                            worksheet.Cell(currentRow, m).Value = PContent;

                            worksheet.Cell(currentRow, m).Style.Border.TopBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, m).Style.Border.BottomBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, m).Style.Border.RightBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, m).Style.Border.LeftBorder = XLBorderStyleValues.Thin;
                            worksheet.Cell(currentRow, m).Style.Alignment.SetHorizontal(XLAlignmentHorizontalValues.Center);
                            worksheet.Cell(currentRow, m).Style.Alignment.SetVertical(XLAlignmentVerticalValues.Center);
                            m++;
                        }
                    }
                }
                db.Close();

                worksheet.Columns().Style.Font.FontSize = 12;
                worksheet.Columns().AdjustToContents();
                

                using (var stream = new MemoryStream())
                {
                    workbook.SaveAs(stream);
                    var content = stream.ToArray();
                    return File(
                        content,
                        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                        "TMS Data.xlsx");

                }
            }
        }

```