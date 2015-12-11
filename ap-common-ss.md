using System;
using System.Configuration;
using System.Data;
using System.IO;
using System.Net;
using System.Text;
using System.Web;

namespace shoppana.common
{
    public class dataAccess
    {
        private string GetEncodedCredentials()
        {
            string username = ConfigurationManager.AppSettings["username"];
            string password = ConfigurationManager.AppSettings["password"];  
            string mergedCredentials = string.Format("{0}:{1}", username, password);
            byte[] byteCredentials = UTF8Encoding.UTF8.GetBytes(mergedCredentials);
            return Convert.ToBase64String(byteCredentials);
        }

        public DataTable HttpGet(string url)
        {
            try
            {
                HttpWebRequest req = WebRequest.Create(url) as HttpWebRequest;
                string base64Credentials = GetEncodedCredentials();
                req.Headers.Add("Authorization", "Basic " + base64Credentials);
                string result = null;
                using (HttpWebResponse resp = req.GetResponse() as HttpWebResponse)
                {
                    StreamReader reader =
                        new StreamReader(resp.GetResponseStream());
                    result = reader.ReadToEnd();
                }

                DataSet ds = new DataSet();
                result = result.Substring(38, result.Length - 38);
                if (result.Length > 0)
                {
                    result = "<tablelist>" + result;
                    result = result + "</tablelist>";
                    StringReader rd = new StringReader(result);
                    ds.ReadXml(rd);
                    return ds.Tables[0];
                }
                else
                {
                    return null;
                }
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        public DataTable HttpPostReturnDataTable(string url, string[] paramName, string[] paramVal)
        {
            try
            {
            HttpWebRequest req = WebRequest.Create(new Uri(url))
                                 as HttpWebRequest;
            string base64Credentials = GetEncodedCredentials();
            req.Headers.Add("Authorization", "Basic " + base64Credentials);
            req.Method = "POST";
            req.ContentType = "application/x-www-form-urlencoded";

            // Build a string with all the params, properly encoded.
            // We assume that the arrays paramName and paramVal are
            // of equal length:
            StringBuilder paramz = new StringBuilder();
            for (int i = 0; i < paramName.Length; i++)
            {
                paramz.Append(paramName[i]);
                paramz.Append("=");
                paramz.Append(HttpUtility.UrlEncode(paramVal[i]));
                paramz.Append("&");
            }

            // Encode the parameters as form data:
            byte[] formData =
                UTF8Encoding.UTF8.GetBytes(paramz.ToString());
            req.ContentLength = formData.Length;

            // Send the request:
            using (Stream post = req.GetRequestStream())
            {
                post.Write(formData, 0, formData.Length);
            }

            // Pick up the response:
            string result = null;
            using (HttpWebResponse resp = req.GetResponse()
                                          as HttpWebResponse)
            {
                StreamReader reader =
                    new StreamReader(resp.GetResponseStream());
                result = reader.ReadToEnd();
            }

            //DataSet ds = new DataSet();
            //StringReader rd = new StringReader(result);
            //ds.ReadXml(rd);
            //return ds.Tables[0];
            DataSet ds = new DataSet();
            result = result.Substring(38, result.Length - 38);
            if (result.Length > 0)
            {
                result = "<tablelist>" + result;
                result = result + "</tablelist>";
                StringReader rd = new StringReader(result);
                ds.ReadXml(rd);
                return ds.Tables[0];
            }
            else
                {
                    return null;
                }
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        public void HttpPost(string url, string[] paramName, string[] paramVal)
        {
            HttpWebRequest req = WebRequest.Create(new Uri(url))
                                 as HttpWebRequest;
            string base64Credentials = GetEncodedCredentials();
            req.Headers.Add("Authorization", "Basic " + base64Credentials);
            req.Method = "POST";
            req.ContentType = "application/x-www-form-urlencoded";

            // Build a string with all the params, properly encoded.
            // We assume that the arrays paramName and paramVal are
            // of equal length:
            StringBuilder paramz = new StringBuilder();
            for (int i = 0; i < paramName.Length; i++)
            {
                paramz.Append(paramName[i]);
                paramz.Append("=");
                paramz.Append(HttpUtility.UrlEncode(paramVal[i]));
                paramz.Append("&");
            }

            // Encode the parameters as form data:
            byte[] formData =
                UTF8Encoding.UTF8.GetBytes(paramz.ToString());
            req.ContentLength = formData.Length;

            // Send the request:
            using (Stream post = req.GetRequestStream())
            {
                post.Write(formData, 0, formData.Length);
            }

            // Pick up the response:
            string result = null;
            using (HttpWebResponse resp = req.GetResponse()
                                          as HttpWebResponse)
            {
                StreamReader reader =
                    new StreamReader(resp.GetResponseStream());
                result = reader.ReadToEnd();
            }
        }

        public void HttpPost(string url, string[] paramName, Array[] paramVal)
        {
            HttpWebRequest req = WebRequest.Create(new Uri(url))
                                 as HttpWebRequest;
            string base64Credentials = GetEncodedCredentials();
            req.Headers.Add("Authorization", "Basic " + base64Credentials);
            req.Method = "POST";
            req.ContentType = "application/x-www-form-urlencoded";

            // Build a string with all the params, properly encoded.
            // We assume that the arrays paramName and paramVal are
            // of equal length:
            StringBuilder paramz = new StringBuilder();
            for (int i = 0; i < paramName.Length; i++)
            {
                paramz.Append(paramName[i]);
                paramz.Append("=");
                paramz.Append(HttpUtility.UrlEncode(paramVal[i].ToString()));
                paramz.Append("&");
            }

            // Encode the parameters as form data:
            byte[] formData =
                UTF8Encoding.UTF8.GetBytes(paramz.ToString());
            req.ContentLength = formData.Length;

            // Send the request:
            using (Stream post = req.GetRequestStream())
            {
                post.Write(formData, 0, formData.Length);
            }

            // Pick up the response:
            string result = null;
            using (HttpWebResponse resp = req.GetResponse()
                                          as HttpWebResponse)
            {
                StreamReader reader =
                    new StreamReader(resp.GetResponseStream());
                result = reader.ReadToEnd();
            }
        }
    }
}

using System;
using System.Collections.Generic;
using System.Configuration;
using System.Linq;
using System.Web;

namespace shoppana.common
{
    public class GlobalVariation
    {
        //The dropdown List Default value
        public const string selectValueAsAll = "- All -";
        public const string selectValueAsSelect = "- Select -";
        //Module languagesetting
        public const string httpViewLanguage = httpRootWeb + "/MobileLanguageSetting";

        //public const string httpRootWeb = GlobalVariation.webhost;
        //Module Country
        public const string viewAllCountry = "/wbviewAllCountry";
        public const string httpViewCountry = httpRootWeb+"/Country";
        public const string deleteCountry = "/wbdeleteCountry";
        public const string viewCountryById = "/wbviewCountryById";
        //Module Functions(Menu chuc nang)
        public const string viewAllFunctions = "/wbviewAllFunctions";
        public const string viewAllParentFunctions = "/wbviewAllParentFunctions";
        //Module Permission
        public const string httpViewPermission = httpRootWeb+"/Permission";
        public const string getFunctionsByPermissionId = "/wbgetFunctionsByPermissionId";
        public const string getPermissionByUsername = "/wbget-User-By-Id";
        public const string deleteFunction_Permission = "/wbdeleteFunction_Permission";
        public const string deletePermission = "/wbdeletePermission";
        public const string viewAllPermission = "/wbviewAllPermission";
        public const string getFunctionsFollowPermission = "/wbgetFunctionsFollowPermission";
        public const string viewPermissionById = "/wbviewPermissionById";
        //Module Shop
        public const string httpViewShop = httpRootWeb+"/Shop";
        public const string viewAllShop = "/wbviewAllShop";
        public const string deleteShop = "/wbdeleteShop";
        public const string viewShopById = "/wbviewShopById";
        public const string getBranchIdNameIntoDropdowlist = "/wbgetBranchIdNameIntoDropdowlist";
        public const string getDealerIdNameIntoDropdowlist = "/wbgetDealerIdNameIntoDropdowlist";
        public const string viewJoinShopBranchDealer = "/wbviewJoinShopBranchDealer";
        public const string viewShopByBranch = "/wbview-Shop-By-Branch";
        public const string viewShopByDealer = "/wbview-Shop-By-Dealer";
        //Module Area
        public const string httpViewArea = httpRootWeb+"/Area";
        public const string viewAllArea = "/wbviewAllArea";
        public const string deleteArea = "/wbdeleteArea";
        public const string viewAreaById = "/wbviewAreaById";
        public const string viewAreaByCountry = "/wbget-Area-By-country_id";
        //Module Province
        public const string httpViewProvince = httpRootWeb+"/Province";
        public const string viewAllProvince = "/wbviewAllProvince";
        public const string deleteProvince = "/wbdeleteProvince";
        public const string viewProvinceById = "/wbviewProvinceById";
        public const string viewProvinceByArea = "/wbget-Province-By-area_id";
        //Module InterestedFeature
        public const string httpviewInterestedfeature= httpRootWeb+"/Interestedfeature";
        public const string createInterestedfeature = "/wbcreate-Interestedfeature";
        public const string updateInterestedfeature = "/wbupdate-Interestedfeature";
        public const string viewAllinterestedfeature = "/wbview-All-Interestedfeature";
        public const string viewinterestedfeatureBycategory = "/wbview-Interestedfeature-By-Category";
        public const string viewinterestedfeatureNotById = "/wbview-Interestedfeature-Not-By-Id";
        public const string viewinterestedfeatureById = "/wbview-Interestedfeature-By-Id";
        public const string deleteinterestedfeature = "/wbdelete_Interestedfeature";
        //Module City
        public const string httpViewCity = httpRootWeb+"/City";
        public const string viewAllCity = "/wbviewAllCity";
        public const string deleteCity = "/wbdeleteCity";
        public const string viewCityById = "/wbviewCityById";
        public const string viewCityByProvince = "/wbviewCityByProvince";
        //Module Branch
        public const string httpViewBranch = httpRootWeb+"/Branch";
        public const string viewAllBranch = "/wbviewAllBranch";
        public const string deleteBranch = "/wbdeleteBranch";
        public const string viewBranchById = "/wbviewBranchById";
        public const string viewBranchByCity = "/wbviewBranchByCity";
        //Module Category
        public const string httpViewCategory = httpRootWeb+"/Category";
        public const string viewAllCategory1 = "/wbviewAllCategory1";
        public const string viewAllCategory2 = "/wbviewAllCategory2";
        public const string deleteCategory = "/wbdeleteCategory";
        public const string viewAllCategory = "/wbviewAllCategory";
        public const string viewCategoryById = "/wbviewCategoryById";
        public const string viewCategoryByBulletin = "/wbviewCategoryByBulletin";
        public const string getCategoryIdByBrand = "/wbgetCategoryIdByBrand";
        public const string getCategoryIdByUsername = "/wbgetCategoryIdByUser";
        public const string getCategoryNameByBrand = "/wbgetCategoryNameByBrand";
        // Module SalesTarget
        public const string viewAllSalesTarget = "/wb-view-All-Sale-Target";
        //public const string viewallPromoterByCategory = "/wb-view-All-Promoter-By-Category";
        public const string getListPromoterByArea = "/wb-get-List-Promoter-By-Area";
        public const string getCategoryByPromoter = "/wb-get-Category-By-Promoter";
        public const string insertSaleTarget = "/wb-insert-SaleTarget";
        public const string deleteSaleTarget = "/wb-delete-SaleTarget";
        public const string httpViewSaleTarget = httpRootWeb + "/SalesTarget";
        public const string httpGetSaletargetById = "/wb-Get-Saletarget-By-Id";
        public const string updateSaletarget = "/wb-Update-Saletarget";
        //Module Model
        public const string httpViewModel = httpRootWeb+"/Model";
        public const string viewAllModel = "/wb_viewAllModel";
        public const string viewJoinModelCategory = "/wb_viewJoinModelCategory";
        public const string getCategoryLevel1IntoDropdowlist = "/wb_getCategoryLevel1IntoDropdowlist";
        public const string getCategoryLevel2IntoDropdowlist = "/wb_getCategoryLevel2IntoDropdowlist";
        public const string getCategoryLevel3IntoDropdowlist = "/wb_getCategoryLevel3IntoDropdowlist";
        public const  string getCategory2ByCategory1 = "/wb_getCategory2ByCategory1";
        public const string getAllCategory1InHierarchy = "/wb_getAllCategory1InHierarchy";
        public const string getAllCategory2InHierarchy = "/wb_getAllCategory2InHierarchy";
        public const string deleteModel = "/wb_deleteModel";
        public const string viewModelById = "/wb_viewModelById";
        public const string deleteHierarchy = "/wb_deleteHierarchy";
        public const string insertCountryModel = "/wb_Insert-Country-Model";
        public const string deleteModelCountry = "/wb_delete-Model-Country";
        public const string getCounryByModel = "/wb_getCounryByModel";
        public const string getCoutryNameByModel = "/wb_getCoutryNameByModel";
        //Module Channel
        public const string httpViewChannel = httpRootWeb+"/Channel";
        public const string viewAllChannel = "/wbviewAllChannel";
        public const string deleteChannel = "/wbdeleteChannel";
        public const string viewChannelById = "/wbviewChannelById";
        public const string getChannelIntoDropdowlist = "/wbget-Channel-Into-Dropdowlist";
        //Module PurchaseReason
        public const string httpViewPurchaseReason = httpRootWeb+"/PurchaseReason";
        public const string viewAllPurchaseReason = "/wbview-All-Purchase_Reason";
        public const string deletePurchaseReason = "/wbdelete-Purchase_Reason";
        public const string viewPurchaseReasonById = "/wbview-Purchase_Reason-By-Id";
        public const string getPurchaseReasonIntoDropdowlist = "/wbget-PurchaseReason-Into-Dropdowlist";
        //Module Dealer
        public const string httpViewDealer = httpRootWeb+"/Dealer";
        public const string viewAllDealer = "/wbviewAllDealer";
        public const string deleteDealer = "/wbdeleteDealer";
        public const string viewDealerById = "/wbviewDealerById";
        public const string viewDealerByChannel = "/wbget-Dealer-By-channel_id";
        //Module Brand
        public const string httpViewBrand = httpRootWeb+"/Brand";
        public const string viewAllBrand = "/wbviewAllBrand";
        public const string deleteBrand = "/wbdeleteBrand";
        public const string deleteCategoryBrand = "/wbdelete-Category-Brand";
        public const string viewBrandById = "/wbviewBrandById";
        public const string viewInsertBrandCategory = "/wbInsert-Brand-Category";
        public const string viewInsertBrand = "/wbcreateBrand";
        //Module report.
        public const string viewDrawReport = "/wbviewDrawReport";
        public const string getReportBySearch = "/wbgetReportBySearch";
        //Module TransactionType
        public const string viewAllTransactionType = "/wb_viewAllTransactionType";
        //Module User
        public const string httpViewUser = httpRootWeb + "/User";
        public const string httpCreateUser = httpRootWeb+"/User/CreateUser";
        public const string viewAllUser = "/wbviewAllUser";
        public const string deleteUser = "/wbdeleteUser";
        public const string getShopIdNameIntoDropdowlist = "/wbgetShopIdNameIntoDropdowlist";
        public const string getPermissionIdNameIntoDropdowlist = "/wbgetPermissionIdNameIntoDropdowlist";
        public const string viewUserById = "/wbviewUserById";
        public const string viewJoinUserPermissionShop = "/wbviewJoinUserPermissionShop";
        public const string insertcategory_user = "/wbinsert-category-user";
        public const string getCategoryNameByUsername = "/wbgetCategoryNameByUsername";
        public const string deleteCategory_user = "/wb_deleteCategory_user";
        public const string insertCategory_User = "/wb_insertCategory_User";
       
        //Module Bulletin
        public const string httpViewBulletin= httpRootWeb+"/Bulletin";
        public const string deleteBulletin = "/wb_deleteBulletin";
        public const string deleteBulletin_Category = "/wb_deleteBulletin_Category";
        public const string deleteBulletin_Promoter = "/wb_deleteBulletin_Promoter";
        public const string viewBulletinById = "/wb_viewBulletinById";
        public const string viewAllBulletin = "/wb_viewAllBulletin";
        public const string insertBulletin = "/wb_insertBulletin";
        public const string insertBulletinCategory = "/wb_insertBulletinCategory";
        public const string insertBulletinUser = "/wb_insertBulletinUser";
        public const string getUserByBulletin = "/wb_getUserByBulletin";
        public const string getCategoryUser = "/wb_getCategoryUser";
        //DashBoard
        public const string viewAllDashBoard = "/wbviewAllDashBoard";
        //Module User (Promoter)
        public const string searchPromoter = "/wb-search-promoter";
        //Module User Web
        public const string httpViewUserWeb = httpRootWeb + "/UserWeb";
        public const string httpCreateUserWeb = httpRootWeb + "/UserWeb/CreateUser";
        public const string getPermissionUserWebById = "/wb-get-Permission-User-Web-By-Id";
        public const string getUserWebList = "/wb-get-User-Web-List";
        public const string getUserWebListByCountryAndPermission = "/wb-get-User-Web-List-By-Country-And-Permission";
        public const string getUserInfoById = "/wb-get-User-By-ID";
        public const string deleteUserWeb = "/wb-delete-User-Web";
        // Module Submit Transaction
        public const string httpViewSubmitTransaction = httpRootWeb + "/SubmitTransaction";
        public const string insertTransactionFromWeb = "/wb-insert-transaction-from-web";
        public const string insertTransactionDataFromWeb = "/wb-insert-transaction-data-from-web";
        // Module MobileSessionSetting
        public const string updateMobileSessionSetting = "/wb-Update-MobileSessionSetting";
        
        //common const
        /* IT link */
        public const string httpRootWeb = "http://10.92.200.12:412";
        public const string httpRoot = "http://10.92.200.68:8984/AP_Mobility_Dev";
        /* UT link */
        //public const string httpRootWeb = "http://localhost:56789";
        //public const string httpRoot = "http://localhost:8984/AP_Mobility_Dev";
        /* Customer BaseX link */
        //public const string httpRoot = "http://10.92.200.12:8984/AP_Mobility_Dev";
        //public const string httpRoot = "http://10.92.200.68:8984/AP_Mobility_Dev";
        //public const string httpRoot = "http://10.81.25.219:8984/AP_Mobility_Dev";
        public const string tableName = "TABLE_NAME";
        public const string folderUploadFile = "~/Content/";
        public const string queryStringExcel = "Select * from [{0}]";
        public const string excelConnectionString12 = "Provider=Microsoft.ACE.OLEDB.12.0;Data Source={0};Extended Properties=\"Excel 12.0;HDR=Yes;IMEX=2\"";
        public const string excelConnectionString14 = "Provider=Microsoft.Jet.OLEDB.4.0;Data Source={0};Extended Properties=\"Excel 8.0;HDR=Yes;IMEX=2\"";
        
    }
}

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using OfficeOpenXml;
using System.Data;

namespace shoppana.common
{
    public abstract class ReportObject
    {
        public string SERVER_MAPPATH { get; set; }
        public string ReportFileName { get; set; }
        public string FORMATNUMBEREXPORT_1 { get; set; }
        public string FORMATNUMBEREXPORT_2 { get; set; }
        public string FORMATNUMBEREXPORT_3 { get; set; }
        public string ReportSaveAs { get; set; }
        public int ReportType { get; set; }
        public string WorkSheetName { get; set; }
        public string TitleDocument { get; set; }
        public string ExtentTitleDocument { get; set; }
        public string CompanyName { get; set; }
        public string ReportDate { get; set; }
        public List<string> ColumnName { get; set; }

        public DateTime GetFirstDayOfMonth(DateTime dt)
        {
            return new DateTime(dt.Year, dt.Month, 1).Date;
        }

        public DateTime GetLastDayOfMonth(DateTime dt)
        {
            return new DateTime(dt.Year, dt.Month, DateTime.DaysInMonth(dt.Year, dt.Month)).Date;
        }

        /// <summary>
        /// iType: 0 - Profit_Loss;
        /// iType: 1 - Inventory_Items_Summary;
        /// iType: 2 - Cash Summary;
        /// </summary>
        /// <param name="iType"></param>
        /// <param name="iStep"></param>
        /// <param name="dtColumn"></param>
        /// <param name="list"></param>
        /// <returns></returns>
        public List<string> GetColumnName(int iType, int iStep, DateTime dtColumn, params object[] list)
        {
            List<string> oMonth = new List<string>();
            if (iStep != 0)
            {
                var FormatDate = (string)list[0];
                bool bFlag = false;
                for (int i = 0; i > iStep; i--)
                {
                    if ((i == -1) && (iType == 2) && !bFlag)
                    {
                        oMonth.Add((string)list[2]);
                        i = 0;
                        bFlag = true;
                    }
                    else
                    {
                        oMonth.Add(dtColumn.AddMonths(i).Date.ToString(FormatDate));
                    }
                }
            }
            if (list != null)
            {
                int j = 1;
                if (iStep == 0)
                {
                    j = 0;
                }
                for (int i = j; i < list.Length; i++)
                {
                    oMonth.Add(list[i].ToString());
                }
            }
            return oMonth;
        }

        /// <summary>
        /// Set Column for work sheet
        /// </summary>
        /// <param name="ws"></param>
        /// <param name="obj"></param>
        public void SetColumnWorkSheet(ExcelWorksheet ws, DataTable dt, int iRow, int iCol)
        {
            if (dt != null)
            {
                for (int i = 0; i <= dt.Rows.Count - 1; i++)
                {
                    ws.Cells[iRow, iCol + i].Value =dt.Rows[i][""];
                }
            }
        }
    }

    #region public class process Profit Loss

    public class Income_LOE
    {
        public int AccountID { get; set; }
        public string AccountName { get; set; }
        public int AccountType { get; set; }
        public double? TotalAccountTran_1 { get; set; }
        public double? TotalAccountTran_2 { get; set; }
        public double? TotalAccountTran_3 { get; set; }
        public double? TotalAccountTran_4 { get; set; }
        public double? TotalAccountTran_YTD { get; set; }

        public string s_TotalAccountTran_1 { get; set; }
        public string s_TotalAccountTran_2 { get; set; }
        public string s_TotalAccountTran_3 { get; set; }
        public string s_TotalAccountTran_4 { get; set; }
        public string s_TotalAccountTran_YTD { get; set; }
    }

    public class Profit_Loss : ReportObject
    {
        public List<Income_LOE> Income { get; set; }
        public List<Income_LOE> OperatingExpenses { get; set; }

        public string Title_Income { get; set; }
        public string Title_TotalIncome { get; set; }
        public string Title_GrossProfit { get; set; }
        public string Title_OperatingExpenses { get; set; }
        public string Title_TotalOperatingExpenses { get; set; }
        public string Title_NetProfit { get; set; }

        public string s_TotalIncome_1 { get; set; }
        public string s_TotalIncome_2 { get; set; }
        public string s_TotalIncome_3 { get; set; }
        public string s_TotalIncome_4 { get; set; }
        public string s_TotalIncome_YTD { get; set; }

        public string s_TotalOperatingExpenses_1 { get; set; }
        public string s_TotalOperatingExpenses_2 { get; set; }
        public string s_TotalOperatingExpenses_3 { get; set; }
        public string s_TotalOperatingExpenses_4 { get; set; }
        public string s_TotalOperatingExpenses_YTD { get; set; }

        public string s_NetProfit_1 { get; set; }
        public string s_NetProfit_2 { get; set; }
        public string s_NetProfit_3 { get; set; }
        public string s_NetProfit_4 { get; set; }
        public string s_NetProfit_YTD { get; set; }

        /// <summary>
        /// list[0]: SERVER_MAPPATH;
        /// list[1]: ReportFileName;
        /// list[2]: FORMATNUMBEREXPORT;
        /// list[3]: WorkSheetName;
        /// list[4]: TitleDocument;
        /// list[5]: Title_Income;
        /// list[6]: Title_TotalIncome;
        /// list[7]: Title_GrossProfit;
        /// list[8]: Title_OperatingExpenses;
        /// list[9]: Title_TotalOperatingExpenses;
        /// list[10]: Title_NetProfit;
        /// list[11]: date time report;
        /// list[12]: FORMATDATETIME_1;
        /// list[13]: added string;
        /// list[14]: CompanyName;
        /// list[15]: ReportName;
        /// list[16]: PrintDate;
        /// list[17]: date column;
        /// list[18]: column added;
        /// </summary>
        public Profit_Loss SetPropertyAll(params object[] list)
        {
            var obj = new Profit_Loss();
            obj.SERVER_MAPPATH = (string)list[0];
            obj.ReportFileName = (string)list[1];
            obj.FORMATNUMBEREXPORT_1 = (string)list[2];
            obj.WorkSheetName = (string)list[3];
            obj.TitleDocument = (string)list[4];
            obj.Title_Income = (string)list[5];
            obj.Title_TotalIncome = (string)list[6];
            obj.Title_GrossProfit = (string)list[7];
            obj.Title_OperatingExpenses = (string)list[8];
            obj.Title_TotalOperatingExpenses = (string)list[9];
            obj.Title_NetProfit = (string)list[10];
            DateTime dt = (DateTime)list[11];
            obj.ReportDate = GetDateMonthReport((string)list[12], (string)list[13]);
            obj.CompanyName = (string)list[14];

            obj.ReportSaveAs = obj.CompanyName + " - " + (string)list[15] + DateTime.Now.ToString((string)list[16]) + ".xlsx";
            obj.ColumnName = GetColumnName(0, -4, DateTime.Now, (string)list[17], (string)list[18]);
            return obj;
        }

        private string GetDateMonthReport(string FormatDate, string sAdded)
        {
            string sDateReport = string.Empty;
            sDateReport += sAdded;
            sDateReport += GetLastDayOfMonth(DateTime.Now).ToString(FormatDate);
            return sDateReport;
        }

        /// <summary>
        /// list[0]: report date -
        /// list[1]: name worksheet -
        /// list[2]: title document -
        /// list[3]: company name -
        /// list[4]: column
        /// list[5..]: row
        /// list[5,6]: row income
        /// list[6]: title income
        /// list[7]: list income
        /// list[8]: title gross profit
        /// </summary>
        /// <param name="list"></param>
        /// <returns></returns>
        public byte[] ExcelPackageProcess(DataTable dt)
        {
            //string ReportFileName = "Report.xlsx";
            //var fileTemp = new System.IO.FileInfo(GlobalVariation.folderUploadFile + ReportFileName);
            //var fileNew = new System.IO.FileInfo(GlobalVariation.folderUploadFile + ReportFileName.Replace(ReportFileName, "Temp.xlsx"));
            //ExcelPackage pck = new ExcelPackage(fileNew, fileTemp);
            ExcelPackage pck = new ExcelPackage();
            var ws = pck.Workbook.Worksheets[0];
            ws.Name = "Reports";// list[1].ToString();
            ws.Cells[1, 1].Value = 11;// list[2];
            ws.Cells[2, 1].Value = 21;// list[3];
            ws.Cells[3, 1].Value = 31;// list[0];

            SetColumnWorkSheet(ws, dt, 5, 2);

            ws.Cells[7, 1].Value = dt.Rows[0][""];

            //ws.Cells[8, 2, iNextRow, 6].Style.Numberformat.Format = FORMATNUMBEREXPORT_1;
            return pck.GetAsByteArray();
        }

        /// <summary>
        /// Set Row for income less operating expense
        /// </summary>
        /// <param name="ws"></param>
        /// <param name="Title_totalIncome_LOE"></param>
        /// <param name="obj"></param>
        /// <param name="Title_End"></param>
        /// <param name="iCurrentRow"></param>
        /// <param name="iStatus"></param>
        /// <param name="iNextRow"></param>
        /// <param name="lstNetProfitStart"></param>
        private void SetRowForIncome_LOE(ExcelWorksheet ws, object Title_totalIncome_LOE, object obj, object Title_End, int iCurrentRow, int iStatus, ref int iNextRow, ref List<string> lstNetProfitStart)
        {
            if (obj != null)
            {
                var lst = (List<Income_LOE>)obj;
                ws.InsertRow(iCurrentRow, lst.Count - 1);//them dong trong
                List<string> lstStart = new List<string>(), lstEnd = new List<string>(), lstNetProfitEnd = new List<string>();
                for (int i = 0; i < lst.Count; i++)
                {
                    if (i == 0)
                    {//start
                        lstStart.Add(ws.Cells[iCurrentRow, 2].Address);
                        lstStart.Add(ws.Cells[iCurrentRow, 3].Address);
                        lstStart.Add(ws.Cells[iCurrentRow, 4].Address);
                        lstStart.Add(ws.Cells[iCurrentRow, 5].Address);
                        lstStart.Add(ws.Cells[iCurrentRow, 6].Address);
                    }
                    ws.Cells[iCurrentRow, 1].Value = lst[i].AccountName;
                    ws.Cells[iCurrentRow, 2].Value = lst[i].TotalAccountTran_1;
                    ws.Cells[iCurrentRow, 3].Value = lst[i].TotalAccountTran_2;
                    ws.Cells[iCurrentRow, 4].Value = lst[i].TotalAccountTran_3;
                    ws.Cells[iCurrentRow, 5].Value = lst[i].TotalAccountTran_4;
                    ws.Cells[iCurrentRow, 6].Value = lst[i].TotalAccountTran_YTD;

                    if (i == lst.Count - 1)
                    {//end
                        lstEnd.Add(ws.Cells[iCurrentRow, 2].Address);
                        lstEnd.Add(ws.Cells[iCurrentRow, 3].Address);
                        lstEnd.Add(ws.Cells[iCurrentRow, 4].Address);
                        lstEnd.Add(ws.Cells[iCurrentRow, 5].Address);
                        lstEnd.Add(ws.Cells[iCurrentRow, 6].Address);
                    }
                    iCurrentRow += 1;
                    iNextRow = iCurrentRow;
                }

                if (lstStart.Count > 0 && lstEnd.Count > 0 && lstStart.Count == lstEnd.Count)
                {
                    ws.Cells[iCurrentRow, 1].Value = Title_totalIncome_LOE;
                    ws.Cells[iCurrentRow, 2].Formula = string.Format("SUM({0}:{1})", lstStart[0], lstEnd[0]);
                    ws.Cells[iCurrentRow, 3].Formula = string.Format("SUM({0}:{1})", lstStart[1], lstEnd[1]);
                    ws.Cells[iCurrentRow, 4].Formula = string.Format("SUM({0}:{1})", lstStart[2], lstEnd[2]);
                    ws.Cells[iCurrentRow, 5].Formula = string.Format("SUM({0}:{1})", lstStart[3], lstEnd[3]);
                    ws.Cells[iCurrentRow, 6].Formula = string.Format("SUM({0}:{1})", lstStart[4], lstEnd[4]);
                    iCurrentRow += 2;
                    switch (iStatus)
                    {
                        case 1:

                            ws.Cells[iCurrentRow, 1].Value = Title_End;
                            ws.Cells[iCurrentRow, 2].Formula = string.Format("SUM({0}:{1})", lstStart[0], lstEnd[0]);
                            ws.Cells[iCurrentRow, 3].Formula = string.Format("SUM({0}:{1})", lstStart[1], lstEnd[1]);
                            ws.Cells[iCurrentRow, 4].Formula = string.Format("SUM({0}:{1})", lstStart[2], lstEnd[2]);
                            ws.Cells[iCurrentRow, 5].Formula = string.Format("SUM({0}:{1})", lstStart[3], lstEnd[3]);
                            ws.Cells[iCurrentRow, 6].Formula = string.Format("SUM({0}:{1})", lstStart[4], lstEnd[4]);

                            lstNetProfitStart.Add(ws.Cells[iCurrentRow, 2].Address);
                            lstNetProfitStart.Add(ws.Cells[iCurrentRow, 3].Address);
                            lstNetProfitStart.Add(ws.Cells[iCurrentRow, 4].Address);
                            lstNetProfitStart.Add(ws.Cells[iCurrentRow, 5].Address);
                            lstNetProfitStart.Add(ws.Cells[iCurrentRow, 6].Address);
                            break;

                        case 2:

                            ws.Cells[iCurrentRow, 1].Value = Title_End;
                            lstNetProfitEnd.Add(ws.Cells[iNextRow, 2].Address);
                            lstNetProfitEnd.Add(ws.Cells[iNextRow, 3].Address);
                            lstNetProfitEnd.Add(ws.Cells[iNextRow, 4].Address);
                            lstNetProfitEnd.Add(ws.Cells[iNextRow, 5].Address);
                            lstNetProfitEnd.Add(ws.Cells[iNextRow, 6].Address);

                            ws.Cells[iCurrentRow, 2].Formula = string.Format("= {0} - {1}", lstNetProfitStart[0], lstNetProfitEnd[0]);
                            ws.Cells[iCurrentRow, 3].Formula = string.Format("= {0} - {1}", lstNetProfitStart[1], lstNetProfitEnd[1]);
                            ws.Cells[iCurrentRow, 4].Formula = string.Format("= {0} - {1}", lstNetProfitStart[2], lstNetProfitEnd[2]);
                            ws.Cells[iCurrentRow, 5].Formula = string.Format("= {0} - {1}", lstNetProfitStart[3], lstNetProfitEnd[3]);
                            ws.Cells[iCurrentRow, 6].Formula = string.Format("= {0} - {1}", lstNetProfitStart[4], lstNetProfitEnd[4]);

                            break;
                    }
                    iNextRow = iCurrentRow + 2;
                }
            }
        }
    }
    #endregion public class process Profit Loss

}

using System;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.Web;

namespace shoppana.common
{
    public class Utilities
    {
        public string getUnicodeString(string str)
        {
            str = str.Replace("##", "#");
            str = str.Replace("/", "_");
            str = str.Replace(".", "");
            str = str.Replace(" ", "");
            return str;
        }
        public int getWeeksOfYear()
        {
            CultureInfo ciCurr = CultureInfo.CurrentCulture;
            int weekNum = ciCurr.Calendar.GetWeekOfYear(DateTime.Today, CalendarWeekRule.FirstFourDayWeek, DayOfWeek.Monday);
            return weekNum;
        }
        public string getFormatWeeks()
        {
            string weeks = string.Empty;
            int lastDays = 0;
            if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Sunday))
            {
                lastDays = 6;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Monday))
            {
                lastDays = 0;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Tuesday))
            {
                lastDays = 1;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Wednesday))
            {
                lastDays = 2;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Thursday))
            {
                lastDays = 3;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Friday))
            {
                lastDays = 4;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Saturday))
            {
                lastDays = 5;
            }
            weeks = DateTime.Now.AddDays(-lastDays - 49).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 43).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 43).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays - 42).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 36).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 36).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays - 35).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 29).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 29).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays - 28).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 22).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 22).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays - 21).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 15).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 15).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays - 14).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 8).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 8).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays - 7).Day.ToString() + "-" + DateTime.Now.AddDays(-lastDays - 1).Day.ToString() + "/" + DateTime.Now.AddDays(-lastDays - 1).Month.ToString() + "#" +
                    DateTime.Now.AddDays(-lastDays).Day.ToString() + "-" + DateTime.Now.Day.ToString() + "/" + DateTime.Now.Month.ToString();
            return weeks;
        }

        public int getDays()
        {
            int lastDays = 0;
            if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Sunday))
            {
                lastDays = 6;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Monday))
            {
                lastDays = 0;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Tuesday))
            {
                lastDays = 1;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Wednesday))
            {
                lastDays = 2;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Thursday))
            {
                lastDays = 3;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Friday))
            {
                lastDays = 4;
            }
            else if (DateTime.Today.DayOfWeek.Equals(DayOfWeek.Saturday))
            {
                lastDays = 5;
            }
            return lastDays;
        }
    }
}
using System.Web;
using System.Web.Optimization;

