
using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class AreaController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Area objectArea = new Models.Area();
        
        /// <summary>
        /// Delete area function.
        /// </summary>
        /// <param name="iD">id of area</param>
        /// <returns>view area homepage</returns>
        public ActionResult Delete(string iD)
        {
            try{
            if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //define parameters.
            var dataAccess = new shoppana.common.dataAccess();
            string url =  GlobalVariation.httpRoot + GlobalVariation.deleteArea;
            string[] paramName = { objectArea.areaId };
            string[] paramVal = { iD };
            //call the rest to delete area.
            dataAccess.HttpPost(url, paramName, paramVal);
            //return the homepage view of Area.
            return RedirectToAction("Index", "Area");
            }
            catch (Exception ex)
            {
               return RedirectToAction("Index", "Area");
            }
        }

        /// <summary>
        /// view area homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try{
            //Generate the menu.
            if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllArea;
            var dataTable = dataAccess.HttpGet(url);
            //get the Area and fill into the viewbag.
            SortingPagingInfo(dataTable, PageSize);
            //return homepage of Area.
            return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create area action.
        /// </summary>
        /// <returns>view edit area mode</returns>
        public ActionResult Create()
        {
            try{
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //define parameters.
            var data = new List<shoppana.Models.Area>();
            DataTable areaQuickImport = new DataTable();
            ViewBag.tableData = areaQuickImport;
            //get the list area to fill in dropdownlist. 
            GetDataFillIntoDropdownList();
            //return view of Area in create new mode.
            return View("CreateArea", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateArea");
            }
        }

        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of area</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
            if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            DataSet ds = new DataSet();
            //Get data to fill into dropdowlist.
            GetDataFillIntoDropdownList();
            //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Area$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfAreas(ds);
                            //return the view of province in edit mode.
                            return View("CreateArea", data.ToList());
                        }
                    }
                return View("CreateArea", RetrunListOfAreas(null).ToList());
            }
            return View("CreateArea", RetrunListOfAreas(null).ToList());
             }
            catch (Exception ex)
            {
                return View("CreateArea", RetrunListOfAreas(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of area from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of area</returns>
        public List<shoppana.Models.Area> RetrunListOfAreas(DataSet ds)
        {
            try{
            //define parameters.
            var areas = new List<Area>();
            //Query areas informations.
            if (ds != null)
            {
                areas = (from rows in ds.Tables[0].AsEnumerable()
                         where rows[0].ToString() != string.Empty
                         select new Area
                         {
                             areaName = rows[0].ToString(),
                             description = rows[1].ToString(),
                             countryId = rows[2].ToString()
                         }).ToList();
            }
            //return areas information.
            return areas;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataFillIntoDropdownList()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.tableArea = dataAccess.HttpGet(url);
        }
        /// <summary>
        /// edit area action
        /// </summary>
        /// <param name="iD">id of area</param>
        /// <returns>view area mode</returns>
        public ActionResult Edit(string iD)
        {
            try{
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.viewAreaById;
            string[] paramName = { objectArea.areaId};
            string[] paramVal = { iD };
            var dataAccess = new shoppana.common.dataAccess();
            //get the area and fill into the viewbag.
            ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            //Get data into Dropdownlist;
            string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            ViewBag.tableArea = dataAccess.HttpGet(url2);
            //return the view of area in edit mode.
            return View("EditArea");
            }
            catch (Exception ex)
            {
                return View("EditArea");
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class DealerController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Dealer objectDealer = new Models.Dealer();

        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllDealer;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the province and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //getdata into dropdown list
                GetDataFillIntoDropdownList();
                //return homepage of province.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }


        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of province</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Dealer$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfDealers(ds);
                            //return the view of province in edit mode.
                            return View("CreateDealer", data.ToList());
                        }
                        return View("CreateDealer", RetrunListOfDealers(null).ToList());
                    }
                }
                return View("CreateDealer", RetrunListOfDealers(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateDealer",RetrunListOfDealers(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of province from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of province</returns>
        public List<Dealer> RetrunListOfDealers(DataSet ds)
        {
            //define parameters.
            var dealers = new List<Dealer>();
            //Query province informations.
            if (ds != null)
            {
                dealers = (from rows in ds.Tables[0].AsEnumerable()
                           where rows[0].ToString() != string.Empty 
                             select new Dealer
                             {
                                 dealerName = rows[0].ToString(),
                                 description = rows[1].ToString(),
                                 channelId = rows[2].ToString(),
                             }).ToList();
            }
            //return province information.
            return dealers;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataFillIntoDropdownList()
        {
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllChannel;
            //get the area and fill into the viewbag.
            ViewBag.tableArea = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new province.
        /// </summary>
        /// <returns>view of province in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Dealer>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.tableData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateDealer",data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateDealer", new List<shoppana.Models.Dealer>());
            }
        }

        /// <summary>
        /// Edit a province.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>view of province in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewDealerById;
                string[] paramName = { objectDealer.dealerId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllChannel;
                //get the province and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                ViewBag.tableArea = dataAccess.HttpGet(url2);
                //return the view of province in edit mode.
                return View("EditDealer");
            }
            catch (Exception ex)
            {
                return View("EditDealer");
            }
        }

        /// <summary>
        /// Delete province functions.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>homepage view of province</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteDealer;
                string[] paramName = { objectDealer.dealerId };
                string[] paramVal = { iD };
                //call the rest to delete province.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of province.
                return RedirectToAction("Index", "Dealer");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Dealer");
            }
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class DashBoardController : Controller
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();

        public ActionResult Index()
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.drdCountry = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllTransactionType;
            if (Session["PermissionId"] != null)
            {
                //Get parent function.
                url = GlobalVariation.httpRoot + GlobalVariation.viewAllParentFunctions;
                DataTable tableFunctionParent = dataAccess.HttpGet(url);
                Session["tableFunctionParent"] = tableFunctionParent;
                Session["tableFunctionParentCount"] = tableFunctionParent.Rows.Count;
                ViewBag.mennuParent = Session["tableFunctionParent"];
                ViewBag.RowsmennuParent = Session["tableFunctionParentCount"];
                //Get child functions table filter by PermissionId.
                url = GlobalVariation.httpRoot + GlobalVariation.getFunctionsByPermissionId;
                string[] paramName = { "permission_id" };
                string[] paramVal = { Session["PermissionId"].ToString() };
                DataTable tableFunctionChildByPermission = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);

                Session["tableFunctionChild"] = tableFunctionChildByPermission;
                Session["tableFunctionChildCount"] = tableFunctionChildByPermission.Rows.Count;
                ViewBag.mennuChild = Session["tableFunctionChild"];
                ViewBag.RowsmennuChild = Session["tableFunctionChildCount"];
                HttpCookie cookieTableFunctionParent = new HttpCookie("tableFunctionParent");
                return View();
            }
            else
            {
                return RedirectToAction("Index", "Login");
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using PagedList;

namespace shoppana.Controllers
{
    public class CountryController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private shoppana.Models.Country objectCountry = new Models.Country();

        /// <summary>
        /// Delete Level function.
        /// </summary>
        /// <param name="iD">id of Level</param>
        /// <returns>view Level homepage</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url = GlobalVariation.httpRoot + GlobalVariation.deleteCountry;
                string[] paramName = { objectCountry.countryId };
                string[] paramVal = { iD };
                //call the rest to delete Level.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Country.
                return RedirectToAction("Index", "Country");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Country");
            }
        }

        /// <summary>
        /// view Level homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
                var dataTable = dataAccess.HttpGet(url);
                SortingPagingInfo(dataTable, PageSize);
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create Level action.
        /// </summary>
        /// <returns>view edit Level mode</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var data = new List<shoppana.Models.Country>();
                //return view of Country in create new mode.
                return View("CreateCountry", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateCountry");
            }

        }

        /// <summary>
        /// Advance import Category
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of Level</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            //try
            //{
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Country$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfCountry(ds);
                            //return the view of Category in edit mode.
                            return View("CreateCountry", data.ToList());
                        }
                        return View("CreateCountry", RetrunListOfCountry(null).ToList());
                    }
                }
                return View("CreateCountry", RetrunListOfCountry(null).ToList());
            //}
            //catch (Exception ex)
            //{
            //    return View("CreateCountry", RetrunListOfCountry(null).ToList());
            //}
        }

        /// <summary>
        /// Return the list of Level from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of Level</returns>
        public List<shoppana.Models.Country> RetrunListOfCountry(DataSet ds)
        {
            try
            {
                //define parameters.
                var Countrys = new List<Country>();
                //Query Countrys informations.
                if (ds != null)
                {
                    Countrys = (from rows in ds.Tables[0].AsEnumerable()
                                where rows[0].ToString() != string.Empty
                                select new Country
                                {
                                    countryName = rows[0].ToString(),
                                    description = rows[1].ToString(),
                                    currency = rows[2].ToString()
                                }).ToList();
                }
                //return Countrys information.
                return Countrys;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        /// <summary>
        /// edit Level action
        /// </summary>
        /// <param name="iD">id of Level</param>
        /// <returns>view Level mode</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewCountryById;
                string[] paramName = { objectCountry.countryId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Level and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of Level in edit mode.
                return View("EditCountry");
            }
            catch (Exception ex)
            {
                return View("EditCountry");
            }
        }

    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class CityController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.City objectCity = new Models.City();

        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllCity;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the province and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //get data into dropdownlist
                GetDataFillIntoDropdownList();
                //return homepage of province.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of province</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "City$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfcitys(ds);
                            //return the view of province in edit mode.
                            return View("CreateCity", data.ToList());
                        }
                        return View("CreateCity", RetrunListOfcitys(null).ToList());
                    }
                }
                return View("CreateCity", RetrunListOfcitys(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateCity", RetrunListOfcitys(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of province from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of province</returns>
        public List<Models.City> RetrunListOfcitys(DataSet ds)
        {
            //define parameters.
            var citys = new List<Models.City>();
            //Query province informations.
            if (ds != null)
            {
                citys = (from rows in ds.Tables[0].AsEnumerable()
                         where rows[0].ToString() != string.Empty 
                           select new shoppana.Models.City
                           {
                               cityName = rows[0].ToString(),
                               description = rows[1].ToString(),
                               provinceId = rows[2].ToString(),
                           }).ToList();
            }
            //return province information.
            return citys;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataFillIntoDropdownList()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllProvince;
            //get the area and fill into the viewbag.
            ViewBag.tableProvince = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.tableCountry = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new province.
        /// </summary>
        /// <returns>view of province in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.City>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.tableData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateCity", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateCity", new List<shoppana.Models.City>());
            }
        }

        /// <summary>
        /// Edit a province.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>view of province in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewCityById;
                string[] paramName = { objectCity.cityId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllProvince;
                //get the province and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                ViewBag.tableArea = dataAccess.HttpGet(url2);
                //return the view of province in edit mode.
                return View("EditCity");
            }
            catch (Exception ex)
            {
                return View("EditCity");
            }
        }

        /// <summary>
        /// Delete province functions.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>homepage view of province</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteCity;
                string[] paramName = { objectCity.cityId };
                string[] paramVal = { iD };
                //call the rest to delete province.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of province.
                return RedirectToAction("Index", "City");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "City");
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class ChannelController : BaseController
    {

        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Channel objectChannel = new Models.Channel();
        
        /// <summary>
        /// Delete Level function.
        /// </summary>
        /// <param name="iD">id of Level</param>
        /// <returns>view Level homepage</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteChannel;
                string[] paramName = { objectChannel.channelId };
                string[] paramVal = { iD };
                //call the rest to delete Level.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Channel.
                return RedirectToAction("Index", "Channel");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Channel");
            }
        }

        /// <summary>
        /// view Level homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllChannel;
                var dataTable = dataAccess.HttpGet(url);
                //get the Channel and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of Channel.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create Level action.
        /// </summary>
        /// <returns>view edit Level mode</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var data = new List<shoppana.Models.Channel>();
                //return view of Channel in create new mode.
                return View("CreateChannel",data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateChannel");
            }

        }

        /// <summary>
        /// Advance import Category
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of Level</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Channel$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfLevels(ds);
                            //return the view of Category in edit mode.
                            return View("CreateChannel", data.ToList());
                        }
                        return View("CreateChannel", RetrunListOfLevels(null).ToList());
                    }
                }
                return View("CreateChannel", RetrunListOfLevels(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateChannel", RetrunListOfLevels(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of Level from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of Level</returns>
        public List<shoppana.Models.Channel> RetrunListOfLevels(DataSet ds)
        {
            try
            {
                //define parameters.
                var channels = new List<Channel>();
                //Query channels informations.
                if (ds != null)
                {
                    channels = (from rows in ds.Tables[0].AsEnumerable()
                                where rows[0].ToString() != string.Empty 
                             select new Channel
                             {
                                 channelName = rows[0].ToString(),
                                 description = rows[1].ToString()
                             }).ToList();
                }
                //return channels information.
                return channels;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        /// <summary>
        /// edit Level action
        /// </summary>
        /// <param name="iD">id of Level</param>
        /// <returns>view Level mode</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewChannelById;
                string[] paramName = { objectChannel.channelId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Level and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of Level in edit mode.
                return View("EditChannel");
            }
            catch (Exception ex)
            {
                return View("EditChannel");
            }
        }

    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using shoppana.Models;

namespace shoppana.Controllers
{
    public class CategoryController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Category objectCategory = new Models.Category();

        /// <summary>
        /// view Category homepage
        /// </summary>
        /// <returns>list of Category</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the Category and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of Category.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import Category
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of Category</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Category$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfCategorys(ds);
                            //return the view of Category in edit mode.
                            return View("CreateCategory", data.ToList());
                        }
                        return View("CreateCategory", RetrunListOfCategorys(null).ToList());
                    }
                }
                return View("CreateCategory", RetrunListOfCategorys(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateCategory", RetrunListOfCategorys(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of Category from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of Category</returns>
        public List<Models.Category> RetrunListOfCategorys(DataSet ds)
        {
            //define parameters.
            var Categorys = new List<Category>();
            //Query Category informations.
            if (ds != null)
            {
                Categorys = (from rows in ds.Tables[0].AsEnumerable()
                             where rows[0].ToString() != string.Empty 
                             select new Category
                             {
                                 categoryName = rows[0].ToString(),
                                 description = rows[1].ToString(),
                                 level = rows[2].ToString(),
                             }).ToList();
            }
            //return Category information.
            return Categorys;
        }

        /// <summary>
        /// Get the list of Level.
        /// </summary>
        public void GetDataFillIntoDropdownList()
        {
            //get the Level and fill into the viewbag.
            DataTable tableLevel = new DataTable();
            tableLevel.Columns.Add("ID", typeof(string));
            tableLevel.Columns.Add("Level", typeof(string));
            tableLevel.Rows.Add("1", "1");
            tableLevel.Rows.Add("2", "2");
            tableLevel.Rows.Add("3", "3");
            ViewBag.tableLevel = tableLevel;
        }

        /// <summary>
        /// Action of create new Category.
        /// </summary>
        /// <returns>view of Category in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Category>();
                DataTable LevelQuickImport = new DataTable();
                ViewBag.tableData = LevelQuickImport;
                //get the list Level to fill in dropdownlist. 
                GetDataFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateCategory", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateCategory", new List<shoppana.Models.Category>());
            }
        }

        /// <summary>
        /// Edit a Category.
        /// </summary>
        /// <param name="iD">id of Category</param>
        /// <returns>view of Category in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewCategoryById;
                string[] paramName = { objectCategory.categoryId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Category and fill into the viewbag.
                GetDataFillIntoDropdownList();
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of Category in edit mode.
                return View("EditCategory");
            }
            catch (Exception ex)
            {
                return View("EditCategory");
            }
        }

        /// <summary>
        /// Delete Category functions.
        /// </summary>
        /// <param name="iD">id of Category</param>
        /// <returns>homepage view of Category</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteCategory;
                string[] paramName = { objectCategory.categoryId };
                string[] paramVal = { iD };
                //call the rest to delete Category.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Category.
                return RedirectToAction("Index", "Category");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Category");
            }
        }

    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class BulletinController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Bulletin objectBulletin = new Models.Bulletin();
        /// <summary>
        /// Delete area function.
        /// </summary>
        /// <param name="iD">id of area</param>
        /// <returns>view area homepage</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                var dataAccess = new shoppana.common.dataAccess();
                string urldeleteBulletin_Category = GlobalVariation.httpRoot + GlobalVariation.deleteBulletin_Category;
                string[] paramName2 = { objectBulletin.bulletinId };
                string[] paramVal2 = { iD };
                dataAccess.HttpPost(urldeleteBulletin_Category, paramName2, paramVal2);
                string urldeletebulletin_user = GlobalVariation.httpRoot + GlobalVariation.deleteBulletin_Promoter;
                string[] paramName4 = { objectBulletin.bulletinId };
                string[] paramVal4 =  { iD };
                dataAccess.HttpPost(urldeletebulletin_user, paramName4, paramVal4);
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.deleteBulletin;
                string[] paramName = { objectBulletin.bulletinId };
                string[] paramVal = { iD };
                //call the rest to delete area.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Bulletin.
                return RedirectToAction("Index", "Bulletin");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Bulletin");
            }
        }

        /// <summary>
        /// view area homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllBulletin;
                var dataTable = dataAccess.HttpGet(url);
                //get the Bulletin and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of Bulletin.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create area action.
        /// </summary>
        /// <returns>view edit area mode</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var data = new List<shoppana.Models.Bulletin>();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //return view of Bulletin in create new mode.
                return View("CreateBulletin", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateBulletin");
            }
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.getCategoryUser;
            DataTable dt= new DataTable();
            dt=dataAccess.HttpGet(url);
            DataView view = new DataView(dt);
            DataTable distinctCategory = view.ToTable(true, "category_id", "category_name");
            DataTable distinctUser = view.ToTable(true, "user_id", "user_name");
            //get the area and fill into the viewbag.
            ViewBag.tblCategory = distinctCategory;
            ViewBag.tblUser = distinctUser;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList_Edit(string iD)
        {
            //get all category
            string url = GlobalVariation.httpRoot + GlobalVariation.getCategoryUser;
            DataTable dt = new DataTable();
            dt = dataAccess.HttpGet(url);
            DataView view = new DataView(dt);
            DataTable distinctCategory = view.ToTable(true, "category_id", "category_name");
            DataTable dtAllCategory = distinctCategory;
            //get category that already set to bulletin.
            url = GlobalVariation.httpRoot + GlobalVariation.viewCategoryByBulletin;
            string[] paramName = { objectBulletin.bulletinId};
            string[] paramVal = { iD };
            DataTable dtCategoryByBulletin = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            //get category that mixed between bulletin_category table and category table.
            DataTable dtCategory = new DataTable();
            dtCategory.Columns.Add("edited", typeof(string));
            dtCategory.Columns.Add("category_id", typeof(string));
            dtCategory.Columns.Add("category_name", typeof(string));
            if (dtAllCategory != null)
            { 
                foreach (DataRow rows in dtAllCategory.Rows)
                {
                    if (dtCategoryByBulletin != null)
                    {
                        var bln = false;
                        foreach (DataRow rows2 in dtCategoryByBulletin.Rows)
                        {
                            if (rows["category_id"].ToString() == rows2["category_id"].ToString())
                            {
                                dtCategory.Rows.Add("1", rows[0], rows[1]);
                                bln = true;
                            }
                        }

                        if (!bln)
                        {
                            dtCategory.Rows.Add("0", rows[0], rows[1]);
                        }
                    }
                    else
                    {
                        dtCategory.Rows.Add("0", rows[0], rows[1]);
                    }
                }
            }
            //set to ViewBag.
            ViewBag.tableCategoryEdit = dtCategory;
            //get user from category-user.
            DataTable distinctUser = view.ToTable(true, "user_id", "user_name");
            //get category that already set to bulletin.
            url = GlobalVariation.httpRoot + GlobalVariation.getUserByBulletin;
            string[] paramName2 = { objectBulletin.bulletinId };
            string[] paramVal2 = { iD };
            DataTable dtUserByBulletin = dataAccess.HttpPostReturnDataTable(url, paramName2, paramVal2);
            //get category that mixed between bulletin_category table and category table.
            DataTable dtUserEdited = new DataTable();
            dtUserEdited.Columns.Add("edited", typeof(string));
            dtUserEdited.Columns.Add("user_id", typeof(string));
            dtUserEdited.Columns.Add("full_name", typeof(string));
            if (distinctUser != null)
            {
                foreach (DataRow rows in distinctUser.Rows)
                {
                    if (dtUserByBulletin != null)
                    {
                        var bln = false;
                        foreach (DataRow rows2 in dtUserByBulletin.Rows)
                        {
                            if (rows["user_id"].ToString() == rows2["user_id"].ToString())
                            {
                                dtUserEdited.Rows.Add("1", rows["user_id"], rows["full_name"]);
                                bln = true;
                            }
                        }

                        if (!bln)
                        {
                            dtUserEdited.Rows.Add("0", rows["user_id"], rows["full_name"]);
                        }
                    }
                    else
                    {
                        dtUserEdited.Rows.Add("0", rows["user_id"], rows["full_name"]);
                    }
                }
            }
            //set to ViewBag.
            ViewBag.dtUserEdited = dtUserEdited;


        }
        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of area</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Bulletin$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfAreas(ds);
                            //return the view of province in edit mode.
                            return View("CreateBulletin", data.ToList());
                        }
                        return View("CreateBulletin", RetrunListOfAreas(null).ToList());
                    }
                }
                return View("CreateBulletin", RetrunListOfAreas(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateBulletin", RetrunListOfAreas(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of area from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of area</returns>
        public List<shoppana.Models.Bulletin> RetrunListOfAreas(DataSet ds)
        {
            try
            {
                //define parameters.
                var channels = new List<Bulletin>();
                //Query channels informations.
                if (ds != null)
                {
                    channels = (from rows in ds.Tables[0].AsEnumerable()
                                where rows[0].ToString() != string.Empty 
                                select new Bulletin
                                {
                                    bulletinId = rows[0].ToString(),
                                    startDate = rows[1].ToString(),
                                    endDate= rows[2].ToString(),
                                    content = rows[3].ToString(),
                                    category = rows[4].ToString(),
                                    userId= rows[5].ToString()
                                }).ToList();
                }
                //return channels information.
                return channels;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        /// <summary>
        /// edit area action
        /// </summary>
        /// <param name="iD">id of area</param>
        /// <returns>view area mode</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewBulletinById;
                string[] paramName = { objectBulletin.bulletinId};
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the area and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get data of Category and fill into dropdownlist
                GetDataToFillIntoDropdownList_Edit(iD);
                //return the view of area in edit mode.
                return View("EditBulletin");
            }
            catch (Exception ex)
            {
                return View("EditBulletin");
            }
        }

    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class BrandController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Brand objectBrand = new Models.Brand();
        /// <summary>
        /// Delete area function.
        /// </summary>
        /// <param name="iD">id of area</param>
        /// <returns>view area homepage</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteBrand;
                string[] paramName = { objectBrand.brandId };
                string[] paramVal = { iD };
                //call the rest to delete area.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Brand.
                return RedirectToAction("Index", "Brand");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Brand");
            }
        }

        /// <summary>
        /// view area homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllBrand;
                var dataTable = dataAccess.HttpGet(url);
                //get the Brand and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of Brand.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create area action.
        /// </summary>
        /// <returns>view edit area mode</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var data = new List<shoppana.Models.Brand>();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //return view of Brand in create new mode.
                return View("CreateBrand", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateBrand");
            }
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            //get the area and fill into the viewbag.
            ViewBag.tableCategory = dataAccess.HttpGet(url);
        }
        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of area</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Brand$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfAreas(ds);
                            //return the view of province in edit mode.
                            return View("CreateBrand", data.ToList());
                        }
                        return View("CreateBrand", RetrunListOfAreas(null).ToList());
                    }
                }
                return View("CreateBrand", RetrunListOfAreas(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateBrand", RetrunListOfAreas(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of area from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of area</returns>
        public List<shoppana.Models.Brand> RetrunListOfAreas(DataSet ds)
        {
            try
            {
                //define parameters.
                var channels = new List<Brand>();
                //Query channels informations.
                if (ds != null)
                {
                    channels = (from rows in ds.Tables[0].AsEnumerable()
                                where rows[0].ToString() != string.Empty
                                select new Brand
                                {
                                    brandName = rows[0].ToString(),
                                    description = rows[1].ToString(),
                                    categories=rows[2].ToString()
                                }).ToList();
                }
                //return channels information.
                return channels;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        /// <summary>
        /// edit area action
        /// </summary>
        /// <param name="iD">id of area</param>
        /// <returns>view area mode</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewBrandById;
                string[] paramName = { objectBrand.brandId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the area and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get data of Category and fill into dropdownlist
                GetDataToFillIntoDropdownList_Edit(iD);
                //return the view of area in edit mode.
                return View("EditBrand");
            }
            catch (Exception ex)
            {
                return View("EditBrand");
            }
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList_Edit(string iD)
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            DataTable dtAllCategory = dataAccess.HttpGet(url);
            //
            url = GlobalVariation.httpRoot + GlobalVariation.getCategoryIdByBrand;
            string[] paramName = { objectBrand.brandId};
            string[] paramVal = { iD };

            DataTable dtCategoryByBrand = dataAccess.HttpPostReturnDataTable(url,paramName,paramVal);
            DataTable tableEdit = new DataTable();
            tableEdit.Columns.Add("edited", typeof(string));
            tableEdit.Columns.Add("category_id", typeof(string));
            tableEdit.Columns.Add("category_name", typeof(string));
            if (dtAllCategory != null)
            {
                foreach (DataRow rows in dtAllCategory.Rows)
                {
                    if (dtCategoryByBrand != null)
                    {
                        var bln = false;
                        foreach (DataRow rows2 in dtCategoryByBrand.Rows)
                        {
                            if (rows[0].ToString() == rows2[1].ToString())
                            {
                                tableEdit.Rows.Add("1", rows[0], rows[1]);
                                bln = true;
                            }
                        }

                        if (!bln)
                        {
                            tableEdit.Rows.Add("0", rows[0], rows[1]);
                        }
                    }
                    else
                    {
                        tableEdit.Rows.Add("0", rows[0], rows[1]);
                    }
                }
            }
            //get the area and fill into the viewbag.
            ViewBag.tableCategoryEdit = tableEdit;
        }

        public ActionResult viewCategories(string id)
        { 
            try {
                string url = GlobalVariation.httpRoot + GlobalVariation.getCategoryNameByBrand;
                string[] paramName = { objectBrand.brandId };
                string[] paramVal = { id };
                DataTable dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get the Category and fill into the viewbag.
                if (dataTable != null)
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = dataTable.Rows.Count;
                }
                else
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = 0;
                }
                //return homepage of Category.
                return View("ViewCategories");
            }
            catch (Exception ex)
            {
                return View("ViewCategories", new List<Category>());
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class BranchController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Branch objectBranch = new Models.Branch();

        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllBranch;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the province and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //get data into dropdownlist
                GetDataFillIntoDropdownList();
                //return homepage of province.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of province</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Branch$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfBranchs(ds);
                            //return the view of province in edit mode.
                            return View("CreateBranch", data.ToList());
                        }
                        return View("CreateBranch", RetrunListOfBranchs(null).ToList());
                    }
                }
                return View("CreateBranch", RetrunListOfBranchs(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateBranch", RetrunListOfBranchs(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of province from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of province</returns>
        public List<Models.Branch> RetrunListOfBranchs(DataSet ds)
        {
            //define parameters.
            var Branchs = new List<Models.Branch>();
            //Query province informations.
            if (ds != null)
            {
                Branchs = (from rows in ds.Tables[0].AsEnumerable()
                           where rows[0].ToString() != string.Empty 
                         select new shoppana.Models.Branch
                         {
                             branchName = rows[0].ToString(),
                             description = rows[1].ToString(),
                             cityId = rows[2].ToString(),
                         }).ToList();
            }
            //return province information.
            return Branchs;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataFillIntoDropdownList()
        {
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllCity;
            //get the area and fill into the viewbag.
            ViewBag.tableCity = dataAccess.HttpGet(url);

            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.tableCountry = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new province.
        /// </summary>
        /// <returns>view of province in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Branch>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.tableData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateBranch", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateBranch", new List<shoppana.Models.Branch>());
            }
        }

        /// <summary>
        /// Edit a province.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>view of province in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewBranchById;
                string[] paramName = { objectBranch.branchId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllCity;
                //get the province and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                ViewBag.tableCity = dataAccess.HttpGet(url2);
                //return the view of province in edit mode.
                return View("EditBranch");
            }
            catch (Exception ex)
            {
                return View("EditBranch");
            }
        }

        /// <summary>
        /// Delete province functions.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>homepage view of province</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteBranch;
                string[] paramName = { objectBranch.branchId };
                string[] paramVal = { iD };
                //call the rest to delete province.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of province.
                return RedirectToAction("Index", "Branch");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Branch");
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class BaseController : Controller
    {
        public bool GenerateMenu()
        {
            if (Session["tableFunctionParent"]==null)
            {
                return false;
            }
            else
            {
                ViewBag.mennuParent = Session["tableFunctionParent"];
                ViewBag.RowsmennuParent = Session["tableFunctionParentCount"];
                ViewBag.mennuChild = Session["tableFunctionChild"];
                ViewBag.RowsmennuChild = Session["tableFunctionChildCount"];
                return true;
            }
        }

        public void SortingPagingInfo(DataTable dataTable, int? PageSize)
        {
            SortingPagingInfo info = new SortingPagingInfo();
            info.PageSize = PageSize == null ? 5 : Convert.ToInt32(PageSize);
            info.CurrentPageIndex = 0;
            info.PageCount = 0;
            if (dataTable != null)
            {
                if (dataTable.Rows.Count % info.PageSize == 0)
                {
                    info.PageCount = Convert.ToInt32(Math.Ceiling((double)(dataTable.Rows.Count
                    / info.PageSize)));
                }
                else
                {
                    info.PageCount = Convert.ToInt32(Math.Ceiling((double)(dataTable.Rows.Count
                    / info.PageSize))) + 1;
                }
            }
            ViewBag.SortingPagingInfo = info;
        }


    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class HomeController : Controller
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        public virtual ActionResult Index()
        {
            if (Session["PermissionId"] != null)
            {
                //Get parent function.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllParentFunctions;
                DataTable tableFunctionParent = dataAccess.HttpGet(url);
                Session["tableFunctionParent"] = tableFunctionParent;
                Session["tableFunctionParentCount"] = tableFunctionParent.Rows.Count;
                ViewBag.mennuParent = Session["tableFunctionParent"];
                ViewBag.RowsmennuParent = Session["tableFunctionParentCount"];
                //Get child functions table filter by PermissionId.
                url = GlobalVariation.httpRoot + GlobalVariation.getFunctionsByPermissionId;
                string[] paramName = { "permission_id" };
                string[] paramVal = { Session["PermissionId"].ToString() };
                DataTable tableFunctionChildByPermission = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                
                Session["tableFunctionChild"] = tableFunctionChildByPermission;
                Session["tableFunctionChildCount"] = tableFunctionChildByPermission.Rows.Count;
                ViewBag.mennuChild = Session["tableFunctionChild"];
                ViewBag.RowsmennuChild = Session["tableFunctionChildCount"];
                HttpCookie cookieTableFunctionParent = new HttpCookie("tableFunctionParent");
                return View();
            }
            else {
                return RedirectToAction("Index", "Login");
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class InterestedfeatureController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Interestedfeature objectinterestedfeature = new Models.Interestedfeature();

        /// <summary>
        /// view interestedfeature homepage
        /// </summary>
        /// <returns>list of interestedfeature</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllinterestedfeature;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the interestedfeature and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of interestedfeature.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import interestedfeature
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of interestedfeature</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetcategoryListToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Interested Feature$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfinterestedfeatures(ds);
                            //return the view of interestedfeature in edit mode.
                            return View("Createinterestedfeature", data.ToList());
                        }
                        return View("Createinterestedfeature", RetrunListOfinterestedfeatures(null).ToList());
                    }
                }
                return View("Createinterestedfeature", RetrunListOfinterestedfeatures(null).ToList());
            }
            catch (Exception ex)
            {
                return View("Createinterestedfeature", RetrunListOfinterestedfeatures(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of interestedfeature from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of interestedfeature</returns>
        public List<Interestedfeature> RetrunListOfinterestedfeatures(DataSet ds)
        {
            //define parameters.
            var interestedfeatures = new List<Interestedfeature>();
            //Query interestedfeature informations.
            if (ds != null)
            {
                interestedfeatures = (from rows in ds.Tables[0].AsEnumerable()
                                      where rows[0].ToString() != string.Empty 
                                      select new Interestedfeature
                             {
                                 interestedfeatureName = rows[0].ToString(),
                                 description = rows[1].ToString(),
                                 categoryId = rows[2].ToString(),
                             }).ToList();
            }
            //return interestedfeature information.
            return interestedfeatures;
        }

        /// <summary>
        /// Get the list of category.
        /// </summary>
        public void GetcategoryListToFillIntoDropdownList()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            //get the category and fill into the viewbag.
            ViewBag.tablecategory = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new interestedfeature.
        /// </summary>
        /// <returns>view of interestedfeature in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Interestedfeature>();
                DataTable categoryQuickImport = new DataTable();
                ViewBag.tableData = categoryQuickImport;
                //get the list category to fill in dropdownlist. 
                GetcategoryListToFillIntoDropdownList();
                //return the view in create new mode.
                return View("Createinterestedfeature", data.ToList());
            }
            catch (Exception ex)
            {
                return View("Createinterestedfeature", new List<shoppana.Models.Interestedfeature>());
            }
        }

        /// <summary>
        /// Edit a interestedfeature.
        /// </summary>
        /// <param name="iD">id of interestedfeature</param>
        /// <returns>view of interestedfeature in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewinterestedfeatureById;
                string[] paramName = { objectinterestedfeature.interestedfeatureId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the interestedfeature and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //Get data into Dropdownlist;
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
                ViewBag.tablecategory = dataAccess.HttpGet(url2);
                //return the view of interestedfeature in edit mode.
                return View("Editinterestedfeature");
            }
            catch (Exception ex)
            {
                return View("Editinterestedfeature");
            }
        }

        /// <summary>
        /// Delete interestedfeature functions.
        /// </summary>
        /// <param name="iD">id of interestedfeature</param>
        /// <returns>homepage view of interestedfeature</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url = GlobalVariation.httpRoot + GlobalVariation.deleteinterestedfeature;
                string[] paramName = { objectinterestedfeature.interestedfeatureId };
                string[] paramVal = { iD };
                //call the rest to delete interestedfeature.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of interestedfeature.
                return RedirectToAction("Index", "interestedfeature");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "interestedfeature");
            }
        }
    }
}

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class LoginController : Controller
    {
        public ActionResult Index()
        {
            return View();
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class MenuController : Controller
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        public ActionResult Index()
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            var areaDataTable = dataAccess.HttpGet(url);
            SortingPagingInfo info = new SortingPagingInfo();
            info.SortDirection = "asc";
            info.PageSize = 3;
            info.CurrentPageIndex = 0;
            ViewBag.SortingPagingInfo = info;
            if (areaDataTable != null)
            {
                info.PageCount = Convert.ToInt32(Math.Ceiling((double)(areaDataTable.Rows.Count
                    / info.PageSize)));
            }
            else
            {
                info.PageCount = Convert.ToInt32(Math.Ceiling((double)(8
                    / info.PageSize)));
            }
            return View();
        }

    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class MobileLanguageSettingController : BaseController
    {
        private common.dataAccess dataAccess = new common.dataAccess();

        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                LoadData();
                //return the view of province in edit mode.
                return View("Index");
            }
            catch (Exception ex)
            {
                return View("Index");
            }
        }

        private void LoadData()
        {
               string url = GlobalVariation.httpRoot + "/wb-view-all-language";
                var dataTable = dataAccess.HttpGet(url);
                DataTable tableHeader= new DataTable();
                if (dataTable != null)
                {
                    tableHeader.Columns.Add("colsName", typeof(string));
                    tableHeader.Columns.Add("id", typeof(string));
                    DataRow newRow1 = tableHeader.NewRow();
                    newRow1["colsName"] = "Key Word";
                    newRow1["id"] = "- All -";
                    tableHeader.Rows.Add(newRow1);
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        DataRow newRow = tableHeader.NewRow();
                        newRow["colsName"] = dataTable.Rows[i]["name"].ToString();
                        newRow["id"] = dataTable.Rows[i]["id"].ToString();
                        tableHeader.Rows.Add(newRow);
                    }
                }

                ViewBag.language = tableHeader;
                ViewBag.languageCount = tableHeader.Rows.Count;
        }
        /// <summary>
        /// Create area action.
        /// </summary>
        /// <returns>view edit area mode</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                //define parameters.
                var data = new List<shoppana.Models.Language>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.tableData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                //return view of Area in create new mode.
                return View("Create", data.ToList());
            }
            catch (Exception ex)
            {
                return View("Create");
            }
        }

        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of area</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string filename = Request.Files["file"].FileName;
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + filename;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Language$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds, filename);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfAreas(ds,filename);
                            //return the view of province in edit mode.
                            return View("Create", data.ToList());
                        }
                    }
                    return View("Create", RetrunListOfAreas(null, null).ToList());
                }
                return View("Create", RetrunListOfAreas(null, null).ToList());
            }
            catch (Exception ex)
            {
                return View("Create", RetrunListOfAreas(null, null).ToList());
            }
        }

        /// <summary>
        /// Return the list of area from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of area</returns>
        public List<shoppana.Models.Language> RetrunListOfAreas(DataSet ds,string filename)
        {
            try
            {
                //define parameters.
                var areas = new List<Models.Language>();
                //Query areas informations.
                if (ds != null)
                {
                    areas = (from rows in ds.Tables[0].AsEnumerable()
                             where rows[0].ToString() != string.Empty
                             select new Models.Language
                             {
                                 keyword = rows[0].ToString(),
                                 value = rows[1].ToString(),
                                 filename = filename
                             }).ToList();
                }
                //return areas information.
                return areas;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        public ActionResult Delete(string iD)
        {
            if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
            string url = GlobalVariation.httpRoot + "/wb-delete-language";
            string[] paramName = { "id"};
            string[] paramVal = { iD};
            dataAccess.HttpPost(url,paramName,paramVal);
            LoadData();
            return View("Index");
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class MobileSessionSettingController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        /// <summary>
        /// view Level homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
                //get the area and fill into the viewbag.
                DataTable dt = new DataTable();
                dt= dataAccess.HttpGet(url);
                var data = RetrunListOfCountry(dt);
                //return the view of province in edit mode.
                return View("Index", data.ToList());
            }
            catch (Exception ex)
            {
                return View("Index", RetrunListOfCountry(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of Level from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of Level</returns>
        public List<shoppana.Models.Country> RetrunListOfCountry(DataTable dt)
        {
            try
            {
                //define parameters.
                var Countrys = new List<shoppana.Models.Country>();
                //Query Countrys informations.
                if (dt != null)
                {
                    Countrys = (from rows in dt.AsEnumerable()
                                where rows[0].ToString() != string.Empty
                                select new shoppana.Models.Country
                                {
                                    countryId = rows["country_id"].ToString().Trim(),
                                    countryName = rows["country_name"].ToString().Trim(),
                                    timeOut = rows["time_out"].ToString().Trim()
                                }).ToList();
                }
                //return Countrys information.
                return Countrys;
            }
            catch (Exception ex)
            {
                return null;
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class ModelController : BaseController
    {
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();
        private shoppana.Models.Model objectModel = new shoppana.Models.Model();
        /// <summary>
        /// view Model homepage
        /// </summary>
        /// <returns>list of Model</returns>
        public ActionResult Index(int? pageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewJoinModelCategory;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the Model and fill into the viewbag.
                SortingPagingInfo(dataTable, pageSize);
                //
                GetDataToFillIntoDropdownList_Fiter();
                //return homepage of Model.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import Model
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of Model</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Model$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfobjectModel(ds);
                            //return the view of Model in edit mode.
                            return View("CreateModel", data.ToList());
                        }
                        return View("CreateModel", RetrunListOfobjectModel(null).ToList());
                    }
                }
                return View("CreateModel", RetrunListOfobjectModel(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateModel", RetrunListOfobjectModel(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of Model from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of Model</returns>
        public List<shoppana.Models.Model> RetrunListOfobjectModel(DataSet ds)
        {
            //define parameters.
            var objectModel = new List<shoppana.Models.Model>();
            //Query Model informations.
            if (ds != null)
            {
                objectModel = (from rows in ds.Tables[0].AsEnumerable()
                               where rows[0].ToString() != string.Empty 
                         select new Model
                         {
                             modelName = rows[0].ToString(),
                             description = rows[1].ToString(),
                             category1 = rows[2].ToString(),
                             category2 = rows[3].ToString(),
                             countries = rows[4].ToString()
                         }).ToList();
            }
            //return Model information.
            return objectModel;
        }
        
        /// <summary>
        /// Get the list of category.
        /// </summary>
        public void GetDataToFillIntoDropdownList_Fiter()
        {
            //get data into country dropdownlist
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            ViewBag.tableCountry = dataAccess.HttpGet(url);
            //get data into category1 dropdownlist
            url = GlobalVariation.httpRoot + GlobalVariation.getAllCategory1InHierarchy;
            ViewBag.drdCategory1 = dataAccess.HttpGet(url);
            //get data into category2 dropdownlist 
            url = GlobalVariation.httpRoot + GlobalVariation.getAllCategory2InHierarchy;
            ViewBag.drdCategory2 = dataAccess.HttpGet(url);
        }
        /// <summary>
        /// Get the list of category.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.getCategoryLevel1IntoDropdowlist;
            //get the category and fill into the viewbag.
            ViewBag.drdCategory1 = dataAccess.HttpGet(url);
            url =  GlobalVariation.httpRoot + GlobalVariation.getCategoryLevel2IntoDropdowlist;
            ViewBag.drdCategory2 = dataAccess.HttpGet(url);
            url =  GlobalVariation.httpRoot + GlobalVariation.getCategoryLevel3IntoDropdowlist;
            ViewBag.drdCategory3 = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            ViewBag.tableCountry = dataAccess.HttpGet(url);
        }
        
        /// <summary>
        /// Action of create new Model.
        /// </summary>
        /// <returns>view of Model in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Model>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.viewData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateModel", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateModel", new List<shoppana.Models.Model>());
            }
        }

        /// <summary>
        /// Edit a Model.
        /// </summary>
        /// <param name="iD">id of Model</param>
        /// <returns>view of Model in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewModelById;
                string[] paramName = { objectModel.modelId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Model and fill into the viewbag.
                ViewBag.viewData = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                GetDataToFillIntoDropdownList();
                GetDataToFillIntoDropdownList_Edit(iD);
                //return the view of Model in edit mode.
                return View("EditModel");
            }
            catch (Exception ex)
            {
                return View("EditModel");
            }
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList_Edit(string iD)
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            DataTable dtAllCountry = dataAccess.HttpGet(url);
            //
            url = GlobalVariation.httpRoot + GlobalVariation.getCounryByModel;
            string[] paramName = { objectModel.modelId};
            string[] paramVal = { iD };

            DataTable dtCountryByModel = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            DataTable tableEdit = new DataTable();
            tableEdit.Columns.Add("edited", typeof(string));
            tableEdit.Columns.Add("country_id", typeof(string));
            tableEdit.Columns.Add("country_name", typeof(string));
            if (dtAllCountry != null)
            {
                foreach (DataRow rows in dtAllCountry.Rows)
                {
                    if (dtCountryByModel != null)
                    {
                        var bln = false;
                        foreach (DataRow rows2 in dtCountryByModel.Rows)
                        {
                            if (rows[0].ToString() == rows2[1].ToString())
                            {
                                tableEdit.Rows.Add("1", rows[0], rows[1]);
                                bln = true;
                            }
                        }

                        if (!bln)
                        {
                            tableEdit.Rows.Add("0", rows[0], rows[1]);
                        }
                    }
                    else
                    {
                        tableEdit.Rows.Add("0", rows[0], rows[1]);
                    }
                }
            }
            //get the area and fill into the viewbag.
            ViewBag.tableCountryEdit = tableEdit;
        }

        /// <summary>
        /// Delete Model functions.
        /// </summary>
        /// <param name="iD">id of Model</param>
        /// <returns>homepage view of Model</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url = GlobalVariation.httpRoot + GlobalVariation.deleteModel;
                string[] paramName = { objectModel.modelId};
                string[] paramVal = { iD.Split('/')[0]};
                //call the rest to delete Model.
                dataAccess.HttpPost(url, paramName, paramVal);
                //call the rest to delete CategoryHierarchy.
                string[] paramName2 = { objectModel.categoryHierarchy };
                string[] paramVal2 = {iD.Split('/')[1] };
                url = GlobalVariation.httpRoot + GlobalVariation.deleteHierarchy;
                dataAccess.HttpPost(url, paramName2, paramVal2);
                //return the homepage view of Model.
                return RedirectToAction("Index", "Model");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Model");
            }
        }

        public ActionResult viewCountries(string id)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getCoutryNameByModel;
                string[] paramName = { objectModel.modelId };
                string[] paramVal = { id };
                DataTable dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get the Category and fill into the viewbag.
                if (dataTable != null)
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = dataTable.Rows.Count;
                }
                else
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = 0;
                }
                //return homepage of Category.
                return View("ViewCountries");
            }
            catch (Exception ex)
            {
                return View("ViewCountries", new List<Country>());
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class PermissionController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Permission objectPermission = new Models.Permission();

        /// <summary>
        /// Delete Permission function.
        /// </summary>
        /// <param name="iD">id of Permission</param>
        /// <returns>view Permission homepage</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deletePermission;
                string[] paramName = { objectPermission.permissionId };
                string[] paramVal = { iD };
                //call the rest to delete Permission.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Permission.
                return RedirectToAction("Index", "Permission");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Permission");
            }
        }

        /// <summary>
        /// view Permission homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllPermission;
                var PermissionDataTable = dataAccess.HttpGet(url);
                //get the Permission and fill into the viewbag.
                if (PermissionDataTable != null)
                {
                    ViewBag.dataView = PermissionDataTable;
                    ViewBag.NumCount = PermissionDataTable.Rows.Count;
                }
                //return homepage of Permission.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create Permission action.
        /// </summary>
        /// <returns>view edit Permission mode</returns>
        public ActionResult CreatePermission()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                DataSet ds = new DataSet();
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllFunctions;
                DataTable PermissionDataTable = dataAccess.HttpGet(url);
                if (PermissionDataTable != null)
                {
                    ViewBag.dataView = PermissionDataTable;
                    ViewBag.NumCount = PermissionDataTable.Rows.Count;
                }
                //return view of Permission in create new mode.
                return View("CreatePermission");
            }
            catch (Exception ex)
            {
                return View("CreatePermission", new List<Permission>());
            }

        }

        /// <summary>
        /// Return the list of Permission from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of Permission</returns>
        public List<shoppana.Models.Permission> RetrunListOfPermissions(DataTable dt)
        {
            try
            {
                //define parameters.
                var Permissions = new List<Permission>();
                //Query Permissions informations.
                    Permissions = (from rows in dt.AsEnumerable()
                                   where rows[1].ToString() != string.Empty
                                   select new Permission
                                   {
                                       permissionName = rows[1].ToString(),
                                       permissionId = rows[0].ToString()
                                   }).ToList();
                //return Permissions information.
                return Permissions;
            }
            catch (Exception ex)
            {
                return null;
            }
        }
        /// <summary>
        /// edit Permission action
        /// </summary>
        /// <param name="iD">id of Permission</param>
        /// <returns>view Permission mode</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewPermissionById;
                string[] paramName = { objectPermission.permissionId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Permission and fill into the viewbag.
                ViewBag.dataView = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get all functions.
                url = GlobalVariation.httpRoot + GlobalVariation.viewAllFunctions;
                DataTable tableFunctionsList = dataAccess.HttpGet(url);
                url = GlobalVariation.httpRoot + GlobalVariation.getFunctionsFollowPermission;
                DataTable tableFunctionPermission = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                DataTable tableEdit = new DataTable();
                tableEdit.Columns.Add("function_id", typeof(string));
                tableEdit.Columns.Add("function_name", typeof(string));
                tableEdit.Columns.Add("function_level", typeof(string));
                tableEdit.Columns.Add("order_by", typeof(string));
                tableEdit.Columns.Add("edited", typeof(string));
                if ((tableFunctionPermission != null) && (tableFunctionsList!=null))
                {
                    Boolean blnChecked = false;
                    foreach (DataRow rows in tableFunctionsList.Rows)
                    {
                        foreach (DataRow rows2 in tableFunctionPermission.Rows)
                        { 
                            if(rows[0].ToString().ToLower().Equals(rows2[0].ToString().ToLower()))
                            {
                                blnChecked = true;
                                tableEdit.Rows.Add(rows[0].ToString(), rows[1].ToString(), rows[2].ToString(), rows[3].ToString(), "1");
                                break;
                            }
                        }
                        if (!blnChecked)
                        {
                            tableEdit.Rows.Add(rows[0].ToString(), rows[1].ToString(), rows[2].ToString(), rows[3].ToString(), "0");
                        }
                        blnChecked = false;
                    }
                }
                else
                {
                    if (tableFunctionsList != null)
                    {
                        foreach (DataRow rows in tableFunctionsList.Rows)
                        {
                            tableEdit.Rows.Add(rows[0].ToString(), rows[1].ToString(), rows[2].ToString(), rows[3].ToString(), "0");
                        }
                    }
                }
                ViewBag.DataFunctionList = tableEdit;
                ViewBag.Rowcount = tableFunctionsList.Rows.Count;
                //return the view of Permission in edit mode.
                return View("EditPermission");
            }
            catch (Exception ex)
            {
                return View("EditPermission");
            }
        }

    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class ProvinceController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Province objectProvince = new Models.Province();
        
        /// <summary>
        /// view province homepage
        /// </summary>
        /// <returns>list of province</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewAllProvince;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the province and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //get data into dropdownlist
                GetDataToFillIntoDropdownList();
                //return homepage of province.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import province
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of province</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            //string query = string.Format(GlobalVariation.queryStringExcel, excelSheets[0]);
                            string query = string.Format(GlobalVariation.queryStringExcel, "Province$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfProvinces(ds);
                            //return the view of province in edit mode.
                            return View("CreateProvince", data.ToList());
                        }
                        return View("CreateProvince", RetrunListOfProvinces(null).ToList());
                    }
                }
                return View("CreateProvince", RetrunListOfProvinces(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateProvince", RetrunListOfProvinces(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of province from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of province</returns>
        public List<Province> RetrunListOfProvinces(DataSet ds)
        {
            //define parameters.
            var provinces = new List<Province>();
            //Query province informations.
            if (ds != null)
            {
                provinces = (from rows in ds.Tables[0].AsEnumerable()
                             where rows[0].ToString() != string.Empty 
                             select new Province
                             {
                                 provinceName = rows[0].ToString(),
                                 description = rows[1].ToString(),
                                 areaId = rows[2].ToString(),
                             }).ToList();
            }
            //return province information.
            return provinces;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllArea;
            //get the area and fill into the viewbag.
            ViewBag.tableArea = dataAccess.HttpGet(url);
            //define parameters.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.tableCountry= dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new province.
        /// </summary>
        /// <returns>view of province in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Province>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.tableData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateProvince", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateProvince",new List<shoppana.Models.Province>());
            }
        }

        /// <summary>
        /// Edit a province.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>view of province in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try{
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.viewProvinceById;
            string[] paramName = { objectProvince.provinceId };
            string[] paramVal = { iD };
            var dataAccess = new shoppana.common.dataAccess();
            //get the province and fill into the viewbag.
            ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            //Get data into Dropdownlist;
            string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllArea;
            ViewBag.tableArea = dataAccess.HttpGet(url2);
            //return the view of province in edit mode.
            return View("EditProvince");
            }
            catch (Exception ex)
            {
                return View("EditProvince");
            }
        }

        /// <summary>
        /// Delete province functions.
        /// </summary>
        /// <param name="iD">id of province</param>
        /// <returns>homepage view of province</returns>
        public ActionResult Delete(string iD)
        {
            try{
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //define parameters.
            var dataAccess = new shoppana.common.dataAccess();
            string url =  GlobalVariation.httpRoot + GlobalVariation.deleteProvince;
            string[] paramName = { objectProvince.provinceId };
            string[] paramVal = { iD };
            //call the rest to delete province.
            dataAccess.HttpPost(url, paramName, paramVal);
            //return the homepage view of province.
            return RedirectToAction("Index", "Province");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Province");
            }
        }
    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class PurchaseReasonController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.PurchaseReason objectpurchaseReason = new Models.PurchaseReason();

        /// <summary>
        /// Delete Level function.
        /// </summary>
        /// <param name="iD">id of Level</param>
        /// <returns>view Level homepage</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url = GlobalVariation.httpRoot + GlobalVariation.deletePurchaseReason;
                string[] paramName = { objectpurchaseReason.purchaseReasonId};
                string[] paramVal = { iD };
                //call the rest to delete Level.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of purchaseReason.
                return RedirectToAction("Index", "PurchaseReason");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "PurchaseReason");
            }
        }

        /// <summary>
        /// view Level homepage.
        /// </summary>
        /// <returns></returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllPurchaseReason;
                var dataTable = dataAccess.HttpGet(url);
                //get the purchaseReason and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of purchaseReason.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Create Level action.
        /// </summary>
        /// <returns>view edit Level mode</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var data = new List<shoppana.Models.PurchaseReason>();
                //return view of purchaseReason in create new mode.
                return View("CreatepurchaseReason", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreatepurchaseReason");
            }

        }

        /// <summary>
        /// Advance import Category
        /// </summary>
        /// <param name="file">excell file name</param>
        /// <returns>view edit multile record of Level</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty);
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            //string query = string.Format(GlobalVariation.queryStringExcel, excelSheets[0]);
                            string query = string.Format(GlobalVariation.queryStringExcel, "Purchase Reason$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfLevels(ds);
                            //return the view of Category in edit mode.
                            return View("CreatepurchaseReason", data.ToList());
                        }
                        return View("CreatepurchaseReason", RetrunListOfLevels(null).ToList());
                    }
                }
                return View("CreatepurchaseReason", RetrunListOfLevels(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreatepurchaseReason", RetrunListOfLevels(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of Level from dataset
        /// </summary>
        /// <param name="ds">data set name</param>
        /// <returns>list of Level</returns>
        public List<shoppana.Models.PurchaseReason> RetrunListOfLevels(DataSet ds)
        {
            try
            {
                //define parameters.
                var purchaseReasons = new List<PurchaseReason>();
                //Query purchaseReasons informations.
                if (ds != null)
                {
                    purchaseReasons = (from rows in ds.Tables[0].AsEnumerable()
                                       where rows[0].ToString() != string.Empty 
                                select new PurchaseReason
                                {
                                    purchaseReasonName = rows[0].ToString(),
                                    description = rows[1].ToString()
                                }).ToList();
                }
                //return purchaseReasons information.
                return purchaseReasons;
            }
            catch (Exception ex)
            {
                return null;
            }
        }

        /// <summary>
        /// edit Level action
        /// </summary>
        /// <param name="iD">id of Level</param>
        /// <returns>view Level mode</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewPurchaseReasonById;
                string[] paramName = { objectpurchaseReason.purchaseReasonId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Level and fill into the viewbag.
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of Level in edit mode.
                return View("EditpurchaseReason");
            }
            catch (Exception ex)
            {
                return View("EditpurchaseReason");
            }
        }


    }
}

