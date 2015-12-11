@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@{
    shoppana.Models.SortingPagingInfo info = ViewBag.SortingPagingInfo;
}
@section featured {
<div id="content" class="full">
<script src="~/Scripts/jquery-1.10.2.min.js"></script>
<script type="text/javascript">
    $(document).ready(function () {
        pagesize = $("#selectPageSize").val();
        GetRecords(0, 0, pagesize);

        $('#selectPageSize').change(
         function () {
             var pagesize = $("#selectPageSize").val()
             GetRecords(0, 0, pagesize);
         }
        );
    });

    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Country2.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize
            }),
            success: OnSuccess,
            failure: function (response) {
                alert(response.d);
            },
            error: function (response) {
                alert(response.d);
            }
        });
    }

    function OnSuccess(response) {
        var data = response.d;
        if (data != null) {
            for (var i = 1; i < data.length; i++) {
            var html = '<tr>';
            html += '<td hidden="hidden">' + data[i].countryId + '</td>';
            html += '<td>' + data[i].countryName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td>' + data[i].currency + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Country/Edit?iD=' + data[i].countryId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].countryId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage + endPage ; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage + endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + currentPage + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + startPage + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage) + 1;
        }

        if (currentPage == '>>') {
            startPage = 1000000;
            currentPage = 1000000;
        }

        if (currentPage == '<') {
            currentPage = parseInt(startPage) - 1;
            if (startPage > 0) {
                startPage = startPage - 1;
            }
        }
        if (currentPage == '<<') {
            startPage = 0;
            currentPage = 0;
        }

        if (currentPage == '...') {
            currentPage = startPage;
            startPage = startPage;
        }
        var pagesize = $("#selectPageSize").val();
        GetRecords(startPage, currentPage, pagesize);
    }

    function doDeleteItem(id) {
        var arrIdValidationName = ["country_id", "country_id"];
        var arrTableValidationName = ["User", "Area"];
        deleteItem(id, arrIdValidationName, arrTableValidationName, "/Country");
    }
  
</script>
@using (Html.BeginForm("Index", "Country", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Country">Country</a>
                </div>
                <div class="con_title">
                    <h1>Country List
                    </h1>
                </div>
                <div class="con_article left">
                    <div class="pagelist">
                        <div id="myTabContent" class="tab-content left">
                            <div class="tab-pane fade active in" id="draft">
                                <div class="tmt_toolbar tooltop right">
                                </div>
                                <div class="left">
                                    <div id="pagelist_top_search" hidden="hidden" class="right">
                                        <div class="input-group">
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Country Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Country/Create">
                                    Create Country
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>country-id</span></th>
                                         <th><span>Country Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Currency</span></th>
                                         <th style="text-align: left; width: 50px;"><span>Edit</span></th>
                                         <th style="text-align: left; width: 50px;"><span>Delete</span></th>
                                      </tr>
                                     <tr class="pagerRow">
                                     </tr>
                                   </table>
                                     <div class="tmt_clr left"></div>
                                    <div class="pag">
                                        <div class="listpag left">
                                            <div class="pagination-container">
                                                <ul class="pagination">
                                                     <label class="left" style="padding-top: 20px !important;">Page</label>
                                                    <li class="activePager">
                                                    </li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="showpage right">
                                            <label class="left">Showing</label>
                                            <select class="form-control" id="selectPageSize">
                                                <option value="5">5</option>
                                                <option value="10">10</option>
                                                <option value="75">75</option>
                                                <option value="100">100</option>
                                            </select>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>
        </div>
        }
        </div>
    }
@{
    ViewBag.Title = "Edit";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    function isInArray(array, search) {
        return (array.indexOf(search) >= 0) ? true : false;
    }

    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Country/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
        var txtcurrency = $('#txtcurrency').val();
        var isEmpty = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
        });
        if (!isEmpty) {
            $.ajax({
                type: "POST",
                url: "../Services/Country2.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    currency: txtcurrency
                }),
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Country has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCountry");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Country does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCountry");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Country name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Country name can not be empty.', 'Message', 255, 400, "#");
        }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if (($("#txtName", tr).val().trim() == arrayName[i].trim())) {
                    $("#txtName", tr).addClass('error');
                }
            }
        });
    }

  function RemoveRow(element) {
    var rowCount = $('#tableGridViewContent tbody tr').length;
    if (rowCount < 2) {
      CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 120, 400, '#');
      return;
    }
    else {
      var tr = $(element).closest('tr');
      tr.remove();
    }
  }
    </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Country</h1>
  </div>
  <div class="con_article left form-horizontal">

    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">currency</th>
                </thead>
                <tbody id="insertRow">
                    @if(ViewBag.dtv !=null){
                    <tr class="old">
                        <td class="paddingr5 paddingl15">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[0]" />
                            <input type="text" id="txtName" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[1]" />
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtDescription" class="form-control description" value="@ViewBag.dtv.Rows[0].ItemArray[2]"  />
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtcurrency" class="form-control description" value="@ViewBag.dtv.Rows[0].ItemArray[3]"  />
                        </td>
                    </tr>
                    }
                </tbody>
            </table>
      <div style="clear: both;"></div>
      <div class="tmt_clr left"></div>
      <div style="clear: both;"></div>
      <input type="button" class="btn btn-primary" id="btnSaveSubmit" onclick="UpdateData();" value="Save" style="font-weight:normal;width:69px;background-image:linear-gradient(to bottom, #1A729A, #196C94)"/>
     <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
    </div>
  </div>
