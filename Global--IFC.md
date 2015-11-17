using System;
using System.Collections.Generic;
using System.Configuration;
using System.Data;
using System.Linq;
using System.Web.Script.Serialization;
using Newtonsoft.Json;
using System.Web;

namespace AMISS_WEB_V02.framework
{
    public class Globals
    {
        public static string UserNameService()
        {
            return ConfigurationManager.AppSettings["username"];
        }
        public static string PasswordService()
        {
            return ConfigurationManager.AppSettings["password"];
        }
        public static string GetPathUpload()
        {
            return ConfigurationManager.AppSettings["pathUpload"];
        }

        /// <summary>
        /// Mã hóa mật khẩu
        /// </summary>
        /// <param name="password"></param>
        /// <returns></returns>
        public static string PasswordEncrypt(string password)
        {
            return SLCommon.Security.EncryptString(password);
        }

        /// <summary>
        /// Convert giá trị trả về từ Services sang Json Oject. Tức là cắt chuỗi Json từ service trả ra.
        /// </summary>
        /// <param name="response"></param>
        /// <param name="objectName"></param>
        /// <returns></returns>
        public static string ConvertResponseToJson(string response, string objectName)
        {
            var check = response.Substring(response.IndexOf(";state=", System.StringComparison.Ordinal) + 7,
                                           response.LastIndexOf(";", System.StringComparison.Ordinal) - (response.IndexOf(";state=", System.StringComparison.Ordinal) + 7));
            if (!check.ToLower().Equals("ok")) return "";
            var startIndex = response.LastIndexOf("responce=", System.StringComparison.Ordinal) + 9;
            var length = response.LastIndexOf(";state=", System.StringComparison.Ordinal) - startIndex;
            var json = response.Substring(startIndex, length);
            return json.Trim(); 
        }

        /// <summary>
        /// Convert giá trị trả về từ Json sang DataTable
        /// </summary>
        /// <param name="sJsonOject"></param>
        /// <param name="tableName"></param>
        /// <returns></returns>
        public static DataTable ConvertJsonToDataTable(string sJsonOject, string tableName)
        {
            if(sJsonOject == "[]" || string.IsNullOrEmpty(sJsonOject))return new DataTable();
            var jsonObjWithTableName = "{\"" + tableName + "\":" + sJsonOject.Trim() + "}";
            var ds = JsonConvert.DeserializeObject<DataSet>(jsonObjWithTableName);
            var dt = ds.Tables[tableName];
            return dt;
        }

        /// <summary>
        /// Convert giá trị trả về từ Json sang nhiều DataTable
        /// Các tên bảng trả về chính là các giá trị truyền vào
        /// </summary>
        /// <param name="response"></param>
        /// <param name="arrResultReturn"></param>
        /// <returns></returns>
        public static DataSet ConvertJsonToDataSet(string sJsonOject, List<string> arrResultReturn)
        {
            var ds = new DataSet();
            for (int i = 0; i < arrResultReturn.Count; i++)
            {
                if (i == arrResultReturn.Count - 1)
                {
                    var result = sJsonOject;
                    if (string.IsNullOrEmpty(result)) result = "[]";
                    var tblResult = JsonConvert.DeserializeObject<DataSet>("{\"" + arrResultReturn[i] + "\":" + result.Trim() + "}").Tables[arrResultReturn[i]];
                    DataTable tblTemp = tblResult.Copy();
                    ds.Tables.Add(tblTemp);
                }
                else
                {
                    var result = sJsonOject;
                    if (string.IsNullOrEmpty(result)) result = "[]";
                    var tblResult = JsonConvert.DeserializeObject<DataSet>("{\"" + arrResultReturn[i] + "\":" + result.Trim() + "}").Tables[arrResultReturn[i]];
                    DataTable tblTemp = tblResult.Copy();
                    ds.Tables.Add(tblTemp);
                }
            }
            return ds;
        }