using OfficeOpenXml;
using OfficeOpenXml.Drawing.Chart;
using OfficeOpenXml.Style;
using shoppana.common;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using System.Linq;
using System.Web;
using System.Web.Mvc;
using System.Web.Script.Services;
using System.Web.Services;
using System.Web.UI.WebControls;

namespace shoppana.Controllers
{
    public class ReportController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Utilities objUtility = new Utilities();
        public ActionResult Index2(string sortOrder)
        {
            string order = sortOrder;
            return View();
        }
        public ActionResult Index()
        {
            if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
            //Get data for header
            GetDataIntoDropDownlist();
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewDrawReport;
            DataTable viewDataTable = dataAccess.HttpGet(url);
            //string url = GlobalVariation.httpRoot + GlobalVariation.getReportBySearch;
            //string[] paramName = { "city_id" };
            //string[] paramVal = { "bc4dd6df-a77f-4ef5-a99a-acf0010d71ab" };
            //call the rest to delete Level.
            //DataTable viewDataTable=dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            //get the province and fill into the viewbag.
            if (viewDataTable != null)
            {
                ViewBag.dataView = viewDataTable;
                ViewBag.NumCount = viewDataTable.Rows.Count;
            }
            //return homepage of province.
            return View();
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataIntoDropDownlist()
        {
            //define parameters.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.drdCountry = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllTransactionType;
            ViewBag.drdTransactionType = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllChannel;
            ViewBag.drdChannel = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllModel;
            ViewBag.drdModel = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllBrand;
            ViewBag.drdBrand = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllUser;
            ViewBag.drdPromoter = dataAccess.HttpGet(url);
            //get data into category1 dropdownlist
            url = GlobalVariation.httpRoot + GlobalVariation.getAllCategory1InHierarchy;
            ViewBag.drdCategory1 = dataAccess.HttpGet(url);
            //get data into category2 dropdownlist 
            url = GlobalVariation.httpRoot + GlobalVariation.getAllCategory2InHierarchy;
            ViewBag.drdCategory2 = dataAccess.HttpGet(url);
        }

        public ActionResult Search()
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.getReportBySearch;
            string[] paramName = { "city_id" };
            string[] paramVal = { "bc4dd6df-a77f-4ef5-a99a-acf0010d71ab" };
             DataTable viewDataTable=dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            //get the province and fill into the viewbag.
             if (viewDataTable != null)
             {
                 ViewBag.dataView = viewDataTable;
                 ViewBag.NumCount = viewDataTable.Rows.Count;
             }
            return View();
        }