namespace shoppana
{
    public class BundleConfig
    {
        // For more information on Bundling, visit http://go.microsoft.com/fwlink/?LinkId=254725
        public static void RegisterBundles(BundleCollection bundles)
        {
            bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
                      "~/Scripts/jquery-{version}.js"));

            bundles.Add(new ScriptBundle("~/bundles/jqueryui").Include(
                        "~/Scripts/jquery-ui-{version}.js"));

            bundles.Add(new ScriptBundle("~/bundles/jqueryval").Include(
                        "~/Scripts/jquery.unobtrusive*",
                        "~/Scripts/jquery.validate*"));

            // Use the development version of Modernizr to develop with and learn from. Then, when you're
            // ready for production, use the build tool at http://modernizr.com to pick only the tests you need.
            bundles.Add(new ScriptBundle("~/bundles/modernizr").Include(
                        "~/Scripts/modernizr-*"));

            bundles.Add(new StyleBundle("~/Content/css").Include("~/Content/site.css"));

            bundles.Add(new StyleBundle("~/Content/themes/base/css").Include(
                        "~/Content/themes/base/jquery.ui.core.css",
                        "~/Content/themes/base/jquery.ui.resizable.css",
                        "~/Content/themes/base/jquery.ui.selectable.css",
                        "~/Content/themes/base/jquery.ui.accordion.css",
                        "~/Content/themes/base/jquery.ui.autocomplete.css",
                        "~/Content/themes/base/jquery.ui.button.css",
                        "~/Content/themes/base/jquery.ui.dialog.css",
                        "~/Content/themes/base/jquery.ui.slider.css",
                        "~/Content/themes/base/jquery.ui.tabs.css",
                        "~/Content/themes/base/jquery.ui.datepicker.css",
                        "~/Content/themes/base/jquery.ui.progressbar.css",
                        "~/Content/themes/base/jquery.ui.theme.css"));