        /// <summary>
        /// Convert giá trị trả về từ Json sang nhiều Object Json
        /// Các tên bảng trả về chính là các giá trị truyền vào
        /// </summary>
        /// <param name="response"></param>
        /// <param name="arrResultReturn"></param>
        /// <returns></returns>
        public static string ConvertJsonToMultiObject(string sJsonObj, List<string> arrResultReturn)
        {
            var ds = new DataSet();
            for (int i = 0; i < arrResultReturn.Count; i++)
            {
                if (i == arrResultReturn.Count - 1)
                {
                    var startIndex = sJsonObj.LastIndexOf(arrResultReturn[i] + "=", System.StringComparison.Ordinal) + (arrResultReturn[i].Length + 1);
                    var endIndex = sJsonObj.LastIndexOf("}", System.StringComparison.Ordinal);
                    var result = sJsonObj.Substring(startIndex, endIndex - startIndex);
                    if (string.IsNullOrEmpty(result)) result = "[]";
                    var tblResult = JsonConvert.DeserializeObject<DataSet>("{\"" + arrResultReturn[i] + "\": " + result.Trim() + "}").Tables[arrResultReturn[i]];
                    DataTable tblTemp = tblResult.Copy();
                    ds.Tables.Add(tblTemp);
                }
                else
                {
                    var startIndex = sJsonObj.LastIndexOf(arrResultReturn[i] + "=", System.StringComparison.Ordinal) + (arrResultReturn[i].Length + 1);
                    var endIndex = sJsonObj.LastIndexOf(";" + arrResultReturn[i + 1] + "=", System.StringComparison.Ordinal);
                    var result = sJsonObj.Substring(startIndex, endIndex - startIndex);
                    if (string.IsNullOrEmpty(result)) result = "[]";
                    var tblResult = JsonConvert.DeserializeObject<DataSet>("{\"" + arrResultReturn[i] + "\": " + result.Trim() + "}").Tables[arrResultReturn[i]];
                    DataTable tblTemp = tblResult.Copy();
                    ds.Tables.Add(tblTemp);
                }
            }
            return JsonConvert.SerializeObject(ds);
        }

        /// <summary>
        /// Lấy về câu lệnh request lên Services
        /// </summary>
        /// <param name="command"></param>
        /// <param name="arrParameter"></param>
        /// <returns></returns>
        public static string CommandRequestServices(string command, Dictionary<string, string> arrParameter)
        {
            var strCommand = "command = " + command + ";";
            var strParameter = arrParameter == null || arrParameter.Count == 0 ? "" : arrParameter.Aggregate("", (current, pair) => current + (pair.Key + " = '" + pair.Value + "';"));
            return strCommand + strParameter.Substring(0, strParameter.Length-1);
        }

        /// <summary>
        /// Chuyển đổi từ Datatable sang json
        /// </summary>
        /// <param name="dt"></param>
        /// <returns></returns>
        public static string ConvertDataTableToJson(DataTable dt)
        {
            var serializer = new JavaScriptSerializer();
            var rows = (from DataRow dr in dt.Rows select dt.Columns.Cast<DataColumn>().ToDictionary(col => col.ColumnName.Trim(), col => dr[col])).ToList();
            return serializer.Serialize(rows);
        }

        #region Convert DataTable to Table Html 