        public ActionResult ExportExcel(string filter)
        {
            string url = GlobalVariation.httpRoot + "/wb_getAllCategoryWithModel";
            DataTable tableAllCategoryWithModleId = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.viewDrawReport;
            var tableModelWithQty = dataAccess.HttpGet(url);
            if (tableModelWithQty == null) return null;
            tableModelWithQty = getModelWithQty(tableModelWithQty);

            DataTable dtResult = new DataTable();
            dtResult.Columns.Add("category_name", typeof(string));
            dtResult.Columns.Add("week1", typeof(string));
            dtResult.Columns.Add("week2", typeof(string));
            dtResult.Columns.Add("week3", typeof(string));
            dtResult.Columns.Add("week4", typeof(string));
            dtResult.Columns.Add("week5", typeof(string));
            dtResult.Columns.Add("week6", typeof(string));
            dtResult.Columns.Add("week7", typeof(string));
            dtResult.Columns.Add("week8", typeof(string));
            dtResult.Columns.Add("colType", typeof(string));
            
            int weeksNumber = objUtility.getWeeksOfYear();
            foreach (DataRow row in tableAllCategoryWithModleId.Rows)
            {

                DataRow categoryRow;
                categoryRow = dtResult.NewRow();
                categoryRow["category_name"] = row["category_name"];
                categoryRow["week1"] = "";
                categoryRow["week2"] = "";
                categoryRow["week3"] = "";
                categoryRow["week4"] = "";
                categoryRow["week5"] = "";
                categoryRow["week6"] = "";
                categoryRow["week7"] = "";
                categoryRow["week8"] = "";
                categoryRow["colType"] = "c";
                dtResult.Rows.Add(categoryRow);
                
                DataRow sellOutRow;
                sellOutRow = dtResult.NewRow();
                sellOutRow["category_name"] = "Sell Out";
                sellOutRow["week1"] = "W" + (weeksNumber - 7).ToString();
                sellOutRow["week2"] = "W" + (weeksNumber - 6).ToString();
                sellOutRow["week3"] = "W" + (weeksNumber - 5).ToString();
                sellOutRow["week4"] = "W" + (weeksNumber - 4).ToString();
                sellOutRow["week5"] = "W" + (weeksNumber - 3).ToString();
                sellOutRow["week6"] = "W" + (weeksNumber - 2).ToString();
                sellOutRow["week7"] = "W" + (weeksNumber - 1).ToString();
                sellOutRow["week8"] = "W" + weeksNumber.ToString();
                categoryRow["colType"] = "s";
                dtResult.Rows.Add(sellOutRow);
                int days = objUtility.getDays();

                foreach (DataRow row2 in tableModelWithQty.Rows)
                {
                    if (row["category_id"].ToString().Equals(row2["category_id"].ToString()))
                    {
                        DataRow modelRow;
                        modelRow = dtResult.NewRow();
                        modelRow["category_name"] = row2["model_name"];
                        modelRow["week8"] = getQtyByWeek(row2["model_name"].ToString(), days, 0, tableModelWithQty);
                        modelRow["week7"] = getQtyByWeek(row2["model_name"].ToString(), days + 7, 7 - days, tableModelWithQty);
                        modelRow["week6"] = getQtyByWeek(row2["model_name"].ToString(), days + 14, 14 - days, tableModelWithQty);
                        modelRow["week5"] = getQtyByWeek(row2["model_name"].ToString(), days + 21, 21 - days, tableModelWithQty);
                        modelRow["week4"] = getQtyByWeek(row2["model_name"].ToString(), days + 28, 28 - days, tableModelWithQty);
                        modelRow["week3"] = getQtyByWeek(row2["model_name"].ToString(), days + 35, 35 - days, tableModelWithQty);
                        modelRow["week2"] = getQtyByWeek(row2["model_name"].ToString(), days + 42, 42 - days, tableModelWithQty);
                        modelRow["week1"] = getQtyByWeek(row2["model_name"].ToString(), days + 49, 49 - days, tableModelWithQty);
                        categoryRow["colType"] = "m";
                        dtResult.Rows.Add(modelRow);
                    }
                }
                //DataView view = new DataView(dtResult);
                //dtResult = view.ToTable(true, "category_name", "week1", "week2", "week3", "week4", "week5", "week6", "week7", "week8");

                DataRow blankRow;
                blankRow = dtResult.NewRow();
                blankRow["category_name"] = "";
                blankRow["week1"] = "";
                blankRow["week2"] = "";
                blankRow["week3"] = "";
                blankRow["week4"] = "";
                blankRow["week5"] = "";
                blankRow["week6"] = "";
                blankRow["week7"] = "";
                blankRow["week8"] = "";
                categoryRow["colType"] = "b";
                dtResult.Rows.Add(blankRow);
            }
            DataView view = new DataView(dtResult);
            //DataTable distsinctResult = view.ToTable(true, "category_name", "week1", "week2", "week3", "week4", "week5", "week6", "week7", "week8");

            DataTable distsinctTmp = view.ToTable(true, "category_name");
            DataTable distinct = new DataTable();
            distinct.Columns.Add("category_name", typeof(string));
            distinct.Columns.Add("week1", typeof(string));
            distinct.Columns.Add("week2", typeof(string));
            distinct.Columns.Add("week3", typeof(string));
            distinct.Columns.Add("week4", typeof(string));
            distinct.Columns.Add("week5", typeof(string));
            distinct.Columns.Add("week6", typeof(string));
            distinct.Columns.Add("week7", typeof(string));
            distinct.Columns.Add("week8", typeof(string));
            distinct.Columns.Add("colType", typeof(string));
            foreach (DataRow row in distsinctTmp.Rows)
            {
                if (row["category_name"].ToString() != "Sell Out" && !string.IsNullOrEmpty(row["category_name"].ToString()))
                {
                    int week1 = 0;
                    int week2 = 0;
                    int week3 = 0;
                    int week4 = 0;
                    int week5 = 0;
                    int week6 = 0;
                    int week7 = 0;
                    int week8 = 0;
                    string typeName = string.Empty;
                    foreach (DataRow row2 in dtResult.Rows)
                    {
                        if (row["category_name"].Equals(row2["category_name"]))
                        {
                            week1 = string.IsNullOrEmpty(row2["week1"].ToString()) ? 0 : Convert.ToInt32(row2["week1"].ToString());
                            week2 = string.IsNullOrEmpty(row2["week2"].ToString()) ? 0 : Convert.ToInt32(row2["week2"].ToString());
                            week3 = string.IsNullOrEmpty(row2["week3"].ToString()) ? 0 : Convert.ToInt32(row2["week3"].ToString());
                            week4 = string.IsNullOrEmpty(row2["week4"].ToString()) ? 0 : Convert.ToInt32(row2["week4"].ToString());
                            week5 = string.IsNullOrEmpty(row2["week5"].ToString()) ? 0 : Convert.ToInt32(row2["week5"].ToString());
                            week6 = string.IsNullOrEmpty(row2["week6"].ToString()) ? 0 : Convert.ToInt32(row2["week6"].ToString());
                            week7 = string.IsNullOrEmpty(row2["week7"].ToString()) ? 0 : Convert.ToInt32(row2["week7"].ToString());
                            week8 = string.IsNullOrEmpty(row2["week8"].ToString()) ? 0 : Convert.ToInt32(row2["week8"].ToString());
                            typeName = row2["colType"].ToString();
                        }
                    }
                    DataRow rowAdd;
                    rowAdd = distinct.NewRow();
                    rowAdd["category_name"] = row["category_name"];
                    rowAdd["week1"] = week1;
                    rowAdd["week2"] = week2;
                    rowAdd["week3"] = week3;
                    rowAdd["week4"] = week4;
                    rowAdd["week5"] = week5;
                    rowAdd["week6"] = week6;
                    rowAdd["week7"] = week7;
                    rowAdd["week8"] = week8;
                    rowAdd["colType"] = typeName;
                    distinct.Rows.Add(rowAdd);
                }
            }
            // Define table with Sell Out and Blank Row.

            DataTable dtReport = new DataTable();
            dtReport.Columns.Add("category_name", typeof(string));
            dtReport.Columns.Add("week1", typeof(string));
            dtReport.Columns.Add("week2", typeof(string));
            dtReport.Columns.Add("week3", typeof(string));
            dtReport.Columns.Add("week4", typeof(string));
            dtReport.Columns.Add("week5", typeof(string));
            dtReport.Columns.Add("week6", typeof(string));
            dtReport.Columns.Add("week7", typeof(string));
            dtReport.Columns.Add("week8", typeof(string));
            dtReport.Columns.Add("colType", typeof(string));
            for (int r = 0; r < distinct.Rows.Count ; r++)
            {
                DataRow Row;
                Row = dtReport.NewRow();
                Row["category_name"] = distinct.Rows[r]["category_name"];
                Row["week1"] = distinct.Rows[r]["week1"];
                Row["week2"] = distinct.Rows[r]["week2"];
                Row["week3"] = distinct.Rows[r]["week3"];
                Row["week4"] = distinct.Rows[r]["week4"];
                Row["week5"] = distinct.Rows[r]["week5"];
                Row["week6"] = distinct.Rows[r]["week6"];
                Row["week7"] = distinct.Rows[r]["week7"];
                Row["week8"] = distinct.Rows[r]["week8"];
                Row["colType"] = string.IsNullOrEmpty(distinct.Rows[r]["colType"].ToString()) ? "m" : distinct.Rows[r]["colType"]; 
                dtReport.Rows.Add(Row);
                //
                if(distinct.Rows[r]["colType"].ToString().Equals("b"))
                {
                    DataRow sellOutRow;
                    sellOutRow = dtReport.NewRow();
                    sellOutRow["category_name"] = "Sell Out";
                    sellOutRow["week1"] = "W" + (weeksNumber - 7).ToString();
                    sellOutRow["week2"] = "W" + (weeksNumber - 6).ToString();
                    sellOutRow["week3"] = "W" + (weeksNumber - 5).ToString();
                    sellOutRow["week4"] = "W" + (weeksNumber - 4).ToString();
                    sellOutRow["week5"] = "W" + (weeksNumber - 3).ToString();
                    sellOutRow["week6"] = "W" + (weeksNumber - 2).ToString();
                    sellOutRow["week7"] = "W" + (weeksNumber - 1).ToString();
                    sellOutRow["week8"] = "W" + weeksNumber.ToString();
                    sellOutRow["colType"] = "s";
                    dtReport.Rows.Add(sellOutRow);
                }
            }

            DataTable dtReport2 = new DataTable();
            dtReport2.Columns.Add("category_name", typeof(string));
            dtReport2.Columns.Add("week1", typeof(string));
            dtReport2.Columns.Add("week2", typeof(string));
            dtReport2.Columns.Add("week3", typeof(string));
            dtReport2.Columns.Add("week4", typeof(string));
            dtReport2.Columns.Add("week5", typeof(string));
            dtReport2.Columns.Add("week6", typeof(string));
            dtReport2.Columns.Add("week7", typeof(string));
            dtReport2.Columns.Add("week8", typeof(string));
            dtReport2.Columns.Add("colType", typeof(string));
            for (int r = 0; r < dtReport.Rows.Count; r++)
            {
                DataRow Row;
                Row = dtReport2.NewRow();
                Row["category_name"] = dtReport.Rows[r]["category_name"];
                Row["week1"] = dtReport.Rows[r]["week1"];
                Row["week2"] = dtReport.Rows[r]["week2"];
                Row["week3"] = dtReport.Rows[r]["week3"];
                Row["week4"] = dtReport.Rows[r]["week4"];
                Row["week5"] = dtReport.Rows[r]["week5"];
                Row["week6"] = dtReport.Rows[r]["week6"];
                Row["week7"] = dtReport.Rows[r]["week7"];
                Row["week8"] = dtReport.Rows[r]["week8"];
                Row["colType"] = string.IsNullOrEmpty(dtReport.Rows[r]["colType"].ToString()) ? "m" : dtReport.Rows[r]["colType"];
                dtReport2.Rows.Add(Row);

                if (r > 0 && r < dtReport.Rows.Count - 1)// Loai bo 2 can tren duoi table.
                {
                    if (dtReport.Rows[r]["colType"].ToString().Equals("m") && dtReport.Rows[r + 1]["colType"].ToString().Equals("b")) 
                    {
                        DataRow blankRow;
                        blankRow = dtReport2.NewRow();
                        blankRow["category_name"] = string.Empty;
                        blankRow["week1"] = string.Empty;
                        blankRow["week2"] = string.Empty;
                        blankRow["week3"] = string.Empty;
                        blankRow["week4"] = string.Empty;
                        blankRow["week5"] = string.Empty;
                        blankRow["week6"] = string.Empty;
                        blankRow["week7"] = string.Empty;
                        blankRow["week8"] = string.Empty;
                        blankRow["colType"] = string.Empty;
                        dtReport2.Rows.Add(blankRow);
                    }

                    if (dtReport.Rows[r]["colType"].ToString().Equals("s") && dtReport.Rows[r + 1]["colType"].ToString().Equals("b"))
                    {
                        DataRow blankRow;
                        blankRow = dtReport2.NewRow();
                        blankRow["category_name"] = string.Empty;
                        blankRow["week1"] = string.Empty;
                        blankRow["week2"] = string.Empty;
                        blankRow["week3"] = string.Empty;
                        blankRow["week4"] = string.Empty;
                        blankRow["week5"] = string.Empty;
                        blankRow["week6"] = string.Empty;
                        blankRow["week7"] = string.Empty;
                        blankRow["week8"] = string.Empty;
                        blankRow["colType"] = string.Empty;
                        dtReport2.Rows.Add(blankRow);
                    }
                }
            }
            // End Define table with Sell Out and Blank Row.
            // Define table with Display Quatity,Routation Ratio
            DataTable dtDisplay = new DataTable();
            dtDisplay.Columns.Add("category_name", typeof(string));
            dtDisplay.Columns.Add("week1", typeof(string));
            dtDisplay.Columns.Add("week2", typeof(string));
            dtDisplay.Columns.Add("week3", typeof(string));
            dtDisplay.Columns.Add("week4", typeof(string));
            dtDisplay.Columns.Add("week5", typeof(string));
            dtDisplay.Columns.Add("week6", typeof(string));
            dtDisplay.Columns.Add("week7", typeof(string));
            dtDisplay.Columns.Add("week8", typeof(string));
            dtDisplay.Columns.Add("colType", typeof(string));
            bool isJumStart = false;
            int startRow = 0;
            int endRow = 0;
            
            for (int r = 0; r < dtReport2.Rows.Count; r++)
            {
                DataRow Row;
                Row = dtDisplay.NewRow();
                Row["category_name"] = dtReport2.Rows[r]["category_name"];
                Row["week1"] = dtReport2.Rows[r]["week1"];
                Row["week2"] = dtReport2.Rows[r]["week2"];
                Row["week3"] = dtReport2.Rows[r]["week3"];
                Row["week4"] = dtReport2.Rows[r]["week4"];
                Row["week5"] = dtReport2.Rows[r]["week5"];
                Row["week6"] = dtReport2.Rows[r]["week6"];
                Row["week7"] = dtReport2.Rows[r]["week7"];
                Row["week8"] = dtReport2.Rows[r]["week8"];
                Row["colType"] = dtReport2.Rows[r]["colType"];
                dtDisplay.Rows.Add(Row);
               
                if (dtReport2.Rows[r]["colType"].ToString().Equals("m") && !isJumStart)
                {
                    startRow = r;
                    isJumStart = true;
                }
                if (dtReport2.Rows[r]["colType"].ToString().Equals("m") && string.IsNullOrEmpty(dtReport2.Rows[r+1]["colType"].ToString()))
                {
                    endRow = r+1;
                    for (int q = startRow; q < endRow; q++)
                    {
                        //Add Blank row
                        DataRow blankRow;
                        blankRow = dtDisplay.NewRow();
                        blankRow["category_name"] = string.Empty;
                        blankRow["week1"] = string.Empty;
                        blankRow["week2"] = string.Empty;
                        blankRow["week3"] = string.Empty;
                        blankRow["week4"] = string.Empty;
                        blankRow["week5"] = string.Empty;
                        blankRow["week6"] = string.Empty;
                        blankRow["week7"] = string.Empty;
                        blankRow["week8"] = string.Empty;
                        blankRow["colType"] = "";
                        dtDisplay.Rows.Add(blankRow);
                        //Add Model Row
                        DataRow displayRow;
                        displayRow = dtDisplay.NewRow();
                        displayRow["category_name"] = dtReport2.Rows[q]["category_name"];
                        displayRow["week1"] = "W" + (weeksNumber - 7).ToString();
                        displayRow["week2"] = "W" + (weeksNumber - 6).ToString();
                        displayRow["week3"] = "W" + (weeksNumber - 5).ToString();
                        displayRow["week4"] = "W" + (weeksNumber - 4).ToString();
                        displayRow["week5"] = "W" + (weeksNumber - 3).ToString();
                        displayRow["week6"] = "W" + (weeksNumber - 2).ToString();
                        displayRow["week7"] = "W" + (weeksNumber - 1).ToString();
                        displayRow["week8"] = "W" + weeksNumber.ToString();
                        displayRow["colType"] = "m1";
                        dtDisplay.Rows.Add(displayRow);
                        //Add Display Quality Row
                        displayRow = dtDisplay.NewRow();
                        displayRow["category_name"] = "Display Quatity";
                        displayRow["week1"] = 1;
                        displayRow["week2"] = 1;
                        displayRow["week3"] =1;
                        displayRow["week4"] =1;
                        displayRow["week5"] =1;
                        displayRow["week6"] =1;
                        displayRow["week7"] = 1;
                        displayRow["week8"] = 1;
                        displayRow["colType"] = "ratio";
                        dtDisplay.Rows.Add(displayRow);
                        //Add Routation Ratio Row
                        displayRow = dtDisplay.NewRow();
                        displayRow["category_name"] = "Routation Ratio";
                        displayRow["week1"] = dtReport2.Rows[q]["week1"];
                        displayRow["week2"] = dtReport2.Rows[q]["week2"];
                        displayRow["week3"] = dtReport2.Rows[q]["week3"];
                        displayRow["week4"] = dtReport2.Rows[q]["week4"];
                        displayRow["week5"] = dtReport2.Rows[q]["week5"];
                        displayRow["week6"] = dtReport2.Rows[q]["week6"];
                        displayRow["week7"] = dtReport2.Rows[q]["week7"];
                        displayRow["week8"] = dtReport2.Rows[q]["week8"];
                        displayRow["colType"] = "ratio";
                        dtDisplay.Rows.Add(displayRow);
                    }
                    isJumStart = false;
                }

            }
            // End of define table with Display Quatity,Routation Ratio
            // Add Model Range Into ArrayList
            ArrayList arrModel = new ArrayList();
            bool bln = false;
            for (int i = 2; i < dtDisplay.Rows.Count-1; i++)
            {
                if (dtDisplay.Rows[i]["colType"].ToString().Equals("m") && !bln)
                {
                    arrModel.Add(dtDisplay.Rows[i-2]["category_name"].ToString());
                    arrModel.Add(i+6);
                    bln = true;
                }
                if (dtDisplay.Rows[i]["colType"].ToString().Equals("m") && string.IsNullOrEmpty(dtDisplay.Rows[i+1]["colType"].ToString()))
                {
                    arrModel.Add(i+7);
                    bln = false;
                }
            }
            // End of Add Model Range Into ArrayList
            byte[] pck = null;
            string Heading = "PSV Weekly Promoter sell-out by key model";
            string[] param = { "province_id", "country_id", "area_id" };
            pck = ExportExcel(dtDisplay, arrModel, Heading, param);
            string fileSave = "salesReport.xlsx";
            Export_Report(fileSave, pck);
            return View();
        }