            //bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
            //            "~/Scripts/jquery-{version}.js"));

            //bundles.Add(new ScriptBundle("~/bundles/jqueryui").Include(
            //            "~/Scripts/bootstrap.js"));

            //bundles.Add(new ScriptBundle("~/bundles/jqueryui").Include(
            //            "~/Scripts/jqsimplemenu.js"));

            //bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
            //            "~/Scripts/jquery-{version}.js"));

            //bundles.Add(new ScriptBundle("~/bundles/jquery").Include(
            //            "~/Scripts/jquery-{version}.min.js"));

            //bundles.Add(new ScriptBundle("~/bundles/jqueryval").Include(
            //            "~/Scripts/jquery.unobtrusive*",
            //            "~/Scripts/jquery.validate*"));

            //bundles.Add(new ScriptBundle("~/bundles/jqueryui").Include(
            //            "~/Scripts/main.js"));
            //// Use the development version of Modernizr to develop with and learn from. Then, when you're
            //// ready for production, use the build tool at http://modernizr.com to pick only the tests you need.
            //bundles.Add(new ScriptBundle("~/bundles/modernizr").Include(
            //            "~/Scripts/modernizr-*"));

            //bundles.Add(new StyleBundle("~/Content/css").Include("~/Content/main.css"));
            //bundles.Add(new StyleBundle("~/Content/css").Include("~/Content/bootstrap.css"));
            ////bundles.Add(new StyleBundle("~/Content/css").Include("~/Content/site.css"));
            //bundles.Add(new StyleBundle("~/Content/themes/base/css").Include(
            //    "~/Content/themes/base/jquery-ui.css",
            //    "~/Content/themes/base/jquery.ui.all.css",
            //    "~/Content/themes/base/jquery.ui.base.css",
            //            "~/Content/themes/base/jquery.ui.core.css",
            //            "~/Content/themes/base/jquery.ui.resizable.css",
            //            "~/Content/themes/base/jquery.ui.selectable.css",
            //            "~/Content/themes/base/jquery.ui.accordion.css",
            //            "~/Content/themes/base/jquery.ui.autocomplete.css",
            //            "~/Content/themes/base/jquery.ui.button.css",
            //            "~/Content/themes/base/jquery.ui.dialog.css",
            //            "~/Content/themes/base/jquery.ui.slider.css",
            //            "~/Content/themes/base/jquery.ui.tabs.css",
            //            "~/Content/themes/base/jquery.ui.datepicker.css",
            //            "~/Content/themes/base/jquery.ui.progressbar.css",
            //            "~/Content/themes/base/jquery.ui.theme.css"));
            
        }
    }
}