</div>
</section>
</div>
</div>
</section>
}
@{
    ViewBag.Title = "CreateCountry";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Country> 
@section featured {
<section class="featured">
<div id="content" class="full">
<div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    function isInArray(array, search) {
        return (array.indexOf(search) >= 0) ? true : false;
    }
    $(document).ready(function () {
        $("#frmMain").validate({
            // Specify the validation rules
            rules: {
                txtName: { required: true },
                txtDescription: { required: false }
            },

            // Specify the validation error messages
            messages: {
                txtName: "Please enter your name."
            },
            submitHandler: function (form) {
                form.submit();
            }
           });

           $('#btnAdd').unbind('click').click(function () {
               var value = $('#QuickImport').css('display');
               if (value == 'none') {
                   $('#QuickImport').css('display', 'block');
               } else {
               }
               return false;
           });
           $('#btnCancelSubmit').click(function () {
               window.location.href = "/Country/";
           });
           $('#btnCancelLoad').click(function () {
               $('#QuickImport').css('display', 'none');
           });

           $("#addline_CreateNew").unbind('click').click(function (e) {
               var $tr = jQuery('div#form_body table#tableGridViewContent').find("tbody tr:last").clone(true);
               jQuery('table#tableGridViewContent').find("tbody tr:last").after($tr);
               e.preventDefault();
               return false;
             });
    });

    function SaveData() {
        var arrName = [];
        var arrDescription = [];
        var isEmpty = false;
        var isDoubleName = false;
        var arrCurrencty = [];
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true)
            {
                isDoubleName =true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrCurrencty.push($("#txtcurrency", tr).val());
        });
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Country2.asmx/AddNewItem",
                    async: false,
                    contentType: "application/json; charset=utf-8",
                    dataType: "json",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        currency: arrCurrencty
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Country has been createdsuccessfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCountry");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Country does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCountry");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Country name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Country name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Country name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if (($("#txtName", tr).val().trim() == arrayName[i].trim())) {
                    $("#txtName", tr).addClass('error');
                }
            }
        });
    }

  function RemoveRow(element) {
    var rowCount = $('#tableGridViewContent tbody tr').length;
    if (rowCount < 2) {
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, '#');
      return;
    }
    else {
      var tr = $(element).closest('tr');
      tr.remove();
    }
  }
     
</script>
    
<div class="con_content view32">
   <div class="con_title">
    <h1>Add New Country</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" novalidate="novalidate">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:340px;text-align:left; padding-left:20px;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
            <th style="width:340px;text-align:left; padding-left:20px;">currency</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
               @if (Model.Count() > 0)
                {
                    foreach (var item in Model)
                    { 
                      <tr>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.countryName) " />
                          </td>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                          </td>
                           <td class="paddingr5 paddingl15">
                              <input type="text" id="txtcurrency" name="txtcurrency" class="form-control description" value="@Html.Raw(item.currency) "/>
                          </td>
                          <td style="text-align: center;">
                              <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                                  
                                  Delete
                              </a>
                          </td>
                      </tr>
                    }
                }
                else
                {
                  <tr class="old">
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtcurrency" name="txtcurrency" class="form-control description" />
                      </td>
                      <td style="text-align: center;">
                          <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                              
                              Delete
                          </a>
                      </td>
                  </tr>
               }
          </tbody>
        </table>
            <div style="clear: both;"></div>
            <div class="row rowbottom margintop15 row100"></div>
            <button class="addline btn btn-add-line" id="addline_CreateNew" type="button" style="background-color: #428bca; color: #fffff0;">
              <i class="tmt_add_line left"></i>
              <span class="right">Add a new line</span>
            </button>
      <div style="clear: both;"></div>
      <div class="tmt_clr left"></div>
      <div style="clear: both;"></div>
      <input type="button" onclick="SaveData();" value="Save" class="btn btn-save" style="font-weight:normal;width:69px;background-image:linear-gradient(to bottom, #1A729A, #196C94)" />
      <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
       </form>
    </div>
    <div class="rsow" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" class="row" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                        &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
                    </form>
                </div>
            </div>
      </div>
  </div>