        public static byte[] ExportExcel(DataTable dt,ArrayList arrModel, string Heading = "", params string[] IgnoredColumns)
        {
            Utilities objUtility = new Utilities();
            int weeksNumber = objUtility.getWeeksOfYear();
            string week1 = "W" + (weeksNumber - 7).ToString();
            string week2 = "W" + (weeksNumber - 6).ToString();
            string week3 = "W" + (weeksNumber - 5).ToString();
            string week4 = "W" + (weeksNumber - 4).ToString();
            string week5 = "W" + (weeksNumber - 3).ToString();
            string week6 = "W" + (weeksNumber - 2).ToString();
            string week7 = "W" + (weeksNumber - 1).ToString();
            string week8 = "W" + weeksNumber.ToString(); 

            byte[] result = null;
            using (ExcelPackage pck = new ExcelPackage())
            {

                ExcelWorksheet ws = pck.Workbook.Worksheets.Add("Sell out of selected models");
                int StartFromRow = String.IsNullOrEmpty(Heading) ? 1 : 4;
                //
                // add the content into the Excel file
                //ws.Cells["A" + StartFromRow].LoadFromDataTable(dt, false);
                for (int k = 5; k < dt.Rows.Count + 5; k++)
                {
                    ws.Cells[k, 1].Value = dt.Rows[k - 5]["category_name"];
                    ws.Cells[k, 2].Value = dt.Rows[k-5]["week1"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week1"].ToString()) ? dt.Rows[k-5]["week1"] : Convert.ToInt32(dt.Rows[k-5]["week1"].ToString());
                    ws.Cells[k, 3].Value = dt.Rows[k-5]["week2"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week2"].ToString()) ? dt.Rows[k-5]["week2"] : Convert.ToInt32(dt.Rows[k-5]["week2"].ToString());
                    ws.Cells[k, 4].Value = dt.Rows[k-5]["week3"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week3"].ToString()) ? dt.Rows[k-5]["week3"] : Convert.ToInt32(dt.Rows[k-5]["week3"].ToString());
                    ws.Cells[k, 5].Value = dt.Rows[k-5]["week4"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week4"].ToString()) ? dt.Rows[k-5]["week4"] : Convert.ToInt32(dt.Rows[k-5]["week4"].ToString());
                    ws.Cells[k, 6].Value = dt.Rows[k-5]["week5"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week5"].ToString()) ? dt.Rows[k-5]["week5"] : Convert.ToInt32(dt.Rows[k-5]["week5"].ToString());
                    ws.Cells[k, 7].Value = dt.Rows[k-5]["week6"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week6"].ToString()) ? dt.Rows[k-5]["week6"] : Convert.ToInt32(dt.Rows[k-5]["week6"].ToString());
                    ws.Cells[k, 8].Value = dt.Rows[k-5]["week7"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week7"].ToString()) ? dt.Rows[k-5]["week7"] : Convert.ToInt32(dt.Rows[k-5]["week7"].ToString());
                    ws.Cells[k, 9].Value = dt.Rows[k-5]["week8"].ToString().Contains("W") || string.IsNullOrEmpty(dt.Rows[k-5]["week8"].ToString()) ? dt.Rows[k-5]["week8"] : Convert.ToInt32(dt.Rows[k-5]["week8"].ToString());
                    
                    if (dt.Rows[k - 5]["colType"].ToString().Equals("b"))
                    {
                        using (ExcelRange r = ws.Cells[k, 2, k, dt.Columns.Count - 1])
                        {
                            r.Value = string.Empty;
                        }
                        ws.Cells[k, 1].Style.Font.Bold = true;
                        ws.Cells[k, 1].Style.Fill.PatternType = OfficeOpenXml.Style.ExcelFillStyle.Solid;
                        ws.Cells[k, 1].Style.Fill.BackgroundColor.SetColor(System.Drawing.Color.Yellow);
                        ws.Cells[k, 1].Style.Font.Color.SetColor(System.Drawing.Color.Red);
                    }

                    if (dt.Rows[k - 5]["colType"].ToString().Equals("m1"))
                    {
                        using (ExcelRange r = ws.Cells[k, 2, k, dt.Columns.Count - 1])
                        {
                            r.Style.Fill.PatternType = OfficeOpenXml.Style.ExcelFillStyle.Solid;
                            r.Style.Fill.BackgroundColor.SetColor(System.Drawing.Color.DarkOrange);
                        }
                    }

                    if (dt.Rows[k - 5]["colType"].ToString().Equals("s"))
                    {
                        using (ExcelRange r = ws.Cells[k, 2, k, dt.Columns.Count - 1])
                        {
                            r.Style.Fill.PatternType = OfficeOpenXml.Style.ExcelFillStyle.Solid;
                            r.Style.Fill.BackgroundColor.SetColor(System.Drawing.Color.DarkOrange);
                        }

                        ws.Cells[k, 1].Style.Font.Bold = true;
                        ws.Cells[k, 1].Style.Font.Color.SetColor(System.Drawing.Color.Black);
                    }

                    if (dt.Rows[k - 5]["colType"].ToString().Equals("ratio"))
                    {
                        ws.Cells[k, 1].Style.Font.Bold = false;
                        ws.Cells[k, 1].Style.Fill.PatternType = OfficeOpenXml.Style.ExcelFillStyle.Solid;
                        ws.Cells[k, 1].Style.Fill.BackgroundColor.SetColor(System.Drawing.Color.YellowGreen);
                        ws.Cells[k, 1].Style.Font.Color.SetColor(System.Drawing.Color.Black);
                    }
                }
                // autofit width of cells with small content
                for (int colindex = 1; colindex < dt.Columns.Count - 1; colindex++)
                {
                    ExcelRange columnCells = ws.Cells[ws.Dimension.Start.Row, colindex, ws.Dimension.End.Row, colindex];
                    int maxLength = columnCells.Max(cell => cell.Value.ToString().Count());
                    if (maxLength < 150)
                        ws.Column(colindex).AutoFit();
                }

                // format cells - add borders
                for (int k = 5; k < dt.Rows.Count + 5; k++)
                {
                    for (int j = 1; j < 10; j++)
                    {
                        if (!string.IsNullOrEmpty(ws.Cells[k, 1].Value.ToString()))
                        {
                            ws.Cells[k, j].Style.Border.Top.Style = ExcelBorderStyle.Thin;
                            ws.Cells[k, j].Style.Border.Bottom.Style = ExcelBorderStyle.Thin;
                            ws.Cells[k, j].Style.Border.Left.Style = ExcelBorderStyle.Thin;
                            ws.Cells[k, j].Style.Border.Right.Style = ExcelBorderStyle.Thin;

                            ws.Cells[k, j].Style.Border.Top.Color.SetColor(System.Drawing.Color.Gray);
                            ws.Cells[k, j].Style.Border.Bottom.Color.SetColor(System.Drawing.Color.Gray);
                            ws.Cells[k, j].Style.Border.Left.Color.SetColor(System.Drawing.Color.Gray);
                            ws.Cells[k, j].Style.Border.Right.Color.SetColor(System.Drawing.Color.Gray);
                        }
                    }
                }
                
                // Aligment
                using (ExcelRange r = ws.Cells[StartFromRow + 1, 2, StartFromRow + dt.Rows.Count + 7, dt.Columns.Count])
                {
                    r.Style.HorizontalAlignment = ExcelHorizontalAlignment.Center;
                }
                // removed ignored columns
                for (int i = dt.Columns.Count - 1; i >= 0; i--)
                {
                    if (IgnoredColumns.Contains(dt.Columns[i].ColumnName))
                    {
                        ws.DeleteColumn(i + 1);
                    }
                }

                // add header and an additional column (left) and row (top)
                if (!String.IsNullOrEmpty(Heading))
                {
                    ws.Cells["B1"].Value = Heading;
                    ws.Cells["B1"].Style.Font.Size = 24;
                    ws.Cells["B1"].Style.Font.UnderLineType = OfficeOpenXml.Style.ExcelUnderLineType.Double;
                    ws.Cells["B1"].Style.Font.UnderLine = true;
                    ws.Cells["B1"].Style.Font.Color.SetColor(System.Drawing.Color.SkyBlue);
                    ws.Cells["B1"].Style.Font.Italic = true;
                    ws.Cells["B1"].Style.Font.Bold = true;
                    ws.InsertColumn(1, 1);
                    ws.InsertRow(1, 1);
                    ws.Column(1).Width = 5;
                    ws.View.FreezePanes(4, 30);
                }
                //Begin draw chart here
                int numberChart = 0;
                for(int chart=0; chart< arrModel.Count/3;chart++)
                {
                    DrawChart(ws, arrModel, numberChart);
                    numberChart += 3;
                }
                //End of draw chart is here.
                result = pck.GetAsByteArray();
            }

            return result;
        }

        private static void DrawChart(ExcelWorksheet ws, ArrayList arrModel, int numberChart)
        {
            var barChart = ws.Drawings.AddChart("barChart" + arrModel[numberChart].ToString(), eChartType.ColumnStacked) as ExcelBarChart;
            int fromRow = Convert.ToInt32(arrModel[numberChart + 1].ToString());
            int toRow = Convert.ToInt32(arrModel[numberChart + 2].ToString());
            //Set top left corner to row 1 column 2
            barChart.SetSize(600, 400);
            barChart.SetPosition(fromRow-4, 0, 12, 0);
            barChart.Title.Text = arrModel[numberChart].ToString();
            barChart.Series.Add(ExcelRange.GetAddress(10, 2, 10, 10), ExcelRange.GetAddress(10, 3, 10, 10));
            for (int r = fromRow; r < toRow; r++)
                {
                    barChart.Series.Add(ExcelRange.GetAddress(r, 3, r, 10), ExcelRange.GetAddress(5, 3, 5, 10));
                    barChart.Series[r - fromRow].Header = ws.Cells[r , 2].Value.ToString();
                }
            barChart.Series[toRow - fromRow - 1].Header = ws.Cells[toRow - 1, 2].Value.ToString();
            //Set datalabels and remove the legend
            //barChart.DataLabel.ShowCategory = true;
            barChart.DataLabel.ShowPercent = true;
            barChart.DataLabel.ShowLeaderLines = true;
            barChart.DataLabel.ShowBubbleSize = true;
            barChart.DataLabel.ShowLegendKey = false;
            //barChart.DataLabel.ShowSeriesName = true;
        }

        private string getQtyByWeek(string modelName, int startDays,int endDays, DataTable dt)
        {
            int qty = 0;
            var rows = dt.AsEnumerable().Where(row => row.Field<DateTime?>("sales_date") >= DateTime.Now.AddDays(-(startDays+1)) 
                && row.Field<DateTime?>("sales_date") <= DateTime.Now.AddDays(-endDays))
                          .OrderBy(row => row.Field<String>("model_name"));
                dt = rows.Any() ? rows.CopyToDataTable() : null;
                if (dt != null)
                {
                    foreach (DataRow rows1 in dt.Rows)
                    {
                        if (modelName.Equals(rows1["model_name"].ToString()))
                        {
                            qty += Convert.ToInt32(rows1["qty"].ToString());
                        }
                    }
                }
                else
                {
                    return "0";
                }
            return qty.ToString();
        }
   
        private DataTable getModelWithQty(DataTable dt)
        {
            // Create sample Customers table, in order
            // to demonstrate the behavior of the DataTableReader.
            DataTable table = new DataTable();
                        
            table.Columns.Add("sales_date", typeof(DateTime));
            table.Columns.Add("qty", typeof(string));

            table.Columns.Add("model_id", typeof(string));
            table.Columns.Add("model_name", typeof(string));
            table.Columns.Add("category_id", typeof(string));
            table.Columns.Add("category_name", typeof(string));

            foreach (DataRow row in dt.Rows)
            {
                if (!string.IsNullOrEmpty(row["category1_id"].ToString()) && !string.IsNullOrEmpty(row["model_name"].ToString()))
                {
                    DataRow rowAdd;
                    rowAdd = table.NewRow();
                    rowAdd["model_id"] = row["model_id"];
                    rowAdd["model_name"] = row["model_name"];

                    rowAdd["category_id"] = row["category1_id"];
                    rowAdd["sales_date"] = (string.IsNullOrEmpty(row["sales_date"].ToString())) ? DateTime.Now.AddYears(-100) : DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture);
                    rowAdd["qty"] = row["qty"];
                    rowAdd["category_name"] = row["category1_name"];

                    table.Rows.Add(rowAdd);
                }
            }

            return table;
        }

        private void Export_Report(string FileName, byte[] pckArr)
        {
            Response.Clear();
            Response.ContentType = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";
            Response.AddHeader("content-disposition", "attachment;  filename=" + FileName);
            Response.BinaryWrite(pckArr);
            Response.End();
        }
    }
}
using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class SalesTargetController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.SaleTarget objectSaleTarget = new Models.SaleTarget();

        /// <summary>
        /// view SaleTarget homepage
        /// </summary>
        /// <returns>list of SaleTarget</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                GetDataFillIntoDropdownList();
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllSalesTarget;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the SaleTarget and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of SaleTarget.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import SaleTarget
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of SaleTarget</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Sales Target ");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfSaleTargets(ds);
                            //return the view of SaleTarget in edit mode.
                            return View("CreateSalesTarget", data.ToList());
                        }
                        return View("CreateSalesTarget", RetrunListOfSaleTargets(null).ToList());
                    }
                }
                return View("CreateSalesTarget", RetrunListOfSaleTargets(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateSalesTarget", RetrunListOfSaleTargets(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of SaleTarget from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of SaleTarget</returns>
        public List<Models.SaleTarget> RetrunListOfSaleTargets(DataSet ds)
        {
            //define parameters.
            var SaleTargets = new List<SaleTarget>();
            //Query SaleTarget informations.
            if (ds != null)
            {
                SaleTargets = (from rows in ds.Tables[0].AsEnumerable()
                               where rows[2].ToString() != string.Empty 
                             select new SaleTarget
                             {
                                 targetId= rows[2].ToString(),
                                 categoryId = rows[1].ToString(),
                                 promoterId = rows[2].ToString(),
                                 target = rows[2].ToString(),
                                 month = rows[0].ToString()
                             }).ToList();
            }
            //return SaleTarget information.
            return SaleTargets;
        }

        /// <summary>
        /// Return the list of SaleTarget from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of SaleTarget</returns>
        public List<Models.SaleTarget> RetrunListSaleTargets(DataTable dt)
        {
            //define parameters.
            var SaleTargets = new List<SaleTarget>();
            //Query SaleTarget informations.
            if (dt != null)
            {
                SaleTargets = (from rows in dt.AsEnumerable()
                               select new SaleTarget
                               {
                                   targetId = rows["sale_target_id"].ToString(),
                                   categoryId = rows["category_name"].ToString(),
                                   promoterId = rows["user_name"].ToString(),
                                   target = rows["target"].ToString(),
                                   month = rows["month"].ToString()
                               }).ToList();
            }
            //return SaleTarget information.
            return SaleTargets;
        }
        
        
        /// <summary>
        /// Get the list of Level.
        /// </summary>
        public void GetDataFillIntoDropdownList()
        {
            //get all user(Promoter)
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllUser;
            ViewBag.tablePromoter = dataAccess.HttpGet(url);
            //get all country.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            //get the area and fill into the viewbag.
            ViewBag.drdCountry = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new SaleTarget.
        /// </summary>
        /// <returns>view of SaleTarget in create new mode.</returns>
        public ActionResult CreateSalesTarget()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                GetDataFillIntoDropdownList();
                return View("CreateSalesTarget");
            }
            catch (Exception ex)
            {
                return View("CreateSalesTarget", new List<shoppana.Models.SaleTarget>());
            }
        }

       
        /// <summary>
        /// Edit a SaleTarget.
        /// </summary>
        /// <param name="iD">id of SaleTarget</param>
        /// <returns>view of SaleTarget in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.httpGetSaletargetById;
                string[] paramName = { objectSaleTarget.targetId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the SaleTarget and fill into the viewbag.
                GetDataFillIntoDropdownList_Edit();
                ViewBag.dtv = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of SaleTarget in edit mode.
                return View("EditSalesTarget");
            }
            catch (Exception ex)
            {
                return View("EditSalesTarget");
            }
        }

        /// <summary>
        /// Get the list of Level.
        /// </summary>
        public void GetDataFillIntoDropdownList_Edit()
        {
            //get all user(Promoter)
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllUser;
            ViewBag.drdPromoter = dataAccess.HttpGet(url);
            //get all country.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            //get the area and fill into the viewbag.
            ViewBag.drdCategory = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Delete SaleTarget functions.
        /// </summary>
        /// <param name="iD">id of SaleTarget</param>
        /// <returns>homepage view of SaleTarget</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url = GlobalVariation.httpRoot+ GlobalVariation.deleteSaleTarget;
                string[] paramName = { objectSaleTarget.targetId };
                string[] paramVal = { iD };
                //call the rest to delete SaleTarget.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of SaleTarget.
                return RedirectToAction("Index", "SalesTarget");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "SalesTarget");
            }
        }

    }
}

