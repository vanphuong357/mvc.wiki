using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Web.Script.Services;
using System.Web.Services;
using System.Data;
using shoppana.common;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for area
    /// </summary>
    [WebService(Namespace = "http://microsoft.com/webservices/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class area : System.Web.Services.WebService
    {
        private Area objectArea = new Models.Area();
        private const string updateArea = "/wbupdateArea";
        private const string createArea = "/wbcreateArea";
        private const string viewAreaNotById = "/wbviewAreaNotById";
        private common.dataAccess dataAccess = new common.dataAccess();
        
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Area[] getDropdownlist(string countryId)
        {
            try
            {
                var permision = Session["PermissionId"];
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAreaByCountry;
                string[] paramName = { objectArea.countryId };
                string[] paramVal = { countryId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url,paramName,paramVal);
                if (dataTable != null)
                {
                    List<Models.Area> dataList = new List<Models.Area>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Area item = new Models.Area();
                        item.areaId = dataTable.Rows[i]["area_id"].ToString();
                        item.areaName = dataTable.Rows[i]["area_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Area[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllArea;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage,currentpageindex, pagesize);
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

        public Models.Area[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Area> dataList = new List<Models.Area>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Area item = new Models.Area();
                item.areaId = table.Rows[j]["area_id"].ToString();
                item.areaName = table.Rows[j]["area_name"].ToString();
                item.countryId = table.Rows[j]["country_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Area item1 = new Models.Area();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);
            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string SaveArea(string iD, string name, string description, string country_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewAreaNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectArea.areaId };
                string[] paramVal = { iD};
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdatetArea(iD, name, description, country_id);
                    }

                }
                else
                {
                    DoUpdatetArea(iD, name, description, country_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdatetArea(string iD, string name, string description, string country_id)
        {
            string url =  GlobalVariation.httpRoot + updateArea;
            string[] paramName = { objectArea.areaId, objectArea.areaName, objectArea.description, "country_id" };
            string[] paramVal = { iD, name, description, country_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] countryId)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllArea;
                string strNameExist=string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsertArea(name, description, countryId);
                    }

                }
                else
                {
                    DoInsertArea(name, description, countryId);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsertArea(string[] name, string[] description, string[] countryId)
        {
            string url =  GlobalVariation.httpRoot + createArea;
            string[] paramName = { objectArea.areaId, objectArea.areaName, objectArea.description,"country_id" };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], countryId[i]};
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Branch
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Branch : System.Web.Services.WebService
    {
        private Models.Branch objectBranch = new Models.Branch();
        private const string urlUpdate = "/wbUpdateBranch";
        private const string urlCreate = "/wbcreateBranch";
        private const string viewBranchNotById = "/wbviewBranchNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();


        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Branch[] getDropdownlist(string cityId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewBranchByCity;
                string[] paramName = { objectBranch.cityId};
                string[] paramVal = { cityId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    List<Models.Branch> dataList = new List<Models.Branch>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Branch item = new Models.Branch();
                        item.branchId = dataTable.Rows[i]["branch_id"].ToString();
                        item.branchName = dataTable.Rows[i]["branch_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Branch[] LoadData(string startpage, string currentpageindex, string pagesize, string country, string area, string province, string city)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllBranch;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (!string.IsNullOrEmpty(country))
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("country_id") == country)
                      .OrderByDescending(row => row.Field<String>("branch_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(area) && dt !=null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("area_id") == area)
                      .OrderByDescending(row => row.Field<String>("branch_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(province) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("province_id") == province)
                      .OrderByDescending(row => row.Field<String>("branch_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(city) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("city_id") == city)
                      .OrderByDescending(row => row.Field<String>("branch_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage,currentpageindex, pagesize);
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

        public Models.Branch[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }
            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Branch> dataList = new List<Models.Branch>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Branch item = new Models.Branch();
                item.branchId = table.Rows[j]["branch_id"].ToString();
                item.branchName = table.Rows[j]["branch_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.cityId = table.Rows[j]["city_name"].ToString();
                item.provinceId = table.Rows[j]["province_name"].ToString();
                item.areaId = table.Rows[j]["area_name"].ToString();
                item.countryId = table.Rows[j]["country_name"].ToString();
                dataList.Add(item);
                j += 1;
            }
            Models.Branch item1 = new Models.Branch();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);
            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string city_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewBranchNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectBranch.branchId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, city_id);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, city_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string city_id)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectBranch.branchId, objectBranch.branchName, objectBranch.description, objectBranch.cityId };
            string[] paramVal = { iD, name, description, city_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] city_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllBranch;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, city_id);
                    }

                }
                else
                {
                    DoInsert(name, description, city_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        private void DoInsert(string[] name, string[] description, string[] city_id)
        {
            string url =  GlobalVariation.httpRoot + urlCreate;
            string[] paramName = { objectBranch.branchId, objectBranch.branchName, objectBranch.description, objectBranch.cityId };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], city_id[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Brand
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Brand : System.Web.Services.WebService
    {
        private Models.Brand objectBrand = new Models.Brand();
        private const string updateBrand = "/wbupdateBrand";
        private const string createBrand = "/wbcreateBrand";
        private const string viewBrandNotById = "/wbviewBrandNotById";
        private common.dataAccess dataAccess = new common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Brand[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllBrand;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.Brand[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Brand> dataList = new List<Models.Brand>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Brand item = new Models.Brand();
                item.brandId = table.Rows[j]["brand_id"].ToString();
                item.brandName = table.Rows[j]["brand_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Brand item1 = new Models.Brand();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description,string[] categories)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewBrandNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectBrand.brandId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, categories);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, categories);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string[] categories)
        {
            //update table brand.
            string url =  GlobalVariation.httpRoot + updateBrand;
            string[] paramName = { objectBrand.brandId, objectBrand.brandName, objectBrand.description };
            string[] paramVal = { iD, name, description };
            dataAccess.HttpPost(url, paramName, paramVal);
            //update category_brand table
            //step1: delete old data in category_brand 
            string urlDelete = GlobalVariation.httpRoot + GlobalVariation.deleteCategoryBrand;
            string[] paramName2 = { objectBrand.brandId };
            string[] paramVal2 = { iD };
            dataAccess.HttpPost(urlDelete, paramName, paramVal);
            //step2: insert new data into category_brand table.
            var arrcategory = categories[0].Split(',');
            string[] paramName3 = { "category_brand_id", "brand_id", "category_id" };
            string url3 = GlobalVariation.httpRoot + GlobalVariation.viewInsertBrandCategory;
             for (int j = 0; j < arrcategory.Length; j++)
             {
                 string[] paramVal3 = { Guid.NewGuid().ToString(), iD, arrcategory[j] };
                 dataAccess.HttpPost(url3, paramName3, paramVal3);
             }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description,string[] categories)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllBrand;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, categories);
                    }

                }
                else
                {
                    DoInsert(name, description, categories);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] description, string[] category)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.viewInsertBrand;
            string[] paramName = { objectBrand.brandId, objectBrand.brandName, objectBrand.description };

            string[] paramName2 = { "category_brand_id", "brand_id", "category_id"};
            string url2 = GlobalVariation.httpRoot + GlobalVariation.viewInsertBrandCategory;
            
            for (int i = 0; i < name.Length; i++)
            {
                string brand_Id=Guid.NewGuid().ToString();
                string[] paramVal = { brand_Id, name[i], description[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
                var arrcategory = category[i].Split(',');
                for (int j = 0; j < arrcategory.Length; j++)
                {
                    string[] paramVal2 = { Guid.NewGuid().ToString(),brand_Id, arrcategory[j] };
                    dataAccess.HttpPost(url2, paramName2, paramVal2);
                }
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Bulletin
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Bulletin : System.Web.Services.WebService
    {

        private Models.Bulletin objectBulletin = new Models.Bulletin();
        private const string updateBulletin = "/wb_updateBulletin";
        private const string createBulletin = "/wb_createBulletin";
        private const string viewBulletinNotById = "/wb_viewBulletinNotById";
        private common.dataAccess dataAccess = new common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Bulletin[] LoadData(string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllBulletin;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, currentpageindex, pagesize);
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

        public Models.Bulletin[] arrayofObjectItem(DataTable table, string currentpageindex, string pagesize)
        {
            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Bulletin> dataList = new List<Models.Bulletin>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Bulletin item = new Models.Bulletin();
                item.bulletinId = table.Rows[j]["bulletin_id"].ToString();
                item.content = table.Rows[j]["content"].ToString();
                item.startDate = table.Rows[j]["start_date"].ToString();
                item.endDate = table.Rows[j]["end_date"].ToString();
                dataList.Add(item);
                j += 1;
            }
            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string startdate, string enddate, string name, string[] category, string[] user)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + viewBulletinNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectBulletin.bulletinId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, startdate, enddate,category,user);
                    }

                }
                else
                {
                    DoUpdate(iD, name, startdate, enddate, category, user);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string startdate, string enddate, string[] category, string[] user)
        {
            //update bulletin table.
            string url = GlobalVariation.httpRoot + updateBulletin;
            string[] paramName = { objectBulletin.bulletinId, objectBulletin.content, objectBulletin.startDate,objectBulletin.endDate };
            string[] paramVal = { iD, name, startdate,enddate };
            dataAccess.HttpPost(url, paramName, paramVal);
            //update bulletin_category table
            //step1: delete old data in bulletin_category 
            string urldeleteBulletin_Category = GlobalVariation.httpRoot + GlobalVariation.deleteBulletin_Category;
            string[] paramName2 = { objectBulletin.bulletinId};
            string[] paramVal2 = { iD};
            dataAccess.HttpPost(urldeleteBulletin_Category, paramName2, paramVal2);
            //step2: insert new data into bulletin_category table.
            string[] paramName3 = { "bulletin_category_id", "bulletin_id", "category_id" };
            string urlInsertBulletin_Category = GlobalVariation.httpRoot + GlobalVariation.insertBulletinCategory;
            var arrcategory = category[0].Split(',');
            for (int j = 0; j < arrcategory.Length; j++)
            {
                string[] paramVal3 = { Guid.NewGuid().ToString(), iD, arrcategory[j] };
                dataAccess.HttpPost(urlInsertBulletin_Category, paramName3, paramVal3);
            }
            //update bulletin_user(promoter) table
            //step1: delete old data in bulletin_user(promoter) 
            string urldeletebulletin_user = GlobalVariation.httpRoot + GlobalVariation.deleteBulletin_Promoter;
            string[] paramName4 = { objectBulletin.bulletinId };
            string[] paramVal4 = { iD };
            dataAccess.HttpPost(urldeletebulletin_user, paramName4, paramVal4);
            //step2: insert new data into bulletin_user(promoter) table.
            string[] paramName5 = { "bulletin_category_id", "bulletin_id", "user_id" };
            string urlInsertBulletin_user = GlobalVariation.httpRoot + GlobalVariation.insertBulletinUser;
            var arruser = user[0].Split(',');
            for (int j = 0; j < arruser.Length; j++)
            {
                string[] paramVal5 = { Guid.NewGuid().ToString(), iD, arruser[j] };
                dataAccess.HttpPost(urlInsertBulletin_user, paramName5, paramVal5);
            }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] startDate, string[] endDate, string[] categories,string[] users)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllBulletin;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, startDate, endDate,categories,users);
                    }

                }
                else
                {
                    DoInsert(name, startDate, endDate, categories, users);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] startDate, string[] endDate, string[] categories, string[] users)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.insertBulletin;
            string urlBulletin_category = GlobalVariation.httpRoot + GlobalVariation.insertBulletinCategory;
            string urlBulletin_User = GlobalVariation.httpRoot + GlobalVariation.insertBulletinUser;
            string[] paramName = { objectBulletin.bulletinId, objectBulletin.startDate,objectBulletin.endDate,objectBulletin.content };
            string[] paramName2 = { "bulletin_category_id", "bulletin_id","category_id" };
            string[] paramName3 = { "bulletin_user_id", "bulletin_id", "user_id" };
            for (int i = 0; i < name.Length; i++)
            {
                //Genneration bulletinID
                string bulletin_id = Guid.NewGuid().ToString();
                //Insert Bulletin table.
                string[] paramVal = { bulletin_id, startDate[i], endDate[i], name[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
                //Insert Bulletin_Category table.
                var arrcategory = categories[i].Split(',');
                for (int j = 0; j < arrcategory.Length; j++)
                {
                    string[] paramVal2 = { Guid.NewGuid().ToString(), bulletin_id, arrcategory[j] };
                    dataAccess.HttpPost(urlBulletin_category, paramName2, paramVal2);
                }
                //Insert Bulletin_User table.
                var arrusers = users[i].Split(',');
                for (int k = 0; k < arrusers.Length; k++)
                {
                    string[] paramVal3 = { Guid.NewGuid().ToString(), bulletin_id, arrusers[k] };
                    dataAccess.HttpPost(urlBulletin_User, paramName3, paramVal3);
                }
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Category
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Category : System.Web.Services.WebService
    {
        private Models.Category objectCategory = new Models.Category();
        private const string urlUpdate = "/wbUpdateCategory";
        private const string urlCreate = "/wbcreateCategory";
        private const string viewCategoryNotById = "/wbviewCategoryNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Category[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.Category[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Category> dataList = new List<Models.Category>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Category item = new Models.Category();
                item.categoryId = table.Rows[j]["category_id"].ToString();
                item.categoryName = table.Rows[j]["category_name"].ToString();
                item.level = table.Rows[j]["level"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Category item1 = new Models.Category();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string Level_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewCategoryNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectCategory.categoryId };
                string[] paramVal = { iD };
                DataTable LevelDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (LevelDataTable != null)
                {
                    foreach (DataRow rows in LevelDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, Level_id);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, Level_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string Level_id)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectCategory.categoryId, objectCategory.categoryName, objectCategory.description, objectCategory.level };
            string[] paramVal = { iD, name, description, Level_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] Level_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllCategory;
                string strNameExist = string.Empty;
                DataTable LevelDataTable = dataAccess.HttpGet(url2);
                if (LevelDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in LevelDataTable.Rows)
                        {
                            if (name[i].ToString().ToLower().Split('#')[0].Trim() == rows["category_name"].ToString().ToLower().Trim()
                                && name[i].ToString().ToLower().Split('#')[1].Trim() == rows["level"].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Split('#')[0] + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, Level_id);
                    }

                }
                else
                {
                    DoInsert(name, description, Level_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        
        private void DoInsert(string[] name, string[] description, string[] Level_id)
        {
            string url =  GlobalVariation.httpRoot + urlCreate;
            string[] paramName = { objectCategory.categoryId, objectCategory.categoryName, objectCategory.description, objectCategory.level };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i].ToString().Split('#')[0].Trim(), description[i], Level_id[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
            }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string VerifyRelationToDelete(string itemId)
        {
            try
            {
                return "#200#";
            }
            catch (Exception ex)
            {
                return "#201#";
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Channel
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Channel : System.Web.Services.WebService
    {
        private Models.Channel objectChannel = new Models.Channel();
        private const string updateChannel = "/wbupdateChannel";
        private const string createChannel = "/wbcreateChannel";
        private const string viewAllChannel = "/wbviewAllChannel";
        private const string viewChannelNotById = "/wbviewChannelNotById";
        private common.dataAccess dataAccess = new common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Channel[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllChannel;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable,startpage, currentpageindex, pagesize);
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

        public Models.Channel[] arrayofObjectItem(DataTable table,string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Channel> dataList = new List<Models.Channel>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Channel item = new Models.Channel();
                item.channelId = table.Rows[j]["channel_id"].ToString();
                item.channelName = table.Rows[j]["channel_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Channel item1 = new Models.Channel();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewChannelNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectChannel.channelId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description)
        {
            string url =  GlobalVariation.httpRoot + updateChannel;
            string[] paramName = { objectChannel.channelId, objectChannel.channelName, objectChannel.description };
            string[] paramVal = { iD, name, description };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllChannel;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description);
                    }

                }
                else
                {
                    DoInsert(name, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] description)
        {
            string url =  GlobalVariation.httpRoot + createChannel;
            string[] paramName = { objectChannel.channelId, objectChannel.channelName, objectChannel.description };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for City
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class City : System.Web.Services.WebService
    {
        private Models.City objectCity = new Models.City();
        private const string urlUpdate = "/wbUpdateCity";
        private const string urlCreate = "/wbcreateCity";
        private const string viewAllCity = "/wbviewAllCity";
        private const string viewCityNotById = "/wbviewCityNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();
        
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.City[] getDropdownlist(string provinceId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewCityByProvince;
                string[] paramName = { objectCity.provinceId };
                string[] paramVal = { provinceId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    List<Models.City> dataList = new List<Models.City>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.City item = new Models.City();
                        item.cityId = dataTable.Rows[i]["city_id"].ToString();
                        item.cityName = dataTable.Rows[i]["city_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.City[] LoadData(string startpage, string currentpageindex, string pagesize, string country, string area, string province)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCity;
                var dataTable = dataAccess.HttpGet(url);

                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (country != string.Empty)
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("country_id") == country)
                      .OrderByDescending(row => row.Field<String>("city_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (area != string.Empty && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("area_id") == area)
                      .OrderByDescending(row => row.Field<String>("city_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (province != string.Empty && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("province_id") == province)
                      .OrderByDescending(row => row.Field<String>("city_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }


                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage,currentpageindex, pagesize);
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

        public Models.City[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.City> dataList = new List<Models.City>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.City item = new Models.City();
                item.cityId = table.Rows[j]["city_id"].ToString();
                item.cityName = table.Rows[j]["city_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.provinceId = table.Rows[j]["province_name"].ToString();
                item.areaId = table.Rows[j]["area_name"].ToString();
                item.countryId = table.Rows[j]["country_name"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.City item1 = new Models.City();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string province_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewCityNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectCity.cityId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, province_id);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, province_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string province_id)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectCity.cityId, objectCity.cityName, objectCity.description, objectCity.provinceId };
            string[] paramVal = { iD, name, description, province_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] province_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllCity;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, province_id);
                    }

                }
                else
                {
                    DoInsert(name, description, province_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        private void DoInsert(string[] name, string[] description, string[] province_id)
        {
            string url =  GlobalVariation.httpRoot + urlCreate;
            string[] paramName = { objectCity.cityId, objectCity.cityName, objectCity.description, objectCity.provinceId };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], province_id[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Serialization;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Country2
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
     [System.Web.Script.Services.ScriptService]
    public class Country2 : System.Web.Services.WebService
    {
        private Models.Country objectCountry = new Models.Country();
        private const string updateCountry = "/wbupdateCountry";
        private const string createCountry = "/wbcreateCountry";
        private const string viewAllCountry = "/wbviewAllCountry";
        private const string viewCountryNotById = "/wbviewCountryNotById";
        private common.dataAccess dataAccess = new common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string VerifyRelationToDelete(string itemId,string[] arrIdValidationName,string[] arrTableValidationName)
        {
            try {
                //Do something here.
                string url = string.Empty;
                for (int i = 0; i < arrIdValidationName.Length; i++)
                {
                    url = "/wbget-" + arrTableValidationName[i] + "-By-" + arrIdValidationName[i];
                    string url2 = GlobalVariation.httpRoot + url;
                    string strNameExist = string.Empty;
                    string[] paramName = { arrIdValidationName[i] };
                    string[] paramVal = { itemId };
                    DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                    if (areaDataTable != null)
                    {
                        return arrTableValidationName[i];
                    }
                }
                //ready to delete
                return "#200#";
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Country[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.Country[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count/int.Parse(pagesize))-1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Country> dataList = new List<Models.Country>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize ; i++)
            {
                Models.Country item = new Models.Country();
                item.countryId = table.Rows[j]["country_id"].ToString();
                item.countryName = table.Rows[j]["country_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.currency = table.Rows[j]["currency"].ToString();
                item.timeOut = table.Rows[j]["time_out"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Country item1 = new Models.Country();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string currency)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + viewCountryNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectCountry.countryId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, currency);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, currency);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string currency)
        {
            string url = GlobalVariation.httpRoot + updateCountry;
            string[] paramName = { objectCountry.countryId, objectCountry.countryName, objectCountry.description, objectCountry.currency };
            string[] paramVal = { iD, name, description, currency };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string UpdateSession(string[] iD, string[] timeout)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.updateMobileSessionSetting;
                string[] paramName = { objectCountry.countryId, objectCountry.timeOut};
                for (int i = 0; i < iD.Length; i++)
                {
                    string[] paramVal = { iD[i], timeout[i] };
                    dataAccess.HttpPost(url, paramName, paramVal);
                }
                return "#200#";
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] currency)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, currency);
                    }

                }
                else
                {
                    DoInsert(name, description, currency);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] description, string[] currency)
        {
            string url = GlobalVariation.httpRoot + createCountry;
            string[] paramName = { objectCountry.countryId, objectCountry.countryName, objectCountry.description, objectCountry.currency };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], currency[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
            }
        }
    }
}

using shoppana.common;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for DashBoard
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class DashBoard : System.Web.Services.WebService
    {
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.DashBoard[] LoadData(string todate, string country, string area)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllDashBoard;
                var dt = dataAccess.HttpGet(url);
                if (dt == null) return null;
                dt = GetDashBoard(dt);

                //Filter data for only 8 Week from the current.
                if (dt != null)
                { 
                    var rows = dt.AsEnumerable().Where(row => row.Field<DateTime?>("sales_date") >= DateTime.Now.AddDays(-60))
                          .OrderBy(row => row.Field<String>("category_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(country) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("country_id") == country)
                      .OrderBy(row => row.Field<String>("category_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(area) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("area_id") == area)
                      .OrderBy(row => row.Field<String>("category_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }
                //End Filter data for only 8 Week from the current.

                if (dt != null)
                {
                    DataView view = new DataView(dt);
                    DataTable distinctCategory = view.ToTable(true, "category_id", "category_name");
                  
                    string categoryName = string.Empty;
                    string categoryId = string.Empty;
                    for (int i = 0; i < distinctCategory.Rows.Count; i++)
                    {
                        if (!string.IsNullOrEmpty(distinctCategory.Rows[i]["category_name"].ToString()))
                        {
                            categoryName += distinctCategory.Rows[i]["category_name"].ToString() + "#";
                            categoryId += distinctCategory.Rows[i]["category_id"].ToString() + "#";
                        }
                    }
                   
                    //get qty of panasonic
                    Utilities objUtility = new Utilities();
                    categoryId = objUtility.getUnicodeString(categoryId);
                    string s1 = string.Empty;
                    string s2 = string.Empty;
                    //0: code for panasonic
                    //if (!string.IsNullOrEmpty(categoryId))
                    //{
                        s1 = getQtyofPanasonic(categoryId, dt, 0);// Case for panasonic sales.
                        s2 = getQtyofPanasonic(categoryId, dt, 1);// Case for others.
                    //}
                    // return result.
                    //get category name.
                    categoryName = objUtility.getUnicodeString(categoryName);
                    string weeks = "week1#week2#week3#week4#week5#week6#week7#week8";
                    weeks = objUtility.getFormatWeeks();
                    return arrayofObjectItem(categoryName, s1,s2,weeks);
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
        
        private string getQtyofPanasonic(string categoryId, DataTable dt,int typeQty)
        {
            string[] categoryIdArry={};
            if (!string.IsNullOrEmpty(categoryId))
            {
                categoryIdArry = categoryId.Substring(0, categoryId.Length - 1).Split('#');
            }
            DataRow[] dataRowsArray = null;
            string categoryQty=string.Empty;
            foreach (string itemId in categoryIdArry)//Loop for category.one category like [qty_w1,qty_w2,....qty_w8]
            {
                string categoryItemQty = string.Empty;// "[";
                Utilities objUtilities = new Utilities();
                int lastDays = objUtilities.getDays();
                int firstDays = 0;

                for (int week = 0; week < 8; week++)//Loop for week.
                {
                    int qty=0;
                    if (typeQty.Equals(0))
                    {
                        dataRowsArray = dt.Select("brand_id='0' and sales_date >= #" + DateTime.Now.AddDays(-(lastDays+1)) + "# AND sales_date <= #" + DateTime.Now.AddDays(-firstDays) + "# and category_id='" + itemId + "'");
                    }
                    else
                    {
                        dataRowsArray = dt.Select("brand_id <> '0' and sales_date >= #" + DateTime.Now.AddDays(-(lastDays+1)) + "# AND sales_date <= #" + DateTime.Now.AddDays(-firstDays) + "# and category_id='" + itemId + "'");
                    }
                    foreach (DataRow rows in dataRowsArray)//Loop for qty
                    {
                        if(!string.IsNullOrEmpty(rows["qty"].ToString()))
                        {
                            qty += Convert.ToInt32(rows["qty"].ToString());
                        }
                    }

                    firstDays = lastDays + 1;
                    lastDays += 7;
                    categoryItemQty = "," + qty+ categoryItemQty;
                 }
                categoryItemQty = categoryItemQty.Substring(1, categoryItemQty.Length - 1);// +"]";
                categoryQty = categoryQty + "#" + categoryItemQty;
            }
            categoryQty = categoryQty.Substring(1, categoryQty.Length-1);
            //categoryQty = "[" + categoryQty + "]";
            return categoryQty;
        }

        private static DataTable GetDashBoard(DataTable dt)
        {
            // Create sample Customers table, in order
            // to demonstrate the behavior of the DataTableReader.
            DataTable table = new DataTable();
            table.Columns.Add("country_id", typeof(string));
            table.Columns.Add("country_name", typeof(string));
            table.Columns.Add("area_id", typeof(string));
            table.Columns.Add("area_name", typeof(string));

            table.Columns.Add("transaction_id", typeof(string));
            table.Columns.Add("sales_date", typeof(DateTime));
            table.Columns.Add("qty", typeof(string));
            table.Columns.Add("brand_id", typeof(string));
            table.Columns.Add("brand_name", typeof(string));
            
            table.Columns.Add("category_id", typeof(string));
            table.Columns.Add("category_name", typeof(string));

            foreach (DataRow row in dt.Rows)
            {
                if (!string.IsNullOrEmpty(row["category1_id"].ToString()))
                {
                    DataRow rowAdd;
                    rowAdd = table.NewRow();
                    rowAdd["country_id"] = row["country_id"];
                    rowAdd["country_name"] = row["country_name"];
                    rowAdd["area_id"] = row["area_id"];
                    rowAdd["area_name"] = row["area_name"];

                    rowAdd["transaction_id"] = row["transaction_id"];
                    rowAdd["sales_date"] = (string.IsNullOrEmpty(row["sales_date"].ToString())) ? DateTime.Now.AddYears(-100) : DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture);
                    rowAdd["qty"] = row["qty"];
                    rowAdd["brand_id"] = row["brand_id"];
                    rowAdd["brand_name"] = row["brand_name"];

                    rowAdd["category_id"] = row["category1_id"];
                    rowAdd["category_name"] = row["category1_name"];

                    table.Rows.Add(rowAdd);
                }

                if (!string.IsNullOrEmpty(row["category2_id"].ToString()))
                {
                    DataRow rowAdd;
                    rowAdd = table.NewRow();

                    rowAdd["country_id"] = row["country_id"];
                    rowAdd["country_name"] = row["country_name"];
                    rowAdd["area_id"] = row["area_id"];
                    rowAdd["area_name"] = row["area_name"];

                    rowAdd["transaction_id"] = row["transaction_id"];
                    rowAdd["sales_date"] = (string.IsNullOrEmpty(row["sales_date"].ToString())) ? DateTime.Now.AddYears(-100) : DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture);
                    rowAdd["qty"] = row["qty"];
                    rowAdd["brand_id"] = row["brand_id"];
                    rowAdd["brand_name"] = row["brand_name"];

                    rowAdd["category_id"] = row["category2_id"];
                    rowAdd["category_name"] = row["category2_name"];
                    table.Rows.Add(rowAdd);
                }
            }

            return table;
        }

        public Models.DashBoard[] arrayofObjectItem(string categoryName, string s1, string s2, string weeks)
        {
            
            List<Models.DashBoard> dataList = new List<Models.DashBoard>();
            Models.DashBoard item = new Models.DashBoard();
            item.category1_name = categoryName;
            item.brand_name = s1;
            item.brand_id = s2;
            item.weeks = weeks;
            dataList.Add(item);
            return dataList.ToArray();
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Dealer
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Dealer : System.Web.Services.WebService
    {
        private Models.Dealer objectDealer = new Models.Dealer();
        private const string updateDealer = "/wbupdateDealer";
        private const string createDealer = "/wbcreateDealer";
        private const string viewDealerNotById = "/wbviewDealerNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Dealer[] getDropdownlist(string channelId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewDealerByChannel;
                string[] paramName = { objectDealer.channelId };
                string[] paramVal = { channelId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    List<Models.Dealer> dataList = new List<Models.Dealer>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Dealer item = new Models.Dealer();
                        item.dealerId = dataTable.Rows[i]["dealer_id"].ToString();
                        item.dealerName = dataTable.Rows[i]["dealer_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Dealer[] LoadData(string startpage, string currentpageindex, string pagesize, string channel)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllDealer;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (!string.IsNullOrEmpty(channel))
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("channel_id") == channel)
                      .OrderByDescending(row => row.Field<String>("dealer_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage, currentpageindex, pagesize);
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

        public Models.Dealer[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Dealer> dataList = new List<Models.Dealer>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Dealer item = new Models.Dealer();
                item.dealerId = table.Rows[j]["dealer_id"].ToString();
                item.dealerName = table.Rows[j]["dealer_name"].ToString();
                item.channelId = table.Rows[j]["channel_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                dataList.Add(item);
                j += 1;
            }
            Models.Dealer item1 = new Models.Dealer();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);
            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string UpdateDealer(string iD, string name, string description, string channel_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewDealerNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectDealer.dealerId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdatet(iD, name, description, channel_id);
                    }

                }
                else
                {
                    DoUpdatet(iD, name, description, channel_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdatet(string iD, string name, string description, string channel_id)
        {
            string url =  GlobalVariation.httpRoot + updateDealer;
            string[] paramName = { objectDealer.dealerId, objectDealer.dealerName, objectDealer.description, objectDealer.channelId };
            string[] paramVal = { iD, name, description, channel_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string InsertDealer(string[] name, string[] description, string[] channel_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllDealer;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, channel_id);
                    }

                }
                else
                {
                    DoInsert(name, description, channel_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        private void DoInsert(string[] name, string[] description, string[] channel_id)
        {
            string url =  GlobalVariation.httpRoot + createDealer;
            string[] paramName = { objectDealer.dealerId, objectDealer.dealerName, objectDealer.description, objectDealer.channelId };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], channel_id[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Interestedfeature
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Interestedfeature : System.Web.Services.WebService
    {
        private Models.Interestedfeature objectinterestedfeature = new Models.Interestedfeature();
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Interestedfeature[] getDropdownlist(string categoryId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewinterestedfeatureBycategory;
                string[] paramName = { objectinterestedfeature.categoryId };
                string[] paramVal = { categoryId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    List<Models.Interestedfeature> dataList = new List<Models.Interestedfeature>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Interestedfeature item = new Models.Interestedfeature();
                        item.interestedfeatureId = dataTable.Rows[i]["interested_feature_id"].ToString();
                        item.interestedfeatureName = dataTable.Rows[i]["name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Interestedfeature[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllinterestedfeature;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.Interestedfeature[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Interestedfeature> dataList = new List<Models.Interestedfeature>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Interestedfeature item = new Models.Interestedfeature();
                item.interestedfeatureId = table.Rows[j]["interested_feature_id"].ToString();
                item.interestedfeatureName = table.Rows[j]["name"].ToString();
                item.description = table.Rows[j]["description"].ToString();

                if (table.Columns.Contains("category_name").Equals(true))
                { item.categoryId = table.Rows[j]["category_name"].ToString(); }
                else
                {
                    item.categoryId = "";
                }
                dataList.Add(item);
                j += 1;
            }

            Models.Interestedfeature item1 = new Models.Interestedfeature();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string category_id)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewinterestedfeatureNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectinterestedfeature.interestedfeatureId };
                string[] paramVal = { iD };
                DataTable categoryDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (categoryDataTable != null)
                {
                    foreach (DataRow rows in categoryDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, category_id);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, category_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string category_id)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.updateInterestedfeature;
            string[] paramName = { objectinterestedfeature.interestedfeatureId, objectinterestedfeature.interestedfeatureName, objectinterestedfeature.description, objectinterestedfeature.categoryId };
            string[] paramVal = { iD, name, description, category_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] category_id)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllinterestedfeature;
                string strNameExist = string.Empty;
                DataTable categoryDataTable = dataAccess.HttpGet(url2);
                if (categoryDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in categoryDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, category_id);
                    }

                }
                else
                {
                    DoInsert(name, description, category_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        private void DoInsert(string[] name, string[] description, string[] category_id)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.createInterestedfeature;
            string[] paramName = { objectinterestedfeature.interestedfeatureName };
            string itemInfor = "{" + '"' + "interestedfeatures" + '"' + ": [";
            for (int i = 0; i < name.Length; i++)
            {
                itemInfor +=
                "{" +
                  '"' + "name" + '"' + ':' + '"' + name[i] + '"' + ',' +
                  '"' + "description" + '"' + ':' + '"' + description[i] + '"' + ',' +
                  '"' + "categoryId" + '"' + ':' + '"' + category_id[i] + '"' +
                "},";
            }
            itemInfor = itemInfor.Substring(0, itemInfor.Length - 1);
            itemInfor += "]}";
            string[] paramVal = { itemInfor };
            DataTable dt = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
        }
    }
}

using shoppana.Models;
using System;
using System.Collections.Generic;
using System.Web.Script.Services;
using System.Web.Services;
using System.Data;
using shoppana.common;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Language
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Language : System.Web.Services.WebService
    {
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Language[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + "/wb-view-all-language";
                var dataTable = dataAccess.HttpGet(url);
                DataTable outputTable = new DataTable();
                if (dataTable != null)
                {
                    outputTable.Columns.Add("keyword", typeof(string));
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        outputTable.Columns.Add(dataTable.Rows[i]["name"].ToString(), typeof(string));
                    }

                    string cols = string.Empty;
                    for (int i = 0; i < dataTable.Columns.Count - 1; i++)
                    {
                        cols = dataTable.Columns[i].ColumnName;
                        if (cols != "id" && cols != "name")
                        {
                            DataRow newRow = outputTable.NewRow();
                            newRow["keyword"] = cols;
                            for (int j = 0; j < dataTable.Rows.Count; j++)
                            {
                                newRow[j + 1] = dataTable.Rows[j][cols].ToString();
                            }
                            outputTable.Rows.Add(newRow);
                        }
                    }
                }
                else
                {
                    return null;
                }

                if (outputTable != null)
                {
                    return arrayofObjectItem(outputTable, startpage, currentpageindex, pagesize);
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

        public Models.Language[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Language> dataList = new List<Models.Language>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Language item = new Models.Language();
                item.keyword = table.Rows[j][0].ToString();
                for (int col = 1; col < table.Columns.Count; col++)
                {
                    if (col == 1)
                    {
                        item.value = table.Rows[j][col].ToString();
                    }
                    if (col == 2)
                    {
                        item.value1 = table.Rows[j][col].ToString();
                    }
                    if (col == 3)
                    {
                        item.value2 = table.Rows[j][col].ToString();
                    }
                    if (col == 4)
                    {
                        item.value3 = table.Rows[j][col].ToString();
                    }
                    if (col == 5)
                    {
                        item.value4 = table.Rows[j][col].ToString();
                    }
                    if (col == 6)
                    {
                        item.value5 = table.Rows[j][col].ToString();
                    }
                    if (col == 7)
                    {
                        item.value6 = table.Rows[j][col].ToString();
                    }
                    if (col == 8)
                    {
                        item.value7 = table.Rows[j][col].ToString();
                    }
                    if (col == 9)
                    {
                        item.value8 = table.Rows[j][col].ToString();
                    }
                    if (col == 10)
                    {
                        item.value9 = table.Rows[j][col].ToString();
                    }
                    if (col == 11)
                    {
                        item.value10 = table.Rows[j][col].ToString();
                    }
                    if (col == 12)
                    {
                        item.value11 = table.Rows[j][col].ToString();
                    }
                    if (col == 13)
                    {
                        item.value12 = table.Rows[j][col].ToString();
                    }
                }
                dataList.Add(item);
                j += 1;
            }

            Models.Language item1 = new Models.Language();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 49)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 50;
            }
            dataList.Add(item1);
            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] keyword, string[] value,string filename)
        {
            try
            {
                //check existed filename?
                string url = GlobalVariation.httpRoot + "/wb-get-filename-language";
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    foreach(DataRow row in dataTable.Rows)
                    {
                        if (row["filename"].Equals(filename.Split('.')[0]))
                            return row["filename"].ToString();
                    }
                }
                string language = string.Empty;
                language = formatXmlLanguage(keyword, value, filename);
                url = GlobalVariation.httpRoot + "/wb-create-language";
                string[] paramName = { "language" };
                string[] paramVal = { language };
                dataAccess.HttpPost(url, paramName, paramVal);
                return "#200#";
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private string formatXmlLanguage(string[] keyword, string[] value, string filename)
        {
            string language = "<language id='" + filename.Substring(0, 2).ToLower() + "' name='"+ filename.Split('.')[0]+"'>";
            if (keyword.Length > 0)
            {
                for (int i = 0; i < keyword.Length; i++)
                {
                    language += "<" + keyword[i] + ">";
                    language += value[i];
                    language += "</" + keyword[i] + ">";
                }
            }
            language += "</language>";
            return language;
        }
    }
}

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;
using System.IO;
using shoppana.common;
using System.Data;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Login
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Login : System.Web.Services.WebService
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string CheckLogin(string idUser, string password)
        {
            try
            {
                //GeneratePermission();
                //Get PermissionId from userpv table.
                GetPermissionId(idUser, password);
                return "success";
            }
            catch (Exception ex)
            {
                return "error";
            }
        }

        private void GetPermissionId(string idUser, string password)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.getPermissionUserWebById;
            string[] paramName = { "user_id" };
            string[] paramVal = { idUser };
            DataTable viewDataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
            if (viewDataTable != null)
            {
                Session["PermissionId"] = viewDataTable.Rows[0]["permission_id"].ToString();
            }
            else
            {
                Session["PermissionId"] = null;
            }
        }

        private void GeneratePermission()
        {
            string mydocpath = Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments);
            string text = "<ul class='menu'>" +
                         "<li><a href='/home'><span>Dashboard</span></a></li> " +
                         "<li>" +
                             "<a><span>Master Maintenance</span><i class='tmt_icon tmt_arrow right icon_content_menu'></i></a>" +
                             "<ul class='haschild'>" +
                                "<li class='arrow_top'></li>" +
                                "<li class='item_parent'>" +
                                    "<a href='/area'>Area</a>" +
                                "</li>" +
                                "<li class='item_parent'>" +
                                    "<a href='/Province'>Province</a>" +
                                "</li>" +
                             "</ul>" +
                          "</li></ul>";
            // WriteAllText creates a file, writes the specified string to the file,
            // and then closes the file.You do NOT need to call Flush() or Close().
            File.WriteAllText(@"~/Views/Shared/_Menu.cshtml", text);
        }
    }
}

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Menu
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Menu : System.Web.Services.WebService
    {

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string functionId, string permissionName, string description)
        {
            try
            {
                return "<ul class='menu'>"+
                         "<li><a href='/home'><span>Dashboard</span></a></li> "+
                         "<li>"+
                             "<a href='javascript:void(0);'><span>Master Maintenance</span><i class='tmt_icon tmt_arrow right icon_content_menu'></i></a>"+
                             "<ul class='haschild'>"+
                                "<li class='arrow_top'></li>"+
                                "<li class='item_parent'>"+
                                    "<a href='/area'>Area</a>"+
                                "</li>"+
                                "<li class='item_parent'>"+
                                    "<a href='/Province'>Province</a>"+
                                "</li>"+
                             "</ul>"+
                          "</li></ul>";
            }
            catch (Exception ex)
            {
                return "error";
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for MobileSessionSetting
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class MobileSessionSetting : System.Web.Services.WebService
    {
        private Models.Country objectCountry = new Models.Country();
        private common.dataAccess dataAccess = new common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Country[] LoadData(string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllCountry;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, currentpageindex, pagesize);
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

        public Models.Country[] arrayofObjectItem(DataTable table, string currentpageindex, string pagesize)
        {
            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Country> dataList = new List<Models.Country>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Country item = new Models.Country();
                item.countryId = table.Rows[j]["country_id"].ToString();
                item.countryName = table.Rows[j]["country_name"].ToString();
                item.timeOut= table.Rows[j]["time_out"].ToString();
                dataList.Add(item);
                j += 1;
            }
            return dataList.ToArray();
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Model
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Model : System.Web.Services.WebService
    {
        private Models.Model objectModel = new Models.Model();
        private const string UpdateModel = "/wb_UpdateHierarchyAndModel";
        private const string UpdateHierarchy = "/wb_UpdateHierarchy";
        private const string createModel = "/wb_createModel";
        private const string createCategoryHierarchy = "/wb_createCategoryHierarchy";
        private const string viewModelNotById = "/wb_viewModelNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();
        
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Model[] getDropdownlist(string category)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getCategory2ByCategory1;
                string[] paramName = { objectModel.category1 };
                string[] paramVal = { category };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    List<Models.Model> dataList = new List<Models.Model>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Model item = new Models.Model();
                        item.category2 = dataTable.Rows[i]["category2_id"].ToString();
                        item.modelName = dataTable.Rows[i]["category2_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Model[] getDropdownlistAllCategory2(string category)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getAllCategory2InHierarchy;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    List<Models.Model> dataList = new List<Models.Model>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Model item = new Models.Model();
                        item.category2 = dataTable.Rows[i]["category2_id"].ToString();
                        item.modelName = dataTable.Rows[i]["category2_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Model[] LoadData(string startpage, string currentpageindex, string pagesize, string country, string category1, string category2)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewJoinModelCategory;
                var dataTable = dataAccess.HttpGet(url);

                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (country != string.Empty)
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("country_id") == country)
                      .OrderByDescending(row => row.Field<String>("model_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (category1 != string.Empty && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("category_id1") == category1)
                      .OrderByDescending(row => row.Field<String>("model_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (category2 != string.Empty && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("category_id2") == category2)
                      .OrderByDescending(row => row.Field<String>("model_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }


                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage, currentpageindex, pagesize);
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

        public Models.Model[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Model> dataList = new List<Models.Model>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Model item = new Models.Model();
                item.modelId = table.Rows[j]["model_id"].ToString();
                item.categoryHierarchy = table.Rows[j]["category_hierarchy_id"].ToString();
                item.modelName = table.Rows[j]["model_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.category1 = table.Rows[j]["category_name1"].ToString();
                item.category2 = table.Rows[j]["category_name2"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Model item1 = new Models.Model();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string categoryHierarchyId,string category1Id, string category2Id, string category3Id,string[] countries)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewModelNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectModel.modelId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, categoryHierarchyId, category1Id, category2Id, category3Id,countries);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, categoryHierarchyId, category1Id, category2Id, category3Id,countries);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string categoryHierarchyId, string category1Id, string category2Id, string category3Id, string[] countries)
        {
            //update model table.
            string url = GlobalVariation.httpRoot + UpdateModel;
            string[] paramName = {objectModel.modelId, objectModel.modelName, objectModel.description, objectModel.categoryHierarchy, objectModel.category1, objectModel.category2, objectModel.category3 };
            string[] paramVal = {iD, name, description, categoryHierarchyId, category1Id, category2Id, category3Id };
            dataAccess.HttpPost(url, paramName, paramVal);
            //update country_model table
            //step1: delete old data in country_model 
            string urlDelete = GlobalVariation.httpRoot + GlobalVariation.deleteModelCountry;
            string[] paramName2 = { objectModel.modelId};
            string[] paramVal2 = { iD };
            dataAccess.HttpPost(urlDelete, paramName, paramVal);
            //step2: insert new data into country_model table.
            var arrcountry = countries[0].Split(',');
            string[] paramName3 = { "country_model_id",  "model_id", "country_id" };
            string url3 = GlobalVariation.httpRoot + GlobalVariation.insertCountryModel;
             for (int j = 0; j < arrcountry.Length; j++)
             {
                 string[] paramVal3 = { Guid.NewGuid().ToString(), iD, arrcountry[j] };
                 dataAccess.HttpPost(url3, paramName3, paramVal3);
             }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] category1Id, string[] category2Id, string[] category3Id, string[] countryId)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllModel;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, category1Id, category2Id, category3Id, countryId);
                    }

                }
                else
                {
                    DoInsert(name, description, category1Id, category2Id, category3Id, countryId);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] description, string[] category1Id, string[] category2Id, string[] category3Id, string[] countryId)
        {

            string urlcreateModel =  GlobalVariation.httpRoot + createModel;
            string url3 = GlobalVariation.httpRoot + GlobalVariation.insertCountryModel;
            string categoryHierarchyId = string.Empty;
            string modelID=string.Empty;
            string[] paramName = { objectModel.modelId, objectModel.modelName, objectModel.description, objectModel.categoryHierarchy };

            for (int i = 0; i < name.Length; i++)
            {
                //insert CategoryHierarchy talbe.
                //if exitsed category1 and category2 then return categoryHierarchyId.
                categoryHierarchyId = getHierarchyId(category1Id[i], category2Id[i]);
                modelID = Guid.NewGuid().ToString();
                //insert Model table
                string[] paramVal = { modelID, name[i], description[i], categoryHierarchyId };
                dataAccess.HttpPost(urlcreateModel, paramName, paramVal);

                //Insert Into country_model table for set relationship many to many.
                var arrcountry_id = countryId[i].Split(',');
                for (int j = 0; j < arrcountry_id.Length; j++)
                {
                    var country_model_id = Guid.NewGuid().ToString();
                    string[] paramName3 = { "country_model_id", "country_id", "model_id" };
                    string[] paramVal3 = { country_model_id, arrcountry_id[j], modelID };
                    dataAccess.HttpPost(url3, paramName3, paramVal3);
                }
            }
        }

        private string getHierarchyId(string category1Id, string category2Id)
        {
            string url = GlobalVariation.httpRoot+ "/getHierarchyByCategory1and2";
            string[] paramName2 = { objectModel.category1, objectModel.category2 };
            string[] paramVal2 = { category1Id, category2Id };
            DataTable dt= dataAccess.HttpPostReturnDataTable(url, paramName2, paramVal2);
            if (dt != null)
            {
                return dt.Rows[0]["category_hierarchy_id"].ToString();
            }
            else
            {
                url=GlobalVariation.httpRoot+ "/wbcreateCategoryHierarchy";
                string HierarchyId=Guid.NewGuid().ToString();
                string[] paramName3 = { objectModel.categoryHierarchy,objectModel.category1, objectModel.category2 };
                string[] paramVal3 = { HierarchyId,category1Id, category2Id };
                dataAccess.HttpPost(url, paramName3, paramVal3);
                //
                return HierarchyId;
            }
        }
    }
}

using shoppana.common;
using System;
using System.Data;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Permission
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Permission : System.Web.Services.WebService
    {

        private Models.Permission objectPermission = new Models.Permission();
        private const string urlUpdate = "/wbUpdatePermission";
        private const string urlCreate = "/wbcreatePermission";
        private const string viewAllPermission = "/wbviewAllPermission";
        private const string viewPermissionNotById = "/wbviewPermissionNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string[] functionId,string iD, string permissionName, string description)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewPermissionNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectPermission.permissionId };
                string[] paramVal = { iD };
                DataTable permissionDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (permissionDataTable != null)
                {
                    foreach (DataRow rows in permissionDataTable.Rows)
                    {
                        if (permissionName.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += permissionName.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(functionId, iD, permissionName, description);
                    }

                }
                else
                {
                    DoUpdate(functionId, iD, permissionName, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string[] functionId, string iD, string permissionName, string description)
        {
            //update permission table
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectPermission.permissionId, objectPermission.permissionName, objectPermission.description};
            string[] paramVal = { iD, permissionName, description };
            dataAccess.HttpPost(url, paramName, paramVal);
            //update function_permission table here.
            //step one: Delete old data in function_permission table.
            //step two: Insert new data into functions_permission table.
            //step one:
            url = GlobalVariation.httpRoot + GlobalVariation.deleteFunction_Permission;
            string[] paramName2 = { objectPermission.permissionId};
            string[] paramVal2 = { iD };
            dataAccess.HttpPost(url, paramName2, paramVal2);
            //step two:
            var urlInsertfunction_permission = "/wbinsertFunctionPermission";
            url = GlobalVariation.httpRoot + urlInsertfunction_permission;
            string[] paramName3 = { objectPermission.permissionId, "function_id" };
            for (int i = 0; i < functionId.Length; i++)
            {
                string[] paramVal3 = { iD, functionId[i] };
                dataAccess.HttpPost(url, paramName3, paramVal3);
            }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] functionId, string permissionName, string description)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllPermission;
                string strNameExist = string.Empty;
                DataTable permissionDataTable = dataAccess.HttpGet(url2);
                if (permissionDataTable != null)
                {
                    for (int i = 0; i < functionId.Length; i++)
                    {
                        foreach (DataRow rows in permissionDataTable.Rows)
                        {
                            if (permissionName.ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += strNameExist.ToString().Trim() + "#";
                                return strNameExist;
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(functionId, permissionName, description);
                    }

                }
                else
                {
                    DoInsert(functionId, permissionName, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        private void DoInsert(string[] functionId, string permissionName, string description)
        {
            //Do insert permission table
            string url =  GlobalVariation.httpRoot + urlCreate;
            string permissionId = Guid.NewGuid().ToString();
            string[] paramName = { objectPermission.permissionId, objectPermission.permissionName, objectPermission.description};
            string[] paramVal = { permissionId, permissionName, description };
            dataAccess.HttpPost(url, paramName, paramVal);
            //Do insert function_permission table here.
            var urlInsertfunction_permission = "/wbinsertFunctionPermission";
            url =  GlobalVariation.httpRoot + urlInsertfunction_permission;
            string[] paramName2 = { objectPermission.permissionId, "function_id" };
            for (int i = 0; i < functionId.Length; i++)
            {
                string[] paramVal2 = { permissionId, functionId[i] };
                dataAccess.HttpPost(url, paramName2, paramVal2);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Province
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Province : System.Web.Services.WebService
    {
        private Models.Province objectProvince = new Models.Province();
        private const string urlUpdate = "/wbUpdateProvince";
        private const string urlCreate = "/wbcreateProvince";
        private const string viewProvinceNotById = "/wbviewProvinceNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Province[] getDropdownlist(string areaId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewProvinceByArea;
                string[] paramName = { objectProvince.areaId};
                string[] paramVal = { areaId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    List<Models.Province> dataList = new List<Models.Province>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Province item = new Models.Province();
                        item.provinceId = dataTable.Rows[i]["province_id"].ToString();
                        item.provinceName = dataTable.Rows[i]["province_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Province[] LoadData(string startpage,string currentpageindex, string pagesize,string country, string area)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllProvince;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();
            
                if (!string.IsNullOrEmpty(country))
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("country_id") == country)
                      .OrderByDescending(row => row.Field<String>("province_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(area) && dt !=null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("area_id") == area)
                      .OrderByDescending(row => row.Field<String>("province_name"));
                      dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    return arrayofObjectItem(dt,startpage ,currentpageindex, pagesize);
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

        public Models.Province[] arrayofObjectItem(DataTable table,string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Province> dataList = new List<Models.Province>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Province item = new Models.Province();
                item.provinceId= table.Rows[j]["province_id"].ToString();
                item.provinceName = table.Rows[j]["province_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.areaId = table.Rows[j]["area_name"].ToString();
                item.countryId= table.Rows[j]["country_name"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Province item1 = new Models.Province();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string area_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + viewProvinceNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectProvince.provinceId};
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, area_id);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, area_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string area_id)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectProvince.provinceId, objectProvince.provinceName, objectProvince.description, objectProvince.areaId };
            string[] paramVal = { iD, name, description, area_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] area_id)
        {
            try
            {
                string url2 =  GlobalVariation.httpRoot + GlobalVariation.viewAllProvince;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, area_id);
                    }

                }
                else
                {
                    DoInsert(name, description, area_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }
        private void DoInsert(string[] name, string[] description, string[] area_id)
        {
            string url =  GlobalVariation.httpRoot + urlCreate;
            string[] paramName = { objectProvince.provinceId, objectProvince.provinceName, objectProvince.description, objectProvince.areaId };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], area_id[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for PurchaseReason
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class PurchaseReason : System.Web.Services.WebService
    {
        private Models.PurchaseReason objectPurchaseReason = new Models.PurchaseReason();
        private const string updatePurchaseReason = "/wbupdate-Purchase-Reason";
        private const string createPurchaseReason = "/wbcreate-Purchase-Reason";
        private const string viewAllPurchaseReason = "/wbviewAllPurchaseReason";
        private const string viewPurchaseReasonNotById = "/wbview-Purchase-Reason-Not-By-Id";
        private common.dataAccess dataAccess = new common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.PurchaseReason[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllPurchaseReason;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.PurchaseReason[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.PurchaseReason> dataList = new List<Models.PurchaseReason>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.PurchaseReason item = new Models.PurchaseReason();
                item.purchaseReasonId = table.Rows[j]["purchase_reason_id"].ToString();
                item.purchaseReasonName = table.Rows[j]["name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.PurchaseReason item1 = new Models.PurchaseReason();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + viewPurchaseReasonNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectPurchaseReason.purchaseReasonId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description)
        {
            string url = GlobalVariation.httpRoot + updatePurchaseReason;
            string[] paramName = { objectPurchaseReason.purchaseReasonId, objectPurchaseReason.purchaseReasonName, objectPurchaseReason.description };
            string[] paramVal = { iD, name, description };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllPurchaseReason;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(url2);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[1].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description);
                    }

                }
                else
                {
                    DoInsert(name, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] description)
        {
            string url = GlobalVariation.httpRoot + createPurchaseReason;
            string[] paramName = { objectPurchaseReason.purchaseReasonName };
            string itemInfor = "{" + '"' + "purchaseReasons" + '"' + ": [";
            for (int i = 0; i < name.Length; i++)
            {
                itemInfor +=
                "{" +
                  '"' + "name" + '"' + ':' + '"' + name[i] + '"' + ',' +
                  '"' + "description" + '"' + ':' + '"' + description[i] + '"' +
                "},";
            }
            itemInfor = itemInfor.Substring(0, itemInfor.Length - 1);
            itemInfor += "]}";
            string[] paramVal = { itemInfor };
            DataTable dt = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
        }
        
    }
}

using OfficeOpenXml;
using OfficeOpenXml.Style;
using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Globalization;
using System.Linq;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Report
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Report : System.Web.Services.WebService
    {
        private dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string area, string province, string city)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getReportBySearch;
                string[] paramName = { "city_id" };
                string[] paramVal = { "bc4dd6df-a77f-4ef5-a99a-acf0010d71ab"};
                //call the rest to delete Level.
                DataTable viewDataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                return "Hello World";
            }
            catch (Exception ex)
            {
                return "";
            }
        }
        //,
        //    string transactiontype, string datefrom, string dateto
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Report[] LoadData(string startpage, string currentpageindex, string pagesize,
            string country, string area, string province, string city, string branch,string shop,
            string channel, string dealer, string model, string brand, string category1,
            string category2, string transactiontype, string promterId, string datefrom, string dateto)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewDrawReport;
                DataTable dt = new DataTable();
                dt= dataAccess.HttpGet(url);
                if (dt == null) return null;
                dt= GetReport(dt);

                if (!string.IsNullOrEmpty(country))
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("country_id") == country)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(area) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("area_id") == area)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(province) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("province_id") == province)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(city) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("city_id") == city)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(branch) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("branch_id") == branch)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(shop) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("shop_id") == shop)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(channel) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("channel_id") == channel)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(dealer) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("dealer_id") == dealer)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(model) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("model_id") == model)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(brand) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("brand_id") == brand)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(category1) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("category1_id") == category1)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(category2) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("category2_id") == category2)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(transactiontype) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("transaction_type_id") == transactiontype)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(promterId) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("promoter_id") == promterId)
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(datefrom) && dt != null)
                {
                    //dt = GetReport(dt, datefrom,"datefrom");
                    var rows = dt.AsEnumerable().Where(row => row.Field<DateTime?>("sales_date") >= DateTime.ParseExact(datefrom.Trim(), "yyyy-MM-dd", CultureInfo.InvariantCulture))
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(dateto) && dt != null)
                {
                    //dt = GetReport(dt, dateto,"dateto");
                    var rows = dt.AsEnumerable().Where(row => row.Field<DateTime?>("sales_date") <= DateTime.ParseExact(dateto.Trim(), "yyyy-MM-dd", CultureInfo.InvariantCulture))
                      .OrderByDescending(row => row.Field<DateTime?>("sales_date"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage, currentpageindex, pagesize);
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

        private static DataTable GetReport(DataTable dt)
        {
            // Create sample Customers table, in order
            // to demonstrate the behavior of the DataTableReader.
            DataTable table = new DataTable();
            table.Columns.Add("country_id", typeof(string));
            table.Columns.Add("area_id", typeof(string));
            table.Columns.Add("province_id", typeof(string));
            table.Columns.Add("city_id", typeof(string));
            
            table.Columns.Add("branch_id", typeof(string));
            table.Columns.Add("shop_id", typeof(string));
            table.Columns.Add("channel_id", typeof(string));
            table.Columns.Add("dealer_id", typeof(string));

            table.Columns.Add("model_id", typeof(string));
            table.Columns.Add("brand_id", typeof(string));
            table.Columns.Add("category1_id", typeof(string));
            table.Columns.Add("category2_id", typeof(string));

            table.Columns.Add("transaction_type_id", typeof(string));
            table.Columns.Add("promoter_id", typeof(string));
            table.Columns.Add("sales_date", typeof(DateTime));
            table.Columns.Add("area_name", typeof(string));

            table.Columns.Add("branch_name", typeof(string));
            table.Columns.Add("channel_name", typeof(string));
            table.Columns.Add("dealer_name", typeof(string));
            table.Columns.Add("shop_name", typeof(string));

            table.Columns.Add("model_name", typeof(string));
            table.Columns.Add("qty", typeof(string));
            table.Columns.Add("price", typeof(string));

            foreach (DataRow row in dt.Rows)
            {
                DataRow rowAdd;
                rowAdd = table.NewRow();

                rowAdd["country_id"] = row["country_id"];
                rowAdd["area_id"] = row["area_id"];
                rowAdd["province_id"] = row["province_id"];
                rowAdd["city_id"] = row["city_id"];

                rowAdd["branch_id"] = row["branch_id"];
                rowAdd["shop_id"] = row["shop_id"];
                rowAdd["channel_id"] = row["channel_id"];
                rowAdd["dealer_id"] = row["dealer_id"];

                rowAdd["model_id"] = row["model_id"];
                rowAdd["brand_id"] = row["brand_id"];
                rowAdd["category1_id"] = row["category1_id"];
                rowAdd["category2_id"] = row["category2_id"];

                rowAdd["transaction_type_id"] = row["transaction_type_id"];
                rowAdd["promoter_id"] = row["promoter_id"];
                //rowAdd["sales_date"] =(string.IsNullOrEmpty(row["sales_date"].ToString())) ? DateTime.Now.AddYears(-100) : DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture);
                rowAdd["sales_date"] = (string.IsNullOrEmpty(row["sales_date"].ToString())) ? DateTime.Now.AddYears(-100) : row["sales_date"];
                rowAdd["area_name"] = row["area_name"];

                rowAdd["branch_name"] = row["branch_name"];
                rowAdd["channel_name"] = row["channel_name"];
                rowAdd["dealer_name"] = row["dealer_name"];
                rowAdd["shop_name"] = row["shop_name"];

                rowAdd["model_name"] = row["model_name"];
                rowAdd["qty"] = row["qty"];
                rowAdd["price"] = row["price"];

                table.Rows.Add(rowAdd);
            }

            return table;
        }

        private static DataTable GetReport(DataTable dt,string dateInput,string typeSelect)
        {
            // Create sample Customers table, in order
            // to demonstrate the behavior of the DataTableReader.
            DataTable table = new DataTable();
            table.Columns.Add("sales_date", typeof(DateTime));
            table.Columns.Add("area_name", typeof(string));
            table.Columns.Add("branch_name", typeof(string));
            table.Columns.Add("channel_name", typeof(string));
            table.Columns.Add("dealer_name", typeof(string));
            table.Columns.Add("shop_name", typeof(string));
            table.Columns.Add("model_name", typeof(string));
            table.Columns.Add("qty", typeof(string));
            table.Columns.Add("price", typeof(string));
            if (typeSelect.Equals("datefrom"))
            {
                foreach (DataRow row in dt.Rows)
                {
                    if (DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture) >= DateTime.ParseExact(dateInput, "dd/MM/yyyy", CultureInfo.InvariantCulture))
                    {
                        DataRow rowAdd;
                        rowAdd = table.NewRow();
                        //rowAdd["sales_date"] = DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture);
                        rowAdd["sales_date"] = row["sales_date"];
                        rowAdd["area_name"] = row["area_name"];
                        rowAdd["branch_name"] = row["branch_name"];
                        rowAdd["channel_name"] = row["channel_name"];
                        rowAdd["dealer_name"] = row["dealer_name"];
                        rowAdd["shop_name"] = row["shop_name"];
                        rowAdd["model_name"] = row["model_name"];
                        rowAdd["qty"] = row["qty"];
                        rowAdd["price"] = row["price"];
                        table.Rows.Add(rowAdd);
                    }
                }
                return table;
            }
            else
            {
                foreach (DataRow row in dt.Rows)
                {
                    if (DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture) <= DateTime.ParseExact(dateInput, "dd/MM/yyyy", CultureInfo.InvariantCulture))
                    {
                        DataRow rowAdd;
                        rowAdd = table.NewRow();
                        //rowAdd["sales_date"] = DateTime.ParseExact(row["sales_date"].ToString(), "dd/MM/yyyy", CultureInfo.InvariantCulture);
                        rowAdd["sales_date"] = row["sales_date"];
                        rowAdd["area_name"] = row["area_name"];
                        rowAdd["branch_name"] = row["branch_name"];
                        rowAdd["channel_name"] = row["channel_name"];
                        rowAdd["dealer_name"] = row["dealer_name"];
                        rowAdd["shop_name"] = row["shop_name"];
                        rowAdd["model_name"] = row["model_name"];
                        rowAdd["qty"] = row["qty"];
                        rowAdd["price"] = row["price"];
                        table.Rows.Add(rowAdd);
                    }
                }
                return table;
            }
            return null;
        }

        public Models.Report[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Report> dataList = new List<Models.Report>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Report item = new Models.Report();
                item.salesDate = table.Rows[j]["sales_date"].ToString().Length > 15 ? table.Rows[j]["sales_date"].ToString().Substring(0, table.Rows[j]["sales_date"].ToString().Length - 11) : table.Rows[j]["sales_date"].ToString();
                item.areaName = table.Rows[j]["area_name"].ToString();
                item.branchName = table.Rows[j]["branch_name"].ToString();
                item.channelName = table.Rows[j]["channel_name"].ToString();
                item.dealerName = table.Rows[j]["dealer_name"].ToString();
                item.shopName = table.Rows[j]["shop_name"].ToString();
                item.modelName = table.Rows[j]["model_name"].ToString();
                item.qty = table.Rows[j]["qty"].ToString();
                item.price = table.Rows[j]["price"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Report item1 = new Models.Report();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 49)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 50;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }
        
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Shop[] LoadShop(string branchId, string dealerId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllShop;
                DataTable dataTable = dataAccess.HttpGet(url);
                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (!string.IsNullOrEmpty(branchId))
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("branch_id") == branchId)
                      .OrderByDescending(row => row.Field<String>("shop_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(dealerId) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("dealer_id") == dealerId)
                      .OrderByDescending(row => row.Field<String>("shop_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    List<Models.Shop> dataList = new List<Models.Shop>();
                    for (int i = 0; i < dt.Rows.Count; i++)
                    {
                        Models.Shop item = new Models.Shop();
                        item.shopId = dt.Rows[i]["shop_id"].ToString();
                        item.shopName = dt.Rows[i]["shop_name"].ToString();
                        item.branchId = dt.Rows[i]["branch_id"].ToString();
                        item.dealerId = dt.Rows[i]["dealer_id"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for SaleTarget
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class SaleTarget : System.Web.Services.WebService
    {

        private Models.SaleTarget objectSaleTarget = new Models.SaleTarget();
        private const string viewCategoryNotById = "/wbviewCategoryNotById";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();
       
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.SaleTarget[] LoadPromoter(string areaId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getListPromoterByArea;
                string[] paramName = { "area_id" };
                string[] paramVal = { areaId };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    DataView view = new DataView(dataTable);
                    DataTable distinctPromoter = view.ToTable(true, "promoter_id", "promoter_name");

                    List<Models.SaleTarget> dataList = new List<Models.SaleTarget>();
                    for (int i = 0; i < distinctPromoter.Rows.Count; i++)
                    {
                        Models.SaleTarget item = new Models.SaleTarget();
                        item.promoterId = distinctPromoter.Rows[i]["promoter_id"].ToString();
                        item.promoterName = distinctPromoter.Rows[i]["promoter_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.SaleTarget[] LoadData(string startpage, string currentpageindex, string pagesize, string country, string area, string promoter, string month)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllSalesTarget;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (!string.IsNullOrEmpty(promoter))
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("user_id") == promoter)
                      .OrderByDescending(row => row.Field<String>("month"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(month) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("month") == month)
                      .OrderByDescending(row => row.Field<String>("month"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage, currentpageindex, pagesize);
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

        public Models.SaleTarget[] arrayofObjectItem(DataTable table,string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.SaleTarget> dataList = new List<Models.SaleTarget>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.SaleTarget item = new Models.SaleTarget();
                item.targetId = table.Rows[j]["sale_target_id"].ToString();
                item.target = table.Rows[j]["target"].ToString();
                item.promoterId = table.Rows[j]["user_id"].ToString();
                item.promoterName = table.Rows[j]["user_name"].ToString();
                item.categoryId = table.Rows[j]["category_id"].ToString();
                item.categoryName = table.Rows[j]["category_name"].ToString();
                item.month = table.Rows[j]["month"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.SaleTarget item1 = new Models.SaleTarget();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 24)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 25;
            }
            dataList.Add(item1);
            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.SaleTarget[] Create(string promoter)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getCategoryByPromoter;
                string[] paramName = { "promoter_id" };
                string[] paramVal = { promoter };
                var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable);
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

        public Models.SaleTarget[] arrayofObjectItem(DataTable table)
        {
                List<Models.SaleTarget> dataList = new List<Models.SaleTarget>();
                foreach (DataRow rows in table.Rows)
                {
                    Models.SaleTarget item = new Models.SaleTarget();
                    //item.saleTargetId = rows["sale_target_id"].ToString();
                    //item.saleTargeName = rows["target"].ToString();
                    //item.promoterId = rows["user_id"].ToString();
                    //item.promoterName = rows["user_name"].ToString();
                    item.categoryId = rows["category_id"].ToString();
                    item.categoryName = rows["category_name"].ToString();
                    //item.month = rows["month"].ToString();
                    dataList.Add(item);
                }
            return dataList.ToArray();
        }
        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string month, string category, string promoter, string target)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + viewCategoryNotById;
                string strNameExist = string.Empty;
                string[] paramName = { objectSaleTarget.categoryId };
                string[] paramVal = { iD };
                DataTable LevelDataTable = dataAccess.HttpPostReturnDataTable(url2, paramName, paramVal);
                if (LevelDataTable != null)
                {
                    foreach (DataRow rows in LevelDataTable.Rows)
                    {
                        //if (month.ToString().Trim().ToLower().Equals(rows["month"].ToString().ToLower().Trim()) &&
                        //        promoter.ToString().Trim().ToLower().Equals(rows["user_id"].ToString().ToLower().Trim()) &&
                        //        category.ToString().Trim().ToLower().Equals(rows["category_id"].ToString().ToLower().Trim()))
                        //{
                        //    strNameExist += month.ToString().Trim() + "#";
                        //}
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, month, category, promoter, target);
                    }

                }
                else
                {
                    DoUpdate(iD, month, category, promoter, target);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string month, string category, string promoter, string target)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.updateSaletarget;
            string[] paramName = { objectSaleTarget.targetId, objectSaleTarget.month, objectSaleTarget.categoryId, objectSaleTarget.promoterId, objectSaleTarget.target };
            string[] paramVal = { iD, month, category, promoter, target};
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] month, string[] category, string[] pormoter, string[] target)
        {
            try
            {
                string url2 = GlobalVariation.httpRoot + GlobalVariation.viewAllSalesTarget;
                string strNameExist = string.Empty;
                DataTable LevelDataTable = dataAccess.HttpGet(url2);
                if (LevelDataTable != null)
                {
                    for (int i = 1; i < target.Length; i++)
                    {
                        foreach (DataRow rows in LevelDataTable.Rows)
                        {
                            if (month[i].ToString().Trim().ToLower().Equals(rows["month"].ToString().ToLower().Trim()) &&
                                pormoter[i].ToString().Trim().ToLower().Equals(rows["user_id"].ToString().ToLower().Trim()) &&
                                category[i].ToString().Trim().ToLower().Equals(rows["category_id"].ToString().ToLower().Trim()))
                            {
                                strNameExist += target[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(month, category, pormoter, target);
                    }

                }
                else
                {
                    DoInsert(month, category, pormoter, target);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] month, string[] category, string[] pormoter, string[] target)
        {
            string url = GlobalVariation.httpRoot + GlobalVariation.insertSaleTarget;
            string[] paramName = { objectSaleTarget.targetId, objectSaleTarget.month, objectSaleTarget.categoryId, objectSaleTarget.promoterId, objectSaleTarget.target};
            for (int i = 0; i < target.Length; i++)
            {
                if (!string.IsNullOrEmpty(pormoter[i]))
                {
                    string[] paramVal = { Guid.NewGuid().ToString(), month[i], category[i], pormoter[i], target[i] };
                    dataAccess.HttpPost(url, paramName, paramVal);
                }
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for Shop
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class Shop : System.Web.Services.WebService
    {

        private Models.Shop objectShop = new Models.Shop();
        private const string urlUpdate = "/wbupdateShop";
        private const string urlInsert = "/wbcreateShop";
        private const string restGetAllShopName = "/wbgetAllShopName";
        private const string getAllShopNameNotLikeId = "/wbgetAllShopNameNotLikeId";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();


        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Shop[] getDropdownlist(string branchId, string dealerId)
        {
            try
            {
                DataTable dataTable1 = null;
                DataTable dataTable2 = null;

               string url1 = GlobalVariation.httpRoot + GlobalVariation.viewShopByBranch;
               string[]  paramName1 = { objectShop.branchId };
               string[]  paramVal1 = { branchId };

               string url2 = GlobalVariation.httpRoot + GlobalVariation.viewShopByDealer;
               string[] paramName2 = { objectShop.dealerId };
               string[] paramVal2 = { dealerId };
                
                if (dealerId.ToString().Equals("") && !branchId.ToString().Equals(""))
                {
                   dataTable1 = dataAccess.HttpPostReturnDataTable(url1, paramName1, paramVal1);
                   if (dataTable1 != null)
                   {
                       List<Models.Shop> dataList = new List<Models.Shop>();
                       for (int i = 0; i < dataTable1.Rows.Count; i++)
                       {
                           Models.Shop item = new Models.Shop();
                           item.shopId = dataTable1.Rows[i]["shop_id"].ToString();
                           item.shopName = dataTable1.Rows[i]["shop_name"].ToString();
                           dataList.Add(item);
                       }
                       return dataList.ToArray();
                   }
                   else
                   {
                       return null;
                   }
                }
                else if (!dealerId.ToString().Equals("") && branchId.ToString().Equals("")){
                    dataTable2 = dataAccess.HttpPostReturnDataTable(url2, paramName2, paramVal2);
                    if (dataTable2 != null)
                    {
                        List<Models.Shop> dataList = new List<Models.Shop>();
                        for (int i = 0; i < dataTable2.Rows.Count; i++)
                        {
                            Models.Shop item = new Models.Shop();
                            item.shopId = dataTable2.Rows[i]["shop_id"].ToString();
                            item.shopName = dataTable2.Rows[i]["shop_name"].ToString();
                            dataList.Add(item);
                        }
                        return dataList.ToArray();
                    }
                    else
                    {
                         return null;
                    }
                }
                else if (!dealerId.ToString().Equals("") && !branchId.ToString().Equals(""))
                {
                    dataTable1 = dataAccess.HttpPostReturnDataTable(url1, paramName1, paramVal1);
                    dataTable2 = dataAccess.HttpPostReturnDataTable(url2, paramName2, paramVal2);
                    if (dataTable1.Rows.Count > 0 && dataTable2.Rows.Count > 0)
                    {
                        if (dataTable1 != null || dataTable2 != null)
                        {
                            List<Models.Shop> dataList = new List<Models.Shop>();
                            for (int i = 0; i < dataTable1.Rows.Count; i++)
                            {
                                for (int j = 0; j < dataTable2.Rows.Count; i++)
                                {
                                    if (dataTable1.Rows[i]["shop_id"].ToString().Equals(dataTable2.Rows[j]["shop_id"].ToString()))
                                    {
                                        Models.Shop item = new Models.Shop();
                                        item.shopId = dataTable2.Rows[i]["shop_id"].ToString();
                                        item.shopName = dataTable2.Rows[i]["shop_name"].ToString();
                                        dataList.Add(item);
                                    }
                                }
                            }
                            return dataList.ToArray();
                        }
                        else
                        {
                            return null;
                        }
                    }
                    else
                    {
                        return null;
                    }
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Shop[] LoadData(string startpage, string currentpageindex, string pagesize, string branch, string dealer)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewJoinShopBranchDealer;
                var dataTable = dataAccess.HttpGet(url);
                
                if (dataTable == null) return null;

                DataTable dt = dataTable.Copy();

                if (!string.IsNullOrEmpty(branch))
                {
                    dt.Clear();
                    var rows = dataTable.AsEnumerable().Where(row => row.Field<String>("branch_id") == branch)
                      .OrderByDescending(row => row.Field<String>("shop_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (!string.IsNullOrEmpty(dealer) && dt != null)
                {
                    var rows = dt.AsEnumerable().Where(row => row.Field<String>("dealer_id") == dealer)
                      .OrderByDescending(row => row.Field<String>("shop_name"));
                    dt = rows.Any() ? rows.CopyToDataTable() : null;
                }

                if (dt != null)
                {
                    return arrayofObjectItem(dt, startpage, currentpageindex, pagesize);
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

        public Models.Shop[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.Shop> dataList = new List<Models.Shop>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.Shop item = new Models.Shop();
                item.shopId = table.Rows[j]["shop_id"].ToString();
                item.shopName = table.Rows[j]["shop_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.branchId = table.Rows[j]["branch_name"].ToString();
                item.dealerId = table.Rows[j]["dealer_name"].ToString();
                dataList.Add(item);
                j += 1;
            }

            Models.Shop item1 = new Models.Shop();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string name, string description, string branch_id, string dealer_id)
        {
            try
            {
                string urlGetAllShopNameNotLikeId =  GlobalVariation.httpRoot + getAllShopNameNotLikeId;
                string strNameExist = string.Empty;
                string[] paramName = { objectShop.shopId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(urlGetAllShopNameNotLikeId, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (name.Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                        {
                            strNameExist += name.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, name, description, branch_id, dealer_id);
                    }

                }
                else
                {
                    DoUpdate(iD, name, description, branch_id, dealer_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string name, string description, string branch_id, string dealer_id)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectShop.shopId, objectShop.shopName, objectShop.description, objectShop.branchId,objectShop.dealerId };
            string[] paramVal = { iD, name, description, branch_id, dealer_id };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] name, string[] description, string[] branch_id, string[] dealer_id)
        {
            try
            {
                string urlGetAllShopName =  GlobalVariation.httpRoot + restGetAllShopName;
                string strNameExist = string.Empty;
                DataTable areaDataTable = dataAccess.HttpGet(urlGetAllShopName);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < name.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (name[i].ToString().Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                            {
                                strNameExist += name[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(name, description, branch_id, dealer_id);
                    }

                }
                else
                {
                    DoInsert(name, description, branch_id, dealer_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] name, string[] description, string[] branch_id, string[] dealer_id)
        {
            string url =  GlobalVariation.httpRoot + urlInsert;
            string[] paramName = { objectShop.shopId, objectShop.shopName, objectShop.description, objectShop.branchId,objectShop.dealerId };
            for (int i = 0; i < name.Length; i++)
            {
                string[] paramVal = { Guid.NewGuid().ToString(), name[i], description[i], branch_id[i], dealer_id[i] };
                dataAccess.HttpPost(url, paramName, paramVal);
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
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for UserWeb
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class SubmitTransaction : System.Web.Services.WebService
    {

        private Models.UserWeb objectUserWeb = new Models.UserWeb();
        private const string urlUpdate = "/wb-Update-User-Web";
        private const string urlInsert = "/wb-Create-User-Web";
        private const string restGetAlluserWebName = "/wb-Get-Web-User-Name";
        private const string getAlluserWebNameNotLikeId = "/wb-Get-Web-User-Diff-User-Id";
        private const string searchUserByCountryAndPermission = "/wb-Search-User-By-Country-And-Permission";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();


        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.UserWeb[] LoadData(string startpage, string currentpageindex, string pagesize, string idCountry, string idPermission)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getUserWebListByCountryAndPermission;
                string[] paramName = { objectUserWeb.country_id, objectUserWeb.permissionId };
                string[] paramVal = { idCountry, idPermission };
                DataTable dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.UserWeb[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.UserWeb> dataList = new List<Models.UserWeb>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.UserWeb item = new Models.UserWeb();
                item.userId = table.Rows[j]["user_id"].ToString();
                item.userName = table.Rows[j]["user_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.fullName = table.Rows[j]["full_name"].ToString();
                item.phoneNo = table.Rows[j]["phone_no"].ToString();
                item.gender = table.Rows[j]["gender"].ToString();
                item.activation = table.Rows[j]["activation"].ToString();
                item.start_working_date = table.Rows[j]["start_working_date"].ToString();
                item.date_of_birth = table.Rows[j]["date_of_birth"].ToString();
                item.email = table.Rows[j]["email"].ToString();
                item.country_id = table.Rows[j]["country_id"].ToString();
                item.permissionId = table.Rows[j]["permission_id"].ToString();
                item.permissionName = table.Rows[j]["permission_name"].ToString();
                item.password = table.Rows[j]["password"].ToString();

                dataList.Add(item);
                j += 1;
            }

            Models.UserWeb item1 = new Models.UserWeb();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string userName, string fullName, string passWord, string phoneNo, string permission_id,
            string gender, string startworkingdate, string dob, string email, string activation, string description)
        {
            try
            {
                string urlGetAlluserNameNotLikeId =  GlobalVariation.httpRoot + getAlluserWebNameNotLikeId;
                string strNameExist = string.Empty;
                string[] paramName = { objectUserWeb.userId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(urlGetAlluserNameNotLikeId, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (userName.Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                        {
                            strNameExist += userName.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, userName, fullName, passWord, phoneNo, permission_id,
                            gender, startworkingdate,dob, email, activation, description);
                    }

                }
                else
                {
                    DoUpdate(iD, userName, fullName, passWord, phoneNo, permission_id,
                            gender, startworkingdate, dob, email, activation, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string userName, string fullName, string passWord, string phoneNo, string permission_id,
            string gender, string startworkingdate, string dob, string email, string activation, string description)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectUserWeb.userId, objectUserWeb.userName, objectUserWeb.fullName, objectUserWeb.password, 
                                     objectUserWeb.phoneNo, objectUserWeb.permissionId, objectUserWeb.gender, objectUserWeb.start_working_date, 
                                     objectUserWeb.date_of_birth, objectUserWeb.email, objectUserWeb.activation, objectUserWeb.description };
            string[] paramVal = { iD, userName, fullName, passWord, phoneNo, permission_id, gender, startworkingdate, dob, email, activation, description };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] userId, string[] shopName, string[] salesDate, string[] modelName, string[] quantity, string[] price,
                                 string[] serialNumber, string[] remark, string[] decisionMakerAge, string[] decisionMakerGender,
                                 string[] purchaseReason, string[] interestedFeatures, string[] transactionType, string[] brand, string[] currency)
        {
            try
            {
                DoInsert(userId, shopName, salesDate, modelName, quantity, price,
                                  serialNumber, remark, decisionMakerAge, decisionMakerGender,
                                  purchaseReason, interestedFeatures,transactionType, brand, currency);
                return "#200#";
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] userId, string[] shopName, string[] salesDate, string[] modelName, string[] quantity, string[] price,
                              string[] serialNumber, string[] remark, string[] decisionMakerAge, string[] decisionMakerGender,
                              string[] purchaseReason, string[] interestedFeatures, string[] transactionType, string[] brand, string[] currency)
        {
            // insert to transaction  
            string url = GlobalVariation.httpRoot + GlobalVariation.insertTransactionFromWeb;
            DateTime registeredDate = DateTime.Now;
            string transactionInfo = "{" + '"' + "transaction" + '"' + ": [";
            // insert to transaction data
            string url1 = GlobalVariation.httpRoot + GlobalVariation.insertTransactionDataFromWeb;
            string transactionDataInfo = "{" + '"' + "transaction_data" + '"' + ": [";

            for (int i = 0; i < userId.Length; i++)
            {
                String transactionID = Guid.NewGuid().ToString();
                transactionInfo +=
                "{" +
                  '"' + "transaction_id" + '"' + ':' + '"' + transactionID + '"' + ',' +
                  '"' + "shop_name" + '"' + ':' + '"' + shopName[i] + '"' + ',' +
                  '"' + "sales_date" + '"' + ':' + '"' + salesDate[i] + '"' + ',' +
                  '"' + "registered_date" + '"' + ':' + '"' + registeredDate.ToString("dd/MM/yyyy HH:mm:ss") + '"' + ',' +
                  '"' + "user_id" + '"' + ':' + '"' + userId[i] + '"' + ',' +
                  '"' + "transaction_type_id" + '"' + ':' + '"' + transactionType[i] + '"' + ',' +
                  '"' + "model_name" + '"' + ':' + '"' + modelName[i] + '"' + ',' +
                  '"' + "status" + '"' + ':' + '"' + "valid" + '"' +
                "},";

                String transactionDataID = Guid.NewGuid().ToString();
                transactionDataInfo +=
                "{" +
                  '"' + "transaction_data_id" + '"' + ':' + '"' + transactionDataID + '"' + ',' +
                  '"' + "transaction_id" + '"' + ':' + '"' + transactionID + '"' + ',' +
                  '"' + "brand_name" + '"' + ':' + '"' + brand[i] + '"' + ',' +
                  '"' + "model_name" + '"' + ':' + '"' + modelName[i] + '"' + ',' +
                  '"' + "qty" + '"' + ':' + '"' + quantity[i] + '"' + ',' +
                  '"' + "price" + '"' + ':' + '"' + price[i] + '"' + ',' +
                  '"' + "currency" + '"' + ':' + '"' + currency[i] + '"' + ',' +
                  '"' + "serial_no" + '"' + ':' + '"' + serialNumber[i] + '"' + ',' +
                  '"' + "remark_one" + '"' + ':' + '"' + remark[i] + '"' + ',' +
                  '"' + "decision_maker_age" + '"' + ':' + '"' + decisionMakerAge[i] + '"' + ',' +
                  '"' + "decision_maker_gender" + '"' + ':' + '"' + decisionMakerGender[i] + '"' + ',' +
                  '"' + "purchase_reason" + '"' + ':' + '"' + purchaseReason[i] + '"' + ',' +
                  '"' + "interest_features" + '"' + ':' + '"' + interestedFeatures[i] + '"' +
                "},";
            }
            transactionInfo = transactionInfo.Substring(0, transactionInfo.Length - 1);
            transactionInfo += "]}";
            string[] paramName = { "transaction" };
            string[] paramVal = { transactionInfo };
            DataTable dt= dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);

            transactionDataInfo = transactionDataInfo.Substring(0, transactionDataInfo.Length - 1);
            transactionDataInfo += "]}";
            string[] paramName1 = { "transaction_data" };
            string[] paramVal1 = { transactionDataInfo };
            dt = dataAccess.HttpPostReturnDataTable(url1, paramName1, paramVal1);
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for User
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class User : System.Web.Services.WebService
    {

        private Models.User objectUser = new Models.User();
        private const string urlUpdate = "/wbupdateUser";
        private const string urlInsert = "/wbcreateUser";
        private const string restGetAlluserName = "/wbresGetAlluserName";
        private const string getAlluserNameNotLikeId = "/wbresGetAlluserNameNotLikeId";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.Area[] getDropdownlist(string countryId)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewAllUser;
                //string[] paramName = { countryId };
                //string[] paramVal = { countryId };
                //var dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    List<Models.Area> dataList = new List<Models.Area>();
                    for (int i = 0; i < dataTable.Rows.Count; i++)
                    {
                        Models.Area item = new Models.Area();
                        item.areaId = dataTable.Rows[i]["user_id"].ToString();
                        item.areaName = dataTable.Rows[i]["full_name"].ToString();
                        dataList.Add(item);
                    }
                    return dataList.ToArray();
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

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.User[] LoadData(string startpage, string currentpageindex, string pagesize)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.viewJoinUserPermissionShop;
                var dataTable = dataAccess.HttpGet(url);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.User[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.User> dataList = new List<Models.User>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.User item = new Models.User();
                item.userId = table.Rows[j]["user_id"].ToString();
                item.userName = table.Rows[j]["user_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.fullName = table.Rows[j]["full_name"].ToString();
                item.phoneNo = table.Rows[j]["phone_no"].ToString();

                item.gender = table.Rows[j]["gender"].ToString();
                item.activation = table.Rows[j]["activation"].ToString();
                item.start_working_date = table.Rows[j]["start_working_date"].ToString();
                item.date_of_birth = table.Rows[j]["date_of_birth"].ToString();

                item.email = table.Rows[j]["email"].ToString();
                item.promoter_ranking = table.Rows[j]["promoter_ranking"].ToString();
                item.outlet_name = table.Rows[j]["outlet_name"].ToString();
                item.outlet_ranking = table.Rows[j]["outlet_ranking"].ToString();

                item.shopId = table.Rows[j]["shop_id"].ToString();
                item.country_id = table.Rows[j]["country_id"].ToString();
                item.permissionId = table.Rows[j]["permission_id"].ToString();
                item.permissionName = table.Rows[j]["permission_name"].ToString();
                item.password = table.Rows[j]["password"].ToString();

                dataList.Add(item);
                j += 1;
            }

            Models.User item1 = new Models.User();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string userName, string fullName, string passWord, string phoneNo, string permission_id, string shop_id,
            string gender, string startworkingdate,string dob, string email, string promoterRanking, string activation, string outletName,
                string outletRanking, string[] categories )
        {
            try
            {
                string urlGetAlluserNameNotLikeId =  GlobalVariation.httpRoot + getAlluserNameNotLikeId;
                string strNameExist = string.Empty;
                string[] paramName = { objectUser.userId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(urlGetAlluserNameNotLikeId, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (userName.Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                        {
                            strNameExist += userName.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, userName, fullName, passWord, phoneNo, permission_id, shop_id,
                            gender, startworkingdate,dob, email, promoterRanking, activation, outletName, outletRanking, categories);
                    }

                }
                else
                {
                    DoUpdate(iD, userName, fullName, passWord, phoneNo, permission_id, shop_id,
                            gender, startworkingdate, dob, email, promoterRanking, activation, outletName, outletRanking, categories);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string userName, string fullName, string passWord, string phoneNo, string permission_id, string shop_id,
            string gender, string startworkingdate, string dob, string email, string promoterRanking, string activation, string outletName,
                string outletRanking, string[] categories)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectUser.userId, objectUser.userName, objectUser.fullName, objectUser.password, objectUser.phoneNo, objectUser.shopId, objectUser.permissionId };
            string[] paramVal = { iD, userName, fullName, passWord, phoneNo, shop_id, permission_id };
            dataAccess.HttpPost(url, paramName, paramVal);
            //update category_user table
            //step1: delete old data in category_brand 
            string urlDelete = GlobalVariation.httpRoot + GlobalVariation.deleteCategory_user;
            string[] paramName2 = { objectUser.userName};
            string[] paramVal2 = { userName };
            dataAccess.HttpPost(urlDelete, paramName2, paramVal2);
            //step2: insert new data into category_user table.
            var arrcategory = categories[0].Split(',');
            string[] paramName3 = { "category_user_id", "user_id", "category_id" };
            string url3 = GlobalVariation.httpRoot + GlobalVariation.insertCategory_User;
            for (int j = 0; j < arrcategory.Length; j++)
            {
                string[] paramVal3 = { Guid.NewGuid().ToString(), iD, arrcategory[j] };
                dataAccess.HttpPost(url3, paramName3, paramVal3);
            }
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] userID, string[] userName, string[] description, string[] fullName, string[] phoneNo, string[] gender, string[] activation,
            string[] start_working_date, string[] date_of_birth, string[] email, string[] promoter_ranking, string[] outlet_name,
            string[] outlet_ranking, string[] shop_id, string[] country_id, string[] permission_id, string[] passWord, string[] category)
        {
            try
            {
                string urlGetAlluserName =  GlobalVariation.httpRoot + restGetAlluserName;
                string strNameExist = string.Empty;
                System.Data.DataTable areaDataTable = dataAccess.HttpGet(urlGetAlluserName);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < userName.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (userName[i].ToString().Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                            {
                                strNameExist += userName[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(userID,userName, description, fullName, phoneNo, gender, activation, start_working_date, date_of_birth
                            , email, promoter_ranking, outlet_name, outlet_ranking, shop_id, country_id, permission_id, passWord, category);
                    }

                }
                else
                {
                    DoInsert(userID,userName, description, fullName, phoneNo, gender, activation, start_working_date, date_of_birth
                            , email, promoter_ranking, outlet_name, outlet_ranking, shop_id, country_id, permission_id, passWord, category);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] userID, string[] userName, string[] description, string[] fullName, string[] phoneNo, string[] gender, string[] activation,
            string[] start_working_date, string[] date_of_birth, string[] email,string[] promoter_ranking,string[] outlet_name,
            string[] outlet_ranking, string[] shop_id, string[] country_id, string[] permission_id, string[] passWord, string[] category)
        {
            string url =  GlobalVariation.httpRoot + urlInsert;
            string url2 = GlobalVariation.httpRoot + GlobalVariation.insertcategory_user;
            string[] paramName = { "userName" };
            string userInfor = "{" + '"' + "users" + '"' + ": [";
            for (int i = 0; i < userName.Length ; i++)
            {
                userInfor +=
                "{" +
                  '"' + "userID" + '"' + ':' + '"' + userID[i] + '"' + ',' +
                  '"' + "userName" + '"' + ':' + '"' + userName[i] + '"' + ',' +
                  '"' + "description" + '"' + ':' + '"' + description[i] + '"' + ',' +
                  '"' + "fullName" + '"' + ':' + '"' + fullName[i] + '"' + ',' +
                  '"' + "phoneNo" + '"' + ':' + '"' + phoneNo[i] + '"' + ',' +
                  '"' + "gender" + '"' + ':' + '"' + gender[i] + '"' + ',' +
                  '"' + "activation" + '"' + ':' + '"' + activation[i] + '"' + ',' +
                  '"' + "startWorkingDate" + '"' + ':' + '"' + start_working_date[i] + '"' + ',' +
                  '"' + "dateOfBirth" + '"' + ':' + '"' + date_of_birth[i] + '"' + ',' +
                  '"' + "email" + '"' + ':' + '"' + email[i] + '"' + ',' +
                  '"' + "promoterRanking" + '"' + ':' + '"' + promoter_ranking[i] + '"' + ',' +
                  '"' + "outletName" + '"' + ':' + '"' + outlet_name[i] + '"' + ',' +
                  '"' + "outletRanking" + '"' + ':' + '"' + outlet_ranking[i] + '"' + ',' +
                  '"' + "shopId" + '"' + ':' + '"' + shop_id[i] + '"' + ',' +
                  '"' + "countryId" + '"' + ':' + '"' + country_id[i] + '"' + ',' +
                  '"' + "permissionId" + '"' + ':' + '"' + permission_id[i] + '"' + ',' +
                  '"' + "password" + '"' + ':' + '"' + passWord[i] + '"' +
                "},";

                //Insert Into country_model table for set relationship many to many.
                var arrccategory_id = category[i].Split(',');
                for (int j = 0; j < arrccategory_id.Length; j++)
                {
                    var category_user_id = Guid.NewGuid().ToString();
                    string[] paramName3 = { "category_user_id", "category_id", "user_id" };
                    string[] paramVal3 = { category_user_id, arrccategory_id[j], userID[i] };
                    dataAccess.HttpPost(url2, paramName3, paramVal3);
                }
            }
            userInfor = userInfor.Substring(0, userInfor.Length - 1);
            userInfor +="]}";
            string[] paramVal = { userInfor };
            DataTable dt= dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
        }
    }
}

using shoppana.common;
using System;
using System.Collections.Generic;
using System.Data;
using System.Linq;
using System.Web;
using System.Web.Script.Services;
using System.Web.Services;

namespace shoppana.Services
{
    /// <summary>
    /// Summary description for UserWeb
    /// </summary>
    [WebService(Namespace = "http://tempuri.org/")]
    [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
    [System.ComponentModel.ToolboxItem(false)]
    // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line. 
    [System.Web.Script.Services.ScriptService]
    public class UserWeb : System.Web.Services.WebService
    {

        private Models.UserWeb objectUserWeb = new Models.UserWeb();
        private const string urlUpdate = "/wb-Update-User-Web";
        private const string urlInsert = "/wb-Create-User-Web";
        private const string restGetAlluserWebName = "/wb-Get-Web-User-Name";
        private const string getAlluserWebNameNotLikeId = "/wb-Get-Web-User-Diff-User-Id";
        private const string searchUserByCountryAndPermission = "/wb-Search-User-By-Country-And-Permission";
        private shoppana.common.dataAccess dataAccess = new shoppana.common.dataAccess();


        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public Models.UserWeb[] LoadData(string startpage, string currentpageindex, string pagesize, string idCountry, string idPermission)
        {
            try
            {
                string url = GlobalVariation.httpRoot + GlobalVariation.getUserWebListByCountryAndPermission;
                string[] paramName = { objectUserWeb.country_id, objectUserWeb.permissionId };
                string[] paramVal = { idCountry, idPermission };
                DataTable dataTable = dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
                if (dataTable != null)
                {
                    return arrayofObjectItem(dataTable, startpage, currentpageindex, pagesize);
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

        public Models.UserWeb[] arrayofObjectItem(DataTable table, string startpage, string currentpageindex, string pagesize)
        {
            // get totalPage here.
            int totalPage = (table.Rows.Count) / (int.Parse(pagesize));
            if (Convert.ToInt32(currentpageindex) == 1000000)
            {
                currentpageindex = totalPage.ToString();
                startpage = totalPage.ToString();
            }

            int ipagesize = 0;
            if (int.Parse(pagesize) > table.Rows.Count)
            {
                ipagesize = table.Rows.Count;
            }
            else
            {
                if (int.Parse(currentpageindex) <= (table.Rows.Count / int.Parse(pagesize)) - 1)
                {
                    ipagesize = int.Parse(pagesize);
                }
                else
                {
                    ipagesize = (table.Rows.Count) % (int.Parse(pagesize));
                }
            }

            int icurrentpageindex = int.Parse(currentpageindex);
            List<Models.UserWeb> dataList = new List<Models.UserWeb>();
            int j = icurrentpageindex * int.Parse(pagesize);
            for (int i = 0; i < ipagesize; i++)
            {
                Models.UserWeb item = new Models.UserWeb();
                item.userId = table.Rows[j]["user_id"].ToString();
                item.userName = table.Rows[j]["user_name"].ToString();
                item.description = table.Rows[j]["description"].ToString();
                item.fullName = table.Rows[j]["full_name"].ToString();
                item.phoneNo = table.Rows[j]["phone_no"].ToString();
                item.gender = table.Rows[j]["gender"].ToString();
                item.activation = table.Rows[j]["activation"].ToString();
                item.start_working_date = table.Rows[j]["start_working_date"].ToString();
                item.date_of_birth = table.Rows[j]["date_of_birth"].ToString();
                item.email = table.Rows[j]["email"].ToString();
                item.country_id = table.Rows[j]["country_id"].ToString();
                item.permissionId = table.Rows[j]["permission_id"].ToString();
                item.permissionName = table.Rows[j]["permission_name"].ToString();
                item.password = table.Rows[j]["password"].ToString();

                dataList.Add(item);
                j += 1;
            }

            Models.UserWeb item1 = new Models.UserWeb();
            if (table.Rows.Count % int.Parse(pagesize) == 0)
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }
            else
            {
                item1.pageSize = Convert.ToInt32(pagesize);
                item1.currentPage = Convert.ToInt32(currentpageindex);
                item1.startPage = Convert.ToInt32(startpage);
            }

            if (totalPage - Convert.ToInt32(currentpageindex) < 4)
            {
                item1.endPage = (totalPage - Convert.ToInt32(currentpageindex)) + 1;
            }
            else
            {
                item1.endPage = 5;
            }
            dataList.Add(item1);

            dataList.Reverse();
            return dataList.ToArray();
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string Update(string iD, string userName, string fullName, string passWord, string phoneNo, string permission_id,
            string gender, string startworkingdate, string dob, string email, string activation, string description)
        {
            try
            {
                string urlGetAlluserNameNotLikeId =  GlobalVariation.httpRoot + getAlluserWebNameNotLikeId;
                string strNameExist = string.Empty;
                string[] paramName = { objectUserWeb.userId };
                string[] paramVal = { iD };
                DataTable areaDataTable = dataAccess.HttpPostReturnDataTable(urlGetAlluserNameNotLikeId, paramName, paramVal);
                if (areaDataTable != null)
                {
                    foreach (DataRow rows in areaDataTable.Rows)
                    {
                        if (userName.Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                        {
                            strNameExist += userName.ToString().Trim() + "#";
                            return strNameExist;
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoUpdate(iD, userName, fullName, passWord, phoneNo, permission_id,
                            gender, startworkingdate,dob, email, activation, description);
                    }

                }
                else
                {
                    DoUpdate(iD, userName, fullName, passWord, phoneNo, permission_id,
                            gender, startworkingdate, dob, email, activation, description);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoUpdate(string iD, string userName, string fullName, string passWord, string phoneNo, string permission_id,
            string gender, string startworkingdate, string dob, string email, string activation, string description)
        {
            string url =  GlobalVariation.httpRoot + urlUpdate;
            string[] paramName = { objectUserWeb.userId, objectUserWeb.userName, objectUserWeb.fullName, objectUserWeb.password, 
                                     objectUserWeb.phoneNo, objectUserWeb.permissionId, objectUserWeb.gender, objectUserWeb.start_working_date, 
                                     objectUserWeb.date_of_birth, objectUserWeb.email, objectUserWeb.activation, objectUserWeb.description };
            string[] paramVal = { iD, userName, fullName, passWord, phoneNo, permission_id, gender, startworkingdate, dob, email, activation, description };
            dataAccess.HttpPost(url, paramName, paramVal);
        }

        [WebMethod(EnableSession = true)]
        [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
        public string AddNewItem(string[] userID, string[] userName, string[] fullName, string[] passWord, string[] phoneNo, string[] permission_id,
            string[] gender, string[] start_working_date, string[] date_of_birth, string[] email, string[] activation, string[] description, string[] country_id)
        {
            try
            {
                string urlGetAlluserWebName =  GlobalVariation.httpRoot + restGetAlluserWebName;
                string strNameExist = string.Empty;
                System.Data.DataTable areaDataTable = dataAccess.HttpGet(urlGetAlluserWebName);
                if (areaDataTable != null)
                {
                    for (int i = 0; i < userName.Length; i++)
                    {
                        foreach (DataRow rows in areaDataTable.Rows)
                        {
                            if (userName[i].ToString().Trim().ToLower() == rows[0].ToString().ToLower().Trim())
                            {
                                strNameExist += userName[i].ToString().Trim() + "#";
                            }
                        }
                    }

                    if (strNameExist != string.Empty)
                    {
                    }
                    else
                    {
                        DoInsert(userID, userName, fullName, passWord, phoneNo, permission_id, gender, start_working_date, date_of_birth, email, activation, description, country_id);
                    }

                }
                else
                {
                    DoInsert(userID, userName, fullName, passWord, phoneNo, permission_id, gender, start_working_date, date_of_birth, email, activation, description, country_id);
                }

                if (string.IsNullOrEmpty(strNameExist))
                    return "#200#";
                else
                    return strNameExist;
            }
            catch (Exception ex)
            {
                return "#201#";
            }
        }

        private void DoInsert(string[] userID, string[] userName, string[] fullName, string[] passWord, string[] phoneNo, string[] permission_id,
            string[] gender, string[] start_working_date, string[] date_of_birth, string[] email, string[] activation, string[] description, string[] country_id)
        {
            string url =  GlobalVariation.httpRoot + urlInsert;
            string[] paramName = { "userName" };
            string userInfor = "{" + '"' + "users" + '"' + ": [";
            for (int i = 0; i < userName.Length ; i++)
            {
                userInfor +=
                "{" +
                  '"' + "userID" + '"' + ':' + '"' + userID[i] + '"' + ',' +
                  '"' + "userName" + '"' + ':' + '"' + userName[i] + '"' + ',' +
                  '"' + "description" + '"' + ':' + '"' + description[i] + '"' + ',' +
                  '"' + "fullName" + '"' + ':' + '"' + fullName[i] + '"' + ',' +
                  '"' + "phoneNo" + '"' + ':' + '"' + phoneNo[i] + '"' + ',' +
                  '"' + "gender" + '"' + ':' + '"' + gender[i] + '"' + ',' +
                  '"' + "activation" + '"' + ':' + '"' + activation[i] + '"' + ',' +
                  '"' + "startWorkingDate" + '"' + ':' + '"' + start_working_date[i] + '"' + ',' +
                  '"' + "dateOfBirth" + '"' + ':' + '"' + date_of_birth[i] + '"' + ',' +
                  '"' + "email" + '"' + ':' + '"' + email[i] + '"' + ',' +
                  '"' + "countryId" + '"' + ':' + '"' + country_id[i] + '"' + ',' +
                  '"' + "permissionId" + '"' + ':' + '"' + permission_id[i] + '"' + ',' +
                  '"' + "password" + '"' + ':' + '"' + passWord[i] + '"' +
                "},";
            }
            userInfor = userInfor.Substring(0, userInfor.Length - 1);
            userInfor +="]}";
            string[] paramVal = { userInfor };
            DataTable dt= dataAccess.HttpPostReturnDataTable(url, paramName, paramVal);
        }
    }
}