        /// <summary>
        /// Chuyển đổi từ giá trị Datatable sang dạng bảng HTML dùng chung có cột STT 
        /// List ==> [0]: Tên cột hiển thị; [1]: Style html của cột; [2]: Kiểu hiển thị của value; [3]; Formart value; 
        /// Nếu muốn lấy id từng dòng thì truyền thêm biến @ phần tên cột
        /// </summary>
        /// <param name="dt"></param>
        /// <param name="arrColumnName"></param>
        /// <returns></returns>
        public static string ConvertDataTableToTableHtml(DataTable dt, Dictionary<string, List<string>> arrColumnName)
        {
            try
            {
                if (dt == null || dt.Rows.Count == 0) return "";
                var headerHtml = "<thead><tr>";
                var strTdHeader = "";
                var strColumnName = new List<String>();

                foreach (var pair in arrColumnName)
                {
                    if (pair.Key.Equals("STT"))
                    {
                        strTdHeader += "<th>" + pair.Value[0] + "</th>";
                    }
                    else
                    {
                        if (!dt.Columns.Contains(pair.Key.ToLower()) && !dt.Columns.Contains(pair.Key.ToLower().Split('@')[0])) continue;
                        strColumnName.Add(pair.Key.IndexOf("@", StringComparison.Ordinal) > 0
                                          ? pair.Key.Split('@')[0]
                                          : pair.Key);
                        strTdHeader += "<th>" + pair.Value[0] + "</th>";
                    }
                }
                var view = new DataView(dt);
                var dtTemp = view.ToTable(true, strColumnName.ToArray());
                headerHtml += strTdHeader + "</tr></thead>";
                var strTrAllData = "";
                for (var i = 0; i < dtTemp.Rows.Count; i++)
                {
                    var strTd = "";
                    var idRow = "";
                    foreach (var pair in arrColumnName)
                    {
                        if (pair.Key.Equals("STT"))
                        {
                            //strTd += "<td>" + (i + 1) + "</td>";
                            strTd += "<td style='" + pair.Value[1] + "'>" + (i + 1) + "</td>";
                        }
                        else if (pair.Key.Contains("@"))
                        {
                            idRow = dtTemp.Rows[i][pair.Key.Split('_')[0]].ToString();
                        }
                        else
                        {
                            if (!dt.Columns.Contains(pair.Key.ToLower()) && !dt.Columns.Contains(pair.Key.ToLower().Split('@')[0])) continue;
                            var value = string.Format((pair.Value.Count == 4) ? pair.Value[3] : "{0}", dtTemp.Rows[i][pair.Key]);
                            strTd += "<td style='" + pair.Value[1] + "'>" + (string.IsNullOrEmpty(pair.Value[2]) ? value : "<input type='" + pair.Value[2] + "' " + (value == "1" ? "checked = 'checked'" : "") + "/>") + "</td>";
                        }
                    }
                    strTrAllData += (idRow == "" ? ("<tr>" + strTd + "</tr>") : ("<tr id = '"+idRow+"'>" + strTd + "</tr>"));
                }
                return "<table id='tableDataHtml'>" + headerHtml + "<tbody>" + strTrAllData + "</tbody>" + "</table>";
            }
            catch (Exception ex)
            {
                return "";
            }
        }

        /// <summary>
        /// Chuyển đổi từ giá trị Datatable sang dạng bảng HTML dùng chung có cột STT 
        /// List ==> [0]: Tên cột hiển thị; [1]: Style html của cột; [2]: Kiểu hiển thị của value; [3]; Formart value; 
        /// Nếu muốn lấy id từng dòng thì truyền thêm biến @ phần tên cột
        /// Dictionary cuối cùng: Đk và Style cho mỗi điều kiện; string abc#$dcef: Đk và text hoặc image
        /// </summary>
        /// <param name="dt"></param>
        /// <param name="arrColumnName"></param>
        /// <param name="arrConditionAndValue"></param>
        /// <returns></returns>
        public static string ConvertDataTableToTableHtmlHasCondition(DataTable dt, Dictionary<string, List<string>> arrColumnName, Dictionary<string,string> arrConditionAndValue )
        {
            try
            {
                if (dt == null || dt.Rows.Count == 0) return "";
                var headerHtml = "<thead><tr>";
                var strTdHeader = "";
                var strColumnName = new List<String>();

                foreach (var pair in arrColumnName)
                {
                    if (pair.Key.Equals("STT"))
                    {
                        strTdHeader += "<th>" + pair.Value[0] + "</th>";
                    }
                    else if (pair.Key.Equals("Action"))
                    {
                        strTdHeader += "<th>" + pair.Value[0] + "</th>";
                    }
                    else
                    {
                        if (!dt.Columns.Contains(pair.Key.ToLower()) && !dt.Columns.Contains(pair.Key.ToLower().Split('@')[0])) continue;
                        strColumnName.Add(pair.Key.IndexOf("@", StringComparison.Ordinal) > 0
                                          ? pair.Key.Split('@')[0]
                                          : pair.Key);
                        strTdHeader += "<th>" + pair.Value[0] + "</th>";
                    }
                }
                var view = new DataView(dt);
                var dtTemp = view.ToTable(true, strColumnName.ToArray());
                headerHtml += strTdHeader + "</tr></thead>";
                var strTrAllData = "";
                for (var i = 0; i < dtTemp.Rows.Count; i++)
                {
                    var strTd = "";
                    var idRow = "";
                    foreach (var pair in arrColumnName)
                    {
                        if (pair.Key.Equals("STT"))
                        {
                            //strTd += "<td>" + (i + 1) + "</td>";
                            strTd += "<td style='" + pair.Value[1] + "'>" + (i + 1) + "</td>";
                        }
                        else if (pair.Key.Equals("Action"))
                        {
                            strTd += "<td style='" + pair.Value[1] + "'> " + pair.Value[2] + " </td>";
                        }
                        else if (pair.Key.Contains("@"))
                        {
                            idRow = dtTemp.Rows[i][pair.Key.Split('_')[0]].ToString();
                        }
                        else
                        {
                            if (!dt.Columns.Contains(pair.Key.ToLower())) continue;
                            var value = string.Format((pair.Value.Count == 3) ? pair.Value[3] : "{0}", dtTemp.Rows[i][pair.Key]);
                            strTd += "<td style='" + pair.Value[1] + "'>" + (string.IsNullOrEmpty(pair.Value[2]) ? value : "<input type='" + pair.Value[2] + "' " + (value == "1" ? "checked = 'checked'" : "") + "/>") + "</td>";

                        }
                    }
                    strTrAllData += (idRow == "" ? ("<tr>" + strTd + "</tr>") : ("<tr id = '" + idRow + "'>" + strTd + "</tr>"));
                }
                return "<table id='tableDataHtml'>" + headerHtml + "<tbody>" + strTrAllData + "</tbody>" + "</table>";
            }
            catch
            {
                return "";
            }
        }