using shoppana.common;
using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class ShopController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.Shop objectShop = new Models.Shop();

        /// <summary>
        /// view Shop homepage
        /// </summary>
        /// <returns>list of Shop</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.viewJoinShopBranchDealer;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the Shop and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //get data into dropdown list.
                GetDataToFillIntoDropdownList();
                //return homepage of Shop.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import Shop
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of Shop</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            //string query = string.Format(GlobalVariation.queryStringExcel, excelSheets[0]);
                            string query = string.Format(GlobalVariation.queryStringExcel, "shop$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfshops(ds);
                            //return the view of Shop in edit mode.
                            return View("CreateShop", data.ToList());
                        }
                        return View("CreateShop", RetrunListOfshops(null).ToList());
                    }
                }
                return View("CreateShop", RetrunListOfshops(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateShop", RetrunListOfshops(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of Shop from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of Shop</returns>
        public List<shoppana.Models.Shop> RetrunListOfshops(DataSet ds)
        {
            //define parameters.
            var shops = new List<shoppana.Models.Shop>();
            //Query Shop informations.
            if (ds != null)
            {
                shops = (from rows in ds.Tables[0].AsEnumerable()
                         where rows[0].ToString() != string.Empty 
                             select new Shop
                             {
                                 shopName = rows[0].ToString(),
                                 description = rows[1].ToString(),
                                 dealerId = rows[2].ToString(),
                                 branchId = rows[3].ToString()
                             }).ToList();
            }
            //return Shop information.
            return shops;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //define parameters.
            string url =  GlobalVariation.httpRoot + GlobalVariation.getBranchIdNameIntoDropdowlist;
            //get the area and fill into the viewbag.
            ViewBag.drdBranch = dataAccess.HttpGet(url);
            url = GlobalVariation.httpRoot + GlobalVariation.getDealerIdNameIntoDropdowlist;
            ViewBag.drdDealer = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new Shop.
        /// </summary>
        /// <returns>view of Shop in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.Shop>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.viewData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateShop", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateShop", new List<shoppana.Models.Shop>());
            }
        }

        /// <summary>
        /// Edit a Shop.
        /// </summary>
        /// <param name="iD">id of Shop</param>
        /// <returns>view of Shop in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewShopById;
                string[] paramName = { objectShop.shopId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the Shop and fill into the viewbag.
                ViewBag.viewData = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                GetDataToFillIntoDropdownList();
                //return the view of Shop in edit mode.
                return View("EditShop");
            }
            catch (Exception ex)
            {
                return View("EditShop");
            }
        }

        /// <summary>
        /// Delete Shop functions.
        /// </summary>
        /// <param name="iD">id of Shop</param>
        /// <returns>homepage view of Shop</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteShop;
                string[] paramName = { objectShop.shopId };
                string[] paramVal = { iD };
                //call the rest to delete Shop.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of Shop.
                return RedirectToAction("Index", "Shop");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "Shop");
            }
        }

    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class SubmitTransactionController : BaseController
    {
        //
        // GET: /SubmitTransaction/
        public ActionResult Index()
        {
            if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
            return View();
        }

        /// <summary>
        /// Advance import User
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of User</returns>
        [HttpPost]
        public ActionResult Index(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                //GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "Transaction$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = ReturnListOfTransaction(ds);
                            //return the view of User in edit mode.
                            return View("Index", data.ToList());
                        }
                        return View("Index", ReturnListOfTransaction(null).ToList());
                    }
                }
                return View("Index", ReturnListOfTransaction(null).ToList());
            }
            catch (Exception ex)
            {
                return View("Index", ReturnListOfTransaction(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of User from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of User</returns>
        public List<shoppana.Models.Transaction> ReturnListOfTransaction(DataSet ds)
        {
            //define parameters.
            var Transactions = new List<shoppana.Models.Transaction>();
            //Query User informations.
            if (ds != null)
            {
                Transactions = (from rows in ds.Tables[0].AsEnumerable()
                         where rows[0].ToString() != string.Empty
                                select new shoppana.Models.Transaction
                         {
                             userId = rows[0].ToString(),//GID
                             pgName = rows[1].ToString(),
                             shopName = rows[2].ToString(),
                             salesDate = rows[3].ToString(),
                             transaction_type = rows[4].ToString(),
                             modelName = rows[5].ToString(),
                             brand = rows[6].ToString(),
                             quantity = rows[7].ToString(),
                             price = rows[8].ToString(),
                             serialNumber = rows[9].ToString(),
                             remark = rows[10].ToString(),
                             decisionMakerAge = rows[11].ToString(),
                             decisionMakerGender = rows[12].ToString(),
                             purchaseReason = rows[13].ToString(),
                             interestedFeatures = rows[14].ToString(),
                             currency = rows[15].ToString(),
                         }).ToList();
            }
            //return User information.
            return Transactions;
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Controllers
{
    public class UserController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.User objectUser = new Models.User();

        /// <summary>
        /// view User homepage
        /// </summary>
        /// <returns>list of User</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewJoinUserPermissionShop;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //get the User and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of User.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import User
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of User</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "User$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfUsers(ds);
                            //return the view of User in edit mode.
                            return View("CreateUser", data.ToList());
                        }
                        return View("CreateUser", RetrunListOfUsers(null).ToList());
                    }
                }
                return View("CreateUser", RetrunListOfUsers(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateUser", RetrunListOfUsers(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of User from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of User</returns>
        public List<shoppana.Models.User> RetrunListOfUsers(DataSet ds)
        {
            //define parameters.
            var Users = new List<shoppana.Models.User>();
            //Query User informations.
            if (ds != null)
            {
                Users = (from rows in ds.Tables[0].AsEnumerable()
                         where rows[0].ToString() != string.Empty 
                         select new shoppana.Models.User
                         {
                             userName = rows[0].ToString(),
                             fullName = rows[1].ToString(),
                             permissionId = rows[2].ToString(),
                             phoneNo = rows[3].ToString(),
                             shopId = rows[4].ToString(),
                             password= "123456",//Tam thoi khong co trong excell file
                             description = "NVPhuong",
                             gender=rows[5].ToString(),
                             start_working_date=rows[6].ToString(),
                             date_of_birth=rows[7].ToString(),
                             email=rows[8].ToString(),
                             promoter_ranking=rows[9].ToString(),
                             outlet_name=rows[10].ToString(),
                             outlet_ranking=rows[11].ToString(),
                             userId = rows[12].ToString(),//GID
                             categories = rows[13].ToString(),
                             activation="true"//Tam thoi khong co trong excell file
                             
                         }).ToList();
            }
            //return User information.
            return Users;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //get shop into dropdownlist.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllShop;
            ViewBag.drdShop = dataAccess.HttpGet(url);
            //define parameters.
             url =  GlobalVariation.httpRoot + GlobalVariation.getPermissionIdNameIntoDropdowlist;
            //get the permission and fill into the viewbag.
            ViewBag.drdPermission = dataAccess.HttpGet(url);
            url =  GlobalVariation.httpRoot + GlobalVariation.getChannelIntoDropdowlist;
            ViewBag.drdChannel = dataAccess.HttpGet(url);
            //get data for Header of create user
            //get data country and fill into the viewbag.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            ViewBag.drdCountry = dataAccess.HttpGet(url);
            //define parameters.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            //get the area and fill into the viewbag.
            ViewBag.tableCategory = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new User.
        /// </summary>
        /// <returns>view of User in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.User>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.viewData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateUser", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateUser", new List<shoppana.Models.User>());
            }
        }

        /// <summary>
        /// Edit a User.
        /// </summary>
        /// <param name="iD">id of User</param>
        /// <returns>view of User in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url =  GlobalVariation.httpRoot + GlobalVariation.viewUserById;
                string[] paramName = { objectUser.userName };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the User and fill into the viewbag.
                GetDataToFillIntoDropdownList_Edit(iD);
                ViewBag.viewData = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of User in edit mode.
                return View("EditUser");
            }
            catch (Exception ex)
            {
                return View("EditUser");
            }
        }

        public void GetDataToFillIntoDropdownList_Edit(string iD)
        {
            //get the permission into dropdownlist.
            string url = GlobalVariation.httpRoot + GlobalVariation.getPermissionIdNameIntoDropdowlist;
            ViewBag.drdPermission = dataAccess.HttpGet(url);
            //get shop into dropdownlist.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllShop;
            ViewBag.drdShop = dataAccess.HttpGet(url);
            //get data for Categories
            //define parameters.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            DataTable dtAllCategory = dataAccess.HttpGet(url);
            //
            url = GlobalVariation.httpRoot + GlobalVariation.getCategoryIdByUsername;
            string[] paramName = { objectUser.userName};
            string[] paramVal = { iD };

            DataTable dtCategoryByBrand = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            DataTable tableEdit = new DataTable();
            tableEdit.Columns.Add("edited", typeof(string));
            tableEdit.Columns.Add("category_id", typeof(string));
            tableEdit.Columns.Add("category_name", typeof(string));
            if (dtAllCategory != null)
            {
                foreach (DataRow rows in dtAllCategory.Rows)
                {
                    if (dtCategoryByBrand != null)
                    {
                        var bln = false;
                        foreach (DataRow rows2 in dtCategoryByBrand.Rows)
                        {
                            if (rows["category_id"].ToString() == rows2["category_id"].ToString())
                            {
                                tableEdit.Rows.Add("1", rows["category_id"], rows["category_name"]);
                                bln = true;
                            }
                        }

                        if (!bln)
                        {
                            tableEdit.Rows.Add("0", rows["category_id"], rows["category_name"]);
                        }
                    }
                    else
                    {
                        tableEdit.Rows.Add("0", rows["category_id"], rows["category_name"]);
                    }
                }
            }
            ViewBag.tableCategoryEdit = tableEdit;
            //End get data for Categories
        }

        /// <summary>
        /// Delete User functions.
        /// </summary>
        /// <param name="iD">id of User</param>
        /// <returns>homepage view of User</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()){ return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url =  GlobalVariation.httpRoot + GlobalVariation.deleteUser;
                string[] paramName = { objectUser.userName };
                string[] paramVal = { iD };
                //call the rest to delete User.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of User.
                return RedirectToAction("Index", "User");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "User");
            }
        }

        public ActionResult AssignCategory(string userName)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getCategoryNameByUsername;
                string[] paramName = { objectUser.userId};
                string[] paramVal = { userName };
                DataTable dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get the Category and fill into the viewbag.
                if (dataTable != null)
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = dataTable.Rows.Count;
                }
                else
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = 0;
                }
                //return homepage of Category.
                return View("ViewCategories");
            }
            catch (Exception ex)
            {
                return View("ViewCategories", new List<Models.Category>());
            }
        }
    }
}