</div>
</section>
</div>
</div>
</section>
}

@{
    Layout = null;
}

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Panasonic-Login</title>
    <script src="/Scripts/jquery-1.7.2.min.js"></script>
    <script src="/Scripts/jquery-1.7.1.js"></script>
    <script src="/Scripts/jquery-1.11.1.js"></script>
    <script src="/Scripts/jquery-1.11.1.min.js"></script>
    <script src="/Scripts/jquery-ui-1.11.1.min.js"></script>
    <script src="/Scripts/jquery-ui.min.js"></script>
    <link href="/Content/main.css" rel="stylesheet" type="text/css" />
    <script src="/Scripts/bootstrap.js"></script>
    <script src="/Scripts/bootstrap.min.js"></script>
    <script src="/Content/js/custom.js"></script>
    <script type="text/javascript">
        function pressKey(e) {
            var key = e.keyCode ? e.keyCode : e.which;
            if (key == 13) {
                Login();
            }
            return true;
        }

        function Login() {
            var username = $('#txtUserName').val();
            var password = $('#txtPassword').val();
            $.ajax({
                type: "POST",
                url: "../Services/Login.asmx/CheckLogin",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    idUser: username,
                    password: password
                }),
                success: function (data) {
                    var results = data.d;
                    if (results == "success") {
                        var loc = window.location;
                        loc.href = "/DashBoard";
                    } else {
                        CreatePopupMessage('divMessage', 'User name or password is not valid.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/Login/");
                  }
                  },
              error: function (xhr, ajaxOptions, thrownError) {
                  alert(thrownError);
              }
          });
      }

      function checkCapsLock(e, divAlert) {
          var key = e.keyCode ? e.keyCode : e.which;
          var shift = e.shiftKey ? e.shiftKey : ((key == 16) ? true : false);

          if (((key >= 65 && key <= 90) && !shift) || ((key >= 97 && key <= 122) && shift)) {
              document.getElementById(divAlert).innerHTML = 'Caps Lock is ON.';
              document.getElementById(divAlert).style.visibility = 'visible';
          }
          else
              document.getElementById(divAlert).style.visibility = 'hidden';
      }

      function checkWhiteSpace(e) {
          var key = e.keyCode ? e.keyCode : e.which;
          if (key == 32) return false;
          return true;
      }

      function processWhiteSpace(e, divAlert) {
          if (e.value.indexOf(" ") >= 0) {
              document.getElementById(divAlert).innerHTML = 'User Name don\'t allow spaces';
              document.getElementById(divAlert).style.visibility = 'visible';
          }
          else
              document.getElementById(divAlert).style.visibility = 'hidden';
      }
    </script>
</head>
<body class="body_login">
    <div class="container">
        <div id="form_login">
            <div id="form_login_top"></div>
            <div id="form_login_bottom">
                <form role="form">
                    <h1>Panasonic</h1>
                    <p>Login for sales data management</p>
                    <div class="alert alert-danger alert-edit" id="divAlert" style="display: none">
                        <label id="loginError">Login Error</label>
                    </div>
                    <ul class="list-group">
                        <li class="list-group-item"><i class="tmt_icon tmt_user left"></i>
                            <input type="text" id="txtUserName" onkeypress="return pressKey(event);" placeholder="Enter username" value="AM00001" /></li>
                        <li class="list-group-item"><i class="tmt_icon tmt_pass left"></i>
                            <input type="password" id="txtPassword" onkeypress="return pressKey(event);" placeholder="Enter password" value="admin" /></li>
                    </ul>
                    <input type="button" class="btn login_button" value="Login" id="btnLogin" onclick="Login();" />
                </form>
                <div id="form_login_footer" class="left"></div>
            </div>
        </div>
    </div>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <title>Home Page - Pana-Shop</title>
    <link href="/favicon.ico" rel="shortcut icon" type="image/x-icon" />
    <meta name="viewport" content="width=device-width" />
    <link href="/Content/bootstrap.css" rel="stylesheet" />
    <!--[if IE]>
            <link href="/Content/ie.css" type="text/css" rel="stylesheet" />
        <![endif]-->
    <!--[if IE 7]>
            <link href="/Content/ie7.css" type="text/css" rel="stylesheet" />
  <![endif]-->
    <script src="/Scripts/jqsimplemenu.js"></script>
    <script src="/Scripts/jquery-1.7.2.min.js"></script>
    <script src="/Scripts/jquery.maskedinput.min.js"></script>
    <script src="/Scripts/jquery.validate.js"></script>
    <script src="/Scripts/jquery.validate.min.js"></script>
    <script src="/Scripts/jquery-ui-1.8.20.min.js"></script>
    <script src="/Scripts/bootstrap.min.js"></script>
    <link href="/Content/main.css" rel="stylesheet" type="text/css" />

    @Styles.Render("~/Content/css")
    @Styles.Render("~/Content/themes/base/css")
    @Scripts.Render("~/bundles/jquery")
    @Scripts.Render("~/bundles/jqueryui")
    @Scripts.Render("~/bundles/modernizr")
    <script src="/Scripts/modernizr-2.6.2.js"></script>
    <script src="/Scripts/jqsimplemenu.js"></script>
    <script src="/Scripts/main.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jquery.jqplot.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.barRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.pieRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.categoryAxisRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.pointLabels.js"></script>
    <link rel="stylesheet" type="text/css" href="~/Scripts/jplot/jquery.jqplot.css" />
    <script src="/Content/js/custom.js"></script>
    <script type="text/javascript">
        $('#logout').click(function () {
            var url = "/wbLogin/Logout";
            $.ajax(
                {
                    type: "POST",
                    url: url,
                    success: function (data) {
                        window.location.href = data;
                    }
                });
        });

    </script>

    <style type="text/css">
        #tblExcel {
            width: 1000px;
            border: none;
            background-color: #000000;
        }

        .tdColumnHeader {
            padding: 2px 2px 2px 2px;
            text-align: center;
            font-family: Verdana;
            font-size: 12px;
            font-weight: bold;
            background-color: cornflowerblue;
            color: #FFFFFF;
        }

        .tdCellData {
            padding: 2px 2px 2px 2px;
            font-family: Verdana;
            font-size: 12px;
            background-color: aqua;
            color: #000000;
        }
    </style>
