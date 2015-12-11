using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class UserWeb
    {
        private string _userId = "user_id";
        private string _userName = "user_name";
        private string _description = "description";
        private string _fullName = "full_name";
        private string _phoneNo = "phone_no";
        private string _gender = "gender";
        private string _activation = "activation";
        private string _start_working_date = "start_working_date";
        private string _date_of_birth = "date_of_birth";
        private string _email = "email";
        private string _permissionId = "permission_id";
        private string _permissionName = "permission_name";
        private string _password = "password";
        private string _country_id = "country_id";
        private string _country_name = "country_name";

        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }

        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }

        public string userId
        {
            get
            {
                return _userId;
            }
            set
            {
                _userId = value;
            }
        }

        public string userName
        {
            get
            {
                return _userName;
            }
            set
            {
                _userName = value;
            }
        }

        public string password
        {
            get
            {
                return _password;
            }
            set
            {
                _password = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }

        public string fullName
        {
            get
            {
                return _fullName;
            }
            set
            {
                _fullName = value;
            }
        }

        public string phoneNo
        {
            get
            {
                return _phoneNo;
            }
            set
            {
                _phoneNo = value;
            }
        }

        public string permissionId
        {
            get
            {
                return _permissionId;
            }
            set
            {
                _permissionId = value;
            }
        }

        public string permissionName
        {
            get
            {
                return _permissionName;
            }
            set
            {
                _permissionName = value;
            }
        }

        public string gender
        {
            get
            {
                return _gender;
            }
            set
            {
                _gender = value;
            }
        }

        public string activation
        {
            get
            {
                return _activation;
            }
            set
            {
                _activation = value;
            }
        }
        
        public string start_working_date
        {
            get
            {
                return _start_working_date;
            }
            set
            {
                _start_working_date = value;
            }
        }
        
        public string date_of_birth
        {
            get
            {
                return _date_of_birth;
            }
            set
            {
                _date_of_birth = value;
            }
        }

        public string email
        {
            get
            {
                return _email;
            }
            set
            {
                _email = value;
            }
        }

        public string country_id
        {
            get
            {
                return _country_id;
            }
            set
            {
                _country_id = value;
            }
        }

        public string country_name
        {
            get
            {
                return _country_name;
            }
            set
            {
                _country_name = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class User
    {
        private string _userId = "user_id";
        private string _userName = "user_name";
        private string _password = "password";
        private string _description = "description";
        private string _fullName = "full_name";
        private string _phoneNo = "phone_no";
        private string _shopId = "shop_id";
        private string _permissionId = "permission_id";
        private string _permissionName = "permission_name";
        private string _country_id = "country_id";
        private string _gender="gender";
        private string _activation="activation";
        private string _start_working_date="start_working_date";
        private string _date_of_birth="date_of_birth";
        private string _email="email";
        private string _promoter_ranking="promoter_ranking";
        private string _outlet_name="outlet_name";
        private string _outlet_ranking="outlet_ranking";
        private string _categories = "categories";

        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }

        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }


        public string categories
        {
            get
            {
                return _categories;
            }
            set
            {
                _categories = value;
            }
        }

        public string userId
        {
            get
            {
                return _userId;
            }
            set
            {
                _userId = value;
            }
        }

        public string userName
        {
            get
            {
                return _userName;
            }
            set
            {
                _userName = value;
            }
        }

        public string password
        {
            get
            {
                return _password;
            }
            set
            {
                _password = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }

        public string fullName
        {
            get
            {
                return _fullName;
            }
            set
            {
                _fullName = value;
            }
        }

        public string phoneNo
        {
            get
            {
                return _phoneNo;
            }
            set
            {
                _phoneNo = value;
            }
        }

        public string shopId
        {
            get
            {
                return _shopId;
            }
            set
            {
                _shopId = value;
            }
        }

        public string permissionId
        {
            get
            {
                return _permissionId;
            }
            set
            {
                _permissionId = value;
            }
        }

        public string permissionName
        {
            get
            {
                return _permissionName;
            }
            set
            {
                _permissionName = value;
            }
        }

        public string gender
        {
            get
            {
                return _gender;
            }
            set
            {
                _gender = value;
            }
        }

        public string activation
        {
            get
            {
                return _activation;
            }
            set
            {
                _activation = value;
            }
        }
        
        public string start_working_date
        {
            get
            {
                return _start_working_date;
            }
            set
            {
                _start_working_date = value;
            }
        }
        
        public string date_of_birth
        {
            get
            {
                return _date_of_birth;
            }
            set
            {
                _date_of_birth = value;
            }
        }

        public string email
        {
            get
            {
                return _email;
            }
            set
            {
                _email = value;
            }
        }

        public string promoter_ranking
        {
            get
            {
                return _promoter_ranking;
            }
            set
            {
                _promoter_ranking = value;
            }
        }
        
        public string outlet_name
        {
            get
            {
                return _outlet_name;
            }
            set
            {
                _outlet_name = value;
            }
        }
        
        public string outlet_ranking
        {
            get
            {
                return _outlet_ranking;
            }
            set
            {
                _outlet_ranking = value;
            }
        }

        public string country_id
        {
            get
            {
                return _country_id;
            }
            set
            {
                _country_id = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Transaction
    {
        private string _userId = "user_id";
        private string _pgName = "pg_name";
        private string _shopName = "shop_name";
        private string _salesDate = "sales_date";
        private string _modelName = "model_name";
        private string _quantity = "qty";
        private string _price = "price";
        private string _serialNumber = "serial_no";
        private string _remark = "remark_one";
        private string _decisionMakerAge = "decision_maker_age";
        private string _decisionMakerGender = "decision_maker_gender";
        private string _purchaseReason = "purchase_reason";
        private string _interestedFeatures = "interest_features";
        private string _currency = "currency";
        private string _transaction_type = "transaction_type_name";
        private string _brand = "brand_name";
        
        /* PAGGING */
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public string userId
        {
            get { return _userId; }
            set { _userId = value; }
        }

        public string pgName
        {
            get { return _pgName; }
            set { _pgName = value; }
        }

        public string shopName
        {
            get { return _shopName; }
            set { _shopName = value; }
        }

        public string salesDate
        {
            get { return _salesDate; }
            set { _salesDate = value; }
        }
        
        public string modelName
        {
            get { return _modelName; }
            set { _modelName = value; }
        }
        
        public string quantity
        {
            get { return _quantity; }
            set { _quantity = value; }
        }
        
        public string price
        {
            get { return _price; }
            set { _price = value; }
        }
 
        public string serialNumber
        {
            get { return _serialNumber; }
            set { _serialNumber = value; }
        }        

        public string remark
        {
            get { return _remark; }
            set { _remark = value; }
        }
        
        public string decisionMakerAge
        {
            get { return _decisionMakerAge; }
            set { _decisionMakerAge = value; }
        }
        
        public string decisionMakerGender
        {
            get { return _decisionMakerGender; }
            set { _decisionMakerGender = value; }
        }
        
        public string purchaseReason
        {
            get { return _purchaseReason; }
            set { _purchaseReason = value; }
        }

        public string interestedFeatures
        {
            get { return _interestedFeatures; }
            set { _interestedFeatures = value; }
        }

        public string currency
        {
            get { return _currency; }
            set { _currency = value; }
        }

        public string transaction_type
        {
            get { return _transaction_type; }
            set { _transaction_type = value; }
        }

        public string brand
        {
            get { return _brand; }
            set { _brand = value; }
        }

        public int endPage
        {
            get { return _endPage; }
            set { _endPage = value; }
        }

        public int pageSize
        {
            get { return _pageSize; }
            set { _pageSize = value; }
        }

        public int startPage
        {
            get { return _startPage; }
            set { _startPage = value; }
        }

        public int MyProperty
        {
            get { return _currentPage; }
            set { _currentPage = value; }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class SortingPagingInfo
    {
        public int tableCount { get; set; }
        public string SortDirection { get; set; }
        public int PageSize { get; set; }
        public int PageCount { get; set; }
        public int CurrentPageIndex { get; set; }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Shop
    {
        private string _shopId = "shop_id";
        private string _dealerId = "dealer_id";
        private string _branchId = "branch_id";
        private string _shopName = "shop_name";
        private string _description = "description";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string shopId
        {
            get
            {
                return _shopId;
            }
            set
            {
                _shopId = value;
            }
        }
        
        public string dealerId
        {
            get
            {
                return _dealerId;
            }
            set
            {
                _dealerId = value;
            }
        }
        
        public string branchId
        {
            get
            {
                return _branchId;
            }
            set
            {
                _branchId = value;
            }
        }

        public string shopName
        {
            get
            {
                return _shopName;
            }
            set
            {
                _shopName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class SaleTarget
    {
        private string _promoterId = "user_id";
        private string _promoterName = "user_name";
        private string _categoryId = "category_id";
        private string _categoryName = "category_name";
        private string _target = "target";
        private string _targetId = "target_id";
        private string _month = "month";
        private string _countryId;
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string promoterId
        {
            get
            {
                return _promoterId;
            }
            set
            {
                _promoterId = value;
            }
        }

        public string promoterName
        {
            get
            {
                return _promoterName;
            }
            set
            {
                _promoterName = value;
            }
        }

        public string categoryId
        {
            get
            {
                return _categoryId;
            }
            set
            {
                _categoryId = value;
            }
        }

        public string categoryName
        {
            get
            {
                return _categoryName;
            }
            set
            {
                _categoryName = value;
            }
        }

        public string target
        {
            get
            {
                return _target;
            }
            set
            {
                _target = value;
            }
        }

        public string targetId
        {
            get
            {
                return _targetId;
            }
            set
            {
                _targetId = value;
            }
        }  
        public string month
        {
            get
            {
                return _month;
            }
            set
            {
                _month = value;
            }
        }

        public string countryId
        {
            get
            {
                return _countryId;
            }
            set
            {
                _countryId = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Report
    {
        private string _areaName ;
        private string _branchName ;
        private string _channelName;
        private string _dealerName;
        private string _salesDate;
        private string _shopName;
        private string _modelName;
        private string _qty;
        private string _price;

        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }

        public string salesDate
        {
            get
            {
                return _salesDate;
            }
            set
            {
                _salesDate = value;
            }
        }
        public string areaName
        {
            get
            {
                return _areaName;
            }
            set
            {
                _areaName = value;
            }
        }
        public string branchName
        {
            get
            {
                return _branchName;
            }
            set
            {
                _branchName = value;
            }
        }
        public string channelName
        {
            get
            {
                return _channelName;
            }
            set
            {
                _channelName = value;
            }
        }

        public string dealerName
        {
            get
            {
                return _dealerName;
            }
            set
            {
                _dealerName = value;
            }
        }

        public string shopName
        {
            get
            {
                return _shopName;
            }
            set
            {
                _shopName = value;
            }
        }

        public string modelName
        {
            get
            {
                return _modelName;
            }
            set
            {
                _modelName = value;
            }
        }


        public string qty
        {
            get
            {
                return _qty;
            }
            set
            {
                _qty = value;
            }
        }

        public string price
        {
            get
            {
                return _price;
            }
            set
            {
                _price = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class PurchaseReason
    {
        private string _purchaseReasonId = "purchaseReason_id";
        private string _purchaseReasonName = "purchaseReason_name";
        private string _description = "description";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string purchaseReasonId
        {
            get
            {
                return _purchaseReasonId;
            }
            set
            {
                _purchaseReasonId = value;
            }
        }
        public string purchaseReasonName
        {
            get
            {
                return _purchaseReasonName;
            }
            set
            {
                _purchaseReasonName = value;
            }
        }
        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Models
{
    public class Province
    {
        private string _areaId = "area_id";
        private string _provinceId = "province_id";
        private string _provinceName = "province_name";
        private string _description = "description";
        private string _countryId = "country_id";

        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }

        public string countryId
        {
            get
            {
                return _countryId;
            }
            set
            {
                _countryId = value;
            }
        }
        public string areaId
        {
            get
            {
                return _areaId;
            }
            set
            {
                _areaId = value;
            }
        }
        public string provinceId
        {
            get
            {
                return _provinceId;
            }
            set
            {
                _provinceId = value;
            }
        }
        public string provinceName
        {
            get
            {
                return _provinceName;
            }
            set
            {
                _provinceName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Permission
    {
        private string _permissionId = "permission_id";
        private string _permissionName = "permission_name";
        private string _description = "description";
        public string permissionId
        {
            get
            {
                return _permissionId;
            }
            set
            {
                _permissionId = value;
            }
        }
        public string permissionName
        {
            get
            {
                return _permissionName;
            }
            set
            {
                _permissionName = value;
            }
        }
        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Model
    {
        private string _modelId = "model_id";
        private string _modelName = "model_name";
        private string _description = "description";
        private string _categoryHierarchy = "category_hierarchy_id";
        private string _category1 = "category_id_level_one";
        private string _category2 = "category_id_level_two";
        private string _category3 = "category_id_level_three";
        private string _countries = "countries_name";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string modelId
        {
            get
            {
                return _modelId;
            }
            set
            {
                _modelId = value;
            }
        }

        public string modelName
        {
            get
            {
                return _modelName;
            }
            set
            {
                _modelName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }

        public string categoryHierarchy
        {
            get
            {
                return _categoryHierarchy;
            }
            set
            {
                _categoryHierarchy = value;
            }
        }

        public string category1
        {
            get
            {
                return _category1;
            }
            set
            {
                _category1 = value;
            }
        }

        public string category2
        {
            get
            {
                return _category2;
            }
            set
            {
                _category2 = value;
            }
        }

        public string category3
        {
            get
            {
                return _category3;
            }
            set
            {
                _category3 = value;
            }
        }

        public string countries
        {
            get
            {
                return _countries;
            }
            set
            {
                _countries = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Menu
    {
        private  string _menuId = "menuId";
        private  string _menuName = "menuName";
        private  string _menuLevel = "menuLevel";
        private  string _menuOrder = "menuOrder";
        private  string _description = "description";

        public  string menuId
        {
            get
            {
                return _menuId;
            }
            set
            {
                _menuId = value;
            }
        }
        public  string menuName
        {
            get
            {
                return _menuName;
            }
            set
            {
                _menuName = value;
            }
        }
        public  string menuLevel
        {
            get
            {
                return _menuLevel;
            }
            set
            {
                _menuLevel = value;
            }
        }
        public  string menuOrder
        {
            get
            {
                return _menuOrder;
            }
            set
            {
                _menuOrder = value;
            }
        }
        public  string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Language
    {
        public string filename { get; set; }
        public string keyword { get; set; }
        public string value { get; set; }

        public int pageSize { get; set; }
        public int currentPage { get; set; }
        public int startPage { get; set; }
        public int endPage { get; set; }
        public string value1 { get; set; }
        public string value2 { get; set; }
        public string value3 { get; set; }
        public string value4 { get; set; }
        public string value5 { get; set; }
        public string value6 { get; set; }
        public string value7 { get; set; }
        public string value8 { get; set; }
        public string value9 { get; set; }
        public string value10 { get; set; }
        public string value11 { get; set; }
        public string value12 { get; set; }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Interestedfeature
    {
        private string _categoryId = "category_id";
        private string _interestedfeatureId = "interestedfeature_id";
        private string _interestedfeatureName = "interestedfeature_name";
        private string _description = "description";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string categoryId
        {
            get
            {
                return _categoryId;
            }
            set
            {
                _categoryId = value;
            }
        }
        public string interestedfeatureId
        {
            get
            {
                return _interestedfeatureId;
            }
            set
            {
                _interestedfeatureId = value;
            }
        }
        public string interestedfeatureName
        {
            get
            {
                return _interestedfeatureName;
            }
            set
            {
                _interestedfeatureName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class ImportExcel
    {
        [Required]
        public HttpPostedFileBase MyExcelFile { get; set; }

        public string MSExcelTable { get; set; }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Dealer
    {
        private string _channelId = "channel_id";
        private string _dealerId = "dealer_id";
        private string _dealerName = "dealer_name";
        private string _description = "description";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string channelId
        {
            get
            {
                return _channelId;
            }
            set
            {
                _channelId = value;
            }
        }
        public string dealerId
        {
            get
            {
                return _dealerId;
            }
            set
            {
                _dealerId = value;
            }
        }
        public string dealerName
        {
            get
            {
                return _dealerName;
            }
            set
            {
                _dealerName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class DashBoard
    {
        public string transaction_id { get; set; }
        public string category1_id { get; set; }
        public string category1_name { get; set; }
        public string category2_id { get; set; }
        public string category2_name { get; set; }
        public string brand_id { get; set; }
        public string brand_name { get; set; }
        public DateTime sales_date { get; set; }
        public string qty { get; set; }
        public string weeks { get; set; }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Country
    {
        private string _countryId = "country_id";
        private string _countryName = "country_name";
        private string _currency = "currency";
        private string _description = "description";
        private string _timeOut = "time_out";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string countryId
        {
            get
            {
                return _countryId;
            }
            set
            {
                _countryId = value;
            }
        }
        public string currency
        {
            get
            {
                return _currency;
            }
            set
            {
                _currency = value;
            }
        }
        public string countryName
        {
            get
            {
                return _countryName;
            }
            set
            {
                _countryName = value;
            }
        }
        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }

        public string timeOut
        {
            get
            {
                return _timeOut;
            }
            set
            {
                _timeOut = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class City
    {
        private string _provinceId = "province_id";
        private string _cityId = "city_id";
        private string _cityName = "city_name";
        private string _description = "description";
        private string _areaId = "area_Id";
        private string _countryId = "country_id";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string countryId
        {
            get
            {
                return _countryId;
            }
            set
            {
                _countryId = value;
            }
        }
        public string areaId
        {
            get
            {
                return _areaId;
            }
            set
            {
                _areaId = value;
            }
        }

        public string provinceId
        {
            get
            {
                return _provinceId;
            }
            set
            {
                _provinceId = value;
            }
        }
        public string cityId
        {
            get
            {
                return _cityId;
            }
            set
            {
                _cityId = value;
            }
        }
        public string cityName
        {
            get
            {
                return _cityName;
            }
            set
            {
                _cityName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Channel
    {
        private string _channelId = "channel_id";
        private string _channelName = "channel_name";
        private string _channelDescription = "description";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string channelId
        {
            get
            {
                return _channelId;
            }
            set
            {
                _channelId = value;
            }
        }
        public string channelName
        {
            get
            {
                return _channelName;
            }
            set
            {
                _channelName = value;
            }
        }
        public string description
        {
            get
            {
                return _channelDescription;
            }
            set
            {
                _channelDescription = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Category
    {
        private string _level = "level";
        private string _categoryId = "category_id";
        private string _categoryName = "category_name";
        private string _description = "description";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string level
        {
            get
            {
                return _level;
            }
            set
            {
                _level = value;
            }
        }
        public string categoryId
        {
            get
            {
                return _categoryId;
            }
            set
            {
                _categoryId = value;
            }
        }
        public string categoryName
        {
            get
            {
                return _categoryName;
            }
            set
            {
                _categoryName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Bulletin
    {
        private string _bulletinId = "bulletin_id";
        private string _userId = "user_id";
        private string _category = "category_id";
        private string _content = "content";
        private string _startDate = "start_date";
        private string _endDate = "end_date";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string bulletinId
        {
            get
            {
                return _bulletinId;
            }
            set
            {
                _bulletinId = value;
            }
        }
        public string userId
        {
            get
            {
                return _userId;
            }
            set
            {
                _userId = value;
            }
        }
        public string category
        {
            get
            {
                return _category;
            }
            set
            {
                _category = value;
            }
        }

        public string content
        {
            get
            {
                return _content;
            }
            set
            {
                _content = value;
            }
        }
        public string startDate
        {
            get
            {
                return _startDate;
            }
            set
            {
                _startDate = value;
            }
        }
        public string endDate
        {
            get
            {
                return _endDate;
            }
            set
            {
                _endDate = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Brand
    {
        private string _brandId = "brand_id";
        private string _brandName = "brand_name";
        private string _Description = "description";
        private string _categories = "category_name";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }
        public string brandId
        {
            get
            {
                return _brandId;
            }
            set
            {
                _brandId = value;
            }
        }
        public string brandName
        {
            get
            {
                return _brandName;
            }
            set
            {
                _brandName = value;
            }
        }
        public string description
        {
            get
            {
                return _Description;
            }
            set
            {
                _Description = value;
            }
        }

        public string categories
        {
            get
            {
                return _categories;
            }
            set
            {
                _categories = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace shoppana.Models
{
    public class Branch
    {
        private string _cityId = "city_id";
        private string _branchId = "branch_id";
        private string _branchName = "branch_name";
        private string _description = "description";
        private string _provinceId = "province_Id";
        private string _areaId = "area_Id";
        private string _countryId = "country_id";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;

        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }

        public string countryId
        {
            get
            {
                return _countryId;
            }
            set
            {
                _countryId = value;
            }
        }
        public string areaId
        {
            get
            {
                return _areaId;
            }
            set
            {
                _areaId = value;
            }
        }

        public string provinceId
        {
            get
            {
                return _provinceId;
            }
            set
            {
                _provinceId = value;
            }
        }

       public string cityId
        {
            get
            {
                return _cityId;
            }
            set
            {
                _cityId = value;
            }
        }
       public string branchName
        {
            get
            {
                return _branchName;
            }
            set
            {
                _branchName = value;
            }
        }

        public string description
        {
            get
            {
                return _description;
            }
            set
            {
                _description = value;
            }
        }

        public string branchId
        {
            get
            {
                return _branchId;
            }
            set
            {
                _branchId = value;
            }
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.Mvc;

namespace shoppana.Models
{
    public class Area
    {
        private string _areaId = "area_id";
        private string _areaName="area_name";
        private string _areaDescription = "description";
        private string _countryId = "country_id";
        private int _endPage;
        private int _pageSize;
        private int _startPage;
        private int _currentPage;
       
        public int endPage
        {
            get
            {
                return _endPage;
            }
            set
            {
                _endPage = value;
            }
        }
        public int pageSize
        {
            get
            {
                return _pageSize;
            }
            set
            {
                _pageSize = value;
            }
        }

        public int startPage
        {
            get
            {
                return _startPage;
            }
            set
            {
                _startPage = value;
            }
        }

        public int currentPage
        {
            get
            {
                return _currentPage;
            }
            set
            {
                _currentPage = value;
            }
        }

        public string areaId
        {
            get
            {
                return _areaId;
            }
            set
            {
                _areaId = value;
            }
        }
        public string areaName
        {
            get
            {
                return _areaName;
            }
            set
            {
                _areaName = value;
            }
        }
        public string description
        {
            get
            {
                return _areaDescription;
            }
            set
            {
                _areaDescription = value;
            }
        }
        public string countryId
        {
            get
            {
                return _countryId;
            }
            set
            {
                _countryId = value;
            }
        }
    }
}