using System;
using System.Collections.Generic;
using System.Data;
using System.Data.OleDb;
using System.Linq;
using System.Web;
using System.Web.Mvc;

using shoppana.common;

namespace shoppana.Controllers
{
    public class UserWebController : BaseController
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        private Models.User objectUser = new Models.User();

        /// <summary>
        /// view User homepage
        /// </summary>
        /// <returns>list of User</returns>
        public ActionResult Index(int? PageSize)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.getUserWebList;
                DataTable dataTable = dataAccess.HttpGet(url);
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //get the User and fill into the viewbag.
                SortingPagingInfo(dataTable, PageSize);
                //return homepage of User.
                return View();
            }
            catch (Exception ex)
            {
                return View();
            }
        }

        /// <summary>
        /// Advance import User
        /// </summary>
        /// <param name="file">file name of excel</param>
        /// <returns>view edit multile record of User</returns>
        [HttpPost]
        public ActionResult Create(HttpPostedFileBase file)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                DataSet ds = new DataSet();
                //Get data to fill into dropdowlist.
                GetDataToFillIntoDropdownList();
                //Verrify if file is not empty.
                if (file != null)
                {
                    if (file.ContentLength > 0)
                    {
                        string fileExtension = System.IO.Path.GetExtension(Request.Files["file"].FileName);
                        //Verrify file type is excell file type.
                        if (fileExtension == ".xls" || fileExtension == ".xlsx")
                        {
                            string fileLocation = Server.MapPath(GlobalVariation.folderUploadFile) + Request.Files["file"].FileName;
                            //Delete file same name in the server if existed.
                            if (System.IO.File.Exists(fileLocation))
                            {
                                System.IO.File.Delete(fileLocation);
                            }
                            //Save file into server.
                            Request.Files["file"].SaveAs(fileLocation);
                            //Define the conection string.
                            string excelConnectionString = string.Empty;
                            excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            //connection String for xls file format.
                            if (fileExtension == ".xls")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString14, fileLocation);
                            }
                            //connection String for xlsx file format.
                            else if (fileExtension == ".xlsx")
                            {
                                excelConnectionString = string.Format(GlobalVariation.excelConnectionString12, fileLocation);
                            }
                            //Create Connection to Excel work book and add oledb namespace
                            OleDbConnection excelConnection = new OleDbConnection(excelConnectionString);
                            excelConnection.Open();
                            DataTable templData = new DataTable();

                            templData = excelConnection.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
                            if (templData == null)
                            {
                                return View(string.Empty); ;
                            }

                            String[] excelSheets = new String[templData.Rows.Count];
                            int sheetNumber = 0;
                            //excel data saves in temp file here.
                            foreach (DataRow row in templData.Rows)
                            {
                                excelSheets[sheetNumber] = row[GlobalVariation.tableName].ToString();
                                sheetNumber++;
                            }

                            OleDbConnection excelConnection1 = new OleDbConnection(excelConnectionString);
                            //Define query string in the fisrt sheet of excell file.
                            string query = string.Format(GlobalVariation.queryStringExcel, "User$");
                            //Fill content from excel file to dataset.
                            using (OleDbDataAdapter dataAdapter = new OleDbDataAdapter(query, excelConnection1))
                            {
                                dataAdapter.Fill(ds);
                            }
                            //Close the connection.
                            excelConnection.Close();
                            //convert data from dataset to list data.
                            var data = RetrunListOfUsers(ds);
                            //return the view of User in edit mode.
                            return View("CreateUser", data.ToList());
                        }
                        return View("CreateUser", RetrunListOfUsers(null).ToList());
                    }
                }
                return View("CreateUser", RetrunListOfUsers(null).ToList());
            }
            catch (Exception ex)
            {
                return View("CreateUser", RetrunListOfUsers(null).ToList());
            }
        }

        /// <summary>
        /// Return the list of User from dataset
        /// </summary>
        /// <param name="ds">dataset name</param>
        /// <returns>list of User</returns>
        public List<shoppana.Models.UserWeb> RetrunListOfUsers(DataSet ds)
        {
            //define parameters.
            var Users = new List<shoppana.Models.UserWeb>();
            //Query User informations.
            if (ds != null)
            {
                Users = (from rows in ds.Tables[0].AsEnumerable()
                         where rows[0].ToString() != string.Empty
                         select new shoppana.Models.UserWeb
                         {
                             userId = rows[0].ToString(),//GID
                             userName = rows[1].ToString(),
                             description = rows[2].ToString(),
                             fullName = rows[3].ToString(),
                             phoneNo = rows[4].ToString(),
                             gender = rows[5].ToString(),
                             activation = rows[6].ToString(),
                             start_working_date = rows[7].ToString(),
                             date_of_birth = rows[8].ToString(),
                             email = rows[9].ToString(),
                             country_name = rows[10].ToString(),
                             permissionId = rows[11].ToString(),
                             password = "123456",//Tam thoi khong co trong excell file
                         }).ToList();
            }
            //return User information.
            return Users;
        }

        /// <summary>
        /// Get the list of area.
        /// </summary>
        public void GetDataToFillIntoDropdownList()
        {
            //get data country and fill into the viewbag.
            string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
            ViewBag.drdCountry = dataAccess.HttpGet(url);
            //get the permission into dropdownlist.
            url = GlobalVariation.httpRoot + GlobalVariation.getPermissionIdNameIntoDropdowlist;
            ViewBag.drdPermission = dataAccess.HttpGet(url);
        }

        /// <summary>
        /// Action of create new User.
        /// </summary>
        /// <returns>view of User in create new mode.</returns>
        public ActionResult Create()
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                //initialize the default of view in create new mode.
                var data = new List<shoppana.Models.UserWeb>();
                DataTable areaQuickImport = new DataTable();
                ViewBag.viewData = areaQuickImport;
                //get the list area to fill in dropdownlist. 
                GetDataToFillIntoDropdownList();
                //return the view in create new mode.
                return View("CreateUser", data.ToList());
            }
            catch (Exception ex)
            {
                return View("CreateUser", new List<shoppana.Models.UserWeb>());
            }
        }

        /// <summary>
        /// Edit a User.
        /// </summary>
        /// <param name="iD">id of User</param>
        /// <returns>view of User in edit mode.</returns>
        public ActionResult Edit(string iD)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                //define parameters.
                string url = GlobalVariation.httpRoot + GlobalVariation.getUserInfoById;
                string[] paramName = { objectUser.userId };
                string[] paramVal = { iD };
                var dataAccess = new shoppana.common.dataAccess();
                //get the User and fill into the viewbag.
                GetDataToFillIntoDropdownList_Edit(iD);
                ViewBag.viewData = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //return the view of User in edit mode.
                return View("EditUser");
            }
            catch (Exception ex)
            {
                return View("EditUser");
            }
        }

        public void GetDataToFillIntoDropdownList_Edit(string iD)
        {
            //get the permission into dropdownlist.
            string url = GlobalVariation.httpRoot + GlobalVariation.getPermissionIdNameIntoDropdowlist;
            ViewBag.drdPermission = dataAccess.HttpGet(url);
            //get shop into dropdownlist.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllShop;
            ViewBag.drdShop = dataAccess.HttpGet(url);
            //get data for Categories
            //define parameters.
            url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
            DataTable dtAllCategory = dataAccess.HttpGet(url);
            //
            url = GlobalVariation.httpRoot + GlobalVariation.getCategoryIdByUsername;
            string[] paramName = { objectUser.userName };
            string[] paramVal = { iD };

            DataTable dtCategoryByBrand = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            DataTable tableEdit = new DataTable();
            tableEdit.Columns.Add("edited", typeof(string));
            tableEdit.Columns.Add("category_id", typeof(string));
            tableEdit.Columns.Add("category_name", typeof(string));
            if (dtAllCategory != null)
            {
                foreach (DataRow rows in dtAllCategory.Rows)
                {
                    if (dtCategoryByBrand != null)
                    {
                        var bln = false;
                        foreach (DataRow rows2 in dtCategoryByBrand.Rows)
                        {
                            if (rows["category_id"].ToString() == rows2["category_id"].ToString())
                            {
                                tableEdit.Rows.Add("1", rows["category_id"], rows["category_name"]);
                                bln = true;
                            }
                        }

                        if (!bln)
                        {
                            tableEdit.Rows.Add("0", rows["category_id"], rows["category_name"]);
                        }
                    }
                    else
                    {
                        tableEdit.Rows.Add("0", rows["category_id"], rows["category_name"]);
                    }
                }
            }
            ViewBag.tableCategoryEdit = tableEdit;
            //End get data for Categories
        }

        /// <summary>
        /// Delete User functions.
        /// </summary>
        /// <param name="iD">id of User</param>
        /// <returns>homepage view of User</returns>
        public ActionResult Delete(string iD)
        {
            try
            {
                if (!GenerateMenu()) { return RedirectToAction("Index", "Login"); }
                //define parameters.
                var dataAccess = new shoppana.common.dataAccess();
                string url = GlobalVariation.httpRoot + GlobalVariation.deleteUserWeb;
                string[] paramName = { objectUser.userId };
                string[] paramVal = { iD };
                //call the rest to delete User.
                dataAccess.HttpPost(url, paramName, paramVal);
                //return the homepage view of User.
                return RedirectToAction("Index", "UserWeb");
            }
            catch (Exception ex)
            {
                return RedirectToAction("Index", "UserWeb");
            }
        }

        public ActionResult AssignCategory(string userName)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getCategoryNameByUsername;
                string[] paramName = { objectUser.userId };
                string[] paramVal = { userName };
                DataTable dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                //get the Category and fill into the viewbag.
                if (dataTable != null)
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = dataTable.Rows.Count;
                }
                else
                {
                    ViewBag.dataView = dataTable;
                    ViewBag.NumCount = 0;
                }
                //return homepage of Category.
                return View("ViewCategories");
            }
            catch (Exception ex)
            {
                return View("ViewCategories", new List<Models.Category>());
            }
        }
    }
}