</head>
<body>
    <input type="hidden" value="0" id="hdfValue" />
    <!---------------HEADER--------------------->
    <!---------------NEW HEADER--------------------->
    <div id="header" class="full">
        <div class="tmt_container">
            <div id="logo" class="left header">
                <b style="font-size: 1.8em;">Panasonic</b>
            </div>
            <div class="right header">
                <ul class="left">
                    <li class="dropdown">
                        <a href="javascript:void(0);" class="dropdown-toggle" data-toggle="dropdown">Help <b class="caret"></b></a>
                    </li>
                    @* <li class="dropdown">
                  <a href="javascript:void(0);" class="dropdown-toggle" data-toggle="dropdown">Language <b class="caret"></b></a>
                  <ul class="dropdown-menu">
                      <li><a href="/Home/ChangeCurrentCulture/1/">ThaiLand</a></li>
                      <li><a href="/Home/ChangeCurrentCulture/0/">English</a></li>
                      <li><a href="/Home/ChangeCurrentCulture/2/">China</a></li>
                  </ul>
              </li>*@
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
                    <li><a href="javascript:void(0);"><i class="tmt_icon tmt_admin left"></i>admin</a></li>
                    <li>
                        <form action="/Login/Logout" id="logoutForm" method="post">
                            <input name="__RequestVerificationToken" type="hidden" value="sHpgmpr2XaTgBnM0mXvLfxiCjWHsP75w8OZMCt8mfXtRLuiYkcWuGecgwdsPFmorCIyfr6B1OHcpN7FJG_YJ6QcLdl9dcvw_o0z3Gn4WiAo1" />
                            <a href="/Login"><i class="tmt_icon tmt_logout left"></i>Logout</a>
                        </form>
                    </li>
                </ul>
            </div>
        </div>
    </div>
    <!---------------END MENU--------------------->
    <div id="content" class="full">
        <div class="tmt_container">
            <section class="Menus">
                <div id="content_menu">
                    @{
                        <ul class="menu">
                            @for (int i = 0; i < ViewBag.RowsmennuParent; i++)
                            { 
                                <li><a href="#"><span>@ViewBag.mennuParent.Rows[i].ItemArray[4]</span></a>
                                    <ul class="haschild">
                                        <li class="arrow_top"></li>
                                        @for (int j = 0; j < ViewBag.RowsmennuChild; j++)
                                        {
                                            //validate parent-child relationship 
                                            if (ViewBag.mennuParent.Rows[i].ItemArray[0].ToString().Equals(ViewBag.mennuChild.Rows[j].ItemArray[2].ToString()))
                                            {
                                            <li class="item_parent">
                                                <a href="/@ViewBag.mennuChild.Rows[j].ItemArray[1]">@ViewBag.mennuChild.Rows[j].ItemArray[4]</a>
                                            </li>
                                            }
                                        }
                                    </ul>
                                </li>
                            }
                        </ul>
                    }
                </div>
            </section>
        </div>
    </div>
    <div id="body">
        @RenderSection("featured", required: false)
    </div>
    <div id="divMessage" name="divMessage" title="Basic dialog" style="background: #FFFFFF;"></div>
    <div id="footer" class="full">
        <div class="tmt_container">
            <p>
                © 2014 - Panasonic MVC Application - Version 1.34
            </p>
        </div>
    </div>
</body>
</html>
