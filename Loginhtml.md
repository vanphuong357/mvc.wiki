using System;
using System.Data;
using System.Collections.Generic;
using System.Globalization;
using System.Linq;
using System.Web;
using System.Web.Script.Serialization;
using System.Web.Script.Services;
using System.Web.Services;
using TMT.ERP.Controllers;
using TMT.ERP.DataAccess.Model;
using TMT.ERP.BusinessLogic.Managers;
using Newtonsoft.Json;
using CommonLib;
using TMT.ERP.Commons;
using TMT.ERP.Models.Lookups;

namespace TMT.ERP.Services
{
  /// <summary>
  /// Summary description for SaleInvoiceService
  /// </summary>
  [WebService(Namespace = "http://tempuri.org/")]
  [WebServiceBinding(ConformsTo = WsiProfiles.BasicProfile1_1)]
  [System.ComponentModel.ToolboxItem(false)]
  // To allow this Web Service to be called from script, using ASP.NET AJAX, uncomment the following line.     
  [System.Web.Script.Services.ScriptService]
  public class SaleInvoiceService : System.Web.Services.WebService
  {
    private readonly JavaScriptSerializer serializer = new JavaScriptSerializer();

    [WebMethod(EnableSession = true)]
    [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
    //saleType: 0-SaleInvoice; 1-CreditNote
    public string SaveSaleInvoice(int? saleInvoiceID, int? supplierID, string supplierName, string createDate, string dueDate,
                                     string invoiceNo, string reference, int? currencyID, int? vatID, int userID, float? subTotal,
                                     double? totalTax, double? totalMoney, int status, int saleType, string saleInvoiceDetail)
    {
      string result = string.Empty;
      if (AppContext.RequestVariables.CurrentUser != null)
      {
          try
          {
              var manager = new GenericManager<SaleInvoice>();
              SaleInvoice oSaleInvoice = manager.FindById(saleInvoiceID);
              if (oSaleInvoice != null)
              {
                  if (manager.Get().Where(x => x.Code == invoiceNo && x.ID != saleInvoiceID).ToList().Count > 0)
                  {
                      result = "ERROR: " + (saleType == 1 ? Resources.Resource.Common_CNUnique : Resources.Resource.Common_SOUnique);
                      return serializer.Serialize(result);
                  }
                  oSaleInvoice.SaleInvoiceDetails.ToList().ForEach(x => manager.Delete(x));
              }
              else
              {
                  if (manager.Get().Where(x => x.Code == invoiceNo).ToList().Count > 0)
                  {
                      result = "ERROR: " + (saleType == 1 ? Resources.Resource.Common_CNUnique : Resources.Resource.Common_SOUnique);
                      //if(saleType!=2)
                      //{
                      //    Utility.UpdateNextNumber(CommonLib.EnumHelper.GetDescription(CodeType.SaleOrder), Constant.CODE_LENGTH, "");
                      //    invoiceNo = Utility.GetCode(CommonLib.EnumHelper.GetDescription(TMT.ERP.Models.Lookups.CodeType.SaleOrder));
                      //}
                      //else
                      //{
                      //    Utility.UpdateNextNumber(CommonLib.EnumHelper.GetDescription(CodeType.SampleOrder), Constant.CODE_LENGTH, "");
                      //    invoiceNo = Utility.GetCode(CommonLib.EnumHelper.GetDescription(TMT.ERP.Models.Lookups.CodeType.SampleOrder));
                      //}
                      return serializer.Serialize(result);
                  }

                  oSaleInvoice = new SaleInvoice();
                  manager.Add(oSaleInvoice);
                  oSaleInvoice.CreatedUserID = userID;
                  oSaleInvoice.RemainMoney = totalMoney;
                  oSaleInvoice.CompanyID = AppContext.RequestVariables.CurrentUser.CompanyID;
              }
              var contact = new ContactService().GetContactByName(supplierName, 1);
              oSaleInvoice.Status = status;
              oSaleInvoice.CreatedDate = !string.IsNullOrEmpty(createDate) ? Convert.ToDateTime(createDate) : DateTime.Now;
              oSaleInvoice.Code = invoiceNo;
              oSaleInvoice.ContactName = supplierName;
              oSaleInvoice.ContactID = contact.ID;
              oSaleInvoice.ContactAddress = contact.PostAddress;
              oSaleInvoice.DueDate = !string.IsNullOrEmpty(dueDate) ? Convert.ToDateTime(dueDate) : DateTime.Now;
              if (status == 2)
                  oSaleInvoice.ApprovalUserID = userID;
              oSaleInvoice.StockID = Constant.CURRENT_STOCK_ID;
              oSaleInvoice.CurrencyID = currencyID;
              oSaleInvoice.UseVAT = vatID;
              oSaleInvoice.Reference = reference;
              oSaleInvoice.SubTotal = subTotal;
              oSaleInvoice.TotalTax = totalTax;
              oSaleInvoice.TotalMoney = totalMoney;
              oSaleInvoice.Type = saleType;
              //db.SaveChanges();                
              //result = oSaleInvoice.ID;
              dynamic array = JsonConvert.DeserializeObject(saleInvoiceDetail);
              foreach (var item in array)
              {
                  if (item.goodId > 0)
                  {
                      var quantity = ((string)item.quantity).Replace("{", "").Replace("}", "");
                      var uom = Convert.ToInt32(((string)item.uomId ?? "0").Replace("{", "").Replace("}", ""));
                      var ratio = Convert.ToDouble(((string)item.ratio ?? "0").Replace("{", "").Replace("}", ""));
                      var itemQuantity = Convert.ToDouble(quantity == "" ? "0" : quantity);

                      var oSaleInvoiceDetails = new SaleInvoiceDetail();

                      oSaleInvoiceDetails.SaleInvoiceID = oSaleInvoice.ID;
                      oSaleInvoiceDetails.GoodID = item.goodId;
                      oSaleInvoiceDetails.UOMID = uom;
                      oSaleInvoiceDetails.Quantity = Convert.ToInt32(Math.Abs(ratio < 0 ? itemQuantity / ratio : itemQuantity * ratio));
                      oSaleInvoiceDetails.Price = SafeConvert.ToNullable<double>(((string)item.price).Replace("{", "").Replace("}", ""));
                      oSaleInvoiceDetails.TaxRateID = SafeConvert.ToNullable<int>(((string)item.taxRateID).Replace("{", "").Replace("}", ""));
                      oSaleInvoiceDetails.AccountID = SafeConvert.ToNullable<int>(((string)item.accountID).Replace("{", "").Replace("}", ""));
                      if (saleType == 0 || saleType == 2)
                          oSaleInvoiceDetails.Discount = SafeConvert.ToNullable<double>(((string)item.discount).Replace("{", "").Replace("}", ""));
                      oSaleInvoiceDetails.TotalMoney = SafeConvert.ToNullable<double>(((string)item.totalMoney).Replace("{", "").Replace("}", ""));
                      oSaleInvoiceDetails.Description = item.description;
                      oSaleInvoice.SaleInvoiceDetails.Add(oSaleInvoiceDetails);
                      //db.SaleInvoiceDetails.Add(oSaleInvoiceDetails);
                  }
              }

              //db.SaveChanges();
              manager.Save();

              if (status == 1) //push notification - NgDang
              {
                  var devices = new GenericManager<Device>().Get();
                  try
                  {
                      foreach (var deviceItem in devices)
                      {
                          var _pushNotificationApple = new PushNotificationApple();
                          _pushNotificationApple.SendNotification(deviceItem.DeviceToken, invoiceNo, "SO", 1);
                      }
                  }
                  catch { }
              }

              if (!saleInvoiceID.HasValue)
              {
                  if (saleType != 2)
                      Utility.UpdateNextNumber(CommonLib.EnumHelper.GetDescription(CodeType.SaleOrder), Constant.CODE_LENGTH, "");
                  else
                      Utility.UpdateNextNumber(CommonLib.EnumHelper.GetDescription(CodeType.SampleOrder), Constant.CODE_LENGTH, "");
              }

              //SO is approved by manager   (200- Sale : Credit ; Account Receivable (610) : Debit )
              if (oSaleInvoice.Status == 2)
              {
                  Utility.CreateAccountTransaction(0, oSaleInvoice.ID, null, null);
              }
              result = oSaleInvoice.ID.ToString();
          }
          catch (Exception ex)
          {
              result = "ERROR: " + ex.Message;
          }
      }
      else
      {
          result = "ERROR: Session is time out";
      }
      return serializer.Serialize(result);
    }

    [WebMethod(EnableSession = true)]
    [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
    public string SaveSaleInvoiceRepeating(int? saleInvoiceID, int? supplierID, string supplierName, string createDate, string dueDate,
                                     string invoiceNo, string reference, int? currencyID, int? vatID, int userID, float? subTotal,
                                     float? totalTax, float? totalMoney, int status, int saleType, string saleInvoiceDetail, int weekOrMonth, int listDate)
    {
      string result = string.Empty;
      try
      {
        var manager = new GenericManager<SaleInvoice>();
        var oSaleInvoice = manager.FindById(saleInvoiceID);
        if (oSaleInvoice != null)
        {
          oSaleInvoice.SaleInvoiceDetails.ToList().ForEach(manager.Delete);
        }
        else
        {
          if (manager.Get().Any(x => x.Code == invoiceNo))
          {
            result = "ERROR: " + Resources.Resource.Common_InvoiceUnique;
            Utility.UpdateNextNumber(CodeType.SaleOrder.GetDescription(), Constant.CODE_LENGTH, "");
            invoiceNo = Utility.GetCode(CodeType.SaleOrder.GetDescription());
          }

          oSaleInvoice = new SaleInvoice();
          manager.Add(oSaleInvoice);
          oSaleInvoice.CreatedUserID = userID;
          oSaleInvoice.RemainMoney = totalMoney;
          oSaleInvoice.CompanyID = AppContext.RequestVariables.CurrentUser.CompanyID;
        }

        var contact = new ContactService().GetContactByName(supplierName, 1);
        oSaleInvoice.Status = status;
        oSaleInvoice.CreatedDate = !string.IsNullOrEmpty(createDate) ? Convert.ToDateTime(createDate) : DateTime.Now;
        oSaleInvoice.Code = invoiceNo;
        oSaleInvoice.ContactName = supplierName;
        oSaleInvoice.ContactID = contact.ID;
        oSaleInvoice.ContactAddress = contact.PostAddress;
        //oSaleInvoice.DueDate = !string.IsNullOrEmpty(dueDate) ? Convert.ToDateTime(dueDate) : DateTime.Now;
        if (status == 0)
        {
          var dateNow = DateTime.Now;
          var day = dateNow.Day;
          var dayDueDate = Convert.ToInt32(dueDate);
          var dateResult = new DateTime();
          int? dataPlusOrSubStract;
          #region GetDate
          if (day > Convert.ToInt32(dueDate))
          {
            dataPlusOrSubStract = day - dayDueDate;
            dateResult = dateNow.AddDays(Convert.ToDouble(-dataPlusOrSubStract));
          }
          if (day < Convert.ToInt32(dueDate))
          {
            dataPlusOrSubStract = dayDueDate - day;
            dateResult = dateNow.AddDays(Convert.ToDouble(dataPlusOrSubStract));
          }
          if (day == dayDueDate)
          {
            dateResult = dateNow;
          }
          #endregion
          if (listDate == 0)
          {
            oSaleInvoice.DueDate = dateResult.AddMonths(1);

          }
          if (listDate == 1)
          {
            oSaleInvoice.DueDate = Convert.ToDateTime(createDate).AddDays(dayDueDate);
          }
          if (listDate == 2)
          {
            oSaleInvoice.DueDate = dateResult;
          }
        }
        if (status == 2)
        {
          oSaleInvoice.ApprovalUserID = userID;
        }

        oSaleInvoice.StockID = Constant.CURRENT_STOCK_ID;
        oSaleInvoice.CurrencyID = currencyID;
        oSaleInvoice.UseVAT = vatID;
        oSaleInvoice.Reference = reference;
        oSaleInvoice.SubTotal = subTotal;
        oSaleInvoice.TotalTax = totalTax;
        oSaleInvoice.TotalMoney = totalMoney;
        oSaleInvoice.Type = saleType;

        dynamic array = JsonConvert.DeserializeObject(saleInvoiceDetail);
        foreach (var item in array)
        {
          if (item.goodId > 0)
          {
            var quantity = ((string)item.quantity).Replace("{", "").Replace("}", "");
            var uom = Convert.ToInt32(((string)item.uomId ?? "0").Replace("{", "").Replace("}", ""));
            var ratio = Convert.ToDouble(((string)item.ratio ?? "0").Replace("{", "").Replace("}", ""));
            var itemQuantity = Convert.ToDouble(quantity == "" ? "0" : quantity);

            var oSaleInvoiceDetails = new SaleInvoiceDetail();
            oSaleInvoiceDetails.SaleInvoiceID = oSaleInvoice.ID;
            oSaleInvoiceDetails.GoodID = item.goodId;
            oSaleInvoiceDetails.UOMID = uom;
            oSaleInvoiceDetails.Quantity = Convert.ToInt32(Math.Abs(ratio < 0 ? itemQuantity / ratio : itemQuantity * ratio));
            oSaleInvoiceDetails.Price = SafeConvert.ToNullable<double>(((string)item.price).Replace("{", "").Replace("}", ""));
            oSaleInvoiceDetails.TaxRateID = SafeConvert.ToNullable<int>(((string)item.taxRateID).Replace("{", "").Replace("}", ""));
            oSaleInvoiceDetails.AccountID = SafeConvert.ToNullable<int>(((string)item.accountID).Replace("{", "").Replace("}", ""));
            if (saleType == 0)
              oSaleInvoiceDetails.Discount = SafeConvert.ToNullable<double>(((string)item.discount).Replace("{", "").Replace("}", ""));
            oSaleInvoiceDetails.TotalMoney = SafeConvert.ToNullable<double>(((string)item.totalMoney).Replace("{", "").Replace("}", ""));
            oSaleInvoiceDetails.Description = item.description;
            oSaleInvoice.SaleInvoiceDetails.Add(oSaleInvoiceDetails);
          }
        }
        manager.Save();
        if (!saleInvoiceID.HasValue)
          Utility.UpdateNextNumber(CodeType.SaleOrder.GetDescription(), Constant.CODE_LENGTH, "");
        if (oSaleInvoice.Status == 2)
        {
          Utility.CreateAccountTransaction(0, oSaleInvoice.ID, null, null);
        }
        result = oSaleInvoice.ID.ToString();
      }
      catch (Exception ex)
      {
        result = "ERROR: " + ex.Message;
      }
      return serializer.Serialize(result);
    }

    [WebMethod(EnableSession = true)]
    [ScriptMethod(ResponseFormat = ResponseFormat.Json)]
    public string CheckMinPrice(int userID, int saleOrderID)
    {
      string result = string.Empty;
      try
      {
        if (UserService.InAdminRole(userID))
          result = "Ok";
        else
        {
          var manager = new GenericManager<SaleInvoice>();
          var saleInvoiceItem = manager.FindById(saleOrderID);
          foreach (var item in saleInvoiceItem.SaleInvoiceDetails)
          {
            if (item.Price < item.Good.MiniminePrice)
            {
              return serializer.Serialize("fail");
            }
          }
        }

        result = "Ok";
      }
      catch (Exception ex)
      {
        result = "ERROR: " + ex.Message;
      }
      return serializer.Serialize(result);
    }

  }
}