        /// <summary>
        /// Chuyển đổi datatable sang dạng bảng HTML đặc biệt 4 row là 1 dòng dữ liệu như TSVH, CSTTĐ, CSC
        /// Các cột merge phải có dấu @ ở tham số key và dữ liệu phải giống nhau theo số row
        /// </summary>
        /// <param name="dt"></param>
        /// <param name="arrColumnName"></param>
        /// <param name="countRowMerge"></param>
        /// <returns></returns>
        public static string ConvertDataTableToTableHtmlSpecial(DataTable dt, Dictionary<string, List<string>> arrColumnName, int countRowMerge)
        {
            try
            {
                if (dt == null || dt.Rows.Count == 0) return "";
                var headerHtml = "<thead><tr>";
                var strTdHeader = "";
                var strColumnName = new List<String>();

                foreach (var pair in arrColumnName)
                {
                    if (!dt.Columns.Contains(pair.Key.ToLower()) && !dt.Columns.Contains(pair.Key.ToLower().Split('@')[0])) continue;
                    strColumnName.Add(pair.Key.IndexOf("@", StringComparison.Ordinal) > 0
                                          ? pair.Key.Split('@')[0]
                                          : pair.Key);
                    strTdHeader += "<th>" + pair.Value[0] + "</th>";
                }
                var view = new DataView(dt);
                var dtTemp = view.ToTable(true, strColumnName.ToArray());
                headerHtml += strTdHeader + "</tr></thead>";
                var strTrAllData = "";
                var strStyle = "";
                var countStyle = 0;
                for (var i = 0; i < dtTemp.Rows.Count; i++)
                {
                    if (i%countRowMerge == 0)
                    {
                        var strTd = "";
                        foreach (var pair in arrColumnName)
                        {
                            if (!dt.Columns.Contains(pair.Key.ToLower().Split('@')[0])) continue;
                            // Format column
                            string sValue = string.Format(pair.Value.Count > 3 ? pair.Value[3] : "{0}",
                                                          dtTemp.Rows[i][pair.Key.ToLower().Split('@')[0]].ToString());
                            if (pair.Key.ToLower().IndexOf("@", StringComparison.Ordinal) > 0)
                            {
                                strTd += "<td rowspan='4' style='" + pair.Value[1] + "'>" +
                                         (string.IsNullOrEmpty(pair.Value[2])
                                              ? sValue
                                              : "<input type='" + pair.Value[2] + "' " +
                                                (sValue == "1" ? "checked = 'checked'" : "") + "/>") + "</td>";
                            }
                            else
                            {
                                strTd += "<td style='" + pair.Value[1] + "'>" +
                                         (string.IsNullOrEmpty(pair.Value[2])
                                              ? sValue
                                              : "<input type='" + pair.Value[2] + "' " +
                                                (sValue == "1" ? "checked = 'checked'" : "") + "/>") + "</td>";
                            }

                        }
                        
                        if (countStyle % 2 == 0)
                        {
                            strTrAllData += "<tr>" + strTd + "</tr>";
                            strStyle = "";
                        }
                        else
                        {
                            strStyle = "style='background-color:#F2F4F5'";
                            strTrAllData += "<tr style='background-color:#F2F4F5'>" + strTd + "</tr>";
                        }
                        countStyle++;
                    }
                    else
                    {
                        var strTd = "";
                        foreach (var pair in arrColumnName)
                        {
                            if (!dt.Columns.Contains(pair.Key.ToLower())) continue;
                            // Format column
                            string sValue = string.Format(pair.Value.Count > 3 ? pair.Value[3] : "{0}",
                                                          dtTemp.Rows[i][pair.Key.ToLower()]);

                            strTd += "<td style='" + pair.Value[1] + "'>" +
                                     (string.IsNullOrEmpty(pair.Value[2])
                                          ? sValue
                                          : "<input type='" + pair.Value[2] + "' " +
                                            (sValue == "1" ? "checked = 'checked'" : "") + "/>") + "</td>";

                        }
                        strTrAllData += "<tr " + strStyle + ">" + strTd + "</tr>";
                    }
                }
                return "<table id='tblDataBinding'>" + headerHtml + "<tbody>" + strTrAllData + "</tbody>" + "</table>";
            }
            catch
            {
                return "";
            }
        }

