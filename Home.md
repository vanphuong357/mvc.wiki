@using System.Globalization
@using System.Threading;

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>@ViewBag.Title - TMT ERP</title>
  <link href="~/favicon.ico" rel="shortcut icon" type="image/x-icon" />
  <meta name="viewport" content="width=device-width" />
  <link href="@Url.Content("~/Content/bootstrap.css")" rel="stylesheet" />

  <!--[if IE]>
            <link href="~/Content/ie.css" type="text/css" rel="stylesheet" />
        <![endif]-->
  <!--[if IE 7]>
            <link href="~/Content/ie7.css" type="text/css" rel="stylesheet" />
        <![endif]-->

  
  @*<script src="@Url.Content("~/Scripts/1.10.2.jquery.min/jquery.min.js")"></script>*@
  <script src="@Url.Content("~/Content/js/jquery.min.js")"></script>
  <script src="@Url.Content("~/Scripts/1.10.3.jquery-ui.min/jquery-ui.min.js")"></script>
  <script src="@Url.Content("~/Scripts/ERPScripts/jquery.formatCurrency-1.4.0.js")"></script>
  <script src="@Url.Content("~/Scripts/jquery-check-all.js")"></script>
  <script src="@Url.Content("~/Scripts/custom.js?rnd=" + Guid.NewGuid().ToString())"></script>
  <script src="@Url.Content("~/Scripts/ext.js?rnd=" + Guid.NewGuid().ToString())"></script>
  <script src="@Url.Content("~/Content/js/bootstrap.js")"></script>
  <script src="@Url.Content("~/Content/js/jqsimplemenu.js")"></script>
  <script src="@Url.Content("~/Content/js/main.js?rnd=" + Guid.NewGuid().ToString())"></script>
  <script src="@Url.Content("~/Scripts/jquery.numeric.js")"></script>
  <script src="@Url.Content("~/Scripts/jquery.validate.js")"></script>
  <script src="@Url.Content("~/Scripts/jquery.maskedinput.min.js")"></script>
  @*<script src="@Url.Content("~/Scripts/jquery.popup.js")"></script>*@
  <script src="@Url.Content("~/Scripts/Highcharts-3.0.1/js/highcharts.src.js")"></script>
  <script src="@Url.Content("~/Scripts/Highcharts-3.0.1/js/highcharts-more.js")"></script>
  <script src="@Url.Content("~/Scripts/Highcharts-3.0.1/js/modules/funnel.js")"></script>
  <script src="@Url.Content("~/Scripts/globalization/en-US.js")"></script>
  <script src="@Url.Content("~/Scripts/core.js")"></script>
  <script src="@Url.Content("~/Scripts/parser.js")"></script>
  @*auto complete *@
  <link href="@Url.Content("~/Content/jquery.ui.autocomplete.css")" rel="stylesheet" />
  <script src="@Url.Content("~/Scripts/jquery.ui.autocomplete.js")"></script>
  @*auto complete *@
  <link href="~/Content/redmond/jquery-ui-1.10.3.custom.css" rel="stylesheet" />
  <link href="@Url.Content("~/Content/main.css")" rel="stylesheet" type="text/css" />
  <style type="text/css">
    /*Thêm tạm*/
    .pagination > .active > a {
      border-radius: 3px !important;
    }

    .pag .listpag ul li {
      padding: 0px 2px !important;
      margin: 2px !important;
    }

    .pagination > li > a {
      padding: 4px !important;
      border: none !important;
    }

    .pag label {
      padding-top: 2px !important;
    }

    table {
      float: left;
    }

    .caret {
      /*margin-top: 10px !important;*/
    }

    .dropdown-menu {
      margin: 0px !important;
    }
  </style>
  <script type="text/javascript">
    $(document).ready(function () {
      custom.Init();
      $('.currency').formatCurrency();

      $('.currency').blur(function () {
        $('.currency').formatCurrency();
      });

      $('#logout').click(function () {
        var url = "/Login/Logout";

        $.ajax(
            {
              type: "POST",
              url: url,
              success: function (data) {
                //window.location.href = data;
              }
            });
      });

      $('.dropdown-menu').mouseleave(function () {
        $("body").trigger("click");
      });
    });

    /*************************** LLam update 25.3.2014 **********************************/
    function NewSalePurchase(status) {

      if (status == 0) {
        //location.href = "/SaleInvoice/Create/";
        location.href = "/SaleInvoice/Create/?isVat=1"; // Sale Order has VAT 
      }
      if (status == 1) {
        location.href = "/Purchase/Create/";
      }
      if (status == 2) {
        location.href = "/purchase/CreateCreditNotePurchase/";
      }
      if (status == 3) {
        location.href = "/SaleInvoice/CreateRepeatingInvoice/";
      }
      if (status == 4) {
        location.href = "/SaleInvoice/CreateCreditNote/";
      }

      if (status == 5) {
        //location.href = "/SaleInvoice/Create/";
        location.href = "/SaleInvoice/Create/?isVat=0"; // Sale Order hasn't VAT 
      }
    }

    /****************************LLam end updating 25.3.2014*********************************/

    $(document).ready(function () {
      $('.PagedList-skipToLast').find('a').html('>>');
      $('.PagedList-skipToNext').find('a').html('>');
      $('.PagedList-skipToPrevious').find('a').html('<');
      $('.PagedList-skipToFirst').find('a').html('<<');
      $('.PagedList-ellipses').find('a').html('..');

      var currentUserID = $('#hdCurrentUserID').val();
      setControlShowHide(currentUserID, 'Menu');
    });

    var prefixDialog;

    function showPrefixSettings() {
      $.ajax({
        type: "GET",
        url: "/Setting/GetPrefixSettings",
        success: function (data) {
          
          if (data.indexOf('<table>') != 0) {
            location.reload();
            return false;
          }

          prefixDialog = $('#prefix-startnumber');
          prefixDialog.empty().append('<p style="width: 100%; font-weight: bold; font-size: 12px; margin-top: 10px; margin-bottom: 5px; text-align: center;">' + data + ' </p><br/><br/>').dialog({
            title: '@Resources.Resource.Prefix_Title',
            modal: true,
            width: 'auto',
            autoOpen: true,
            position: ['top', 50],
            buttons: {
              'OK': function () {
                //setTimeout(function () { savePrefixSettings(); }, 10);
                savePrefixSettings();
              }
            }
          });
        },
        error: function () {
          location.reload();
        }
      });
        }

        function savePrefixSettings() {
          var types = [];
          var prefixs = [];
          var credits = [];
          var nexts = [];

          $('.prefix-item').each(function () {
            types.push($(this).find('.item-type').val());
            prefixs.push($(this).find('.item-prefix').val());
            credits.push($(this).find('.item-cn').val());
            nexts.push($(this).find('.item-nn').val());
          });

          $.ajax({
            type: 'POST',
            url: '/Setting/SavePrefixSettings',
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
              types: types,
              prefixs: prefixs,
              credits: credits,
              nextNumbers: nexts
            }),
            complete: function (e) {
              if (e.responseText == 'ok') prefixDialog.dialog('close');
            }
          });
        }
  </script>
  @{var currentUser = TMT.ERP.Commons.AppContext.RequestVariables.CurrentUser;
    var userName = currentUser == null ? "" : currentUser.UserName;
    var x = Session["Tab"] ?? 0;
  }
  @*        @Styles.Render("~/Content/css")*@
  @Scripts.Render("~/bundles/modernizr")