        #endregion


        /// <summary>
        /// Hàm xuất Excel đầu vào là list string các summary, 1 bảng, danh sách tên cột hiển thị, tên FieldName cần lấy, danh sách cột đặc biệt cần xử lý(bôi đậm,kiểu số nhưng hiển thị dạng text), tên file excel, số bản ghi trên 1 dòng để phân màu, boolean cách dòng hay không,
        /// boolean để màu phân biệt - false là phân màu theo số dòng - true là phân màu theo chẵn lẻ.
        /// Người tạo: Tuanlq
        /// Ngày tạo: 17/07/2014
        /// </summary>
        public static void ExporttoExcel(IList<string> summary, DataTable table, IList<ListColumnExport> lstColumnName, string fileName, int soBanGhiTrenMotDong, bool cachDong, bool toMauPhanBiet)
        {
            try
            {
                HttpContext.Current.Response.Clear();
                HttpContext.Current.Response.ClearContent();
                HttpContext.Current.Response.ClearHeaders();
                HttpContext.Current.Response.Buffer = true;
                HttpContext.Current.Response.ContentType = "application/vnd.ms-excel";
                HttpContext.Current.Response.Write(@"<!DOCTYPE HTML PUBLIC ""-//W3C//DTD HTML 4.0 Transitional//EN"">");
                HttpContext.Current.Response.AddHeader("Content-Disposition", string.Format("attachment;filename={0}.xls", fileName));

                HttpContext.Current.Response.Charset = "utf-8";
                HttpContext.Current.Response.ContentEncoding = System.Text.Encoding.UTF8;
                //sets font
                HttpContext.Current.Response.Write("<font style='font-size:10.0pt; font-family:Times New Roman;'>");
                HttpContext.Current.Response.Write("<BR><BR>");

                //write Summary text
                foreach (var item in summary)
                {

                    HttpContext.Current.Response.Write("<B>");
                    HttpContext.Current.Response.Write(item);
                    HttpContext.Current.Response.Write("</B>");
                    HttpContext.Current.Response.Write("<BR>");
                }
                ForSingleTable(table, lstColumnName, soBanGhiTrenMotDong, cachDong, toMauPhanBiet);
                HttpContext.Current.Response.Write("</font>");
                HttpContext.Current.Response.Flush();
                HttpContext.Current.Response.End();
            }
            catch (Exception ex)
            {
                //throw new Exception(ex.Message);
            }
        }

        public const string General = "<Td>";
        public const string NoDecimal = "<Td style = 'mso-number-format:0'> ";
        public const string ThreeDecimal = "<Td style = 'mso-number-format:'0'\'.000''> ";
        public const string CommaAndTwoDecimal = "<Td style = 'mso-number-format:''\'#'\','\'#'\'#0'\'.00''> ";
        public const string DdMMyyyyHHmm = "<Td style = 'mso-number-format:'dd'\'/MM'\'/yyyy '\'/HH:mm'> ";
        public const string DdMMyyyyHHmmAndBold = "<Td style = 'font-weight:bold; mso-number-format:'dd'\'/MM'\'/yyyy '\'/HH:mm';'> ";
        public const string Percent = "<Td style = 'mso-number-format:Percent'> ";
        public const string NoPercent = "<Td style = 'mso-number-format:0%'> ";
        public const string Fractions = "<Td style = 'mso-number-format:'0'\'.E+00''> ";
        public const string Text = "<Td style = 'mso-number-format:" + @"\@" + "'> ";
        public const string Bold = "<Td style = 'font-weight:bold'> ";
        public const string TextAndBold = "<Td style = 'font-weight:bold; mso-number-format:" + @"\@" + ";'> ";

        public class ListColumnExport
        {
            public string FieldName { get; set; }
            public string Caption { get; set; }
            public string TypeOfFormat { get; set; }
        }
        /// <summary>
        /// Hàm xuất Excel như ExporttoExcel nhưng dành cho nhiêu table
        /// Người tạo: Dattv
        /// Ngày tạo: 17/07/2014
        /// </summary>
        public static void ExporttoExcelMultiTable(IList<string> summary, Dictionary<DataTable, IList<ListColumnExport>> ListTable, string fileName, int soBanGhiTrenMotDong, bool cachDong, bool toMauPhanBiet)
        {
            try
            {
                HttpContext.Current.Response.Clear();
                HttpContext.Current.Response.ClearContent();
                HttpContext.Current.Response.ClearHeaders();
                HttpContext.Current.Response.Buffer = true;
                HttpContext.Current.Response.ContentType = "application/vnd.ms-excel";
                HttpContext.Current.Response.Write(@"<!DOCTYPE HTML PUBLIC ""-//W3C//DTD HTML 4.0 Transitional//EN"">");
                HttpContext.Current.Response.AddHeader("Content-Disposition", string.Format("attachment;filename={0}.xls", fileName));

                HttpContext.Current.Response.Charset = "utf-8";
                HttpContext.Current.Response.ContentEncoding = System.Text.Encoding.UTF8;
                //sets font
                HttpContext.Current.Response.Write("<font style='font-size:10.0pt; font-family:Times New Roman;'>");
                HttpContext.Current.Response.Write("<BR><BR>");
                //write Summary text
                foreach (var item in summary)
                {

                    HttpContext.Current.Response.Write("<B>");
                    HttpContext.Current.Response.Write(item);
                    HttpContext.Current.Response.Write("</B>");
                    HttpContext.Current.Response.Write("<BR>");
                }
                foreach (var dt in ListTable)
                {
                    HttpContext.Current.Response.Write("<BR>");
                    HttpContext.Current.Response.Write(dt.Key.TableName);
                    HttpContext.Current.Response.Write("<BR>");
                    ForSingleTable(dt.Key, dt.Value, soBanGhiTrenMotDong, cachDong, toMauPhanBiet);
                }
                HttpContext.Current.Response.Write("</font>");
                HttpContext.Current.Response.Flush();
                HttpContext.Current.Response.End();
            }
            catch (Exception ex)
            {
                //throw new Exception(ex.Message);
            }
        }
        /// <summary>
        /// Hàm xuất Excel như ExporttoExcel nhưng dành cho 1 table
        /// Người tạo: Dattv
        /// Ngày tạo: 17/07/2014
        /// </summary>
        public static void ForSingleTable(DataTable table, IList<ListColumnExport> lstColumnName, int soBanGhiTrenMotDong, bool cachDong, bool toMauPhanBiet)
        {
            //sets the table border, cell spacing, border color, font of the text, background, foreground, font height
            HttpContext.Current.Response.Write("<Table border='1' bgColor='#ffffff' " +
              "borderColor='#000000' cellSpacing='0' cellPadding='0' " +
              "style='font-size:10.0pt; font-family:Times New Roman; background:white;'>");
            //am getting my grid's column headers
            HttpContext.Current.Response.Write("<Tr>");
            for (var j = 0; j < lstColumnName.Count; j++)
            {      //write in new column
                HttpContext.Current.Response.Write("<Td style='background-color: #0B9CFD;background-image: -moz-linear-gradient(center top , #0B9CFD, #058CE7);color: #FFFFFF;'>");
                //Get column headers  and make it as bold in excel columns
                HttpContext.Current.Response.Write("<B>");
                HttpContext.Current.Response.Write(lstColumnName[j].Caption);
                HttpContext.Current.Response.Write("</B>");
                HttpContext.Current.Response.Write("</Td>");
            }
            HttpContext.Current.Response.Write("</Tr>");
            var indexRow = 0;
            if (!toMauPhanBiet)
            {
                foreach (DataRow row in table.Rows)
                {//write in new row

                    if (indexRow > 0 && indexRow % soBanGhiTrenMotDong == 0 && cachDong)
                    {
                        HttpContext.Current.Response.Write("<Tr>");
                        HttpContext.Current.Response.Write("</Tr>");
                    }
                    HttpContext.Current.Response.Write(toMauPhanBiet ? "<Tr style = 'background-color: #F2F4F5;'>" : "<Tr>");
                    foreach (var column in lstColumnName.Select(x => x.FieldName).ToList())
                    {
                        HttpContext.Current.Response.Write(lstColumnName.SingleOrDefault(x => x.FieldName == column).TypeOfFormat);
                        HttpContext.Current.Response.Write(row.Table.Columns.Contains(column) ? row[column] : "<FONT color = 'RED'>Lỗi tên FieldName liên hệ IFC </FONT>");
                        HttpContext.Current.Response.Write("</Td>");
                    }
                    HttpContext.Current.Response.Write("</Tr>");
                    indexRow++;
                    toMauPhanBiet = indexRow % soBanGhiTrenMotDong == 0 ? !toMauPhanBiet : toMauPhanBiet;
                }
            }
            else
            {
                foreach (DataRow row in table.Rows)
                {//write in new row

                    if (indexRow > 0 && indexRow % soBanGhiTrenMotDong == 0 && cachDong)
                    {
                        HttpContext.Current.Response.Write("<Tr>");
                        HttpContext.Current.Response.Write("</Tr>");
                    }
                    HttpContext.Current.Response.Write(toMauPhanBiet && indexRow > 0 ? "<Tr style = 'background-color: #F2F4F5;'>" : "<Tr>");
                    foreach (var column in lstColumnName.Select(x => x.FieldName).ToList())
                    {
                        HttpContext.Current.Response.Write(lstColumnName.SingleOrDefault(x => x.FieldName == column).TypeOfFormat);
                        HttpContext.Current.Response.Write(row.Table.Columns.Contains(column) ? row[column] : "<FONT color = 'RED'>Lỗi tên FieldName liên hệ IFC </FONT>");
                        HttpContext.Current.Response.Write("</Td>");
                    }
                    HttpContext.Current.Response.Write("</Tr>");
                    indexRow++;
                    toMauPhanBiet = indexRow % 2 != 0;
                }
            }
            HttpContext.Current.Response.Write("</Table>");
        }