</head>
<body>
  <input type="hidden" value="@x" id="hdfValue"/>
  <!---------------HEADER--------------------->
  <!---------------NEW HEADER--------------------->
  <div id="header" class="full">
    <div class="tmt_container">
      <div id="logo" class="left header">
        <a href="javascript:void(0);">
          <img src="/Content/imgs/logo.png" /></a>
      </div>
      <div class="right header">
        <ul class="left">
          <li id="countmessage">
            <a href="javascript:void(0);">
              <i class="tmt_icon tmt_email left"></i>
              <span>Message</span>
              <span id="countMessage">5</span>
            </a>
          </li>

          <li class="dropdown">
            <a href="javascript:void(0);" class="dropdown-toggle" data-toggle="dropdown">MY TMT <b class="caret"></b></a>
          </li>
          <li class="dropdown">
            <a href="javascript:void(0);" class="dropdown-toggle" data-toggle="dropdown">Help <b class="caret"></b></a>
          </li>
          <li class="dropdown">
            <a href="javascript:void(0);" class="dropdown-toggle" data-toggle="dropdown">Language <b class="caret"></b></a>
            <ul class="dropdown-menu">
              @{
                CultureInfo currentCulture = Thread.CurrentThread.CurrentCulture;
                <li><a href="/Home/ChangeCurrentCulture/1/">ThaiLand</a></li>
                <li><a href="/Home/ChangeCurrentCulture/0/">English</a></li>
                <li><a href="/Home/ChangeCurrentCulture/2/">China</a></li>
              }
            </ul>
          </li>
          <li class="dropdown">Version 1.34
          </li>
        </ul>
      </div>
    </div>
  </div>
  <!---------------END NEW HEADER--------------------->
  <!---------------MENU--------------------->
  <div id="menu" class="full">
    <div class="tmt_container">
      <div class="left breadcrumbs">
        <span class="home"><i class="tmt_icon tmt_home left"></i>Home</span>/<span>InventoryMachine</span>/<span>Management Machine</span>/<a href="#">Capacity Planning</a>
      </div>
      <div class="right">
        <ul>
          <li><a href="javascript:void(0);"><i class="tmt_icon tmt_admin left"></i>@userName</a></li>
          <li>
            @using (Html.BeginForm("Logout", "Login", FormMethod.Post, new { id = "logoutForm" }))
            {
              @Html.AntiForgeryToken()
              <a href="javascript:document.getElementById('logoutForm').submit()"><i class="tmt_icon tmt_logout left"></i>Logout</a>
            }
          </li>
        </ul>
      </div>
    </div>
  </div>
  <!---------------END MENU--------------------->

  <input type="hidden" id="hdCurrentUserID" value="@currentUser.ID" />
  <div id="content" class="full">
    <div class="tmt_container">
      <div id="content_menu">
        <ul class="menu">
          <li><a href="/home"><span>Dashboard</span></a></li>
          <li>
            <a href="javascript:void(0);"><span>Inventory</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li class="item_parent">
                <a href="javascript:void(0);">Machine Management</a>
                <ul>
                  <li><a href="/ProductionMonitors/">Machine Capacity Planning</a></li>
                </ul>
              </li>
              <li class="item_parent">
                <a href="javascript:void(0);">Processing</a>
                <ul>
                  <li><a href="/WorkOrder/All/">Work Order</a></li>
                  <li><a href="/AllocWO/">Allocate</a></li>
                </ul>
              </li>
              <li class="item_parent">
                <a href="javascript:void(0);">Stock</a>
                <ul>
                  <li><a href="/StockMovement/Draft/">Transfer Stock</a></li>
                  <li><a href="/Stock/StockManagement?search=0">Stock Management</a></li>
                </ul>
              </li>
              <li class="item_parent">
                <a href="javascript:void(0);">Incoming Shipment</a>
                <ul>
                  <li><a href="/IncomingShipment/">From purchase order</a></li>
                  <li><a href="/IncomingShipment/ShipmentDraftFromWO">From work order</a></li>
                </ul>
              </li>
              <li class="item_parent">
                <a href="javascript:void(0);">Outgoing Shipment</a>
                <ul>
                  <li><a href="/OutgoingShipment/" id="outShipToSO">To sale order</a></li>
                  <li><a href="/OutgoingShipment/ShipmentDraftToWO" id="outShipToWO">To work order</a></li>
                </ul>
              </li>
            </ul>
          </li>
          <li>
            <a href="javascript:void(0);"><span>Accounting</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li>
                <a href="/BankAccounts/" id="mnuBankAccount">Bank account</a>
              </li>
              <li>
                <a href="/Invoice/PayableAwaiting/" id="mnuAccountPayable">Account payable</a>
              </li>
              <li>
                <a href="/Invoice/ReceivableAwaitingApprove/" id="mnuAccountReceivable">Account Receivable</a>
              </li>
              <li>
                <a href="/Invoice/SampleOrderUnfinish/">Sample Order Invoice</a>
              </li>
              <li>
                <a href="/ReminderReceipt/Reminder?page=1">@Resources.Resource.Menu_ReceiptReminder</a>
              </li>
              <li>
                <a href="/PayRun/">Pay Roll</a>
              </li>
              <li>
                <a href="/ExpensiveClaim/CurrentClaim/">Expense Claims</a>
              </li>
              <li>
                <a href="/FixedAssets/">Fixed Asset</a>
              </li>

            </ul>
          </li>
          <li>
            <a href="javascript:void(0);"><span>Sales</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li>
                <a href="/SaleInvoice/Dashboard/">Sale Order</a>
              </li>
              <li>
                <a href="/SaleInvoice/CreateSampleOrder/">
                  @Resources.Resource.SaleInvoice_Create_NewSampleOrder
                </a>
              </li>
            </ul>
          </li>
          <li>
            <a href="javascript:void(0);"><span>Purchase</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li>
                <a href="/Purchase/Dashboard/">Purchase Order</a>
              </li>
            </ul>
          </li>
          <li>
            <a href="javascript:void(0);"><span>Contacts</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li>
                <a href="/Contacts/">Contacts</a>
              </li>
              <li>
                <a href="/Contacts/Customer/">Customer</a>
              </li>
              <li>
                <a href="/Contacts/Supplier/">Supplier</a>
              </li>
              <li>
                <a href="/Contacts/Employee/">Employee</a>
              </li>
            </ul>
          </li>
          <li>
            <a><span>Reports</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li>
                <a href="javascript:void(0);">All Reports</a>
              </li>
              <li>
                <a href="/Report/Profit_Loss/">Profit and Loss</a>
              </li>
              <li>
                <a href="/Report/Inventory_Items_Summary/">Inventory Items Summary</a>
              </li>
              <li>
                <a href="/Report/CashSummary_Report/">Cash Summary</a>
              </li>
              <li>
                <a href="/Report/Customer_Invoice_Report/">Customer Invoice</a>
              </li>
              <li>
                <a href="/Report/Supplier_Invoice_Report/">Supplier Invoice</a>
              </li>
            </ul>
          </li>
          <li>
            <a href="javascript:void(0);"><span>Settings</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
            <ul class="haschild">
              <li class="arrow_top"></li>
              <li>
                <a href="/ProductTypes/">Inventory Types</a>
              </li>
              <li>
                <a href="/Category/">Inventory Categories</a>
              </li>
              <li>
                <a href="/Good/">Inventory Items</a>
              </li>
              <li>
                <a href="/Assortment/">Assortment</a>
              </li>
              <li>
                <a href="/Assortment/AssortmentItems">Assortment Properties</a>
              </li>
              <li>
                <a href="/BOM/">Inventory BOM</a>
              </li>
              <li>
                <a href="/Stock/">Stocks</a>
              </li>

              <li>
                <a href="/Location/">Locations</a>
              </li>

              <li>
                <a href="/WorkCenter/">Work Center</a>
              </li>
              @*<li>
                <a href="/UOMCategory/">@Resources.Resource.Menu_Settings_UOMCategory</a>
              </li>*@
              <li>
                <a href="/UOM/">UOM</a>
              </li>
              <li>
                <a href="/Currency/">Currencies</a>
              </li>
              <li>
                <a href="/Machines/">Machines</a>
              </li>
              <li>
                <a href="/PayItems/">Pay Items</a>
              </li>
              <li>
                <a href="/TaxRate/">Tax Rate</a>
              </li>
              <li>
                <a href="/Accounts/">Chart of Account</a>
              </li>
              <li>
                <a href="/Company/">Company</a>
              </li>
              <li>
                <a href="javascript:;" onclick="showPrefixSettings()">@Resources.Resource.Prefix_MenuTitle</a>
              </li>
            </ul>
          </li>
          @if (currentUser != null && currentUser.ID == 1)
          {
            <li>
              <a href="javascript:void(0);"><span>Permission</span><i class="tmt_icon tmt_arrow right icon_content_menu"></i></a>
              <ul class="haschild">
                <li class="arrow_top"></li>
                <li>
                  <a href="/Function/">Function</a>
                </li>
                <li>
                  <a href="/Control/">Control</a>
                </li>
                <li>
                  <a href="/Roles/">Roles</a>
                </li>
                <li>
                  <a href="/Users/">Users</a>
                </li>
              </ul>
            </li>
          }
        </ul>
      </div>
      @RenderSection("featured", required: false)
      @*<section class="content-wrapper main-content clear-fix">*@
      <section class="con_content left">
        @RenderBody()
      </section>
    </div>
  </div>
  <div id="prefix-startnumber" class="prefix-startnumber" style="display: none"></div>
  <!---------------FOOTER--------------------->
  <div id="footer" class="full">
    <div class="tmt_container">
      <p>
        © 2014 - CMC MVC Application - Version 1.34
      </p>
    </div>
  </div>
  <!---------------END FOOTER--------------------->
  @RenderSection("scripts", required: false)
</body>
</html>