        public static Dictionary<string,string> ConvertJsonParameterFromTreeToDictionary(string jsonParam)
        {
            if(string.IsNullOrEmpty(jsonParam))return null;
            var dictionaryParam = new Dictionary<string, string>();
            var dtParameter = JsonConvert.DeserializeObject<DataSet>(jsonParam).Tables[0];
            dictionaryParam.Add("v_Type", dtParameter.Rows[0]["type"].ToString());
            dictionaryParam.Add("v_Value", dtParameter.Rows[0]["value"].ToString());
            dictionaryParam.Add("v_From", dtParameter.Rows[0]["from"].ToString());
            dictionaryParam.Add("v_To", dtParameter.Rows[0]["to"].ToString());
            dictionaryParam.Add("v_SoGhi", dtParameter.Rows[0]["soghi"].ToString());
            dictionaryParam.Add("v_ChungLoai", dtParameter.Rows[0]["chungloai"].ToString());
            dictionaryParam.Add("v_LoaiCongTo", dtParameter.Rows[0]["loaicongto"].ToString());
            dictionaryParam.Add("v_TrangThai", dtParameter.Rows[0]["trangthai"].ToString());
            dictionaryParam.Add("v_ChuKiChot", dtParameter.Rows[0]["chukichot"].ToString());
            dictionaryParam.Add("v_UserId", dtParameter.Rows[0]["userid"].ToString());
            dictionaryParam.Add("v_Permission", dtParameter.Rows[0]["permission"].ToString());
            return dictionaryParam;
        }
    }
}
