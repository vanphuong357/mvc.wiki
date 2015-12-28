@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ViewCategories</title>
</head>
<body>
    <div>
        <div style="width: 100%; float: left; height: 150px;" class="bovien">
                <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                      <thead>
                        <th><span>Category Name</span></th>
                        <th><span>Level</span></th>
                      </thead>
                      <tbody id="insertRow">
                           @for (int i = 0; i < ViewBag.NumCount; i++)
                            { 
                            <tr class="pagerRow">
                                <td>
                                    @ViewBag.dataView.Rows[i].ItemArray[3]
                                </td>
                                <td>
                                    @ViewBag.dataView.Rows[i].ItemArray[4]
                                </td>
                            </tr>
                            }
                      </tbody>
                </table>
            </div>
    </div>
</body>
</html>

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@using System.Data;
@model IEnumerable<shoppana.Models.User> 

@{
    shoppana.Models.SortingPagingInfo info = ViewBag.SortingPagingInfo;
}

@section featured {
    <script type="text/javascript">
        $(document).ready(function () {
            /* Control filter function */
            $("#drdCountry").change(function () {
                pagesize = $("#selectPageSize").val();
                country = $("#drdCountry").val();
                permission = $("#drdPermission").val();
                GetRecords(0, 0, pagesize, country, permission);
            });

            $("#drdPermission").change(function () {
                pagesize = $("#selectPageSize").val();
                country = $("#drdCountry").val();
                permission = $("#drdPermission").val();
                GetRecords(0, 0, pagesize, country, permission);
            });

            /* Pagging Function */
            pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize, '', '');

            $('#selectPageSize').change(function () {
                 var pagesize = $("#selectPageSize").val()
                 GetRecords(0, 0, pagesize,'','');
            });

            /* hide filter */
            hideFilter(true);
        });

        function GetRecords(startPage, currentPageIndex, pagesize, idCountry, idPermission) {
            $('#dvLoader').fadeIn(2500);
            $('.activePager').empty();
            var rowCount = $('#tableGridViewContent tbody tr').length;
            $("table").find('tr').slice(1, rowCount).remove();
            $.ajax({
                type: "POST",
                url: "../Services/UserWeb.asmx/LoadData",
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                data: JSON.stringify({
                    startpage: startPage,
                    currentpageindex: currentPageIndex,
                    pagesize: pagesize,
                    idCountry: idCountry,
                    idPermission: idPermission
                }),
                success: OnSuccess,
                failure: function (response) {
                    alert(response.d);
                },
                error: function (response) {
                    alert(response.d);
                }
            });
            $('#dvLoader').fadeOut();
        }

        function OnSuccess(response) {
            var data = response.d;
            if (data != null) {
                var rowCount = $('#tableGridViewContent tbody tr').length;
                $("table").find('tr').slice(1, rowCount).remove();
                for (var i = 1; i < data.length; i++) {
                    var html = '<tr>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblUsername" style="width:120px !important;">' + data[i].userId + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblUsername" style="width:120px !important;">' + data[i].userName + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblFullName" style="width:120px !important;">' + data[i].fullName + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblPermission" style="width:120px !important;">' + data[i].permissionName + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblemail" style="width:120px !important; word-wrap: break-word;">' + data[i].email + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblworkingdate" style="width:120px !important;">' + data[i].start_working_date + '</label></td>';
                    html += '<td style="text-align: center;"><a id="btnEdit" class="btn btn-xs btn-edit" href="/UserWeb/Edit?iD=' + data[i].userName + '">' + '<i class="fa fa-file-fdf-o"></i>' + 'Edit </a>';
                    html += '</td>';
                    html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].userName + '\');" href="#">' + '<i class="fa fa-file-fdf-o"></i>' + 'Delete </a>';
                    html += '</td>';
                    html += '</tr>';
                    $(".headerRow").after(html);
                }

                var endPage = data[0].endPage.valueOf();//pagecount get here
                var currentPage = data[0].currentPage.valueOf();//currentPage get here
                var pageSize = data[0].pageSize.valueOf();//pageSize get here
                var startPage = data[0].startPage.valueOf();//startPage get here
                var totalPage = data[0].totalPage.valueOf();//totalPage get here

                if (currentPage > 0) {
                    $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                    $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
                }

                for (var i = startPage; i < startPage+endPage; i++) {
                    if (i == currentPage) {
                        $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                    }
                    else if (i == (startPage+endPage - 1)) {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                    }
                    else {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                    }
                }


                if (endPage > 1) {
                    $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                    $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
                }

            }
        }

        function getPage(startPage, currentPage) {
            if (currentPage == '>') {
                currentPage = parseInt(startPage);
            }

            if (currentPage == '>>') {
                startPage = startPage;
                currentPage = startPage;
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
            country = $("#drdCountry").val();
            permission = $("#drdPermission").val();
            GetRecords(startPage, currentPage, pagesize, country, permission);
        }

        function doDeleteItem(id) {
            var arrIdValidationName = [];
            var arrTableValidationName = [];
            $("#dialog-confirm").dialog({
                resizable: true,
                height: 197,
                width: 349,
                modal: true,
                buttons: {
                    "Delete": function () {
                        deleteItem(id, arrIdValidationName, arrTableValidationName, "/UserWeb");
                        $(this).dialog("close");
                    },
                    Cancel: function () {
                        $(this).dialog("close");
                    }
                }
            });
        }

        function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
            $(_dialog).dialog({
                title: _title,
                modal: true,
                autoOpen: _openStatus,
                open: function () {
                    $(this).load(_url);
                },
                width: _width,
                height: _height,
                minWidth: _width,
                minHeight: _height,
                resizable: false,
                overlay: true
            });
        }

        function AssignCategory(userName, fullName) {
            Create_Popup("#dialog", "List Categories of " + fullName, 600, 600, "/User/AssignCategory?userName=" + userName, false);
            $jq("#dialog").dialog("open");
        }

        function hideFilter(isHideFilter) {
            if (isHideFilter) {
                $("#filterContainer").hide();
                $("#activeFilter").show();
            }
            else {
                $("#filterContainer").show();
                $("#activeFilter").hide();
            }
        }
    </script>
    <div id="content" class="full">
    @using (Html.BeginForm("Index", "User", FormMethod.Post))
    {
       @Html.Hidden("PageCount", info.PageCount)
       @Html.Hidden("PageSize", info.PageSize)
       @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
       <div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
       <div class="tmt_container">
                <section class="con_content left">
                    <div class="left breadcrumbs">
                        <span>Master Maintenance</span>/
                        <a href="/UserWeb">Web User</a>
                    </div>
                    <div class="con_title">
                        <h1>Web User List</h1>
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
                                                <input class="form-control required" id="searchString" name="searchString" placeholder="Please input User Name" style="width: 250px;" type="text" value="" />
                                                <span class="input-group-btn">
                                                    <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                                </span>
                                            </div>
                                        </div>
                                    </div>
                                    <div id="filterContainer">
                                        User Web Filter (<a id="hideFilter" onclick="hideFilter(true)">-</a>)
                                        <div class="tmt_clr left"></div>
                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Country:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdCountry" name="drdCountry" class="form-control description">
                                                    <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                    @if (ViewBag.drdCountry != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdCountry.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                </select>
                                            </div>
                                        </div>
                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Permission:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdPermission" name="drdPermission" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                    @if (ViewBag.drdPermission != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdPermission.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                </select>
                                            </div>
                                        </div>
                                        <div class="tmt_clr left"></div>
                                    </div>                               
                                
                                    <div id="activeFilter" style="float: left; padding-top:15px">
                                            User Web Filter (<a id="showFilter" onclick="hideFilter(false)">+</a>)
                                    </div>
                                    <div class="tmt_toolbar" style="float: right;">
                                        <a class="btn btn-success" href="/UserWeb/Create">
                                            <i class="fa fa-file-fdf-o"></i>
                                            Add New User
                                        </a>
                                    </div>
                                    <div class="tmt_clr left"></div>
                                    <div class="col-md-12" style="padding-left:0; padding-right:0;">
                                     <div style="width: 100%;">
                                       <table id="tableGridViewContent" style="cellspacing:0; width:100%;" >
                                          <tr class="headerRow">
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">GID</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">User Name</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Full Name</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Permission</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Email</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Start Date</th>
                                            <th style="text-align: left; width: 50px;"><span>Edit</span></th>
                                            <th style="text-align: left; width: 50px;"><span>Delete</span></th>

                                            @*<th style="width:140px !important;text-align:left;padding-left:20px;">Phone No</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Shop</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Gender</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">DoB</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Promoter Ranking</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Outlet Name</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Outlet Ranking</th>
                                            <th style="text-align: left; width: 50px;"><span>AssignCategory</span></th>*@
                                          </tr>
                                         <tr class="pagerRow">
                                         </tr>
                                      </table>  
                                     </div>
                                    </div>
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
                </section>
            </div>
    }
    </div>
}

@{
    ViewBag.Title = "EditUser";
    //Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
    <script type="text/javascript">
        $(document).ready(function () {
            $('#btnCancelSubmit').click(function () {
                window.location.href = "/UserWeb/";
            });

            $("#btnDetail").click(function () {
                $("#Detail").dialog({ modal: true, height: 400, width: 450 });
            });
        });

        function UpdateData() {
            var txtFullName = $('#txtFullName').val();
            var txtName = $('#txtName').val();
            var txtId = $('#txtId').val();
            var txtPassWord = $('#txtPassWord').val();
            var txtPhoneNo = $('#txtPhoneNo').val();
            var isEmpty = false;
            $("#tableGridViewContent tbody tr").each(function () {
                var tr = $(this).closest('tr');
                if ($("#txtName", tr).val().trim() == '') {
                    isEmpty = true;
                    $("#txtName", tr).addClass('error');
                }

                if ($("#txtFullName", tr).val().trim() == '') {
                    isEmpty = true;
                    $("#txtFullName", tr).addClass('error');
                }

                if ($("#drdPermission", tr).val() == null) {
                    isEmpty = true;
                    $("#drdPermission", tr).addClass('error');
                }
            });
            if (!isEmpty) {
                $.ajax({
                    type: "POST",
                    url: "../Services/UserWeb.asmx/Update",
                    data: JSON.stringify({
                        iD: txtId,
                        userName: txtName,
                        fullName: txtFullName,
                        passWord: txtPassWord,
                        phoneNo: txtPhoneNo,
                        permission_id: $('#drdPermission').val(),
                        gender: $('#drdGender').val(),
                        startworkingdate: $('#txtStartWorkingDate').val(),
                        dob: $('#txtDob').val(),
                        email: $('#txtEmail').val(),
                        activation: $('#drdActivation').val(),
                        description: $('#txtDescription').val()
                    }),
                    contentType: "application/json; charset=utf-8",
                    //dataType: "json",
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The User has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUserWeb");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The User does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUserWeb");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'User name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
        }
        else {
            CreatePopupMessage('divMessage', 'User name can not be empty.', 'Message', 255, 400, "#");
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
    </script>
    <section class="featured">
        <div id="content" class="full">
            <div class="tmt_container">
                <section class="con_content left">
                    <div class="con_content view32">
                        <div class="con_title">
                            <h1>Edit User Web</h1>
                        </div>
                        <div class="con_article left form-horizontal">
                            <div class="row" id="form_body">
                                <div class="col-md-12" style="width: 1072px; padding-left: 0; padding-right: 0;">
                                    <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                                        <thead>
                                            <th style="width: 70px !important; text-align: left; padding-left: 20px;">GID<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">User Name<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Full Name<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Password</th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Permission<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Email</th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Start Date</th>
                                            <th style="width: 50px !important; text-align: left;">Edit More</th>
                                        </thead>
                                        <tbody id="insertRow">
                                            @if (ViewBag.viewData != null)
                                            {
                                                <tr class="old">
                                                    @*block 1*@
                                                    <td class="paddingr5 paddingl15" style="width: 70px !important;">
                                                        <label id="lblUsername" style="width: 70px !important;">@ViewBag.viewData.Rows[0].ItemArray[0]</label>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="hidden" id="txtId" value="@ViewBag.viewData.Rows[0].ItemArray[0]" />
                                                        <input type="text" id="txtName" class="form-control name" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[1]" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input  id="txtFullName" type="text" name="txtFullName" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[3]" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="password" id="txtPassWord" name="txtPassWord" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[11]" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <select id="drdPermission" class="form-control description" style="width: 140px !important;">
                                                            @if (ViewBag.drdPermission != null)
                                                            {
                                                                foreach (System.Data.DataRow dataRows in ViewBag.drdPermission.Rows)
                                                                {
                                                                    if (!dataRows[1].ToString().ToLower().Equals("promoter"))
                                                                    {
                                                                        if (dataRows[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[10]))
                                                                        {
                                                                <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                                                        }
                                                                        else
                                                                        {
                                                                <option value='@dataRows[0]'>@dataRows[1]</option>
                                                                        }
                                                                    }
                                                                }
                                                           }
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="email" id="txtEmail" required="required" name="txtEmail" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[9]"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="date" id="txtStartWorkingDate" required="required" name="txtStartWorkingDate" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[7]"/>
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a id="btnDetail" class="btn btn-xs btn-edit" onclick="">
                                                            <i class="fa fa-file-fdf-o">Detail</i>
                                                        </a>
                                                    </td>
                                                </tr>}
                                        </tbody>
                                    </table>
                                </div>
                                <div id="Detail" style="display:none;" title="Promoter Edit Detail : @ViewBag.viewData.Rows[0].ItemArray[3]">
                                    <table>
                                        <tr>
                                            <td style="width: 140px !important;">Phone No.</td>
                                            <td>
                                                <input type="text" id="txtPhoneNo" name="txtPhoneNo" class="form-control" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[4]" />
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Gender</td>
                                            <td>
                                                <select id="drdGender" class="form-control description" style="width: 140px !important;">
                                                    @if (ViewBag.viewData.Rows[0].ItemArray[5] == "Male")
                                                    {
                                                        <option value="Male" selected="selected">Male</option>
                                                        <option value="Female">Female</option>
                                                    }
                                                    else
                                                    {
                                                        <option value="Male">Male</option>
                                                        <option value="Female" selected="selected">Female</option>
                                                    }
                                                </select>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Dob</td>
                                            <td>
                                                <input type="datetime" id="txtDob" required="required" name="txtDob" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[8]" />
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Activation</td>
                                            <td>
                                                <input type="text" id="drdActivation" required="required" name="drdActivation" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[6]"/>
                                            </td>
                                        </tr>
                                        <!--tr>
                                            <td>Country</td>
                                            <td>
                                                <label id="lblCountry" style="width: 70px !important;">@ViewBag.viewData.Rows[0].ItemArray[13]</label>
                                            </td>
                                        </tr-->
                                        <tr>
                                            <td>Description</td>
                                            <td>
                                                <input type="text" id="txtDescription" required="required" name="txtDescription" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[2]"/>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td colspan="2">
                                                <i>- Use Ctrl-Click when you want to select multi Categories.<br />
                                                    <i>- Click button [x] when you finished editing detail info of user.</i>
                                            </td>
                                        </tr>
                                    </table>
                                </div>
                                <div style="clear: both;"></div>
                                <input type="button" class="btn btn-primary" id="btnSaveSubmit" onclick="UpdateData();" value="Save" style="font-weight: normal; width: 69px; background-image: linear-gradient(to bottom, #1A729A, #196C94)" />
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
    ViewBag.Title = "CreateUser";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@using System.Data;
@model IEnumerable<shoppana.Models.UserWeb>

@section featured {
<script type="text/javascript">
    function isInArray(array, search) {
        return (array.indexOf(search) >= 0) ? true : false;
    }

    $(document).ready(function () {
        $("#frmMain").validate({
            // Specify the validation rules
            rules: {
                txtName: "required"
            },
            // Specify the validation error messages
            messages: {
                txtName: "Please enter your name."
            },
            submitHandler: function (form) {
                form.submit();
            }
        });
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/UserWeb/";
        });
        $('#btnAdd').unbind('click').click(function () {
            var value = $('#QuickImport').css('display');
            if (value == 'none') {
                $('#QuickImport').css('display', 'block');
            } else {
            }
            return false;
        });

        $('#btnCancelLoad').click(function () {
            $('#QuickImport').css('display', 'none');
        });

        $("#addline_CreateNew").unbind('click').click(function (e) {
            var $tr = jQuery('div#form_body table#tableGridViewContent').find("tbody tr:last").clone(true);
            jQuery('table#tableGridViewContent').find("tbody tr:last").after($tr);
            //e.preventDefault();
            //return false;
        });

        //$("#txtPhoneNo").keypress(function (event) {

        //    var key = event.which || event.keyCode; //use event.which if it's truthy, and default to keyCode otherwise

        //    // Allow: backspace, delete, tab, and enter
        //    var controlKeys = [8, 9, 13];
        //    //for mozilla these are arrow keys
        //    if ($.browser.mozilla) controlKeys = controlKeys.concat([37, 38, 39, 40]);

        //    // Ctrl+ anything or one of the conttrolKeys is valid
        //    var isControlKey = event.ctrlKey || controlKeys.join(",").match(new RegExp(key));

        //    if (isControlKey) { return; }

        //    // stop current key press if it's not a number
        //    if (!(48 <= key && key <= 57)) {
        //        event.preventDefault();
        //        return;
        //    }
        //});

        //$('#txtPhoneNo').keyup(function () {
        //    //to allow decimals,use/[^0-9\.]/g 
        //    var regex = new RegExp(/[^0-9]/g);
        //    var containsNonNumeric = this.value.match(regex);
        //    if (containsNonNumeric)
        //        this.value = this.value.replace(regex, '');
        //});

    });

    function SaveData() {
        var arrUserID = [];
        var arrName = [];
        var arrDescription = [];
        var arrFullName = [];
        var arrPhoneNo = [];
        var arrGender = [];
        var arrActivation = [];
        var arrstartWorkingDate = [];
        var arrDateOfBirth = [];
        var arrEmail = [];
        //var arrCountryId = [];
        var arrPermissionId = [];
        var arrPassword = [];

        var isEmpty = false;
        var isDoubleName = false;

        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');

            if ($("#txtGID", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtGID", tr).addClass('error');
                $("#txtGID", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
                $("#txtName", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#txtFullName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtFullName", tr).addClass('error');
                $("#txtFullName", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#drdPermission", tr).val() == null) {
                isEmpty = true;
                $("#drdPermission", tr).addClass('error');
                $("#drdPermission", tr).parent().parent().css("background-color", "#FF9999");
            }

            if (isInArray(arrUserID, $("#txtGID", tr).val()) == true) {
                isDoubleGID = true;
                $("#txtGID", tr).addClass('error');
                $("#txtGID", tr).parent().parent().css("background-color", "#FF9999");
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
                $("#txtName", tr).parent().parent().css("background-color", "#FF9999");
            }

            arrUserID.push($("#txtGID", tr).val());
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtFullName", tr).val());
            arrFullName.push($("#txtFullName", tr).val());
            arrPhoneNo.push($("#txtPhoneNo", tr).val());
            arrGender.push($("#drdGender", tr).val());
            arrActivation.push($("#drdActivation", tr).val());
            arrstartWorkingDate.push($("#txtStartWorkingDate", tr).val());
            arrDateOfBirth.push($("#txtDob", tr).val());
            arrEmail.push($("#txtEmail", tr).val());
            //arrCountryId.push($("#drdCountry").val());
            arrPermissionId.push($("#drdPermission", tr).val());
            arrPassword.push($("#txtPassWord", tr).val());
        });

        if (arrUserID.length > 1)
        { $('#dvLoader').fadeIn(2500); }

        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/UserWeb.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        userID: arrUserID,
                        userName: arrName,
                        description: arrDescription,
                        fullName: arrFullName,
                        phoneNo: arrPhoneNo,
                        gender: arrGender,
                        activation: arrActivation,
                        start_working_date: arrstartWorkingDate,
                        date_of_birth: arrDateOfBirth,
                        email: arrEmail,
                        //country_id: arrCountryId,
                        permission_id: arrPermissionId,
                        passWord: arrPassword,
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The User has created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUserWeb");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The User does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUserWeb");
                                return;
                            }
                            else {
                                var arrayName = results.split("#");
                                DisplayWarning(arrayName);
                                CreatePopupMessage('divMessage', '[WARNING] - User name has existed. Do not create double name.', 'Import Promoter From Excel File', 255, 400, "#");
                                return;
                            }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'User name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'User name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }

        if (arrUserID.length > 1)
        { $('#dvLoader').fadeOut(); }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if (($("#txtName", tr).val().trim() == arrayName[i].trim())) {
                    $("#txtName", tr).addClass('error');
                    $("#txtName", tr).parent().parent().css("background-color", "#FF9999");
                }
            }
        });
    }

    function RemoveRow(element) {
        var rowCount = $('#tableGridViewContent tbody tr').length;
        if (rowCount < 2) {
            CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpCreateUserWeb");
            return;
        }
        else {
            var tr = $(element).closest('tr');
            tr.remove();
        }
    }

    function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
        $(_dialog).dialog({
            title: _title,
            modal: true,
            autoOpen: _openStatus,
            open: function () {
                $(this).load(_url);
            },
            width: _width,
            height: _height,
            minWidth: _width,
            minHeight: _height,
            resizable: false,
            overlay: true
        });
    }

    function AssignCategory() {
        Create_Popup("#dialog", "Assign Category", 600, 600, "/User/AssignCategory?iD=", false);
        $("#dialog").dialog("open");
    }
</script>
    <section class="featured">
        <div id="content" class="full">
            <div class="tmt_container">
                <section class="con_content left">
                    <div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
                    <div class="con_content view32">
                        <div class="con_title">
                            <h1>Add New User Web</h1>
                        </div>
                        <div class="con_article left form-horizontal">
                            <div class="row" id="form_body">
                                <form action="" id="frmMain" method="post" enctype="multipart/form-data">
                                    <div class="col-md-12" style="overflow-y: auto; overflow-x: auto; width: 1072px; max-height: 500px; padding-left: 0; padding-right: 0;">
                                        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%;">
                                            <thead>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">GID<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">User Name<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Full Name<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Password</th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Permission<span style="color: red;"> (*)</span></th>

                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Phone No.</th>
                                                <th style="width: 60px !important; text-align: left; padding-left: 20px;">Gender</th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Start Working Date</th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">DoB</th>
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Email</th>
                                                <th style="width: 60px !important; text-align: left; padding-left: 20px;">Activation</th>
                                                <!--th style="width: 140px !important; text-align: left; padding-left: 20px;">Country</th-->
                                                <th style="width: 140px !important; text-align: left; padding-left: 20px;">Description</th>
                                                <th style="width: 60px !important; text-align: center;">Delete</th>
                                            </thead>
                                            <tbody id="insertRow">
                                                
                                            @if (Model.Count() > 0)
                                            { 
                                            <!-- TODO Fill content here -->
                                                foreach (var item in Model)
                                                { 
                                                <tr class="old">
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtGID" required="required" name="txtGID" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.userId)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtName" required="required" name="txtName" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.userName)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtFullName" name="txtFullName" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.fullName)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="password" id="txtPassWord" name="txtPassWord" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.password)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdPermission" class="form-control description" style="width: 140px !important;">
                                                        @if (ViewBag.drdPermission != null)
                                                        {
                                                            foreach (System.Data.DataRow dataRows in ViewBag.drdPermission.Rows)
                                                            {
                                                                if (!dataRows[1].ToString().ToLower().Equals("promoter"))
                                                                {
                                                                    if (item.permissionId.ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                                                    {
                                                                        <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                                                    }
                                                                    else
                                                                    {
                                                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                                                    }
                                                                }
                                                            }
                                                        }
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtPhoneNo" name="txtPhoneNo" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.phoneNo)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 60px !important;">
                                                        <select id="drdGender" class="form-control description" style="width: 60px !important;">
                                                            @if (item.gender.ToString().Trim().ToLower().Equals("male"))
                                                            {
                                                              <option value="Male" selected="selected">Male</option>
                                                              <option value="Female">Female</option>
                                                            }
                                                            else
                                                            {
                                                              <option value="Male">Male</option>
                                                              <option value="Female" selected="selected">Female</option>
                                                            }
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="date" id="txtStartWorkingDate" required="required" name="txtStartWorkingDate" class="form-control required" style="width:138px !important;" value="@item.start_working_date"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="date" id="txtDob" required="required" name="txtDob" class="form-control required" style="width:138px !important;" value="@Html.DisplayFor(modelItem => item.date_of_birth)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="email" id="txtEmail" required="required" name="txtEmail" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.email)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 60px !important;">
                                                        <select id="drdActivation" class="form-control description" style="width: 60px !important;">
                                                        @if (item.activation.ToString().Trim().ToLower().Equals("true"))
                                                        {
                                                            <option value="true" selected="selected">true</option>
                                                            <option value="false">false</option>
                                                        }
                                                        else
                                                        {
                                                            <option value="true">true</option>
                                                            <option value="false" selected="selected">false</option>
                                                        }
                                                        </select>
                                                    </td>
                                                    <!--td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdCountry" class="form-control description" style="width: 140px !important;">
                                                        @if (ViewBag.drdCountry != null)
                                                        {
                                                            foreach (System.Data.DataRow dataRows in ViewBag.drdCountry.Rows)
                                                            {
                                                                if (dataRows[1].ToString().ToLower().Equals(item.country_name.ToString().Trim().ToLower()))
                                                                {
                                                                    <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                                                }
                                                                else
                                                                {
                                                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                                                }
                                                            }
                                                        }
                                                        </select>
                                                    </td-->
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="email" id="txtDescription" required="required" name="txtDescription" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.description)"/>
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                                                            <i class="fa fa-file-fdf-o">Delete</i>
                                                        </a>
                                                    </td>
                                                </tr>  
                                                }
                                            }
                                            else
                                            {
                                                <tr class="old">
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtGID" required="required" name="txtGID" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtName" required="required" name="txtName" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtFullName" name="txtFullName" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="password" id="txtPassWord" name="txtPassWord" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdPermission" class="form-control description" style="width: 140px !important;">
                                                        @if (ViewBag.drdPermission != null)
                                                        {
                                                            foreach (System.Data.DataRow dataRows in ViewBag.drdPermission.Rows)
                                                            {
                                                                if (!dataRows[1].ToString().ToLower().Equals("promoter"))
                                                                {
                                                                <option value='@dataRows[0]'>@dataRows[1]</option>
                                                                }
                                                            }
                                                        }
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtPhoneNo" name="txtPhoneNo" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 60px !important;">
                                                        <select id="drdGender" class="form-control description" style="width: 60px !important;">
                                                            <option value="Male" selected="selected">Male</option>
                                                            <option value="Female">Female</option>
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="date" id="txtStartWorkingDate" required="required" name="txtStartWorkingDate" class="form-control required" style="width: 138px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="date" id="txtDob" required="required" name="txtDob" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="email" id="txtEmail" required="required" name="txtEmail" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 60px !important;">
                                                        <select id="drdActivation" class="form-control description" style="width: 60px !important;">
                                                            <option value="true" selected="selected">true</option>
                                                            <option value="false">false</option>
                                                        </select>
                                                    </td>
                                                    <!--td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdCountry" class="form-control description" style="width: 140px !important;">
                                                        @if (ViewBag.drdCountry != null)
                                                        {
                                                            foreach (System.Data.DataRow dataRows in ViewBag.drdCountry.Rows)
                                                            {
                                                                <option value='@dataRows[0]'>@dataRows[1]</option>
                                                            }
                                                        }
                                                        </select>
                                                    </td-->
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="email" id="txtDescription" required="required" name="txtDescription" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                                                            <i class="fa fa-file-fdf-o">Delete</i>
                                                        </a>
                                                    </td>
                                                </tr>                                                
                                                        }
                                            </tbody>
                                        </table>
                                    </div>
                                    <div style="clear: both;"></div>
                                    <div class="row rowbottom margintop15 row100"></div>
                                    <button class="addline btn btn-add-line" id="addline_CreateNew" type="button" style="background-color: #428bca; color: #fffff0;">
                                        <i class="tmt_add_line left"></i>
                                        <span class="right">Add a new line</span>
                                    </button>
                                    <div style="clear: both;"></div>
                                    <div class="tmt_clr left"></div>
                                    <div style="clear: both;"></div>
                                    <input type="button" onclick="SaveData();" value="Save" class="btn btn-save" style="font-weight: normal; width: 69px; background-image: linear-gradient(to bottom, #1A729A, #196C94)" />
                                    <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
                                </form>
                            </div>
                            <div class="row" id="noteAdd" style="padding-top: 25px;">
                                <button class="btn_none addline" id="btnAdd">
                                    <i class="tmt_icon_large tmt_add_line left"></i>
                                    <span class="left">Quick Import</span>
                                </button>
                            </div>
                            <div id="QuickImport" style="display: none;">
                                <div class="form-group">
                                    <div class="col-sm-10">
                                        <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">
                                            <span class="left">
                                                <input type="file" name="file" style="height: 36px;" /></span>
                                            <span class="left">
                                                <input type="submit" value="Load" class="addline btn btn-info" style="width: 69px; font-weight: normal;" /></span>
                                        </form>
                                        &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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

<?xml version="1.0"?>

<configuration>
   
  <configSections>
    <sectionGroup name="system.web.webPages.razor" type="System.Web.WebPages.Razor.Configuration.RazorWebSectionGroup, System.Web.WebPages.Razor, Version=2.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35">
      <section name="host" type="System.Web.WebPages.Razor.Configuration.HostSection, System.Web.WebPages.Razor, Version=2.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" requirePermission="false" />
      <section name="pages" type="System.Web.WebPages.Razor.Configuration.RazorPagesSection, System.Web.WebPages.Razor, Version=2.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" requirePermission="false" />
    </sectionGroup>
  </configSections>

  <system.web.webPages.razor>
    <host factoryType="System.Web.Mvc.MvcWebRazorHostFactory, System.Web.Mvc, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" />
    <pages pageBaseType="System.Web.Mvc.WebViewPage">
      <namespaces>
        <add namespace="System.Web.Mvc" />
        <add namespace="System.Web.Mvc.Ajax" />
        <add namespace="System.Web.Mvc.Html" />
        <add namespace="System.Web.Optimization"/>
        <add namespace="System.Web.Routing" />
      </namespaces>
    </pages>
  </system.web.webPages.razor>
  
  <appSettings>
    <add key="webpages:Enabled" value="false"/>
  </appSettings>
  
  <system.web>
    <httpHandlers>
      <add path="*" verb="*" type="System.Web.HttpNotFoundHandler"/>
    </httpHandlers>

    <!--
        Enabling request validation in view pages would cause validation to occur
        after the input has already been processed by the controller. By default
        MVC performs request validation before a controller processes the input.
        To change this behavior apply the ValidateInputAttribute to a
        controller or action.
    -->
    <pages
        validateRequest="false"
        pageParserFilterType="System.Web.Mvc.ViewTypeParserFilter, System.Web.Mvc, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35"
        pageBaseType="System.Web.Mvc.ViewPage, System.Web.Mvc, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35"
        userControlBaseType="System.Web.Mvc.ViewUserControl, System.Web.Mvc, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35">
      <controls>
        <add assembly="System.Web.Mvc, Version=4.0.0.0, Culture=neutral, PublicKeyToken=31BF3856AD364E35" namespace="System.Web.Mvc" tagPrefix="mvc" />
      </controls>
    </pages>
  </system.web>

  <system.webServer>
    <validation validateIntegratedModeConfiguration="false" />

    <handlers>
      <remove name="BlockViewHandler"/>
      <add name="BlockViewHandler" path="*" verb="*" preCondition="integratedMode" type="System.Web.HttpNotFoundHandler" />
    </handlers>
  </system.webServer>
</configuration>

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ViewCategories</title>
</head>
<body>
    <div>
        <div style="width: 100%; float: left; height: 150px;" class="bovien">
                <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                      <thead>
                        <th><span>Category Name</span></th>
                        <th><span>Level</span></th>
                      </thead>
                      <tbody id="insertRow">
                           @for (int i = 0; i < ViewBag.NumCount; i++)
                            { 
                            <tr class="pagerRow">
                                <td>
                                    @ViewBag.dataView.Rows[i].ItemArray[3]
                                </td>
                                <td>
                                    @ViewBag.dataView.Rows[i].ItemArray[4]
                                </td>
                            </tr>
                            }
                      </tbody>
                </table>
            </div>
    </div>
</body>
</html>

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@using System.Data;
@model IEnumerable<shoppana.Models.User> 

@{
    shoppana.Models.SortingPagingInfo info = ViewBag.SortingPagingInfo;
}

@section featured {
    <script type="text/javascript">
        $(document).ready(function () {
            /* Control filter function */
            function emptyAfterChannelChange() {
                $('#drdCountry').val('');
                $('#drdArea').empty();
                $('#drdArea').append('<option value="">' + "- Select -" + '</option>');
                $('#drdProvince').empty();
                $('#drdProvince').append('<option value="">' + "- Select -" + '</option>');
                $('#drdCity').empty();
                $('#drdCity').append('<option value="">' + "- Select -" + '</option>');
                $('#drdBranch').empty();
                $('#drdBranch').append('<option value="">' + "- Select -" + '</option>');
                $('#drdShopPromoter').empty();
                $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');

                $('#drdDealer').empty();
                $('#drdDealer').append('<option value="">' + "- Select -" + '</option>');
                $('#drdShopPromoter').empty();
                $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');

            }

            function emptyAfterCountryChange() {
                $('#drdChannel').val('');
                $('#drdDealer').empty();
                $('#drdDealer').append('<option value="">' + "- Select -" + '</option>');
                $('#drdShopPromoter').empty();
                $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');

                $('#drdArea').empty();
                $('#drdArea').append('<option value="">' + "- Select -" + '</option>');
                $('#drdProvince').empty();
                $('#drdProvince').append('<option value="">' + "- Select -" + '</option>');
                $('#drdCity').empty();
                $('#drdCity').append('<option value="">' + "- Select -" + '</option>');
                $('#drdBranch').empty();
                $('#drdBranch').append('<option value="">' + "- Select -" + '</option>');
                $('#drdShopPromoter').empty();
                $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');
            }


            /* PATH : Channel => Dealer => Shop */
            $("#drdChannel").change(function () {
                emptyAfterChannelChange();
                loadDealer();
                GetRecords(0, 0);
            });

            function loadDealer() {
                var channelId = $("#drdChannel").val();
                $.ajax({
                    type: "POST",
                    url: "../Services/dealer.asmx/getDropdownlist",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        channelId: channelId
                    }),
                    success: function (response) {
                        var dropdown = $('#drdDealer');
                        dropdown.empty();
                        var data = response.d;
                        dropdown.append('<option value="">' + "- Select -" + '</option>');
                        if (data == null) {
                            $('#drdDealer').empty();
                            $('#drdDealer').append('<option value="">' + "- Select -" + '</option>');
                            $('#drdShopPromoter').empty();
                            $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');
                        }
                        else {
                            for (var i = 0; i < data.length; i++) {
                                dropdown.append(
                                    $('<option>', {
                                        value: data[i].dealerId,
                                        text: data[i].dealerName
                                    }, '<option/>'))
                            }
                            //loadShop(data[0].dealerId, '2');
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        $('#drdDealer').empty();
                        $('#drdDealer').append('<option value="">' + "- Select -" + '</option>');
                        $('#drdShopPromoter').empty();
                        $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');
                        alert(thrownError);
                    }
                });
            }

            $("#drdDealer").change(function () {
                loadShop();
                GetRecords(0, 0);
            });

            /* PATH : Country => Area => Province => City => Branch => Shop */
            $("#drdCountry").change(function () {
                emptyAfterCountryChange()
                loadArea();
                GetRecords(0, 0);
            });

            function loadArea() {
                var countryId = $("#drdCountry").val();
                $.ajax({
                    type: "POST",
                    url: "../Services/area.asmx/getDropdownlist",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        countryId: countryId
                    }),
                    success: function (response) {
                        var dropdown = $('#drdArea');
                        dropdown.empty();
                        var data = response.d;
                        dropdown.append('<option value="">' + "- Select -" + '</option>');
                        if (data == null) {
                            emptyDropdown();
                        }
                        else {
                            for (var i = 0; i < data.length; i++) {
                                dropdown.append(
                                    $('<option>', {
                                        value: data[i].areaId,
                                        text: data[i].areaName
                                    }, '<option/>'))
                            }
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        emptyDropdown();
                        alert(thrownError);
                    }
                });
            }

            $("#drdArea").change(function () {
                loadProvince();
                GetRecords(0, 0);
            });

            function loadProvince() {
                var areaId = $("#drdArea").val();
                $.ajax({
                    type: "POST",
                    url: "../Services/province.asmx/getDropdownlist",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        areaId: areaId
                    }),
                    success: function (response) {
                        var dropdown = $('#drdProvince');
                        dropdown.empty();
                        var data = response.d;
                        dropdown.append('<option value="">' + "- Select -" + '</option>');
                        if (data == null) {
                            emptyDropdown2();
                        }
                        else {
                            for (var i = 0; i < data.length; i++) {
                                dropdown.append(
                                    $('<option>', {
                                        value: data[i].provinceId,
                                        text: data[i].provinceName
                                    }, '<option/>'))
                            }
                            //loadCity(data[0].provinceId);
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        emptyDropdown2();
                        alert(thrownError);
                    }
                });
            }

            $("#drdProvince").change(function () {
                loadCity()
                GetRecords(0, 0, pagesize);
            });

            function loadCity() {
                var provinceId = $("#drdProvince").val();
                $.ajax({
                    type: "POST",
                    url: "../Services/city.asmx/getDropdownlist",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        provinceId: provinceId
                    }),
                    success: function (response) {
                        var dropdown = $('#drdCity');
                        dropdown.empty();
                        var data = response.d;
                        dropdown.append('<option value="">' + "- Select -" + '</option>');
                        if (data == null) {
                            emptyDropdown3();
                        }
                        else {
                            for (var i = 0; i < data.length; i++) {
                                dropdown.append(
                                    $('<option>', {
                                        value: data[i].cityId,
                                        text: data[i].cityName
                                    }, '<option/>'))
                            }
                            //loadBranch(data[0].cityId);
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        emptyDropdown3();
                    }
                });
            }

            $("#drdCity").change(function () {
                loadBranch();
                GetRecords(0, 0);
            });

            function loadBranch() {
                var cityId = $("#drdCity").val();
                $.ajax({
                    type: "POST",
                    url: "../Services/branch.asmx/getDropdownlist",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        cityId: cityId
                    }),
                    success: function (response) {
                        var dropdown = $('#drdBranch');
                        dropdown.empty();
                        var data = response.d;
                        dropdown.append('<option value="">' + "- Select -" + '</option>');
                        if (data == null) {
                            emptyDropdown4();
                        }
                        else {
                            for (var i = 0; i < data.length; i++) {
                                dropdown.append(
                                    $('<option>', {
                                        value: data[i].branchId,
                                        text: data[i].branchName
                                    }, '<option/>'))
                            }
                            //loadShop(data[0].branchId, '1');
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        emptyDropdown4();
                    }
                });
            }

            $("#drdBranch").change(function () {
                loadShop();
                GetRecords(0, 0);
            });

            function loadShop() {
                var branchId = $("#drdBranch").val();
                var dealerId = $("#drdDealer").val();

                $.ajax({
                    type: "POST",
                    url: "../Services/shop.asmx/getDropdownlist",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        branchId: branchId,
                        dealerId: dealerId
                    }),
                    success: function (response) {
                        var dropdown = $('#drdShopPromoter');
                        dropdown.empty();
                        var data = response.d;
                        dropdown.append('<option value="">' + "- Select -" + '</option>');
                        if (data == null) {
                            $('#drdShopPromoter').empty();
                            $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');
                        }
                        else {
                            for (var i = 0; i < data.length; i++) {
                                dropdown.append(
                                    $('<option>', {
                                        value: data[i].shopId,
                                        text: data[i].shopName
                                    }, '<option/>'))
                            }
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        $('#drdShopPromoter').empty();
                        $('#drdShopPromoter').append('<option value="">' + "- Select -" + '</option>');
                        alert(thrownError);
                    }
                });

                $("#drdShopPromoter").change(function () {
                    GetRecords(0, 0);
                });
            }


            /* hide filter */
            hideFilter(true)

            /* Pagging Function */
            pagesize = $("#selectPageSize").val();
            GetRecords(0, 0);

            /* change page size */
            $('#selectPageSize').change(function () {
                 var pagesize = $("#selectPageSize").val()
                 GetRecords(0, 0);
             });
        });

        function GetRecords(startPage, currentPageIndex) {
            $('#dvLoader').fadeIn(2500);
            $('.activePager').empty();
            /* get require parameters */
            var idCountry = $("#drdCountry").val();
            var idArea = $("#drdArea").val();
            var idProvince = $("#drdProvince").val();
            var idCity = $("#drdCity").val();
            var idBranch = $("#drdBranch").val(); 
            var idChannel = $("#drdChannel").val();
            var idDealer = $("#drdDealer").val();
            var idShop = $("#drdShopPromoter").val();
            /* get selected pagesize */
            var pagesize = $("#selectPageSize").val();
            /* Total rows */
            var rowCount = $('#tableGridViewContent tbody tr').length;
            $("table").find('tr').slice(1, rowCount).remove();
            $.ajax({
                type: "POST",
                url: "../Services/User.asmx/LoadData",
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                data: JSON.stringify({
                    startpage: startPage,
                    currentpageindex: currentPageIndex,
                    pagesize: pagesize,
                    idCountry: idCountry,
                    idArea: idArea,
                    idProvince: idProvince, 
                    idCity: idCity,
                    idBranch: idBranch,
                    idChannel: idChannel,
                    idDealer: idDealer,
                    idShop: idShop
                }),
                success: OnSuccess,
                failure: function (response) {
                    alert(response.d);
                },
                error: function (response) {
                    alert(response.d);
                }
            });
            $('#dvLoader').fadeOut();
        }

        function OnSuccess(response) {
            var data = response.d;
            if (data != null) {
                var rowCount = $('#tableGridViewContent tbody tr').length;
                $("table").find('tr').slice(1, rowCount).remove();
                for (var i = 1; i < data.length; i++) {
                    var html = '<tr>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblUsername" style="width:120px !important;">' + data[i].userId + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblUsername" style="width:120px !important;">' + data[i].userName + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblFullName" style="width:120px !important;">' + data[i].fullName + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblPermission" style="width:120px !important;">' + data[i].permissionName + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblemail" style="width:120px !important; word-wrap: break-word;">' + data[i].email + '</label></td>';
                    html += '<td class="paddingr5 paddingl15" style="width:120px !important;"><label id="lblworkingdate" style="width:120px !important;">' + data[i].start_working_date + '</label></td>';
                    html += '<td style="text-align: center;"><a id="btnEdit" class="btn btn-xs btn-edit" href="/User/Edit?iD=' + data[i].userId + '">' + '<i class="fa fa-file-fdf-o"></i>' + 'Edit </a>';
                    html += '</td>';
                    html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].userName + '\');" href="#">' + '<i class="fa fa-file-fdf-o"></i>' + 'Delete </a>';
                    html += '</td>';
                    html += '</tr>';
                    $(".headerRow").after(html);
                }
                //$("#selectPageSize option[value='" + $("#PageSize").val() + "']").attr("selected", "selected");

                var endPage = data[0].endPage.valueOf();//pagecount get here
                var currentPage = data[0].currentPage.valueOf();//currentPage get here
                var pageSize = data[0].pageSize.valueOf();//pageSize get here
                var startPage = data[0].startPage.valueOf();//startPage get here
                var totalPage = data[0].totalPage.valueOf();//startPage get here

                if (currentPage > 0) {
                    $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                    $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
                }

                for (var i = startPage; i < startPage+endPage; i++) {
                    if (i == currentPage) {
                        $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                    }
                    else if (i == (startPage+endPage - 1)) {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                    }
                    else {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                    }
                }

                if (endPage > 1) {
                    $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                    $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
                }

            }
        }

        function getPage(startPage, currentPage) {
            if (currentPage == '>') {
                currentPage = parseInt(startPage);
            }

            if (currentPage == '>>') {
                startPage = startPage;
                currentPage = startPage;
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
            var arrIdValidationName = [];
            var arrTableValidationName = [];
            $("#dialog-confirm").dialog({
                resizable: true,
                height: 197,
                width: 349,
                modal: true,
                buttons: {
                    "Delete": function () {
                        deleteItem(id, arrIdValidationName, arrTableValidationName, "/User");
                        $(this).dialog("close");
                    },
                    Cancel: function () {
                        $(this).dialog("close");
                    }
                }
            });
        }

        function hideFilter(isHideFilter) {
            if (isHideFilter) {
                $("#filterContainer").hide();
                $("#activeFilter").show();
            }
            else {
                $("#filterContainer").show();
                $("#activeFilter").hide();
            }
        }
    </script>
    <div id="content" class="full">
    @using (Html.BeginForm("Index", "User", FormMethod.Post))
    {
       @Html.Hidden("PageCount", info.PageCount)
       @Html.Hidden("PageSize", info.PageSize)
       @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
       <div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
       <div class="tmt_container">
                <section class="con_content left">
                    <div class="left breadcrumbs">
                        <span>Master Maintenance</span>/
                        <a href="/User">User</a>
                    </div>
                    <div class="con_title">
                        <h1>Promoter List</h1>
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
                                                <input class="form-control required" id="searchString" name="searchString" placeholder="Please input User Name" style="width: 250px;" type="text" value="" />
                                                <span class="input-group-btn">
                                                    <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                                </span>
                                            </div>
                                        </div>
                                    </div>

                                    <div id="filterContainer">
                                        Promoter Filter (<a id="hideFilter" onclick="hideFilter(true)">-</a>)
                                        <div class="tmt_clr left"></div>
                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Country:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdCountry" name="drdCountry" class="form-control description">
                                                    <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                    @if (ViewBag.drdCountry != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdCountry.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                </select>
                                            </div>
                                        </div>

                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Branch:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdBranch" name="drdBranch" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                </select>
                                            </div>
                                        </div>

                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Area:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdArea" name="drdArea" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                </select>
                                            </div>
                                        </div>
                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Channel:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdChannel" name="drdChannel" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                     @if (ViewBag.drdChannel != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdChannel.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                </select>
                                            </div>
                                        </div>
                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Province:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdProvince" name="drdProvince" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                </select>
                                            </div>
                                        </div>

                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Dealer:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdDealer" name="drdDealer" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                </select>
                                            </div>
                                        </div>

                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">City:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdCity" name="drdCity" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                </select>
                                            </div>
                                        </div>
                                        <div class="col-md-6" style="padding-bottom:5px; padding-top:5px;">
                                            <div class="col-md-6" style="text-align: right;">
                                                <label class="col-lable">Shop:</label>
                                            </div>
                                            <div class="col-md-6">
                                                <select id="drdShopPromoter" name="drdShopPromoter" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                </select>
                                            </div>
                                        </div>

                                        <div class="tmt_clr left"></div>
                                    </div>                               
                                
                                    <div id="activeFilter" style="float: left; padding-top:15px">
                                            Promoter Filter (<a id="showFilter" onclick="hideFilter(false)">+</a>)
                                    </div>
                                    <div class="tmt_toolbar" style="float: right;">
                                        <a class="btn btn-success" href="/User/Create">
                                            <i class="fa fa-file-fdf-o"></i>
                                            Add New Promoter
                                        </a>
                                    </div>
                                    <div class="tmt_clr left"></div>
                                    <div class="col-md-12" style="padding-left:0; padding-right:0;">
                                     <div style="width: 100%;">
                                       <table id="tableGridViewContent" style="cellspacing:0; width:100%;" >
                                          <tr class="headerRow">
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">GID</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">User Name</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Full Name</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Permission</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Email</th>
                                            <th style="width:120px !important;text-align:left;padding-left:20px;">Start Date</th>
                                            <th style="text-align: left; width: 50px;"><span>Edit</span></th>
                                            <th style="text-align: left; width: 50px;"><span>Delete</span></th>

                                            @*<th style="width:140px !important;text-align:left;padding-left:20px;">Phone No</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Shop</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Gender</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">DoB</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Promoter Ranking</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Outlet Name</th>
                                            <th style="width:140px !important;text-align:left;padding-left:20px;">Outlet Ranking</th>
                                            <th style="text-align: left; width: 50px;"><span>AssignCategory</span></th>*@
                                          </tr>
                                         <tr class="pagerRow">
                                         </tr>
                                      </table>  
                                     </div>
                                    </div>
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
                </section>
            </div>
    }
    </div>
}

@{
    ViewBag.Title = "EditUser";
    //Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
    <script type="text/javascript">
        $(document).ready(function () {
            $('#btnCancelSubmit').click(function () {
                window.location.href = "/User/";
            });

            $("#btnDetail").click(function () {
                $("#Detail").dialog({ modal: true, height: 590, width: 500 });
            });
        });

        function UpdateData() {
            var txtFullName = $('#txtFullName').val();
            var txtName = $('#txtName').val();
            var txtId = $('#txtId').val();
            var txtPassWord = $('#txtPassWord').val();
            var txtPhoneNo = $('#txtPhoneNo').val();
            var isEmpty = false;
            var arrCategory = [];
            $("input[id*='chkCategory']").each(function () {
                if ($(this).is(':checked')) {
                    arrCategory.push($(this).val().toString());
                }
            });
            $("#tableGridViewContent tbody tr").each(function () {
                var tr = $(this).closest('tr');
                if ($("#txtName", tr).val().trim() == '') {
                    isEmpty = true;
                    $("#txtName", tr).addClass('error');
                }

                if ($("#txtFullName", tr).val().trim() == '') {
                    isEmpty = true;
                    $("#txtFullName", tr).addClass('error');
                }

                if ($("#drdPermission", tr).val() == null) {
                    isEmpty = true;
                    $("#drdPermission", tr).addClass('error');
                }

                //if ($("#drdShop", tr).val() == null) {
                //    isEmpty = true;
                //    $("#drdShop", tr).addClass('error');
                //}
            });
            if (!isEmpty) {
                $.ajax({
                    type: "POST",
                    url: "../Services/User.asmx/Update",
                    data: JSON.stringify({
                        iD: txtId,
                        userName: txtName,
                        fullName: txtFullName,
                        passWord: txtPassWord,
                        phoneNo: txtPhoneNo,
                        permission_id: $('#drdPermission').val(),
                        shop_id: $('#drdShop').val(),
                        gender: $('#drdGender').val(),
                        startworkingdate: $('#txtStartWorkingDate').val(),
                        dob: $('#txtDob').val(),
                        email: $('#txtEmail').val(),
                        promoterRanking: $('#txtPromoterRanking').val(),
                        activation: $('#drdActivation').val(),
                        outletName: $('#txtOutletName').val(),
                        outletRanking: $('#txtOutletRanking').val(),
                        categories: arrCategory
                    }),
                    contentType: "application/json; charset=utf-8",
                    //dataType: "json",
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The User has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUser");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The User does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUser");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'User name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'User name can not be empty.', 'Message', 255, 400, "#");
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
    </script>
    <section class="featured">
        <div id="content" class="full">
            <div class="tmt_container">
                <section class="con_content left">
                    <div class="con_content view32">
                        <div class="con_title">
                            <h1>Edit Promoter</h1>
                        </div>
                        <div class="con_article left form-horizontal">
                            <div class="row" id="form_body">
                                <div class="col-md-12" style="width: 1072px; padding-left: 0; padding-right: 0;">
                                    <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                                        <thead>
                                            <th style="width: 70px !important; text-align: left; padding-left: 20px;">GID<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">User Name<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Full Name<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Password</th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Permission<span style="color: red;"> (*)</span></th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Email</th>
                                            <th style="width: 120px !important; text-align: left; padding-left: 20px;">Start Date</th>
                                            <th style="width: 50px !important; text-align: left;">Edit More</th>
                                        </thead>
                                        <tbody id="insertRow">
                                            @if (ViewBag.viewData != null)
                                            {
                                                <tr class="old">
                                                    @*block 1*@
                                                    <td class="paddingr5 paddingl15" style="width: 70px !important;">
                                                        <label id="lblUsername" style="width: 70px !important;">@ViewBag.viewData.Rows[0].ItemArray[0]</label>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="hidden" id="txtId" value="@ViewBag.viewData.Rows[0].ItemArray[0]" />
                                                        <input type="text" id="txtName" class="form-control name" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[1]" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input  id="txtFullName" type="text" name="txtFullName" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[3]" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="password" id="txtPassWord" name="txtPassWord" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[2]" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <select id="drdPermission" class="form-control description" style="width: 140px !important;">
                                                            @if (ViewBag.drdPermission != null)
                                                            {
                                                                foreach (System.Data.DataRow dataRows in ViewBag.drdPermission.Rows)
                                                                {
                                                                      if (dataRows[1].ToString().ToLower().Equals("promoter")){
                                                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                                                      }
                                                                }
                                                            }
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="email" id="txtEmail" required="required" name="txtEmail" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[11]"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 120px !important;">
                                                        <input type="date" id="txtStartWorkingDate" required="required" name="txtStartWorkingDate" class="form-control required" style="width:120px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[10]"/>
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a id="btnDetail" class="btn btn-xs btn-edit" onclick="">
                                                            <i class="fa fa-file-fdf-o">Detail</i>
                                                        </a>
                                                    </td>
                                                </tr>
                                            }
                                        </tbody>
                                    </table>
                                </div>
                                <div id="Detail" style="display:none;" title="Promoter Edit Detail : @ViewBag.viewData.Rows[0].ItemArray[3]">
                                    <table>
                                        <tr>
                                            <td style="width: 140px !important;">Phone No.</td>
                                            <td>
                                                <input type="text" id="txtPhoneNo" name="txtPhoneNo" class="form-control" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[6]" />
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Shop<span style="color: red;"> (*)</span></td>
                                            <td>
                                                <select id="drdShop" class="form-control description" style="width: 140px !important;">
                                                    @if (ViewBag.drdShop != null)
                                                    {
                                                        foreach (System.Data.DataRow dataRows2 in ViewBag.drdShop.Rows)
                                                        {
                                                            if (dataRows2[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[7]))
                                                            {
                                                        <option value='@dataRows2[0]' selected="selected" >@dataRows2[1]</option>
                                                            }
                                                            else
                                                            {
                                                        <option value='@dataRows2[0]'>@dataRows2[1]</option>
                                                            }
                                                        }
                                                    }
                                                </select>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Gender</td>
                                            <td>
                                                <select id="drdGender" class="form-control description" style="width: 140px !important;">
                                                    @if (ViewBag.viewData.Rows[0].ItemArray[8] == "Male")
                                                    {
                                                        <option value="Male" selected="selected">Male</option>
                                                        <option value="Female">Female</option>
                                                    }
                                                    else
                                                    {
                                                        <option value="Male">Male</option>
                                                        <option value="Female" selected="selected">Female</option>
                                                    }
                                                </select>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Dob</td>
                                            <td>
                                                <input type="datetime" id="txtDob" required="required" name="txtDob" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[10]" />
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Promoter Ranking</td>
                                            <td>
                                                <input type="text" id="txtPromoterRanking" required="required" name="txtPromoterRanking" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[12]"/>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Activation</td>
                                            <td>
                                                <input type="text" id="drdActivation" required="required" name="drdActivation" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[13]"/>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Outlet-Name</td>
                                            <td>
                                                <input type="text" id="txtOutletName" required="required" name="txtOutletName" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[14]"/>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Outlet_Ranking</td>
                                            <td>
                                                <input type="text" id="txtOutletRanking" required="required" name="txtOutletRanking" class="form-control required" style="width:140px !important;" value="@ViewBag.viewData.Rows[0].ItemArray[15]"/>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td>Categories</td>
                                            <td>
                                                <div style="border: solid 1px; width: 200px; height: 100px; overflow-y: scroll;">
                                                    @if (ViewBag.tableCategoryEdit != null)
                                                    {
                                                        foreach (System.Data.DataRow dataRows in ViewBag.tableCategoryEdit.Rows)
                                                        {
                                                            if (dataRows[0].Equals("1"))
                                                            {
                                                        <input id="chkCategory_@dataRows[1]" type="checkbox" value='@dataRows[1]' checked="checked" > @dataRows[2]<br/>
                                                            }
                                                            else
                                                            {
                                                        <input id="chkCategory_@dataRows[1]" type="checkbox" value='@dataRows[1]'> @dataRows[2]<br/>
                                                            }
                                                        }
                                                    }
                                                </div>
                                            </td>
                                        </tr>
                                        <tr>
                                            <td colspan="2">
                                                <i>- Use Ctrl-Click when you want to select multi Categories.<br />
                                                    <i>- Click button [x] when you finished editing detail info of user.</i>
                                            </td>
                                        </tr>
                                    </table>
                                </div>
                                <div style="clear: both;"></div>
                                <input type="button" class="btn btn-primary" id="btnSaveSubmit" onclick="UpdateData();" value="Save" style="font-weight: normal; width: 69px; background-image: linear-gradient(to bottom, #1A729A, #196C94)" />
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
        var pagesize = $("#selectPageSize").val();
        GetRecords(0, 0, pagesize);

        $('#selectPageSize').change(
         function () {
             var pagesize = $("#selectPageSize").val()
             GetRecords(0, 0, pagesize);
         }
        );

        $("#drdBranch").change(function () {
            GetRecords(0, 0, pagesize);
         });

        $("#drdDealer").change(function () {
            GetRecords(0, 0, pagesize);
        });
    });

    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Shop.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize,
                branch: $("#drdBranch").val(),
                dealer: $("#drdDealer").val()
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
            html += '<td hidden="hidden">' + data[i].shopId + '</td>';
            html += '<td>' + data[i].shopName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td>' + data[i].dealerId + '</td>';
            html += '<td>' + data[i].branchId + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Shop/Edit?iD=' + data[i].shopId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].shopId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = ["shop_id", "shop_id"];
        var arrTableValidationName = ["User", "Transaction"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Shop");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }
    
</script>
@using (Html.BeginForm("Index", "Shop", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Shop">Shop</a>
                </div>
                <div class="con_title">
                    <h1>Shop List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Shop Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                
                                <div class="col-md-12" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Branch:</label>
                                    </div>
                                    <div class="col-md-10">
                                        <select id="drdBranch" name="drdBranch" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.drdBranch != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.drdBranch.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-12" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Dealer:</label>
                                    </div>
                                    <div class="col-md-10">
                                        <select id="drdDealer" name="drdDealer" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.drdDealer != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.drdDealer.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Shop/Create">
                                    Add New Shop
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Shop-id</span></th>
                                         <th><span>Shop Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Dealer Name</span></th>
                                          <th><span>Branch Name</span></th>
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
                                                <option value="25">25</option>
                                                <option value="50">50</option>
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
    ViewBag.Title = "SubmitTransaction";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@using System.Data;
@model IEnumerable<shoppana.Models.Transaction>

@section featured {
    <script type="text/javascript">
        $(document).ready(function () {

            /* Add blank line to end */
            $("#addline_CreateNew").unbind('click').click(function (e) {
                var $tr = jQuery('div#form_body table#tableGridViewContent').find("tbody tr:last").clone(true);
                jQuery('table#tableGridViewContent').find("tbody tr:last").after($tr);
            });


            /* Cancel import */
            $('#btnCancelSubmit').click(function () {
                window.location.href = "/SubmitTransaction/";
            });

            /* Show & Hide import Excel */
            $('#btnAdd').unbind('click').click(function () {
                var value = $('#QuickImport').css('display');
                if (value == 'none') {
                    $('#QuickImport').css('display', 'block');
                } 
                return false;
            });

            $('#btnCancelLoad').click(function () {
                $('#QuickImport').css('display', 'none');
            });
        });

        /* Delete row */
        function RemoveRow(element) {
            var rowCount = $('#tableGridViewContent tbody tr').length;
            if (rowCount < 2) {
                CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewSubmitTransaction");
                    return;
                }
                else {
                    var tr = $(element).closest('tr');
                    tr.remove();
                }
        }

        function isTXTEmpty(id, tr) {
            if ($(id, tr).val().trim() == '') {
                $(id, tr).addClass('error');
                $(id, tr).parent().parent().css("background-color", "#FF9999");
                return true;
            }
            else {
                return false;
            }
        }

        /* Save Data */
        function SaveData() {
            var arrUserId = [];
            var arrShopName = [];
            var arrSalesDate = [];
            var arrModelName = [];
            var arrQuantity = [];
            var arrPrice = [];
            var arrSerialNumber = [];
            var arrRemark = [];
            var arrDecisionMakerAge = [];
            var arrDecisionMakerGender = [];
            var arrPurchaseReason = [];
            var arrInterestedFeatures = [];
            var arrTransactionType = [];
            var arrBrand = [];
            var arrCurrency = [];

            var isEmpty = false;

            $("#tableGridViewContent tbody tr").each(function () {
                var tr = $(this).closest('tr');

                isEmpty1 = isTXTEmpty("#txtGID", tr);
                isEmpty2 = isTXTEmpty("#txtShopName", tr);
                isEmpty3 = isTXTEmpty("#txtSaleDate", tr);
                isEmpty4 = isTXTEmpty("#txtModel", tr);
                isEmpty5 = isTXTEmpty("#txtQty", tr);
                isEmpty6 = isTXTEmpty("#txtPrice", tr);
                isEmpty7 = isTXTEmpty("#txtCurrency", tr);
                //isEmpty7 = isTXTEmpty("#txtSerialNumber", tr);
                //isEmpty8 = isTXTEmpty("#txtRemark", tr);
                //isEmpty9 = isTXTEmpty("#txtDecisionMakerAge", tr);
                //isEmpty10 = isTXTEmpty("#drdDecisionMakerGender", tr);
                //isEmpty11 = isTXTEmpty("#txtPurchaseReason", tr);
                //isEmpty12 = isTXTEmpty("#txtInterestedFeatures", tr);
                if (isEmpty1 || isEmpty2 || isEmpty3 || isEmpty4 || isEmpty5 || isEmpty6 || isEmpty7 /*|| isEmpty8 || isEmpty9 || isEmpty10 || isEmpty11 || isEmpty12*/) {
                    isEmpty = true;
                }
                else {
                    arrUserId.push($("#txtGID", tr).val());
                    arrShopName.push($("#txtShopName", tr).val());
                    arrSalesDate.push($("#txtSaleDate", tr).val());
                    arrModelName.push($("#txtModel", tr).val());
                    arrQuantity.push($("#txtQty", tr).val());
                    arrPrice.push($("#txtPrice", tr).val());
                    arrSerialNumber.push($("#txtSerialNumber", tr).val());
                    arrRemark.push($("#txtRemark", tr).val());
                    arrDecisionMakerAge.push($("#txtDecisionMakerAge", tr).val());
                    arrDecisionMakerGender.push($("#drdDecisionMakerGender", tr).val());
                    arrPurchaseReason.push($("#txtPurchaseReason").val());
                    arrInterestedFeatures.push($("#txtInterestedFeatures", tr).val());
                    arrTransactionType.push($("#drdTransactionType", tr).val());
                    if ($("#txtBrand", tr).val() != null)
                        arrBrand.push($("#txtBrand", tr).val());
                    else
                        arrBrand.push('Panasonic');
                    arrCurrency.push($("#txtCurrency", tr).val());
                }
            });

            if (!isEmpty) {
                $.ajax({
                    type: "POST",
                    url: "../Services/SubmitTransaction.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        userId: arrUserId,
                        shopName: arrShopName,
                        salesDate: arrSalesDate,
                        modelName: arrModelName,
                        quantity: arrQuantity,
                        price: arrPrice,
                        serialNumber: arrSerialNumber,
                        remark: arrRemark,
                        decisionMakerAge: arrDecisionMakerAge,
                        decisionMakerGender: arrDecisionMakerGender,
                        purchaseReason: arrPurchaseReason,
                        interestedFeatures: arrInterestedFeatures,
                        transactionType: arrTransactionType,
                        brand: arrBrand,
                        currency: arrCurrency,
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'Transactions submited successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewSubmitTransaction");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Some required fields are empty.', 'Message', 255, 400, "#");
            }
        }
    </script>
    <section class="featured">
        <div id="content" class="full">
            <div class="tmt_container">
                <section class="con_content left">
                    <div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
                    <div class="con_content view32">
                        <div class="con_title">
                            <h1>Submit Transactions by Web</h1>
                        </div>
                        <div class="con_article left form-horizontal">
                            <div class="row" id="form_body">
                                <form action="" id="frmMain" method="post" enctype="multipart/form-data">
                                    <div class="col-md-12" style="overflow-y: auto; overflow-x: auto; width: 1072px; max-height: 500px; padding-left: 0; padding-right: 0;">
                                        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%;">
                                            <thead>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">GID<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">PG Name<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Shop Name<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Sales Date<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Model<span style="color: red;"> (*)</span></th>
                                                <!--th style="width: 140px !important; text-align: center; padding-left: 20px;">Brand</th-->
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Quantity<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Price<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Currency<span style="color: red;"> (*)</th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Serial Number<span style="color: red;"> (*)</span></th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Remark</th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Decision Maker<br/>Age</th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Decision Maker<br/>Gender</th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Purcharse Reasons</th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Interested Features</th>
                                                <th style="width: 140px !important; text-align: center; padding-left: 20px;">Transaction Type</th>
                                                <th style="width: 60px !important; text-align: center;">Delete</th>
                                            </thead>
                                            <tbody id="insertRow">
                                            @if (Model != null && Model.Count() > 0)
                                            { 
                                              foreach (var item in Model)
                                              {
                                                <tr class="old">
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtGID" required="required" name="txtGID" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.userId)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtPGName" required="required" name="txtPGName" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.pgName)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtShopName" required="required" name="txtShopName" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.shopName)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtSaleDate" required="required" name="txtSaleDate" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.salesDate)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtModel" required="required" name="txtModel" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.modelName)"/>
                                                    </td>
                                                    <!--td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtBrand" required="required" name="txtBrand" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.brand)"/>
                                                    </td-->
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtQty" required="required" name="txtQty" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.quantity)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="number" id="txtPrice" required="required" name="txtPrice" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.price)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtCurrency" required="required" name="txtCurrency" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.currency)" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtSerialNumber" required="required" name="txtSerialNumber" class="form-control required" style="width: 138px !important;" value="@Html.DisplayFor(modelItem => item.serialNumber)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtRemark" required="required" name="txtRemark" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.remark)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtDecisionMakerAge" required="required" name="txtDecisionMakerAge" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.decisionMakerAge)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdDecisionMakerGender" class="form-control description" style="width: 60px !important;">
                                                            @if (item.decisionMakerGender.ToString().Trim().ToLower().Equals("male"))
                                                            {
                                                              <option value="Male" selected="selected">Male</option>
                                                              <option value="Female">Female</option>
                                                            }
                                                            else
                                                            {
                                                              <option value="Male">Male</option>
                                                              <option value="Female" selected="selected">Female</option>
                                                            }
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtPurchaseReason" required="required" name="txtPurchaseReason" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.purchaseReason)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtInterestedFeatures" required="required" name="txtInterestedFeatures" class="form-control required" style="width: 140px !important;" value="@Html.DisplayFor(modelItem => item.interestedFeatures)"/>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdTransactionType" class="form-control description" style="width: 140px !important;">
                                                            @if (item.transaction_type.ToString().Trim().ToLower().Equals("competitor"))
                                                            {
                                                                <option value="1">Panasonic Sales</option>
                                                                <option value="3" selected="selected">Competitor Sales</option>
                                                            }
                                                            else
                                                            {
                                                                <option value="1" selected="selected">Panasonic Sales</option>
                                                                <option value="3">Competitor Sales</option>
                                                            }
                                                        </select>
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                                                            <i class="fa fa-file-fdf-o">Delete</i>
                                                        </a>
                                                    </td>
                                                </tr>                                                    
                                              }
                                            }
                                            else{
                                                <tr class="old">
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtGID" required="required" name="txtGID" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtPGName" required="required" name="txtPGName" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtShopName" required="required" name="txtShopName" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtSaleDate" required="required" name="txtSaleDate" class="form-control required" style="width: 140px !important;" />
                                                    </td>

                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtModel" required="required" name="txtModel" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <!--td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtBrand" required="required" name="txtBrand" class="form-control required" style="width: 140px !important;" />
                                                    </td-->
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtQty" required="required" name="txtQty" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="number" id="txtPrice" required="required" name="txtPrice" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtCurrency" required="required" name="txtCurrency" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtSerialNumber" required="required" name="txtSerialNumber" class="form-control required" style="width: 138px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtRemark" required="required" name="txtRemark" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtDecisionMakerAge" required="required" name="txtDecisionMakerAge" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdDecisionMakerGender" class="form-control description" style="width: 60px !important;">
                                                            <option value="Male" selected="selected">Male</option>
                                                            <option value="Female">Female</option>
                                                        </select>
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtPurchaseReason" required="required" name="txtPurchaseReason" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <input type="text" id="txtInterestedFeatures" required="required" name="txtInterestedFeatures" class="form-control required" style="width: 140px !important;" />
                                                    </td>
                                                    <td class="paddingr5 paddingl15" style="width: 140px !important;">
                                                        <select id="drdTransactionType" class="form-control description" style="width: 140px !important;">
                                                            <option value="1" selected="selected">Panasonic Sales</option>
                                                            <option value="3">Competitor Sales</option>
                                                        </select>
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                                                            <i class="fa fa-file-fdf-o">Delete</i>
                                                        </a>
                                                    </td>
                                                </tr>    
                                            }                                            
                                            </tbody>
                                        </table>
                                    </div>
                                    <div style="clear: both;"></div>
                                    <div class="row rowbottom margintop15 row100"></div>
                                    <button class="addline btn btn-add-line" id="addline_CreateNew" type="button" style="background-color: #428bca; color: #fffff0;">
                                        <i class="tmt_add_line left"></i>
                                        <span class="right">Add a new line</span>
                                    </button>
                                    <div style="clear: both;"></div>
                                    <div class="tmt_clr left"></div>
                                    <div style="clear: both;"></div>
                                    <input type="button" onclick="SaveData();" value="Save" class="btn btn-save" style="font-weight: normal; width: 69px; background-image: linear-gradient(to bottom, #1A729A, #196C94)" />
                                    <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
                                </form>
                            </div>
                            <div class="row" id="noteAdd" style="padding-top: 25px;">
                                <button class="btn_none addline" id="btnAdd">
                                    <i class="tmt_icon_large tmt_add_line left"></i>
                                    <span class="left">Quick Import</span>
                                </button>
                            </div>
                            <div id="QuickImport" style="display: none;">
                                <div class="form-group">
                                    <div class="col-sm-10">
                                        <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">
                                            <span class="left">
                                                <input type="file" name="file" style="height: 36px;" /></span>
                                            <span class="left">
                                                <input type="submit" value="Load" class="addline btn btn-info" style="width: 69px; font-weight: normal;" /></span>
                                        </form>
                                        &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
    ViewBag.Title = "CreateUser";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@using System.Data;
@model IEnumerable<shoppana.Models.User> 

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
                txtName: "required"
            },
            // Specify the validation error messages
            messages: {
                txtName: "Please enter your name."
            },
            submitHandler: function (form) {
                form.submit();
            }
        });
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/User/";
        });
        $('#btnAdd').unbind('click').click(function () {
            var value = $('#QuickImport').css('display');
            if (value == 'none') {
                $('#QuickImport').css('display', 'block');
            } else {
            }
            return false;
        });

        $('#btnCancelLoad').click(function () {
            $('#QuickImport').css('display', 'none');
        });

        $("#addline_CreateNew").unbind('click').click(function (e) {
            var $tr = jQuery('div#form_body table#tableGridViewContent').find("tbody tr:last").clone(true);
            jQuery('table#tableGridViewContent').find("tbody tr:last").after($tr);
            //e.preventDefault();
            //return false;
        });      
    });

    function SaveData() {
        var arrUserID = [];
        var arrName = [];
        var arrDescription = [];
        var arrFullName = [];
        var arrPhoneNo = [];
        var arrShopId = [];
        var arrGender = [];
        var arrActivation = [];
        var arrstartWorkingDate = [];
        var arrDateOfBirth = [];
        var arrEmail = [];
        var arrPromoterRanking = [];
        var arrOutletName = [];
        var arrOutletRanking = [];
        var arrCountryId = [];
        var arrPermissionId = [];
        var arrPassword = [];
        var arrCategory = [];

        var isEmpty = false;
        var isDoubleName = false;

        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');

            /* Check empty */
            if ($("#txtGID", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtGID", tr).addClass('error');
                $("#txtGID", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
                $("#txtName", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#txtFullName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtFullName", tr).addClass('error');
                $("#txtFullName", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#drdPermission", tr).val() == null) {
                isEmpty = true;
                $("#drdPermission", tr).addClass('error');
                $("#drdPermission", tr).parent().parent().css("background-color", "#FF9999");
            }

            if ($("#drdShop", tr).val() == null) {
                isEmpty = true;
                $("#drdShop", tr).addClass('error');
                $("#drdShop", tr).parent().parent().css("background-color", "#FF9999");
            }

            /* Check double */
            if (isInArray(arrUserID, $("#txtGID", tr).val()) == true) {
                isDoubleGID = true;
                $("#txtGID", tr).addClass('error');
                $("#txtGID", tr).parent().parent().css("background-color", "#FF9999");
            }

            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
                $("#txtName", tr).parent().parent().css("background-color", "#FF9999");
            }

            arrUserID.push($("#txtGID", tr).val());
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtFullName", tr).val());
            arrFullName.push($("#txtFullName", tr).val());
            arrPhoneNo.push($("#txtPhoneNo", tr).val());

            arrShopId.push($("#drdShop", tr).val());
            arrGender.push($("#drdGender", tr).val());
            arrActivation.push($("#drdActivation", tr).val());
            arrstartWorkingDate.push($("#txtStartWorkingDate", tr).val());

            arrDateOfBirth.push($("#txtDob", tr).val());
            arrEmail.push($("#txtEmail", tr).val());
            arrPromoterRanking.push($("#txtPromoterRanking", tr).val());
            arrOutletName.push($("#txtOutletName", tr).val());

            arrOutletRanking.push($("#txtOutletRanking", tr).val());
            arrCountryId.push($("#drdCountry").val());
            arrPermissionId.push($("#drdPermission", tr).val());
            arrPassword.push($("#txtPassWord", tr).val());
            if ($("#drdCategory", tr).val() != null) {
                arrCategory.push($("#drdCategory", tr).val().toString());
            }
            else {
                arrCategory.push("");
            }
        });

        if (arrUserID.length > 1)
        { $('#dvLoader').fadeIn(2500); }

        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/User.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        userID: arrUserID,
                        userName: arrName,
                        description: arrDescription,
                        fullName: arrFullName,
                        phoneNo: arrPhoneNo,
                        gender: arrGender,
                        activation: arrActivation,
                        start_working_date: arrstartWorkingDate,
                        date_of_birth: arrDateOfBirth,
                        email: arrEmail,
                        promoter_ranking: arrPromoterRanking,
                        outlet_name: arrOutletName,
                        outlet_ranking: arrOutletRanking,
                        shop_id: arrShopId,
                        country_id: arrCountryId,
                        permission_id: arrPermissionId,
                        passWord: arrPassword,
                        category: arrCategory
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The User has created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUser");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The User does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewUser");
                                return;
                            }
                            else {
                                var arrayName = results.split("#");
                                DisplayWarning(arrayName);
                                CreatePopupMessage('divMessage', '[WARNING] - User name has existed. Do not create double name.', 'Import Promoter From Excel File', 255, 400, "#");
                                return;
                            }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'User name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'User name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }

        if (arrUserID.length > 1)
        { $('#dvLoader').fadeOut(); }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if (($("#txtName", tr).val().trim() == arrayName[i].trim())) {
                    $("#txtName", tr).addClass('error');
                    $("#txtName", tr).parent().parent().css("background-color", "#FF9999");
                }
            }
        });
    }
    function RemoveRow(element) {
        var rowCount = $('#tableGridViewContent tbody tr').length;
        if (rowCount < 2) {
            CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "#");
        return;
    }
    else {
        var tr = $(element).closest('tr');
        tr.remove();
    }
}

function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
    $(_dialog).dialog({
        title: _title,
        modal: true,
        autoOpen: _openStatus,
        open: function () {
            $(this).load(_url);
        },
        width: _width,
        height: _height,
        minWidth: _width,
        minHeight: _height,
        resizable: false,
        overlay: true
    });
}

function AssignCategory() {
    Create_Popup("#dialog", "Assign Category", 600, 600, "/User/AssignCategory?iD=", false);
    $("#dialog").dialog("open");
}

</script>

<script>
    $(document).ready(function () {
        //$("#txtPhoneNo").keypress(function (event) {

        //    var key = event.which || event.keyCode; //use event.which if it's truthy, and default to keyCode otherwise

        //    // Allow: backspace, delete, tab, and enter
        //    var controlKeys = [8, 9, 13];
        //    //for mozilla these are arrow keys
        //    if ($.browser.mozilla) controlKeys = controlKeys.concat([37, 38, 39, 40]);

        //    // Ctrl+ anything or one of the conttrolKeys is valid
        //    var isControlKey = event.ctrlKey || controlKeys.join(",").match(new RegExp(key));

        //    if (isControlKey) { return; }

        //    // stop current key press if it's not a number
        //    if (!(48 <= key && key <= 57)) {
        //        event.preventDefault();
        //        return;
        //    }
        //});

        //$('#txtPhoneNo').keyup(function () {
        //    //to allow decimals,use/[^0-9\.]/g 
        //    var regex = new RegExp(/[^0-9]/g);
        //    var containsNonNumeric = this.value.match(regex);
        //    if (containsNonNumeric)
        //        this.value = this.value.replace(regex, '');
        //});
    });
</script>
<div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
<div class="con_content view32">
   <div class="con_title">
    <h1>Add New Promoter</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
       <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <div class="col-md-12" style="overflow-y:auto; overflow-x:auto; width: 1072px; max-height:500px; padding-left:0; padding-right:0;">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%;">
          <thead>
            <th style="width:140px !important;text-align:left;padding-left:20px;">GID<span style="color:red;"> (*)</span></th>
            <th style="width:140px !important;text-align:left;padding-left:20px;">User Name<span style="color:red;"> (*)</span></th>
            <th style="width:140px !important;text-align:left;padding-left:20px;">Full Name<span style="color:red;"> (*)</span></th>
            <!--th style="width:140px !important;text-align:left;padding-left:20px;">Password</th-->
            <th style="width:140px !important;text-align:left;padding-left:20px;">Permission<span style="color:red;"> (*)</span></th>

            <th style="width:140px !important;text-align:left;padding-left:20px;">Phone No.</th>
            <th style="width:140px !important;text-align:left; padding-left:20px;">Shop<span style="color:red;"> (*)</span></th>
            <th style="width:60px !important;text-align:left; padding-left:20px;">Gender</th>
            <th style="width:138px !important;text-align:left; padding-left:20px;">Start Working Date</th>

            <th style="width:138px !important;text-align:left; padding-left:20px;">Dob</th>
            <th style="width:140px !important;text-align:left; padding-left:20px;">Email</th>
            <th style="width:140px !important;text-align:left; padding-left:20px;">Promoter Ranking</th>
            <th style="width:60px !important;text-align:left; padding-left:20px;">Activation</th>

            <th style="width:140px !important;text-align:left; padding-left:20px;">Outlet-Name</th>
            <th style="width:140px !important;text-align:left; padding-left:20px;">Outlet_Ranking</th>
            <th style="width:300px !important;text-align:center;">Categories</th>
            <th style="width:50px !important;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() > 0)
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      @*block 1*@
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtGID" required="required" name="txtGID" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.userId)"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.userName)"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtFullName" name="txtFullName" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.fullName)"/>
                         
                      </td>
                      <input type="hidden" id="txtPassWord" name="txtPassWord" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.password)"/>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <select id="drdPermission" class="form-control description" style="width:140px !important;" >
                              @if (ViewBag.drdPermission != null)
                              {
                                  foreach (System.Data.DataRow dataRows in ViewBag.drdPermission.Rows)
                                  {
                                      if (dataRows[1].ToString().ToLower().Equals("promoter")){
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              }
                          </select>
                      </td>
                      @*block 2*@
                       <td class="paddingr5 paddingl15" style="width:140px !important;">
                              <input type="text" id="txtPhoneNo" name="txtPhoneNo" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.phoneNo)"/>
                          </td>
                       <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <select id="drdShop" name="drdShop" class="form-control description" style="width:140px !important;" >
                              @if (ViewBag.drdShop != null)
                              {
                                  foreach (System.Data.DataRow dataRows in ViewBag.drdShop.Rows)
                                  {
                                      if (item.shopId.ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                      {
                                      <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                      }
                                      else
                                      {
                                      <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              }
                          </select>
                      </td>
                       <td class="paddingr5 paddingl15" style="width:60px !important;">
                           <select id="drdGender" class="form-control description" style="width:60px !important;" >
                               @if (item.gender.ToString().Trim().ToLower().Equals("male"))
                               {
                                    <option value="Male" selected="selected" >Male</option>
                                    <option value="Female" >Female</option>
                               }
                               else
                               {
                                   <option value="Male">Male</option>
                                   <option value="Female" selected="selected">Female</option>
                               }
                               
                           </select>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:138px !important;">
                          <input type="date" id="txtStartWorkingDate" required="required" name="txtStartWorkingDate" class="form-control required" style="width:138px !important;" value="@item.start_working_date"/>
                      </td>
                      @*block 3*@
                      <td class="paddingr5 paddingl15" style="width:138px !important;">
                          <input type="date" id="txtDob" required="required" name="txtDob" class="form-control required" style="width:138px !important;" value="@Html.DisplayFor(modelItem => item.date_of_birth)"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="email" id="txtEmail" required="required" name="txtEmail" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.email)"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtPromoterRanking" required="required" name="txtPromoterRanking" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.promoter_ranking)"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:60px !important;">
                                    <select id="drdActivation" class="form-control description" style="width:60px !important;" >
                                        @if (item.activation.ToString().Trim().ToLower().Equals("true"))
                                        {
                                                <option value="true" selected="selected" >true</option>
                                                <option value="false" >false</option>
                                        }
                                        else
                                        {
                                                <option value="true" >true</option>
                                                <option value="false"  selected="selected">false</option>
                                        }
                                    </select>
                      </td>
                      @*block 4*@
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtOutletName" required="required" name="txtOutletName" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.outlet_name)"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtOutletRanking" required="required" name="txtOutletRanking" class="form-control required" style="width:140px !important;" value="@Html.DisplayFor(modelItem => item.outlet_ranking)"/>
                      </td>
                     <td style="text-align: center;" >
                          <select id="drdCategory" name="drdCategory" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;">
                                @if (ViewBag.tableCategory != null)
                                {
                                    if (item.categories != null)
                                    {
                                        string[] inputCategories = item.categories.ToString().Split(',');
                                        foreach (System.Data.DataRow dataRows in ViewBag.tableCategory.Rows)
                                        {
                                            string selected = "";
                                            foreach (string itemCategory in inputCategories)
                                            {
                                                if (itemCategory.Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                                {
                                                    selected = "selected=selected";
                                                    break;
                                                }
                                            }
                                            <option value='@dataRows[0]' @selected>@dataRows[1]</option>
                                        }
                                    }
                                }
                           </select>
                      </td>
                      <td style="text-align: center;" >
                          <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                              <i class="fa fa-file-fdf-o"></i>
                              Delete
                          </a>
                      </td>
                    </tr>
                    }
                }
                else
                {
              <tr class="old">
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtGID" required="required" name="txtGID" class="form-control required" style="width:140px !important;" />
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" style="width:140px !important;" />
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtFullName" name="txtFullName" class="form-control required" style="width:140px !important;"/>
                      </td>
                      <input type="hidden" id="txtPassWord" name="txtPassWord" class="form-control required" style="width:140px !important;"/>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <select id="drdPermission" class="form-control description" style="width:140px !important;" >
                              @if (ViewBag.drdPermission != null)
                              {
                                  foreach (System.Data.DataRow dataRows in ViewBag.drdPermission.Rows)
                                  {
                                      if (dataRows[1].ToString().ToLower().Equals("promoter")){
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              }
                          </select>
                      </td>
                       <td class="paddingr5 paddingl15" style="width:140px !important;">
                              <input type="text" id="txtPhoneNo" name="txtPhoneNo" class="form-control required" style="width:140px !important;" />
                          </td>
                       <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <select id="drdShop" class="form-control description" style="width:140px !important;" >
                               @if (ViewBag.drdShop != null)
                               {
                                   foreach (System.Data.DataRow dataRows in ViewBag.drdShop.Rows)
                                   {
                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                   }
                               }
                          </select>
                      </td>
                       <td class="paddingr5 paddingl15" style="width:60px !important;">
                                <select id="drdGender" class="form-control description" style="width:60px !important;" >
                                    <option value="Male" selected="selected" >Male</option>
                                    <option value="Female" >Female</option>
                               </select>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:138px !important;">
                          <input type="date" id="txtStartWorkingDate" required="required" name="txtStartWorkingDate" class="form-control required" style="width:138px !important;"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:138px !important;">
                          <input type="date" id="txtDob" required="required" name="txtDob" class="form-control required" style="width:138px !important;"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="email" id="txtEmail" required="required" name="txtEmail" class="form-control required" style="width:140px !important;"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtPromoterRanking" required="required" name="txtPromoterRanking" class="form-control required" style="width:140px !important;"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:60px !important;">
                                <select id="drdActivation" class="form-control description" style="width:60px !important;" >
                                    <option value="true" selected="selected" >true</option>
                                    <option value="false" >false</option>
                                </select>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtOutletName" required="required" name="txtOutletName" class="form-control required" style="width:140px !important;"/>
                      </td>
                      <td class="paddingr5 paddingl15" style="width:140px !important;">
                          <input type="text" id="txtOutletRanking" required="required" name="txtOutletRanking" class="form-control required" style="width:140px !important;"/>
                      </td>
                     <td style="text-align: center;" >
                           <select id="drdCategory" name="drdCategory" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;">
                                  @if (ViewBag.tableCategory != null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.tableCategory.Rows)
                                      {
                                          <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                           </select>
                      </td>
                      <td style="text-align: center;" >
                          <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                              <i class="fa fa-file-fdf-o"></i>
                              Delete
                          </a>
                      </td>
              </tr>
                }
          </tbody>
        </table>
        </div>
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

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
    ViewBag.Title = "CreateShop";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Shop> 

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
                txtName: "required"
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
            window.location.href = "/Shop/";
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
        var arrBranchId = [];
        var arrDealerId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrBranchId.push($("#drdBranch", tr).val());
            arrDealerId.push($("#drdDealer", tr).val());
        });

        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }

        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Shop.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        branch_id: arrBranchId,
                        dealer_id: arrDealerId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Shop has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewShop");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Shop does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewShop");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Shop name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Shop name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Shop name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }

        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }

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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/Shop/Create");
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
    <h1>Add New Shop</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Dealer</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Branch</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.shopName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdDealer" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.drdDealer != null)
                              {
                                  foreach (System.Data.DataRow dataRows in ViewBag.drdDealer.Rows)
                                  {
                                      if ((Html.Raw(item.dealerId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                      {
                                       <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                      }
                                      else
                                      {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              }
                          </select>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdBranch" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.drdBranch != null)
                              {
                                  foreach (System.Data.DataRow dataRows in ViewBag.drdBranch.Rows)
                              {
                                  if ((Html.Raw(item.branchId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdDealer" class="form-control description" >
                          @if (ViewBag.drdDealer != null)
                          {
                              foreach (System.Data.DataRow dataRows in ViewBag.drdDealer.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
                  </td>
                   <td class="paddingr5 paddingl15">
                      <select id="drdBranch" class="form-control description" >
                          @if (ViewBag.drdBranch != null)
                          {
                              foreach (System.Data.DataRow dataRows in ViewBag.drdBranch.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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
      <input type="button" onclick="SaveData();" value="Save" class="btn btn-save" />
      <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
       </form>
    </div>

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
    ViewBag.Title = "EditShop";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Shop/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/Shop.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    branch_id: $('#drdBranch').val(),
                    dealer_id: $('#drdDealer').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Shop has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewShop");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Shop does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewShop");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Shop name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Shop name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Shop</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Branch</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Dealer</th>
                </thead>
                <tbody id="insertRow">
                     @if (ViewBag.viewData != null)
                    {
                    <tr class="old">
                        <td class="paddingr5 paddingl15">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.viewData.Rows[0].ItemArray[0]" />
                            <input type="text" id="txtName" class="form-control name" value="@ViewBag.viewData.Rows[0].ItemArray[1]" />
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtDescription" class="form-control description" value="@ViewBag.viewData.Rows[0].ItemArray[2]"  />
                        </td>
                        <td class="paddingr5 paddingl15">
                             <select id="drdBranch" class="form-control description" >
                                  @if (ViewBag.drdBranch !=null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.drdBranch.Rows)
                                  {
                                      if(dataRows[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                        <td class="paddingr5 paddingl15">
                             <select id="drdDealer" class="form-control description" >
                                 @if (ViewBag.drdDealer != null)
                                  { 
                                 foreach (System.Data.DataRow dataRows2 in ViewBag.drdDealer.Rows)
                                  {
                                      if (dataRows2[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[4]))
                                      {
                                          <option value='@dataRows2[0]' selected="selected" >@dataRows2[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows2[0]'>@dataRows2[1]</option>
                                        }
                                  }
                                  }
                              </select>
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
@model System.Web.Mvc.HandleErrorInfo

@{
    ViewBag.Title = "Error";
}

<hgroup class="title">
    <h1 class="error">Error.</h1>
    <h2 class="error">An error occurred while processing your request.</h2>
</hgroup>

@if (Request.IsAuthenticated) {
    <text>
        Hello, @Html.ActionLink(User.Identity.Name, "Manage", "Account", routeValues: null, htmlAttributes: new { @class = "username", title = "Manage" })!
        @using (Html.BeginForm("LogOff", "Account", FormMethod.Post, new { id = "logoutForm" })) {
            @Html.AntiForgeryToken()
            <a href="javascript:document.getElementById('logoutForm').submit()">Log off</a>
        }
    </text>
} else {
    <ul>
        <li>@Html.ActionLink("Register", "Register", "Account", routeValues: null, htmlAttributes: new { id = "registerLink" })</li>
        <li>@Html.ActionLink("Log in", "Login", "Account", routeValues: null, htmlAttributes: new { id = "loginLink" })</li>
    </ul>
}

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
    <script src="/Scripts/modernizr-2.5.3.js"></script>
    <script src="/Scripts/jqsimplemenu.js"></script>
    <script src="/Scripts/main.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jquery.jqplot.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.barRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.pieRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.categoryAxisRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.pointLabels.js"></script>
    <link rel="stylesheet" type="text/css" href="~/Scripts/jplot/jquery.jqplot.css" />
    <script src="~/Content/js/custom.js"></script>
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
        #dvLoader
        {
           background:#000 url('../Content/imgs/loader.jpg') no-repeat center center;
           height: 190px;
           width: 265px;
           position: fixed;
           z-index: 500;
           left: 45%;
           top: 55%;
           margin: -25px 0 0 -25px;
        }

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
    <div id="header" class="full">
        <div class="tmt_container">
            <div id="logo" class="left header">
                <b style="font-size: 1.8em;">Panasonic</b>
            </div>
            <div class="right header">
                <ul class="left">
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
                    <li><a href="javascript:void(0);"><i class="tmt_icon tmt_admin left"></i>@Session["userName"]</a></li>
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
    <div id="dialog-confirm" title="Message" hidden="hidden">
        <p><span class="ui-icon ui-icon-alert" style="float:left; margin:0 7px 20px 0;"></span>Item will be permanently deleted and cannot be recovered. Are you sure?</p>
    </div>
    <div id='dvLoader' hidden="hidden"></div>
    <div id="footer" class="full">
        <div class="tmt_container">
            <p>
                © 2014 - Panasonic MVC Application - Version 1.34
            </p>
        </div>
    </div>
</body>
</html>

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@{
shoppana.Models.SortingPagingInfo info = ViewBag.SortingPagingInfo;
}
@using System.Data;

@section featured {
<div id="content" class="full">
<script src="~/Scripts/jquery-1.10.2.min.js"></script>
<script type="text/javascript">
    $(document).ready(function () {
        var pagesize = $("#selectPageSize").val();
        GetRecords(0, 0, pagesize);
        $(function () {
            $("#txtMonthHeader").datepicker({
                dateFormat: 'yy-mm'
            });
        });

        $('#selectPageSize').change(
          function () {
              var pagesize = $("#selectPageSize").val()
              GetRecords(0, 0, pagesize);
          });

        $("#drdCountry").change(function () {
            $.ajax({
                type: "POST",
                url: "../Services/area.asmx/getDropdownlist",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    countryId: $("#drdCountry").val()
                }),
                success: function (response) {
                    var dropdown = $('#drdArea');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    if (data == null) {
                        $('#drdArea').empty();
                        $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].areaId,
                                    text: data[i].areaName
                                }, '<option/>'))
                        }
                        //loadProvince(data[0].areaId);
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    $('#drdArea').empty();
                    $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    alert(thrownError);
                }
            });
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

        $("#drdArea").change(function () {
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

        function loadPromoter(areaId) {
            $.ajax({
                type: "POST",
                url: "../Services/SaleTarget.asmx/LoadPromoter",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    areaId: areaId
                }),
                success: function (response) {
                    var dropdown = $('#drdCategory');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    if (data == null) {
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].promoterId,
                                    text: data[i].promoterName
                                }, '<option/>'))
                        }
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }

        $("#drdCategory").change(function () {
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

        $("#txtMonthHeader").change(function () {
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

    });

    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('#dvLoader').fadeIn(2500);
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/SaleTarget.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize,
                country: $("#drdCountry").val(),
                area: $("#drdArea").val(),
                category: $("#drdCategory").val(),
                month: $("#txtMonthHeader").val()
            }),
            success: OnSuccess,
            failure: function (response) {
                var html = '<tr>';
                html += '<td colspan="5">No promoter found </td>';
                html += '</tr>';
                $(".headerRow").after(html);
            },
            error: function (response) {
                var html = '<tr>';
                html += '<td colspan="5">No promoter found </td>';
                html += '</tr>';
                $(".headerRow").after(html);
            }
        });
        $('#dvLoader').fadeOut(2000);
    }

    function OnSuccess(response) {
        var data = response.d;
        if (data != null) {
            for (var i = 1; i < data.length; i++) {
                var html = '<tr>';
                html += '<td hidden="hidden">' + data[i].targetId + '</td>';
                html += '<td>' + data[i].month + '</td>';
                html += '<td hidden="hidden">' + data[i].categoryId + '</td>';
                html += '<td>' + data[i].categoryName + '</td>';
                html += '<td hidden="hidden">' + data[i].promoterId + '</td>';
                html += '<td>' + data[i].promoterName + '</td>';
                html += '<td>' + data[i].target + '</td>';
                html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/SalesTarget/Edit?iD=' + data[i].targetId + '">' + 'Edit </a>';
                html += '</td>';
                html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].targetId + '\');" href="#">' + 'Delete </a>';
                html += '</td>';
                html += '</tr>';
                $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1)+ '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + startPage + '\',' + '\'' + '>>\');"></a>');
            }

            if (data.length == 0) {
                var html = '<tr>';
                html += '<td colspan="5">No promoter found </td>';
                html += '</tr>';
                $(".headerRow").after(html);
            }
        }
        else {
            var html = '<tr>';
            html += '<td colspan="5">No promoter found </td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = [];
        var arrTableValidationName = [];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/SalesTarget");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }
</script>
 <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Promoter Management</span>/
                    <a href="/SalesTarget">Sales Target List</a>
                </div>
                <div class="con_title">
                    <h1>SalesTarget List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input SalesTarget Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-6">
                                    <div class="form-group">
                                       <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Country </label>
                                       <div class="col-md-8">
                                        <select id="drdCountry" name="drdCountry" class="form-control description">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                            @if (ViewBag.drdCountry != null)
                                                {
                                                    foreach (DataRow rows in ViewBag.drdCountry.Rows)
                                                    {
                                                    <option value='@rows[0]'>@rows[1]</option>
                                                    }
                                                }
                                        </select>
                                       </div>
                                    </div>
                                </div>
                                <div class="col-md-6">
                                    <div class="form-group">
                                       <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Category </label>
                                       <div class="col-md-8">
                                        <select id="drdCategory" name="drdCategory" class="form-control description">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.drdCategory != null)
                                                {
                                                    foreach (DataRow rows in ViewBag.drdCategory.Rows)
                                                    {
                                                    <option value='@rows[0]'>@rows[1]</option>
                                                    }
                                                }
                                        </select>
                                       </div>
                                    </div>
                                </div>
                                <div class="col-md-6">
                                    <div class="form-group">
                                       <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Area </label>
                                       <div class="col-md-8">
                                        <select id="drdArea" name="drdArea" class="form-control description">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                       </div>
                                    </div>
                                </div>
        
                                <div class="col-md-6">
                                    <div class="form-group">
                                        <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Month </label>
                                        <div class="col-md-8">
                                            <input class="form-control required" id="txtMonthHeader" name="txtMonthHeader" type="text" />
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/SalesTarget/CreateSalesTarget?creatInfor=">
                                    Add New Sales Target
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>SalesTargetId</span></th>
                                          <th><span>Month</span></th>
                                         <th><span>Category</span></th>
                                         <th><span>Promoter</span></th>
                                         <th><span>Target</span></th>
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
                                                <option value="25">25</option>
                                                <option value="50">50</option>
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
@{
    ViewBag.Title = "EditSalesTarget";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $(function () {
            $("#txtMonth").datepicker({ dateFormat: 'yy-mm' });
        });

        $('#btnCancelSubmit').click(function () {
            window.location.href = "/SalesTarget/";
        });
    });

    function UpdateData() {

        var isEmpty = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtMonth", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtMonth", tr).addClass('error');
            }
        });
        if (!isEmpty) {
            $.ajax({
                type: "POST",
                url: "../Services/SaleTarget.asmx/Update",
                data: JSON.stringify({
                    iD: $('#txtId').val(),
                    target: $('#txtTarget').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Saletarget has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewSaleTarget");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Saletarget does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewSaleTarget");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Saletarget name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Saletarget name can not be empty.', 'Message', 255, 400, "#");
        }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if (($("#txtMonth", tr).val().trim() == arrayName[i].trim())) {
                    $("#txtMonth", tr).addClass('error');
                }
            }
        });
    }
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Sale Target</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th hidden="hidden"><span>SalesTargetId</span></th>
                    <th><span>Month</span></th>
                    <th><span>Category</span></th>
                    <th><span>Promoter</span></th>
                    <th><span>Target</span></th>
                </thead>
                <tbody id="insertRow">
                    @if (ViewBag.dtv != null)
                    {
                    <tr class="old">
                        <td class="paddingr5 paddingl15">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[0]" >
                            <input type="text" id="txtMonth" disabled="disabled" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[4]" />
                        </td>
                        <td class="paddingr5 paddingl15">
                                  @if (ViewBag.drdCategory != null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.drdCategory.Rows)
                                      {
                                          if(dataRows[0].Equals(ViewBag.dtv.Rows[0].ItemArray[1]))
                                          {
                                              <input type="text" id="drdCategory" disabled="disabled" class="form-control name" value="@dataRows[1]" />
                                          }
                                      }
                                  }
                        </td>
                        <td class="paddingr5 paddingl15">
                                  @if (ViewBag.drdPromoter != null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.drdPromoter.Rows)
                                      {
                                          if(dataRows[0].Equals(ViewBag.dtv.Rows[0].ItemArray[2]))
                                          {
                                              <input type="text" id="drdPromoter" disabled="disabled" class="form-control name" value="@dataRows[1]" />
                                          }
                                      }
                                  }
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtTarget" class="form-control description" value="@ViewBag.dtv.Rows[0].ItemArray[3]"  />
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateSalesTarget";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@using System.Data;
@model IEnumerable<shoppana.Models.SaleTarget> 
@{
    shoppana.Models.SaleTarget info = ViewBag.SalesInfor;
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
       
        $(function () {
            $("#tableGridViewContent tbody tr").each(function () {
                var tr = $(this).closest('tr');
                $("#txtMonth", tr).datepicker({ dateFormat: 'yy-mm-dd' });
            });
        });

        $(function () {
            $("#txtMonthHeader").datepicker({ dateFormat: 'yy-mm' });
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
            window.location.href = "/SalesTarget/";
        });

        $('#btnCancelLoad').click(function () {
            $('#QuickImport').css('display', 'none');
        });

        $("#drdCountry").change(function () {
            $.ajax({
                type: "POST",
                url: "../Services/area.asmx/getDropdownlist",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    countryId: $("#drdCountry").val()
                }),
                success: function (response) {
                    var dropdown = $('#drdArea');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    if (data == null) {
                        $('#drdArea').empty();
                        $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].areaId,
                                    text: data[i].areaName
                                }, '<option/>'))
                        }
                        //loadProvince(data[0].areaId);
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    $('#drdArea').empty();
                    $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    alert(thrownError);
                }
            });

            if ($('#txtMonthHeader').val() != '') {
                if ($('#drdCategory').val() != '') {
                    GetRecords();
                }
            }
         });

        $("#drdArea").change(function () {
            if ($('#txtMonthHeader').val() != '') {
                if ($('#drdCategory').val() != '') {
                    GetRecords();
                }
            }
        });

        $("#drdCategory").change(function () {
                if ($('#txtMonthHeader').val() != '') {
                GetRecords();
            }
        });

        $("#txtMonthHeader").change(function () {
            if ($('#drdCategory').val() != '') {
                GetRecords();
            }
        });

        function GetRecords() {
            $('#dvLoader').fadeIn(2500);
            var areaId = $("#drdArea").val();
            var countryId = $("#drdCountry").val();
            var rowCount = $('#tableGridViewContent tbody tr').length;
            $("table").find('tr').slice(1, rowCount).remove();
            $.ajax({
                type: "POST",
                url: "../Services/SaleTarget.asmx/Create",
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                data: JSON.stringify({
                    category: $("#drdCategory").val(),
                    area: areaId,
                    country: countryId
                }),
                success: OnSuccess,
                failure: function (response) {
                    alert('faile');
                    alert(response.d);
                },
                error: function (response) {
                    alert('error');
                    alert(response.d);
                }
            });
            $('#dvLoader').fadeOut();
        }

        function OnSuccess(response) {
            var monthTarget = '';
            monthTarget = $("#txtMonthHeader").val().split('-')[1];
            monthTarget += '/';
            monthTarget += $("#txtMonthHeader").val().split('-')[0];
            var data = response.d;
            if (data != null) {
                for (var i = 0; i < data.length; i++) {
                    var html = '<tr>';
                    html += '<td hidden="hidden">' + + '</td>';
                    html += '<td><input type="text" hidden="hidden" id="txtMonth" name="txtMonth" value="' + $("#txtMonthHeader").val() + '" />' + monthTarget + '</td>';
                    html += '<td hidden="hidden"><input type="text" hidden="hidden" id="txtPromoter" name="txtPromoter" value="' + data[i].promoterId + '" /></td>';
                    html += '<td>' + data[i].promoterName + '</td>';
                    html += '<td hidden="hidden"><input type="text" hidden="hidden" id="txtCategory" name="txtCategory" value="' + data[i].categoryId + '"/></td>';
                    html += '<td>' + data[i].categoryName + '</td>';
                    html += '<td style="padding-left: 0px;"><input type="text" id="txtTarget" name="txtTarget" required="required" style="width:100px;" class="form-control required" /></td>';
                    html += '</tr>';
                    $(".headerRow").after(html);
                }
                if (data.length == 0)
                {
                    var html = '<tr>';
                    html += '<td colspan="5">No promoter found </td>';
                    html += '</tr>';
                    $(".headerRow").after(html);
                }
            }
            else {
                var html = '<tr>';
                html += '<td colspan="5">No promoter found </td>';
                html += '</tr>';
                $(".headerRow").after(html);
            }
        }
    });

    function SaveData() {
        var arrCheck = [];
        var arrMonth = [];
        var arrCategory = [];
        var arrPromoter = [];
        var arrTarget = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            var month = '';
            var cate = '';
            var promoter = '';
            month = $("#txtMonth", tr).val();
            cate= $("#txtCategory", tr).val();
            promoter = $("#txtPromoter", tr).val();
            arrMonth.push($("#txtMonth", tr).val());
            arrCategory.push($("#txtCategory", tr).val());
            arrPromoter.push($("#txtPromoter", tr).val());
            arrTarget.push($("#txtTarget", tr).val());
            var check = '';
            check = promoter + cate + month;

            if (isInArray(arrCheck, check) == true) {
                isDoubleName = true;
                $("#txtPromoter", tr).addClass('error');
                $("#txtMonth", tr).addClass('error');
                $("#txtCategory", tr).addClass('error');
            }

            arrCheck.push(check);

            if (month == '') {
                isEmpty = true;
                $("#txtMonth", tr).addClass('error');
            }

            if (cate == '') {
                isEmpty = true;
                $("#txtCategory", tr).addClass('error');
            }

            if (promoter == '') {
                isEmpty = true;
                $("#txtPromoter", tr).addClass('error');
            }
           
        });

        if (arrTarget.length > 1)
        { $('#dvLoader').fadeIn(2000); }

        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/SaleTarget.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        month: arrMonth,
                        category: arrCategory,
                        pormoter: arrPromoter,
                        target: arrTarget
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The SalesTarget has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewSaleTarget");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The SalesTarget does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewSaleTarget");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'SalesTarget has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'SalesTarget name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'SalesTarget name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }

        if (arrTarget.length > 1)
        { $('#dvLoader').fadeOut(); }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            var month = '';
            var cate = '';
            var promoter = '';
            var check = '';
            month = $("#txtMonth", tr).val();
            cate = $("#txtCategory", tr).val();
            promoter = $("#txtPromoter", tr).val();

            if (month == null) {
            }
            else {
                month = $("#txtMonth", tr).val().trim();
            }
            check = month + promoter + cate;
            for (i = 0; i < arrayName.length ; i++) {
                if (check == arrayName[i].trim()) {
                    $("#txtMonth", tr).addClass('error');
                    $("#txtPromoter", tr).addClass('error');
                    $("#txtCategory", tr).addClass('error');
                    $("#txtTarget", tr).addClass('error');
                }
            }
        });
    }

    function RemoveRow(element) {
        var rowCount = $('#tableGridViewContent tbody tr').length;
        if (rowCount < 2) {
            CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/SalesTarget/CreateSalesTarget?creatInfor=");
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
    <h1>Add New Sales Target</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <div class="col-md-6">
            <div class="form-group">
               <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Country </label>
               <div class="col-md-8">
                <select id="drdCountry" name="drdCountry" class="form-control description">
                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                    @if (ViewBag.drdCountry != null)
                    {
                        foreach (DataRow rows in ViewBag.drdCountry.Rows)
                        {
                            <option value='@rows[0]'>@rows[1]</option>
                        }
                    }
                </select>
               </div>
            </div>
        </div>
        <div class="col-md-6">
            <div class="form-group">
               <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Category </label>
               <div class="col-md-8">
                <select id="drdCategory" name="drdCategory" class="form-control description">
                    <option value="">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                     @if (ViewBag.drdCategory != null)
                     {
                         foreach (DataRow rows in ViewBag.drdCategory.Rows)
                         {
                            <option value='@rows[0]'>@rows[1]</option>
                         }
                     }
                </select>
               </div>
            </div>
        </div>
        <div class="col-md-6">
            <div class="form-group">
               <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Area </label>
               <div class="col-md-8">
                <select id="drdArea" name="drdArea" class="form-control description">
                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                </select>
               </div>
            </div>
        </div>
        
        <div class="col-md-6">
            <div class="form-group">
                <label class="col-md-2 control-label" style="text-align:right; padding-top:8px;">Month </label>
                <div class="col-md-8">
                    <input class="form-control required" id="txtMonthHeader" name="txtMonthHeader" type="text" />
                </div>
            </div>
        </div>
        <div class="col-md-12">
        <form action="#" id="frmMain" method="post" enctype="multipart/form-data">
        <div class="col-md-12">
        <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
            <tr class="headerRow">
                <th hidden="hidden"><span>SalesTargetId</span></th>
                <th><span>Month</span></th>
                <th><span>Promoter</span></th>
                <th><span>Category</span></th>
                <th><span>Target</span></th>
            </tr>
            <tbody id="insertRow">
                @if (Model.Count() > 0)
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtMonth" required="required" name="txtMonth" class="form-control required" value="@Html.Raw(item.month) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="txtPromoter" class="form-control description">
                          <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                          @if (ViewBag.tablePromoter != null)
                          {
                              foreach (System.Data.DataRow dataRows in ViewBag.tablePromoter.Rows)
                              {
                                  if ((Html.Raw(item.promoterId)).ToString().Trim().ToLower().Equals(dataRows["user_id"].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows["full_name"]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows["full_name"]</option>
                                  }
                               }
                          }
                          </select>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="txtCategory" class="form-control description">
                          <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                          @if (ViewBag.drdCategory != null)
                          {
                              foreach (System.Data.DataRow dataRows in ViewBag.drdCategory.Rows)
                              {
                                  if ((Html.Raw(item.categoryId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                          }
                          </select>
                      </td>
                       <td class="paddingr5 paddingl15">
                          <input type="text" id="txtTarget" name="txtTarget" class="form-control description" value="@Html.Raw(item.target) "/>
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
                      <tr class="pagerRow">
                      </tr>
                }
            </tbody>
        </table>
        </div>
      <div class="tmt_clr left"></div>
      <div style="clear: both;"></div>
      <input type="button" onclick="SaveData();" value="Save" class="btn btn-save" style="font-weight:normal;width:69px;background-image:linear-gradient(to bottom, #1A729A, #196C94)" />
      <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
       </form>
        </div>        
    </div>
     <div class="row" id="noteAdd" style="padding-top:25px;" >
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
@using System.Data;
@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@section featured {
    <div id="content" class="full">
        <div class="tmt_container">
           <section class="con_content left">
            <script>
                $(document).ready(function () {
                    $("#filterContainer").hide();
                    $("#activeFilter").show();
                    $("#inActiveFilter").hide();

                    $(function () {
                        $("#txtDateFrom").datepicker({ dateFormat: 'yy-mm-dd' });
                        $("#txtDateFrom").click(function () { $(this).focus(); });
                    });

                    $(function () {
                        $("#txtDateTo").datepicker({ dateFormat: 'yy-mm-dd' });
                    });
                  
                    var pagesize = $("#selectPageSize").val();
                    //GetRecords(0, 0, pagesize);

                    $('#selectPageSize').change(
                     function () {
                         var pagesize = $("#selectPageSize").val()
                         GetRecords(0, 0, pagesize);
                     });

                    $('#txtDateFrom').change(
                     function () {
                         var pagesize = $("#selectPageSize").val()
                         //GetRecords(0, 0, pagesize);
                     });

                    $('#txtDateTo').change(
                     function () {
                         var pagesize = $("#selectPageSize").val()
                         //GetRecords(0, 0, pagesize);
                     });

                    $("#drdCountry").change(function () {
                        $.ajax({
                            type: "POST",
                            url: "../Services/area.asmx/getDropdownlist",
                            contentType: "application/json; charset=utf-8",
                            data: JSON.stringify({
                                countryId: $("#drdCountry").val()
                            }),
                            success: function (response) {
                                var dropdown = $('#drdArea');
                                dropdown.empty();
                                var data = response.d;
                                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    emptyDropdown('country');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].areaId,
                                                text: data[i].areaName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                emptyDropdown('country');
                                alert(thrownError);
                            }
                        });
                        //GetRecords(0, 0, pagesize);
                    });

                    $("#drdArea").change(function () {
                        var areaId = $("#drdArea").val();
                        loadProvince(areaId);
                    });

                    function loadProvince(areaId) {
                        $.ajax({
                            type: "POST",
                            url: "../Services/province.asmx/getDropdownlist",
                            contentType: "application/json; charset=utf-8",
                            data: JSON.stringify({
                                areaId: areaId
                            }),
                            success: function (response) {
                                var dropdown = $('#drdProvince');
                                dropdown.empty();
                                var data = response.d;
                                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    emptyDropdown('area');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].provinceId,
                                                text: data[i].provinceName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                emptyDropdown('area');
                                alert(thrownError);
                            }
                        });
                        //GetRecords(0, 0, pagesize);
                    }
                    $("#drdProvince").change(function () {
                        provinceId = $("#drdProvince").val();
                        loadCity(provinceId);
                        //GetRecords(0, 0, pagesize);
                    });
                    function loadCity(provinceId) {
                        $.ajax({
                            type: "POST",
                            url: "../Services/city.asmx/getDropdownlist",
                            contentType: "application/json; charset=utf-8",
                            data: JSON.stringify({
                                provinceId: provinceId
                            }),
                            success: function (response) {
                                var dropdown = $('#drdCity');
                                dropdown.empty();
                                var data = response.d;
                                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    emptyDropdown('province');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].cityId,
                                                text: data[i].cityName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                emptyDropdown('province');
                            }
                        });
                    }
                    $("#drdCity").change(function () {
                        cityId = $("#drdCity").val();
                        loadBranch(cityId);
                        //GetRecords(0, 0, pagesize);
                    });
                    function loadBranch(cityId) {
                        $.ajax({
                            type: "POST",
                            url: "../Services/branch.asmx/getDropdownlist",
                            contentType: "application/json; charset=utf-8",
                            data: JSON.stringify({
                                cityId: cityId
                            }),
                            success: function (response) {
                                var dropdown = $('#drdBranch');
                                dropdown.empty();
                                var data = response.d;
                                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    emptyDropdown('city');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].branchId,
                                                text: data[i].branchName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                emptyDropdown('city');
                            }
                        });
                    }

                    $("#drdBranch").change(function () {
                        branchId = $("#drdBranch").val();
                        loadShop();
                        //GetRecords(0, 0, pagesize);
                    });

                    function loadShop() {
                        $.ajax({
                            type: "POST",
                            url: "../Services/Report.asmx/LoadShop",
                            contentType: "application/json; charset=utf-8",
                            data: JSON.stringify({
                                branchId: $("#drdBranch").val(),
                                dealerId: $("#drdDealer").val()
                            }),
                            success: function (response) {
                                var dropdown = $('#drdShop');
                                dropdown.empty();
                                var data = response.d;
                                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    emptyDropdown('branch');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].shopId,
                                                text: data[i].shopName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                emptyDropdown('branch');
                            }
                        });
                    }

                    $("#drdTransactionType").change(function () {
                       // GetRecords(0, 0, pagesize);
                    });

                    $("#drdUser").change(function () {
                       // GetRecords(0, 0, pagesize);
                    });

                    $("#drdChannel").change(function () {
                        channelId = $("#drdChannel").val();
                        loadDealer(channelId);
                       // GetRecords(0, 0, pagesize);
                    });

                    $("#drdDealer").change(function () {
                       // GetRecords(0, 0, pagesize);
                    });

                    function loadDealer(channelId) {
                        $.ajax({
                            type: "POST",
                            url: "../Services/Dealer.asmx/getDropdownlist",
                            contentType: "application/json; charset=utf-8",
                            data: JSON.stringify({
                                channelId: channelId
                            }),
                            success: function (response) {
                                var dropdown = $('#drdDealer');
                                dropdown.empty();
                                var data = response.d;
                                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    emptyDropdown('channel');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].dealerId,
                                                text: data[i].dealerName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                emptyDropdown('channel');
                            }
                        });
                    }
                    $("#drdModel").change(function () {
                       // GetRecords(0, 0, pagesize);
                    });
                    $("#drdBrand").change(function () {
                      //  GetRecords(0, 0, pagesize);
                    });
                    $("#drdCategory1").change(function () {
                       // GetRecords(0, 0, pagesize);
                    });
                    $("#drdCategory2").change(function () {
                       // GetRecords(0, 0, pagesize);
                    });

                    function emptyDropdown(id) {
                        if (id == 'country') {
                            $('#drdArea').empty();
                            $('#drdArea').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdProvince').empty();
                            $('#drdProvince').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdCity').empty();
                            $('#drdCity').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdBranch').empty();
                            $('#drdBranch').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdShop').empty();
                            $('#drdShop').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                        }
                        else if (id == 'area')
                        {
                            $('#drdProvince').empty();
                            $('#drdProvince').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdCity').empty();
                            $('#drdCity').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdBranch').empty();
                            $('#drdBranch').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdShop').empty();
                            $('#drdShop').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                        }
                        else if (id == 'province')
                        {
                            $('#drdCity').empty();
                            $('#drdCity').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdBranch').empty();
                            $('#drdBranch').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                            $('#drdShop').empty();
                            $('#drdShop').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                        }
                        else if (id == 'city')
                        {
                            $('#drdBranch').empty();
                            $('#drdBranch').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                        }
                        else if (id == 'branch')
                        {
                            $('#drdShop').empty();
                            $('#drdShop').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                        }
                        else if (id == 'channel')
                        {
                            $('#drdDealer').empty();
                            $('#drdDealer').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                        }
                    }

                });

                function GetRecords(startPage, currentPageIndex, pagesize, exports) {
                    $('#dvLoader').fadeIn(2000);
                    $('.activePager').empty();
                    var rowCount = $('#tableGridViewContent tbody tr').length;
                    $("table").find('tr').slice(1, rowCount).remove();
                    $.ajax({
                        type: "POST",
                        url: "../Services/Report.asmx/LoadData",
                        contentType: "application/json; charset=utf-8",
                        dataType: "json",
                        data: JSON.stringify({
                            startpage: startPage,
                            currentpageindex: currentPageIndex,
                            pagesize: pagesize,
                            country: $("#drdCountry").val(),
                            area: $("#drdArea").val(),
                            province: $("#drdProvince").val(),
                            city: $("#drdCity").val(),
                            branch: $("#drdBranch").val(),
                            shop: $("#drdShop").val(),
                            channel: $("#drdChannel").val(),
                            dealer: $("#drdDealer").val(),
                            model: $("#drdModel").val(),
                            brand: $("#drdBrand").val(),
                            category1: $("#drdCategory1").val(),
                            category2: $("#drdCategory2").val(),
                            transactiontype: $("#drdTransactionType").val(),
                            promterId: $("#drdUser").val(),
                            datefrom: $("#txtDateFrom").val(),
                            dateto: $("#txtDateTo").val()
                        }),
                        success: OnSuccess,
                        failure: function (response) {
                            alert(response.d);
                        },
                        error: function (response) {
                            alert(response.d);
                        }
                    });
                    $('#dvLoader').fadeOut(2000);
                }

                function OnSuccess(response) {
                    var data = response.d;
                    if (data != null) {
                            for (var i = 1; i < data.length; i++) {
                                var html = '<tr>';
                                html += '<td>' + data[i].salesDate + '</td>';
                                html += '<td>' + data[i].areaName + '</td>';
                                html += '<td>' + data[i].branchName + '</td>';
                                html += '<td>' + data[i].channelName + '</td>';
                                html += '<td>' + data[i].dealerName + '</td>';
                                html += '<td>' + data[i].shopName + '</td>';
                                html += '<td>' + data[i].modelName + '</td>';
                                html += '<td style="text-align: center;padding-right: 5px;">' + data[i].qty + '</td>';
                                html += '<td style="text-align: center;padding-right: 5px;">' + data[i].price + '</td>';
                                html += '</tr>';
                                $(".headerRow").after(html);
                            }
                            var endPage = data[0].endPage.valueOf();//pagecount get here
                            var currentPage = data[0].currentPage.valueOf();//currentPage get here
                            var pageSize = data[0].pageSize.valueOf();//pageSize get here
                            var startPage = data[0].startPage.valueOf();//startPage get here
                            var totalPage = data[0].totalPage.valueOf();//totalPage get here

                            if (currentPage > 0) {
                                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
                            }

                            for (var i = startPage; i < startPage+endPage; i++) {
                                if (i == currentPage) {
                                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                                }
                                else if (i == (startPage+endPage - 1)) {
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
                    else {
                        var html = '<tr>';
                        html += '<td colspan="5">No report found </td>';
                        html += '</tr>';
                        $(".headerRow").after(html);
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

                function hideFilter(isHideFilter) {
                        if (isHideFilter) {
                            $("#filterContainer").hide();
                            $("#activeFilter").show();
                            $("#inActiveFilter").hide();
                        }
                        else {
                            $("#filterContainer").show();
                            $("#activeFilter").hide();
                            $("#inActiveFilter").show();
                        }
                }
                function ExportExcel()
                {
                    $('#dvLoader').fadeIn(2000);
                    var filter = 'country' + $("#drdCountry").val() + ',area' + $("#drdArea").val() + ',province' + $("#drdProvince").val() + ',city' + $("#drdCity").val() + ',branch' + $("#drdBranch").val();
                    window.location.href = "/Report/ExportExcel?filter=" + filter;
                    $('#dvLoader').fadeOut();
                }

                function Search()
                {
                    var pagesize = $("#selectPageSize").val();
                    GetRecords(0, 0, pagesize);
                }

            </script>
                <div class="left breadcrumbs">
                    <span>Reports</span>/
                    <a href="/Report">Report</a>
                </div>
                <div class="con_title">
                    <h1>Sales Report
                    </h1>
                </div>
                <div class="con_article left">
                        <div id="myTabContent" class="tab-content left">
                            <div class="tab-pane fade active in" id="draft">
                                <div id="inActiveFilter" style="padding-bottom:5px; padding-top:5px;">
                                          <b>Advance Filter (<a id="hideFilter" onclick="hideFilter(true)">-</a>)</b>
                                </div>
                                <div id="filterContainer" style="padding-bottom:5px; padding-top:5px;">
                                   
                                    @*Country*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Country </label>
                                            <div class="col-md-9">
                                                <select id="drdCountry" name="drdCountry" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                    @if (ViewBag.drdCountry != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdCountry.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*TransactionType*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-5 control-label" style="text-align:left; padding:0px;">TransactionType </label>
                                            <div class="col-md-7">
                                                <select id="drdTransactionType" name="drdTransactionType" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                    @if (ViewBag.drdTransactionType != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdTransactionType.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Brand*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Brand </label>
                                            <div class="col-md-9">
                                                <select id="drdBrand"  name="drdBrand" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                    @if (ViewBag.drdBrand != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdBrand.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    
                                    @*Area*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Area </label>
                                            <div class="col-md-9">
                                                <select id="drdArea" name="drdArea" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Promoter*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Promoter </label>
                                            <div class="col-md-9">
                                                <select id="drdUser" name="drdUser" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                    @if (ViewBag.drdPromoter != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdPromoter.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[3]</option>
                                                         }
                                                     }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Category1*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Category1 </label>
                                            <div class="col-md-9">
                                                <select id="drdCategory1" name="drdCategory1" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                     @if (ViewBag.drdCategory1 != null)
                                                        {
                                                         foreach (System.Data.DataRow dataRows in ViewBag.drdCategory1.Rows)
                                                            {
                                                              <option value='@dataRows[0]'>@dataRows[1]</option>
                                                            }
                                                        }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    
                                     @*Province*@
                                    <div class="col-md-4">
                                         <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Province </label>
                                            <div class="col-md-9">
                                                <select id="drdProvince" name="drdProvince" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Channel*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Channel </label>
                                            <div class="col-md-9">
                                                <select id="drdChannel" name="drdChannel" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                    @if (ViewBag.drdChannel != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdChannel.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Category2*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Category2 </label>
                                            <div class="col-md-9">
                                                <select id="drdCategory2" name="drdCategory2" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                        @if (ViewBag.drdCategory2 != null)
                                                        {
                                                         foreach (System.Data.DataRow dataRows in ViewBag.drdCategory2.Rows)
                                                            {
                                                              <option value='@dataRows[0]'>@dataRows[1]</option>
                                                            }
                                                        }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    
                                     @*City*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">City </label>
                                            <div class="col-md-9">
                                                <select id="drdCity" name="drdCity" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Dealer*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Dealer </label>
                                            <div class="col-md-9">
                                                <select id="drdDealer" name="drdDealer" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*DateFrom*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">DateFrom </label>
                                            <div class="col-md-9">
                                                <input class="form-control required" id="txtDateFrom" name="txtDateFrom" type="text" />
                                            </div>
                                        </div>
                                    </div>

                                    @*Branch*@
                                    <div class="col-md-4">
                                         <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Branch </label>
                                            <div class="col-md-9">
                                                <select id="drdBranch" name="drdBranch" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*Model*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;"> Model</label>
                                            <div class="col-md-9">
                                                <select id="drdModel" name="drdModel" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                     @if (ViewBag.drdModel != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdModel.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*DateTo*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">DateTo </label>
                                            <div class="col-md-9">
                                                <input class="form-control required" id="txtDateTo" name="txtDateTo" type="text" />
                                            </div>
                                        </div>
                                    </div>
                                    
                                    @*Shop*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Shop </label>
                                            <div class="col-md-9">
                                                <select id="drdShop" name="drdShop" class="form-control description">
                                                     <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                  </select>
                                            </div>
                                        </div>
                                    </div>
                                    @*None*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;"> </label>
                                            <div class="col-md-10">
                                            </div>
                                        </div>
                                    </div>
                                    @*None*@
                                    <div class="col-md-4">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;"> </label>
                                            <div class="col-md-10">
                                            </div>
                                        </div>
                                    </div>

                                    <div class="col-md-2" style="float: right;">
                                    <a class="btn btn-primary" onclick="Search();">
                                        Search
                                    </a>
                                    <a class="btn btn-primary" onclick="ExportExcel();" >
                                        Export
                                    </a>
                                    </div>
                                </div>

                                <div id="activeFilter" style="padding-bottom:5px; padding-top:5px;">
                                          <b>Advance Filter (<a id="showFilter" onclick="hideFilter(false)">+</a>)</b>
                                </div>

                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th><span>Sales Date</span></th>
                                         <th><span>Area</span></th>
                                         <th><span>Branch</span></th>
                                         <th><span>Channel</span></th>
                                         <th><span>Dealer</span></th>
                                          <th><span>Shop</span></th>
                                         <th><span>Model</span></th>
                                         <th><span>Qty</span></th>
                                         <th><span>Price</span></th>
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
                                                <option value="50">50</option>
                                                <option value="100">100</option>
                                                <option value="150">150</option>
                                                <option value="200">200</option>
                                            </select>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
            </section>
            </div>
        </div>
}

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
            url: "../Services/PurchaseReason.asmx/LoadData",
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
            html += '<td hidden="hidden">' + data[i].purchaseReasonId + '</td>';
            html += '<td>' + data[i].purchaseReasonName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/PurchaseReason/Edit?iD=' + data[i].purchaseReasonId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].purchaseReasonId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }


            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = ["purchase_reason"];
        var arrTableValidationName = ["Transaction_Data"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/PurchaseReason");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

</script>
@using (Html.BeginForm("Index", "PurchaseReason", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/PurchaseReason">PurchaseReason</a>
                </div>
                <div class="con_title">
                    <h1>Purchase Reason List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input PurchaseReason Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/PurchaseReason/Create">
                                    
                                    Add New Purchase Reason
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>PurchaseReason-id</span></th>
                                         <th><span>Name</span></th>
                                         <th><span>Description</span></th>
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
    ViewBag.Title = "EditpurchaseReason";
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
            window.location.href = "/PurchaseReason/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/purchaseReason.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The purchaseReason has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewPurchaseReason");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The purchaseReason does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewPurchaseReason");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'purchaseReason name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'purchaseReason name can not be empty.', 'Message', 255, 400, "#");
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
    <h1>Edit purchaseReason</h1>
  </div>
  <div class="con_article left form-horizontal">

    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                </thead>
                <tbody id="insertRow">
                     @if (ViewBag.dtv != null)
                    {
                    <tr class="old">
                        <td class="paddingr5 paddingl15">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[0]" />
                            <input type="text" id="txtName" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[1]" />
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtDescription" class="form-control description" value="@ViewBag.dtv.Rows[0].ItemArray[2]"  />
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreatepurchaseReason";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.PurchaseReason> 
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
               window.location.href = "/PurchaseReason/";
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
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/PurchaseReason.asmx/AddNewItem",
                    async: false,
                    contentType: "application/json; charset=utf-8",
                    dataType: "json",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Purchase Reason has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewPurchaseReason");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Purchase Reason does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewPurchaseReason");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'PurchaseReason name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Purchase Reason name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Purchase Reason name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
    <h1>Purchase Reason List</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" novalidate="novalidate">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
               @if (Model.Count() > 0)
                {
                    foreach (var item in Model)
                    { 
                      <tr>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.purchaseReasonName) " />
                          </td>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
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
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
    ViewBag.Title = "Province";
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
        var  pagesize = $("#selectPageSize").val();
        GetRecords(0, 0, pagesize);

        $('#selectPageSize').change(
         function () {
             var pagesize = $("#selectPageSize").val()
             GetRecords(0, 0, pagesize);
         }
        );

        $("#drdCountry").change(function () {
            $.ajax({
                type: "POST",
                url: "../Services/area.asmx/getDropdownlist",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    countryId: $("#drdCountry").val()
                }),
                success: function (response) {
                    var dropdown = $('#drdArea');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    if (data == null) {
                        $('#drdArea').empty();
                        $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].areaId,
                                    text: data[i].areaName
                                }, '<option/>'))
                        }
                    }
                },
                 error: function (xhr, ajaxOptions, thrownError) {
                     $('#drdArea').empty();
                     $('#drdArea').append('<option>' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    alert(thrownError);
                }
            });

            GetRecords(0, 0, pagesize);
        });

        $("#drdArea").change(function () {
            GetRecords(0, 0, pagesize);
        });
    });

    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Province.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize,
                country: $("#drdCountry").val(),
                area: $("#drdArea").val()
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
            html += '<td hidden="hidden">' + data[i].provinceId + '</td>';
            html += '<td>' + data[i].provinceName + '</td>';
            html += '<td>' + data[i].description + '</td>'; 
            html += '<td>' + data[i].areaId + '</td>';
            html += '<td>' + data[i].countryId + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Province/Edit?iD=' + data[i].provinceId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].provinceId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
        var endPage = data[0].endPage.valueOf();//pagecount get here
        var currentPage = data[0].currentPage.valueOf();//currentPage get here
        var pageSize = data[0].pageSize.valueOf();//pageSize get here
        var startPage = data[0].startPage.valueOf();//startPage get here
        var totalPage = data[0].totalPage.valueOf();//totalPage get here

        if (currentPage > 0) {
            $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
            $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
        }

        for (var i = startPage; i < startPage+endPage; i++) {
            if (i == currentPage) {
                $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
            }
            else if (i == (startPage+endPage - 1)) {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
            }
            else {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
            }
        }


        if (endPage > 1) {
            $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
            $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
        }

    }
}

function getPage(startPage, currentPage) {
    if (currentPage == '>') {
        currentPage = parseInt(startPage);
    }

    if (currentPage == '>>') {
        startPage = startPage;
        currentPage = startPage;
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
        var arrIdValidationName = ["province_id"];
        var arrTableValidationName = ["City"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Province");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }
   
</script>
@using (Html.BeginForm("Index", "Province", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Province">Province</a>
                </div>
                <div class="con_title">
                    <h1>Province List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Province Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                               
                                <div class="col-md-12" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Country:</label>
                                    </div>
                                    <div class="col-md-10">
                                        <select id="drdCountry" name="drdCountry" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.tableCountry != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.tableCountry.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-12" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Area:</label>
                                    </div>
                                    <div class="col-md-10">
                                        <select id="drdArea" name="drdArea" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Province/Create">
                                    Add New Province
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                       <colgroup>
                                           <col  />
                                       </colgroup>
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Province Id</span></th>
                                         <th><span>Province Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Area</span></th>
                                         <th><span>Country</span></th>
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
    ViewBag.Title = "EditProvince";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Province/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/Province.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    area_id: $('#drdArea').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Province has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewProvince");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Province does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewProvince");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Province name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'province name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Province</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Area</th>
                </thead>
                <tbody id="insertRow">
                    @if (ViewBag.dtv != null)
                    {
                    <tr class="old">
                        <td class="paddingr5 paddingl15">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[0]" />
                            <input type="text" id="txtName" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[1]" />
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtDescription" class="form-control description" value="@ViewBag.dtv.Rows[0].ItemArray[2]"  />
                        </td>
                        <td class="paddingr5 paddingl15">
                             <select id="drdArea" class="form-control description" >
                                  @if(ViewBag.tableArea !=null)
                          {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                                  {
                                      if(dataRows[0].Equals(ViewBag.dtv.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateProvince";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@model IEnumerable<shoppana.Models.Province> 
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

        $('#btnAdd').unbind('click').click(function () {
            var value = $('#QuickImport').css('display');
            if (value == 'none') {
                $('#QuickImport').css('display', 'block');
            } else {
            }
            return false;
        });

        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Province/";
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
        var arrAreaId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrAreaId.push($("#drdArea", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Province.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        area_id: arrAreaId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Province has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewProvince");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Province does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewProvince");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Province name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Province name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Province name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if ($("#txtName", tr).val().trim() == arrayName[i].trim()) {
                    $("#txtName", tr).addClass('error');
                }
            }
        });
    }

    function RemoveRow(element) {
    var rowCount = $('#tableGridViewContent tbody tr').length;
    if (rowCount < 2) {
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/Province/Create");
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
    <h1>Add New Province</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Area</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.provinceName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdArea" class="form-control description">
                          <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                          @if(ViewBag.tableArea !=null)
                          {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                              {
                                  if ((Html.Raw(item.areaId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdArea" class="form-control description" >
                          @if(ViewBag.tableArea !=null)
                          {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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
     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
@using shoppana.common;
@{
    
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
    <div id="content" class="full">
        <script>
            $("#btnAddNew").unbind('click').click(function (e) {
                $.ajax({
                    type: 'GET',
                    url: "/Roles/Create/",
                    success: function (result) {
                        if (result.indexOf("<html") < 0) {
                            Create_Popup("#dialog", "Create New Role", 600, 400, "/Roles/Create/", false);
                            $("#dialog").dialog("open");
                        } else {
                            window.location.href = "/wbRoles/";
                        }

                    }
                });

            });
            function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
                $jq = jQuery.noConflict();
                $jq(_dialog).dialog({
                    title: _title,
                    modal: true,
                    autoOpen: _openStatus,
                    open: function () {
                        $jq(this).load(_url);
                    },
                    width: _width,
                    height: _height,
                    minWidth: _width,
                    minHeight: _height,
                    resizable: false,
                    overlay: true
                });
            }
            function AddNewItem() {
                $jq = jQuery.noConflict();
                Create_Popup("#dialog", "Create New Permission", 900, 510, "/Permission/CreatePermission/", true);
                $jq("#dialog").dialog("open");
            }

            function Edit() {
                Create_Popup("#dialog", "Edit Permission", 600, 600, "/Permission/Edit?iD=" + $("#btnEdit"), false);
                $("#dialog").dialog("open");
            }

            function doDeleteItem(id) {
                var arrIdValidationName = [];
                var arrTableValidationName = [];
                $("#dialog-confirm").dialog({
                    resizable: true,
                    height: 197,
                    width: 349,
                    modal: true,
                    buttons: {
                        "Delete": function () {
                            deleteItem(id, arrIdValidationName, arrTableValidationName, "/Permission");
                            $(this).dialog("close");
                        },
                        Cancel: function () {
                            $(this).dialog("close");
                        }
                    }
                });
            }
        </script>
        <div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
        <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Permission">Permission</a>
                </div>
                <div class="con_title">
                    <h1>Permission List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                    <a class="btn btn-primary" onclick="AddNewItem();">Add New Permission
                                    </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                    <table cellpadding="0" cellspacing="0" width="1005">
                                        <thead>
                                            <th width="150">
                                                <span>Name
                                                </span>
                                            </th>
                                            <th width="340">
                                                <span>Description
                                                </span>
                                            </th>
                                            <th style="text-align: left; width: 50px;">
                                                <span>Edit
                                                </span>
                                            </th>
                                            <th style="text-align: left; width: 50px;">
                                                <span>Delete
                                                </span>
                                            </th>
                                        </thead>
                                        <tbody>
                                            @for (int i = 0; i < ViewBag.NumCount; i++)
                                            { 
                                                <tr class="old">
                                                    <td>
                                                        @ViewBag.dataView.Rows[i].ItemArray[1]
                                                    </td>
                                                    <td>
                                                        @ViewBag.dataView.Rows[i].ItemArray[2]
                                                    </td>
                                                    <td style="text-align: center;">
                                                        <a class="btn btn-xs btn-edit" href="/Permission/Edit?iD=@ViewBag.dataView.Rows[i].ItemArray[0]">Edit
                                                        </a>
                                                    </td>
                                                    <td style="text-align: center;">
                                                        @if (Session[CommonConstants.SESSION_PERMISSION_ID].ToString().Equals(ViewBag.dataView.Rows[i].ItemArray[0]))
                                                        {
                                                            <a class="btn btn-xs btn-delete" onclick="alert('Cannot delete your current Permission !')" href="#">Delete</a>
                                                        }
                                                        else{
                                                            <a class="btn btn-xs btn-delete" onclick="doDeleteItem('@ViewBag.dataView.Rows[i].ItemArray[0]')" href="#">Delete</a>
                                                        }
                                                        
                                                    </td>
                                                </tr>
                                            }
                                        </tbody>
                                    </table>
                                    <div class="tmt_clr left"></div>
                                    <div class="pag">
                                        <div class="listpag left">
                                            <label class="left">Page</label>
                                            <div class="pagination-container">
                                                <ul class="pagination">
                                                    <li class="active"><a>1</a></li>
                                                </ul>
                                            </div>
                                        </div>
                                        <div class="showpage right">
                                            <label class="left">Showing</label>
                                            <select class="form-control" id="selectPageSize">
                                                <option>50</option>
                                                <option>100</option>
                                                <option>150</option>
                                                <option>200</option>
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
    </div>
                                            }
@{
    ViewBag.Title = "EditPermission";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@section featured {
    <section class="featured">
        <div id="content" class="full">
            <div class="tmt_container">
                <section class="con_content left">
                    <script type="text/javascript">
                        $(document).ready(function () {
                            $('#btnCancelSubmit').click(function () {
                                window.location.href = "/Permission/";
                            });
                        });

                        function isInArray(array, search) {
                            return (array.indexOf(search) >= 0) ? true : false;
                        }
                        function SaveData() {
                            var arrFunctionId = [];
                            var arrCountryId = [];

                            var isEmpty = false;
                            if ($("#txtName").val().trim() == '') {
                                isEmpty = true;
                                $("#txtName").addClass('error');
                            }

                            $("input[name=txtFunctionName]:checked").each(
                                function () {
                                    arrFunctionId.push($(this).val());
                                });
                            $("input[name=txtCountryName]:checked").each(
                                function () {
                                    arrCountryId.push($(this).val());
                                });
                            if (!isEmpty) {
                                $.ajax({
                                    type: "POST",
                                    url: "../Services/Permission.asmx/Update",
                                    contentType: "application/json; charset=utf-8",
                                    data: JSON.stringify({
                                        functionId: arrFunctionId,
                                        countryId: arrCountryId,
                                        iD: $("#txtId").val().trim(),
                                        permissionName: $("#txtName").val().trim(),
                                        description: $("#txtDescription").val().trim()
                                    }),
                                    success: function (data) {
                                        var results = data.d;
                                        if (results == '#200#') {
                                            window.location.href = "/Permission/";
                                            return;
                                        }
                                        else if (results == '#201#') {
                                            window.location.href = "/Permission/";
                                            return;
                                        }
                                        else {
                                            var arrayName = results.split("#");
                                            DisplayWarning(arrayName);
                                            CreatePopupMessage('divMessage', 'Permission name has existed. Do not create double name.', 'Message', 255, 400, "#");
                                            return;
                                        }
                                    },
                                    error: function (xhr, ajaxOptions, thrownError) {
                                        alert(thrownError);
                                    }
                                });
                            }
                            else {
                                CreatePopupMessage('divMessage', 'Province name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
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

                        $('#btnDeleteUser').click(function (e) {
                            e.preventDefault();

                            var valueString = [];
                            $("input[name=cbCheck]:checked").each(
                                function () {
                                    valueString.push($(this).val());
                                });
                            if (valueString.length != 0) {
                                $('#confirmDel').empty();
                                $('#confirmDel').append('<p style="text-align:center;font-weight:bold;"></p>');
                                $("#confirmDel").dialog({
                                    modal: true,
                                    height: 140,
                                    autoOpen: false,
                                    buttons: {
                                        'OK': function () {
                                            deleteObject(valueString);
                                            $(this).dialog('close');
                                        },
                                        Cancel: function () {
                                            $(this).dialog('close');
                                        }
                                    }
                                });
                                $('#confirmDel').dialog('open');
                            } else {
                                $('#confirmDel').empty();
                                $('#confirmDel').append('<p style="text-align:center;font-weight:bold;"></p>');
                                $("#confirmDel").dialog({
                                    modal: true,
                                    height: 140,
                                    autoOpen: false,
                                    buttons: {
                                        'OK': function () {
                                            $(this).dialog('close');
                                        }
                                    }
                                });
                                $('#confirmDel').dialog('open');
                            }
                        });
                    </script>
                    <div class="con_content view32">
                        <div class="con_title">
                            <h1>Edit Permission</h1>
                        </div>
                        <div class="con_article left form-horizontal">
                            <div class="row" id="form_body">
                                <div style="width: 20%; float: left; margin-right: 10px;" class="bovien">
                                    <div class="editor-label">
                                        Name
               
                                    </div>
                                    <div class="editor-field">
                                        <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.dataView.Rows[0].ItemArray[0]" />
                                        <input class="required" id="txtName" name="txtName" style="width:200px;" value="@ViewBag.dataView.Rows[0].ItemArray[1]" type="text">
                                    </div>
                                    <div class="cleardiv"></div>
                                    <div class="editor-label">
                                        Description
               
                                    </div>
                                    <div class="editor-field">
                                        <input class="required" id="txtDescription" name="txtDescription" style="width:200px;" value="@ViewBag.dataView.Rows[0].ItemArray[2]" type="text">
                                    </div>
                                    <div class="cleardiv"></div>
                                </div>
                                <div style="width: 30%; float: left; margin-right: 30px;" class="bovien">
                                    <b style="width: 360px; text-align: left; font-size: 14px;">Select Country for Permission</b>
                                    <div style="overflow-y: scroll; height: 350px;">
                                        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                                            <tbody id="insertRow">
                                                @if (ViewBag.DataCountryList != null)
                                                {
                                                    foreach (var rows in ViewBag.DataCountryList.Rows)
                                                    { 
                                                    <tr class="old">
                                                        <td>
                                                            @if (rows.ItemArray[2].ToString() == "1")
                                                            {
                                                                <input name="txtCountryName" value="@rows.ItemArray[0]" id="txtCountryName" style="margin-right: 10px;" type="checkbox" checked="checked">@rows.ItemArray[1]<br>
                                                            }
                                                            else
                                                            {
                                                                <input name="txtCountryName" value="@rows.ItemArray[0]" id="txtCountryName" style="margin-right: 10px;" type="checkbox">@rows.ItemArray[1]<br>
                                                            }
                                                        </td>
                                                    </tr>
                                                    }
                                                }
                                            </tbody>
                                        </table>
                                    </div>
                                </div>
                                <div style="width: 30%; float: left;" class="bovien">
                                    <b style="width: 360px; text-align: left; font-size: 14px;">Select Functions For Permission</b>
                                    <div style="overflow-y: scroll; height: 350px;">
                                        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                                            <tbody id="insertRow">
                                                @if (ViewBag.DataFunctionList != null)
                                                {
                                                    foreach (var rows in ViewBag.DataFunctionList.Rows)
                                                    { 
                                                    <tr class="old">
                                                        <td>
                                                            @if (rows.ItemArray[4].ToString() == "1")
                                                            {
                                                                <input name="txtFunctionName" value="@rows.ItemArray[0]" id="txtFunctionName" style="margin-right: 10px;" type="checkbox" checked="checked">@rows.ItemArray[1]<br>
                                                            }
                                                            else
                                                            {
                                                                <input name="txtFunctionName" value="@rows.ItemArray[0]" id="txtFunctionName" style="margin-right: 10px;" type="checkbox">@rows.ItemArray[1]<br>
                                                            }
                                                        </td>
                                                    </tr>
                                                    }
                                                }
                                            </tbody>
                                        </table>
                                    </div>
                                </div>
                                <div style="clear: both;"></div>
                                <div class="tmt_clr left"></div>
                                <div style="clear: both;"></div>
                                <input type="button" class="btn btn-primary" id="btnSaveSubmit" onclick="SaveData();" value="Save" style="font-weight: normal; width: 69px; background-image: linear-gradient(to bottom, #1A729A, #196C94)" />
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
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>CreatePermission</title>
    @model IEnumerable<shoppana.Models.Permission>
</head>
<body>
    <script type="text/javascript">
        function isInArray(array, search) {
            return (array.indexOf(search) >= 0) ? true : false;
        }

        $(document).ready(function () {
            $("#frmMain").validate({
                // Specify the validation rules
                rules: {
                    txtName: "required"
                },
                // Specify the validation error messages
                messages: {
                    txtName: "Please enter your name."
                },
                submitHandler: function (form) {
                    form.submit();
                }
            });
        });

        function SaveData() {
            var arrFunctionId = [];
            var arrCountryId = [];

            var isEmpty = false;
            if ($("#txtName").val().trim() == '') {
                isEmpty = true;
                $("#txtName").addClass('error');
            }
            $("input[name=txtFunctionName]:checked").each(
               function () {
                   arrFunctionId.push($(this).val());
               });
            $("input[name=txtCountryName]:checked").each(
                function () {
                    arrCountryId.push($(this).val());
                });
            if (!isEmpty) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Permission.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        functionId: arrFunctionId,
                        countryId: arrCountryId,
                        permissionName: $("#txtName").val().trim(),
                        description: $("#txtDescription").val().trim()
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Permission has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewPermission");
                            var z_index = parseInt($("#dialog").parent().css('z-index')) + 1;
                            $("#divMessage").parent().css('z-index', z_index);
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Permission does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewPermission");
                                return;
                            }
                            else {
                                var arrayName = results.split("#");
                                DisplayWarning(arrayName);
                                CreatePopupMessage('divMessage', 'Permission name has existed. Do not create double name.', 'Message', 255, 400, "#");
                                return;
                            }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Province name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }

        function DisplayWarning(arrayName) {
            $("#txtName").addClass('error');
        }

        function closeDialog() {
            var evt = document.createEvent("MouseEvents");
            evt.initMouseEvent("click", true, true, window, 1, 0, 0, 0, 0,
                false, false, false, false, 0, null);

            var cb = $('.ui-dialog').find('.ui-dialog-titlebar-close')[0];
            cb.dispatchEvent(evt);
        }
    </script>
    <div class="row" id="form_body">
        <div class="error" style="display: none;">
            <img src="/images/warning.gif" alt="Warning!" style="float: left; margin: -5px 10px 0px 0px;" height="24" width="24">
            <span></span>.<br clear="all">
        </div>
        <div class="cleardiv"></div>
        <div style="width: 25%; float: left; margin-right: 10px;" class="bovien">
            <div class="editor-label">
                Name<span style="color: red;"> (*)</span>
            </div>
            <div class="editor-field">
                <input class="required" id="txtName" name="txtName" style="width: 200px;" value="" type="text">
            </div>
            <div class="cleardiv"></div>
            <div class="editor-label">
                Description
            </div>
            <div class="editor-field">
                <input class="required" id="txtDescription" name="txtDescription" style="width: 200px;" value="" type="text">
            </div>
            <div class="cleardiv"></div>
        </div>
        <div style="width: 35%; float: left; margin-right: 20px;" class="bovien">
            <b style="width: 360px; text-align: left; font-size: 14px;">Select Country For Permission</b>
            <div style="overflow-y: scroll; height: 350px;">
                <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                    <tbody id="insertRow">
                        @for (int i = 0; i < ViewBag.countryNumCount; i++)
                        { 
                            <tr class="old">
                                <td>
                                    <input name="txtCountryName" value="@ViewBag.countryView.Rows[i].ItemArray[0]" id="txtCountryName" style="margin-right: 10px;" type="checkbox">@ViewBag.countryView.Rows[i].ItemArray[1]<br>
                                </td>
                            </tr>
                        }
                    </tbody>
                </table>
            </div>
        </div>
        <div style="width: 35%; float: left;" class="bovien">
            <b style="width: 360px; text-align: left; font-size: 14px;">Select Functions For Permission</b>
            <div style="overflow-y: scroll; height: 350px;">
                <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                    <tbody id="insertRow">
                        @for (int i = 0; i < ViewBag.NumCount; i++)
                        { 
                            <tr class="old">
                                <td>
                                    <input name="txtFunctionName" value="@ViewBag.dataView.Rows[i].ItemArray[0]" id="txtFunctionName" style="margin-right: 10px;" type="checkbox">@ViewBag.dataView.Rows[i].ItemArray[1]<br>
                                </td>
                            </tr>
                        }
                    </tbody>
                </table>
            </div>
        </div>
        <div class="tmt_clr left"></div>
        <input class="btn btn-primary" style="font-weight: normal; width: 69px; background-image: linear-gradient(to bottom, #1A729A, #196C94)" value="Save" id="btnAdd" onclick="SaveData();">
        <input class="addline btn btn-add-line" style="font-weight: normal;" value="Close" id="btnClose" type="button" onclick="closeDialog();" >
    </div>
</body>
</html>

@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>ViewCategories</title>
</head>
<body>
    <div>
        <div style="width: 100%; float: left; height: 150px;" class="bovien">
                <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="100%">
                      <thead>
                        <th style="font-family: Verdana,Helvetica,sans-serif;font-size: 1.2em;"><span>Country Name</span></th>
                      </thead>
                      <tbody id="insertRow">
                           @for (int i = 0; i < ViewBag.NumCount; i++)
                            { 
                            <tr class="pagerRow">
                                <td>
                                    @ViewBag.dataView.Rows[i].ItemArray[3]
                                </td>
                            </tr>
                            }
                      </tbody>
                </table>
            </div>
    </div>
</body>
</html>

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

        $("#drdCountry").change(function () {
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

        $("#drdCategory1").change(function () {
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

        $("#drdCategory2").change(function () {
            var pagesize = $("#selectPageSize").val();
            GetRecords(0, 0, pagesize);
        });

    });

    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Model.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize,
                country: $("#drdCountry").val(),
                category1: $("#drdCategory1").val(),
                category2: $("#drdCategory2").val()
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
            html += '<td hidden="hidden">' + data[i].modelId + '</td>';
            html += '<td>' + data[i].modelName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td>' + data[i].category1 + '</td>'; 
            html += '<td>' + data[i].category2 + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" onclick="viewCountries(\'' + data[i].modelId + '\',' + '\'' + data[i].modelName + '\');" href="#">' + '' + 'View </a>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Model/Edit?iD=' + data[i].modelId + '">' + '' + 'Edit </a>';
            html += '</td>';
            //html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" href="/Model/Delete?iD=' + data[i].modelId + '/' + data[i].categoryHierarchy + '">' + '' + 'Delete </a>';
            //html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].modelId + '/' + data[i].categoryHierarchy + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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

    function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
        $jq = jQuery.noConflict();
        $jq(_dialog).dialog({
            title: _title,
            modal: true,
            autoOpen: _openStatus,
            open: function () {
                $jq(this).load(_url);
            },
            width: _width,
            height: _height,
            minWidth: _width,

            minHeight: _height,
            resizable: false,
            overlay: true
        });
    }

    function viewCountries(id, name) {
        $jq = jQuery.noConflict();
        Create_Popup("#dialog", "List Countries of model " + name, 450, 450, "/Model/viewCountries?id=" + id, false);
        $jq("#dialog").dialog("open");
    }

    function doDeleteItem(id) {
        var arrIdValidationName = [];
        var arrTableValidationName = [];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/model");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

</script>
<div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
@using (Html.BeginForm("Index", "Model", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Model">Model</a>
                </div>
                <div class="con_title">
                    <h1>Model List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Model Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Category1:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdCategory1" name="drdCategory1" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.drdCategory1 != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.drdCategory1.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Country:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdCountry" name="drdCountry" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                            @if (ViewBag.tableCountry != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.tableCountry.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                             }
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Category2:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdCategory2" name="drdCategory2" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                            @if (ViewBag.drdCategory2 != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.drdCategory2.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Model/Create">
                                    Add New Model
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Model-id</span></th>
                                         <th><span>Model Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Category1</span></th>
                                          <th><span>Category2</span></th>
                                          <th style="text-align: left; width: 50px;"><span>Countries</span></th>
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
    ViewBag.Title = "EditModel";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Model/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
        var txthierarchyId = $('#txthierarchyId').val();
        var arrCountry = [];
        var isEmpty = false;
        
        if ($("#drdCountry").val() != null) {
            arrCountry.push($("#drdCountry").val().toString());
        }
        else {
            arrCountry.push("");
        }

        if (!isEmpty) {
            $.ajax({
                type: "POST",
                url: "../Services/Model.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    categoryHierarchyId: txthierarchyId,
                    category1Id: $('#drdCategory1').val(),
                    category2Id: $('#drdCategory2').val(),
                    category3Id: $('#drdCategory3').val(),
                    countries: arrCountry
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Model has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewModel");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Model does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewModel");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Model name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Model name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Model</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 300px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 240px; text-align: left; padding-left: 20px;">Category1</th>
                    <th style="width: 240px; text-align: left; padding-left: 20px;">Category2</th>
                    <th style="width: 240px; text-align: left; padding-left: 20px;" hidden="hidden">Category3</th>
                    <th style="width: 240px; text-align: left; padding-left: 20px;">Countries</th>
                </thead>
                <tbody id="insertRow">
                    @if (ViewBag.viewData != null)
                    {
                    <tr class="old">
                        <td class="paddingr5 paddingl15">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.viewData.Rows[0].ItemArray[0]" />
                            <input type="hidden" id="txthierarchyId" class="form-control name" value="@ViewBag.viewData.Rows[0].ItemArray[3]" />
                            <input type="text" id="txtName" class="form-control name" value="@ViewBag.viewData.Rows[0].ItemArray[1]" />
                        </td>
                        <td class="paddingr5 paddingl15">
                            <input type="text" id="txtDescription" class="form-control description" value="@ViewBag.viewData.Rows[0].ItemArray[2]"  />
                        </td>
                        <td class="paddingr5 paddingl15">
                             <select id="drdCategory1" class="form-control description" >
                                 <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                  @if (ViewBag.drdCategory1 != null)
                                   {
                                      foreach (System.Data.DataRow dataRows in ViewBag.drdCategory1.Rows)
                                      {
                                          if(dataRows[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[4]))
                                          {
                                              <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                          }
                                          else
                                          {
                                            <option value='@dataRows[0]'>@dataRows[1]</option>
                                          }
                                      }
                                  }
                              </select>
                        </td>
                        <td class="paddingr5 paddingl15">
                             <select id="drdCategory2" class="form-control description" >
                                 <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                  @if (ViewBag.drdCategory2 != null)
                              {foreach (System.Data.DataRow dataRows2 in ViewBag.drdCategory2.Rows)
                                  {
                                      if (dataRows2[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[5]))
                                      {
                                          <option value='@dataRows2[0]' selected="selected" >@dataRows2[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows2[0]'>@dataRows2[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                        <td class="paddingr5 paddingl15" hidden="hidden">
                             <select id="drdCategory3" class="form-control description" >
                                  @if (ViewBag.drdCategory3 != null)
                              {foreach (System.Data.DataRow dataRows2 in ViewBag.drdCategory3.Rows)
                                  {
                                      if (dataRows2[0].Equals(@ViewBag.viewData.Rows[0].ItemArray[6]))
                                      {
                                          <option value='@dataRows2[0]' selected="selected" >@dataRows2[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows2[0]'>@dataRows2[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                        <td style="" class="paddingr5 paddingl15">
                            <select id="drdCountry" name="drdCountry" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;" class="form-control description">
                                        @if (ViewBag.tableCountryEdit != null)
                                        {
                                            foreach (System.Data.DataRow dataRows in ViewBag.tableCountryEdit.Rows)
                                            {
                                                if (dataRows[0].Equals("1"))
                                                {
                                                    <option value='@dataRows[1]' selected="selected" >@dataRows[2]</option>
                                                }
                                                else
                                                {
                                                <option value='@dataRows[1]'>@dataRows[2]</option>
                                                }
                                          }
                                    }
                              </select>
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
    ViewBag.Title = "CreateModel";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@model IEnumerable<shoppana.Models.Model> 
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
                txtName: "required"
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
            window.location.href = "/Model/";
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
        var arrCategory1Id = [];
        var arrCategory2Id = [];
        var arrCategory3Id = [];
        var arrCountry = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrCategory1Id.push($("#drdCategory1", tr).val());
            arrCategory2Id.push($("#drdCategory2", tr).val());
            arrCategory3Id.push($("#drdCategory3", tr).val());
            if ($("#drdCountry", tr).val() != null) {
                arrCountry.push($("#drdCountry", tr).val().toString());
            }
            else {
                arrCountry.push("");
            }
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Model.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        category1Id: arrCategory1Id,
                        category2Id: arrCategory2Id,
                        category3Id: arrCategory3Id,
                        countryId: arrCountry
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Model has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewModel");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Model does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewModel");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Model name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Model name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Model name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/Model/Create");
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
    <h1>Add New Model</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:300px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:240px;text-align:left; padding-left:20px;">Category1</th>
              <th style="width:240px;text-align:left; padding-left:20px;">Category2</th>
              <th style="width:240px;text-align:left; padding-left:20px;">Countries</th>
              <th style="width:240px;text-align:left; padding-left:20px;" hidden="hidden">Category3</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.modelName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdCategory1" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.drdCategory1 != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.drdCategory1.Rows)
                              {
                                  if ((Html.Raw(item.category1)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdCategory2" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.drdCategory2 != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.drdCategory2.Rows)
                              {
                                  if ((Html.Raw(item.category2)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
                      </td>
                      <td class="paddingr5 paddingl15" hidden="hidden">
                          <select id="drdCategory3" class="form-control description">
                               <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.drdCategory3 != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.drdCategory3.Rows)
                              {
                                  if ((Html.Raw(item.modelId)).ToString().Equals(dataRows[0].ToString()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
                      </td>
                      <td class="paddingr5 paddingl15">
                              <select id="drdCountry" name="drdCountry" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;">
                                   <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                  @if (ViewBag.tableCountry != null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.tableCountry.Rows)
                                      {
                                          if (item.countries.ToString().Trim().ToLower().Contains(dataRows[1].ToString().Trim().ToLower()))
                                          {
                                                <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                           }
                                          else
                                           {
                                                <option value='@dataRows[0]'>@dataRows[1]</option>
                                          }
                                      }
                                  }
                              </select>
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
                      <select id="drdCategory1" class="form-control description" >
                          <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                          @if (ViewBag.drdCategory1 != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.drdCategory1.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
                  </td>
                  <td class="paddingr5 paddingl15">
                      <select id="drdCategory2" class="form-control description" >
                          <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                          @if (ViewBag.drdCategory2 != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.drdCategory2.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
                  </td>
                  <td class="paddingr5 paddingl15" hidden="hidden">
                      <select id="drdCategory3" class="form-control description" >
                          @if (ViewBag.drdCategory3 != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.drdCategory3.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
                  </td>
                  <td class="paddingr5 paddingl15">
                              <select id="drdCountry" name="drdCountry" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;">
                                  @if (ViewBag.tableCountry != null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.tableCountry.Rows)
                                      {
                                          <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              </select>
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

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
    ViewBag.Title = "Index";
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

    function UpdateData() {
        var arrid = [];
        var arrtimeout = [];
        var isEmpty = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            arrid.push($("#txtId", tr).val());
            arrtimeout.push($("#txtTimeOut", tr).val());
        });
        if (!isEmpty) {
            $.ajax({
                type: "POST",
                url: "../Services/Country2.asmx/UpdateSession",
                data: JSON.stringify({
                    iD: arrid,
                    timeout: arrtimeout
                }),
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Country Session has been updated successfully.', 'Message', 255, 400, "#");
                        return;
                    }
                    else {
                        CreatePopupMessage('divMessage', 'The Country Session does has exception when updated items.', 'Message', 255, 400, "#");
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
<div class="left breadcrumbs">
<span>System Configuration</span>/
<a href="/MobileSessionSetting">Mobile Session Setting</a>
</div>
<div class="con_content view32">
   <div class="con_title">
    <h1>Mobile Session Setting List</h1>
  </div>
  <div class="con_article left form-horizontal">

    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Country Name</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Time-Out for mobile(hrs)</th>
                </thead>
                <tbody id="insertRow">
                   @if (Model.Count() > 0)
                   {
                       foreach (var item in Model)
                       { 
                          <tr>
                              <td class="paddingr5 paddingl15">
                                  <input type="hidden" id="txtId" name="txtId" hidden="hidden" class="form-control description" value="@Html.Raw(item.countryId)"/>
                                  @Html.Raw(item.countryName)
                              </td>
                              <td class="paddingr5 paddingl15">
                                  <input type="text" id="txtTimeOut" name="txtTimeOut" class="form-control description" value="@Html.Raw(item.timeOut)"/>
                              </td>
                          </tr>
                      }
                    }
                </tbody>
            </table>
      <div class="tmt_clr left"></div>
      <div style="clear: both;"></div>
      <input type="button" class="btn btn-primary" id="btnSaveSubmit" onclick="UpdateData();" value="Save" style="font-weight:normal;width:69px;background-image:linear-gradient(to bottom, #1A729A, #196C94)"/>
    </div>
  </div>
</div>
</section>
</div>
</div>
</section>
}
@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@using System.Data;

@section featured {
<div id="content" class="full">
<script type="text/javascript">
    $(document).ready(function () {

        $("#filterContainer").hide();
        $("#activeFilter").show();
        $("#inActiveFilter").hide();
        pagesize = $("#selectPageSize").val();
        GetRecords(0,0, pagesize);

        $('#selectPageSize').change(
         function () {
             var pagesize = $("#selectPageSize").val()
            GetRecords(0, 0, pagesize);
         }
        );
    });

    function GetRecords(startPage,currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Language.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage:startPage,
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
            if (data[i].keyword != null) {
                html += '<td>' + data[i].keyword + '</td>';
            }
            if (data[i].value != null) {
                html += '<td>' + data[i].value + '</td>';
            }
            if (data[i].value1 != null) {
                html += '<td>' + data[i].value1 + '</td>';
            }
            if (data[i].value2 != null) {
                html += '<td>' + data[i].value2 + '</td>';
            }
            if (data[i].value3 != null) {
                html += '<td>' + data[i].value3 + '</td>';
            }
            if (data[i].value4 != null) {
                html += '<td>' + data[i].value4 + '</td>';
            }
            if (data[i].value5 != null) {
                html += '<td>' + data[i].value5 + '</td>';
            }
            if (data[i].value6 != null) {
                html += '<td>' + data[i].value6 + '</td>';
            }
            if (data[i].value7 != null) {
                html += '<td>' + data[i].value7 + '</td>';
            }
            if (data[i].value8 != null) {
                html += '<td>' + data[i].value8 + '</td>';
            }
            if (data[i].value9 != null) {
                html += '<td>' + data[i].value9 + '</td>';
            }
            if (data[i].value10 != null) {
                html += '<td>' + data[i].value10 + '</td>';
            }
            if (data[i].value11 != null) {
                html += '<td>' + data[i].value11 + '</td>';
            }
            if (data[i].value12 != null) {
                html += '<td>' + data[i].value12 + '</td>';
            }
            html += '</tr>';
            $(".headerRow").after(html);
        }

        var endPage = data[0].endPage.valueOf();//pagecount get here
        var currentPage = data[0].currentPage.valueOf();//currentPage get here
        var pageSize = data[0].pageSize.valueOf();//pageSize get here
        var startPage = data[0].startPage.valueOf();//startPage get here
        var totalPage = data[0].totalPage.valueOf();//totalPage get here

        if (currentPage > 0) {
            $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
            $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
        }

        for (var i = startPage; i < startPage+endPage; i++) {
            if (i == currentPage) {
                $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
            }
            else if (i == (startPage+endPage - 1)) {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
            }
            else {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
            }
        }

        if (endPage > 1) {
            $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
            $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
        }

    }
}

function getPage(startPage, currentPage) {
    if (currentPage == '>') {
        currentPage = parseInt(startPage);
    }

    if (currentPage == '>>') {
        startPage = startPage;
        currentPage = startPage;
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
        //var arrIdValidationName = ["area_id"];
        //var arrTableValidationName = ["Province"];
        //deleteItem(id, arrIdValidationName, arrTableValidationName, "/Area");
    }

    function Delete()
    {
        var id = $("#drdLanguage").val();
        window.location.href = "/MobileLanguageSetting/Delete?ID=" + id;
    }

    function hideFilter(isHideFilter) {
        if (isHideFilter) {
            $("#filterContainer").hide();
            $("#activeFilter").show();
            $("#inActiveFilter").hide();
        }
        else {
            $("#filterContainer").show();
            $("#activeFilter").hide();
            $("#inActiveFilter").show();
        }
    }
</script>
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>System Configuration</span>/
                    <a href="/MobileLanguageSetting">Language Setting</a>
                </div>
                <div class="con_title">
                    <h1>Language Setting List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Area Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div id="inActiveFilter" style="padding-bottom:5px; padding-top:5px;">
                                          <b>Delete Language(<a id="hideFilter" onclick="hideFilter(true)">-</a>)</b>
                                </div>
                                <div id="filterContainer" style="padding-bottom:5px; padding-top:5px;">
                                     @*Country*@
                                    <div class="col-md-8">
                                        <div class="form-group">
                                            <label class="col-md-3 control-label" style="text-align:left; padding:0px;">Select language to delete </label>
                                            <div class="col-md-6">
                                                <select id="drdLanguage" name="drdLanguage" class="form-control description">
                                                    <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                                                    @for (int k = 1; k < ViewBag.languageCount; k++)
                                                    {
                                                      <option value ="@ViewBag.language.Rows[k].ItemArray[1].ToString()">@ViewBag.language.Rows[k].ItemArray[0].ToString()</option>
                                                    }
                                                </select>
                                            </div>
                                            <div class="col-md-3" style="width:73px;"><button class="btn btn-xs btn-delete" id="btnDelete" onclick="Delete()">Delete</button></div>
                                        </div>
                                    </div>
                                </div>
                                <div id="activeFilter" style="padding-bottom:5px; padding-top:5px;">
                                          <b>Delete Language (<a id="showFilter" onclick="hideFilter(false)">+</a>)</b>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/MobileLanguageSetting/Create">
                                    Add New language
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                          @if (ViewBag.language != null)
                                          {
                                              foreach (System.Data.DataRow dataRows in ViewBag.language.Rows)
                                              {
                                                  <th><span>@dataRows["colsName"]</span></th>   
                                              }
                                          }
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
                                                <option value="50">50</option>
                                                <option value="100">100</option>
                                                <option value="150">150</option>
                                                <option value="200">200</option>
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
    </div>
                                     }


@{
    ViewBag.Title = "Create";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@using shoppana
@model IEnumerable<shoppana.Models.Language> 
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

        $('#btnAdd').unbind('click').click(function () {
               var value = $('#QuickImport').css('display');
               if (value == 'none') {
                   $('#QuickImport').css('display', 'block');
               } else {
               }
               return false;
           });

            $('#btnCancelSubmit').click(function () {
                window.location.href = "/MobileLanguageSetting/";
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
        var arrKeyword = [];
        var arrValue = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtKeyword", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtKeyword", tr).addClass('error');
            }
            if (isInArray(arrKeyword, $("#txtKeyword", tr).val()) == true)
            {
                isDoubleName =true;
                $("#txtKeyword", tr).addClass('error');
            }
            arrKeyword.push($("#txtKeyword", tr).val());
            arrValue.push($("#txtValue", tr).val());
        });
         $('#dvLoader').fadeIn(2000); 
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Language.asmx/AddNewItem",
                    async: false,
                    contentType: "application/json; charset=utf-8",
                    dataType: "json",
                    data: JSON.stringify({
                        keyword: arrKeyword,
                        value: arrValue,
                        filename:$("#txtFilename").val()
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#')
                        {
                            CreatePopupMessage('divMessage', 'The language has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewLanguage");
                            return;
                        }
                        else if(results == '#201')
                        {
                            CreatePopupMessage('divMessage', 'The language does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewLanguage");
                            return;
                        }
                        else
                        {
                            CreatePopupMessage('divMessage', 'The language name with '+ results+ ' has been added. Please deleting the '+ results+ ' before Add New One', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewLanguage");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Area name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Area name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        $('#dvLoader').fadeOut();
    }

    function DisplayWarning(arrayName) {
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            for (i = 0; i < arrayName.length ; i++) {
                if (($("#txtKeyword", tr).val().trim() == arrayName[i].trim())) {
                    $("#txtKeyword", tr).addClass('error');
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
    <h1>Add New Language</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" novalidate="novalidate">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Keyword<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Value</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
               @if (Model.Count() > 0)
               {
                   foreach (var item in Model)
                   { 
                      <tr>
                          <td class="paddingr5 paddingl15">
                              <input type="hidden" id="txtFilename" value="@Html.Raw(item.filename)" />
                              <input type="text" id="txtKeyword" required="required" name="txtKeyword" class="form-control required" value="@Html.Raw(item.keyword)" />
                          </td>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtValue" name="txtValue" class="form-control description" value="@Html.Raw(item.value)"/>
                          </td>
                          <td style="width:50px;text-align: center;">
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
                    @*  <td class="paddingr5 paddingl15">
                          <input type="text" id="txtKeyword" required="required" name="txtKeyword" class="form-control required" />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtValue" name="txtValue" class="form-control description" />
                      </td>
                      <td style="width:50px;text-align: center;">
                          <a class="btn btn-xs btn-delete" onclick="RemoveRow(this);">
                              Delete
                          </a>
                      </td>*@
                  </tr>
               }
          </tbody>
        </table>
      <div class="tmt_clr left"></div>
      <div style="clear: both;"></div>
      <input type="button" onclick="SaveData();" value="Save" class="btn btn-save" style="font-weight:normal;width:69px;background-image:linear-gradient(to bottom, #1A729A, #196C94)" />
      <input id="btnCancelSubmit" name="btnCancelSubmit" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
       </form>
    </div>
       <div class="rsow" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Import Language File</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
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
    <script src="~/Scripts/jquery-1.7.2.min.js"></script>
    <script src="~/Scripts/jquery-1.7.1.js"></script>
    <script src="~/Scripts/bootstrap.js"></script>
    <script src="~/Scripts/bootstrap.min.js"></script>
    <script src="~/Content/js/custom.js"></script>
    
    <script src="~/Scripts/jquery-ui-1.8.20.js"></script>
    <script src="~/Scripts/jquery-ui-1.8.20.min.js"></script>
    <script src="~/Scripts/bootstrap.js"></script>
    <script src="~/Scripts/bootstrap.min.js"></script>

    <script src="~/Scripts/jqsimplemenu.js"></script>
    <script src="~/Scripts/jquery.maskedinput.min.js"></script>
    <script src="~/Scripts/jquery.maskedinput.min.js"></script>
    <script src="~/Scripts/jquery.validate.js"></script>
    <script src="~/Scripts/jquery.validate.min.js"></script>
    <link href="~/Content/main.css" rel="stylesheet" type="text/css" />
    <script type="text/javascript">
        $(document).ready(function () {

        });
     $ = jQuery.noConflict();
     function pressKey(e) {
            var key = e.keyCode ? e.keyCode : e.which;
            if (key == 13) {
                Login();
            }
            return true;
        }

     function Login() {
            
            $ = jQuery.noConflict();
            var username = $('#txtUserName').val();
            var password = $('#txtPassword').val();
            $("#loginError").hide();
            $.ajax({
                type: "POST",
                url: "../Services/Login.asmx/CheckLogin",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    userName: username,
                    password: password
                }),
                success: function (data) {
                    var results = data.d;
                    if (results == "success") {
                        var loc = window.location;
                        loc.href = "/DashBoard";
                    }
                    else if (results == "000")
                    {
                        alert('User is not existed.');
                        //$("#txtUserName").addClass('error');
                        //$("#loginError").show();
                    }
                    else
                    {
                        alert('Password is not valid.');
                  }
                  },
              error: function (xhr, ajaxOptions, thrownError) {
                  alert(thrownError);
              }
            });
        }

      function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
            $ = jQuery.noConflict();
            $(_dialog).append('<p style="width: 100%; font-weight: bold; font-size: 12px; margin-top: 10px; margin-bottom: 5px; text-align: center;">User name or password is not valid.</p>');
            $(_dialog).dialog({
                title: _title,
                modal: true,
                autoOpen: _openStatus,
                open: function () {
                    $jq(this).load(_url);
                },
                width: _width,
                height: _height,
                minWidth: _width,
                minHeight: _height,
                resizable: false,
                overlay: true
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
                    <div id="divDialog" title="Basic dialog" style="background: #FFFFFF;"></div>
                    <h1>Panasonic</h1>
                    <p>Login for sales data management</p>
                    <div class="alert alert-danger alert-edit" id="divAlert" style="display: none">
                        <label id="loginError">Login Error</label>
                    </div>
                    <ul class="list-group">
                        <li class="list-group-item"><i class="tmt_icon tmt_user left"></i>
                            <input type="text" id="txtUserName" onkeypress="return pressKey(event);" placeholder="Enter username" value="Administrator" /></li>
                        <li class="list-group-item"><i class="tmt_icon tmt_pass left"></i>
                            <input type="password" id="txtPassword" onkeypress="return pressKey(event);" placeholder="Enter password" value="123456" /></li>
                    </ul>
                    <input type="button" class="btn login_button" value="Login" id="btnLogin" onclick="Login();" />
                </form>
                <div id="form_login_footer" class="left">
                </div>
            </div>
        </div>
    </div>
</body>
</html>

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
            url: "../Services/interestedfeature.asmx/LoadData",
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
            html += '<td hidden="hidden">' + data[i].interestedfeatureId + '</td>';
            html += '<td>' + data[i].interestedfeatureName + '</td>';
            html += '<td>' + data[i].description + '</td>'; 
            html += '<td>' + data[i].categoryId + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/interestedfeature/Edit?iD=' + data[i].interestedfeatureId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].interestedfeatureId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
        var endPage = data[0].endPage.valueOf();//pagecount get here
        var currentPage = data[0].currentPage.valueOf();//currentPage get here
        var pageSize = data[0].pageSize.valueOf();//pageSize get here
        var startPage = data[0].startPage.valueOf();//startPage get here
        var totalPage = data[0].totalPage.valueOf();//totalPage get here

        if (currentPage > 0) {
            $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
            $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
        }

        for (var i = startPage; i < startPage+endPage; i++) {
            if (i == currentPage) {
                $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
            }
            else if (i == (startPage+endPage - 1)) {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
            }
            else {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
            }
        }

        if (endPage > 1) {
            $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
            $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
        }

    }
}

function getPage(startPage, currentPage) {
    if (currentPage == '>') {
        currentPage = parseInt(startPage);
    }

    if (currentPage == '>>') {
        startPage = startPage;
        currentPage = startPage;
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
        var arrIdValidationName = ["interest_features"];
        var arrTableValidationName = ["Transaction_Data"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/interestedfeature");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }
   
</script>
@using (Html.BeginForm("Index", "interestedfeature", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/interestedfeature">interestedfeature</a>
                </div>
                <div class="con_title">
                    <h1>Interested Feature List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input interestedfeature Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/interestedfeature/Create">
                                    
                                    Add New Interested Feature
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>interestedfeature Id</span></th>
                                         <th><span>Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Category name</span></th>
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
    ViewBag.Title = "EditInterestedfeature";
    Layout = "~/Views/Shared/_Layout.cshtml";
}


@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Interestedfeature/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/interestedfeature.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    category_id: $('#drdcategory').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The interestedfeature has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpviewInterestedfeature");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The interestedfeature does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpviewInterestedfeature");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'interestedfeature name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'interestedfeature name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit interestedfeature</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Category</th>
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
                             <select id="drdcategory" class="form-control description" >
                                 @if(ViewBag.tablecategory !=null){
                                  foreach (System.Data.DataRow dataRows in ViewBag.tablecategory.Rows)
                                  {
                                      if(dataRows[0].Equals(@ViewBag.dtv.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                 }
                              </select>
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateInterestedfeature";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Interestedfeature> 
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
                txtName: "required"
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
            window.location.href = "/InterestedFeature/";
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
        var arrcategoryId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrcategoryId.push($("#drdcategory", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/interestedfeature.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        category_id: arrcategoryId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The interestedfeature has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpviewInterestedfeature");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The interestedfeature does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpviewInterestedfeature");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'interestedfeature name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'interestedfeature name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'interestedfeature name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/interestedfeature/Create");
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
    <h1>Add New Interested Feature</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Category</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.interestedfeatureName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdcategory" class="form-control description">
                               <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.tablecategory != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tablecategory.Rows)
                              {
                                  if ((Html.Raw(item.categoryId)).ToString().Equals(dataRows[0].ToString()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdcategory" class="form-control description" >
                           @if (ViewBag.tablecategory != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tablecategory.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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
     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
        $('#drdChannel').change(
            function () {
                pagesize = $("#selectPageSize").val();
                GetRecords(0, 0, pagesize);
        });
    });

    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Dealer.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize,
                channel: $("#drdChannel").val()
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
            html += '<td hidden="hidden">' + data[i].dealerId + '</td>';
            html += '<td>' + data[i].dealerName + '</td>';
            html += '<td>' + data[i].description + '</td>'; 
            html += '<td>' + data[i].channelId + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Dealer/Edit?iD=' + data[i].dealerId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].dealerId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = ["dealer_id"];
        var arrTableValidationName = ["Shop"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Dealer");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

</script>
@using (Html.BeginForm("Index", "Dealer", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Dealer">Dealer</a>
                </div>
                <div class="con_title">
                    <h1>Dealer List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Dealer Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Channel:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdChannel" name="drdChannel" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.tableArea != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Dealer/Create">
                                    
                                    Add New Dealer
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Dealer-id</span></th>
                                         <th><span>Dealer Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Channel Name</span></th>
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
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Dealer/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/Dealer.asmx/UpdateDealer",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    channel_id: $('#drdChannel').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Dealer has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewDealer");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Dealer does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewDealer");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Dealer name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'province name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Dealer</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Channel</th>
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
                             <select id="drdChannel" class="form-control description" >
                                   @if (ViewBag.tableArea != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                                  {
                                      if(dataRows[0].Equals(@ViewBag.dtv.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateDealer";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@model IEnumerable<shoppana.Models.Dealer> 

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
                txtName: "required"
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
            window.location.href = "/Dealer/";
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
        var arrChannelId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrChannelId.push($("#drdChannel", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Dealer.asmx/InsertDealer",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        channel_id: arrChannelId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Dealer has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewDealer");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Dealer does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewDealer");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Dealer name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Dealer name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Dealer name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/Dealer/Create");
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
    <h1>Add New Dealer</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Channel</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.dealerName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdChannel" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                               @if (ViewBag.tableArea != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                              {
                                  if ((Html.Raw(item.channelId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdChannel" class="form-control description" >
                           @if (ViewBag.tableArea != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
@using System.Data;
@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@section featured {
    <script type="text/javascript" src="~/Scripts/jplot/jquery.jqplot.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.barRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.pieRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.categoryAxisRenderer.js"></script>
    <script type="text/javascript" src="~/Scripts/jplot/jqplot.pointLabels.js"></script>
    <link rel="stylesheet" type="text/css" href="~/Scripts/jplot/jquery.jqplot.css"/>
    <div id="content" class="full">
        <div class="tmt_container">
            <section class="con_content left">
                 <script>
                     var $ = jQuery.noConflict();
                     $(document).ready(function () {
                        $(function () {
                             $(window).scroll(function () {
                                 var aTop = $('.ad').height();
                                 if ($(this).scrollTop() >= aTop) {
                                     //alert('header just passed.');
                                     // instead of alert you can use to show your ad
                                     // something like $('#footAd').slideup();
                                 }
                             });
                        });

                        $(function () {
                             $("#txtDateTo").datepicker({ dateFormat: 'dd/mm/yy' });
                        });
                        GetRecords();

                        $("#drdCountry").change(function () {
                            $.ajax({
                                type: "POST",
                                url: "../Services/area.asmx/getDropdownlist",
                                contentType: "application/json; charset=utf-8",
                                data: JSON.stringify({
                                    countryId: $("#drdCountry").val()
                                }),
                                success: function (response) {
                                    var dropdown = $('#drdArea');
                                    dropdown.empty();
                                    var data = response.d;
                                    dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                if (data == null) {
                                    $('#drdArea').empty();
                                    $('#drdArea').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                }
                                else {
                                    for (var i = 0; i < data.length; i++) {
                                        dropdown.append(
                                            $('<option>', {
                                                value: data[i].areaId,
                                                text: data[i].areaName
                                            }, '<option/>'))
                                    }
                                }
                            },
                            error: function (xhr, ajaxOptions, thrownError) {
                                $('#drdArea').empty();
                                $('#drdArea').append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                                alert(thrownError);
                            }
                        });
                            GetRecords();
                        });

                         $("#drdArea").change(function () {
                             GetRecords();
                         });
                     });

                     function GetRecords() {
                         $('#dvLoader').fadeIn(2500);
                         $('.activePager').empty();
                         var rowCount = $('#tableGridViewContent tr').length;
                         $("table").find('tr').slice(0, rowCount-1).remove();
                         $.ajax({
                             type: "POST",
                             url: "../Services/DashBoard.asmx/LoadData",
                             contentType: "application/json; charset=utf-8",
                             dataType: "json",
                             data: JSON.stringify({
                                 todate: '11/11/2015',
                                 country: $("#drdCountry").val(),
                                 area: $("#drdArea").val()
                             }),
                             success: OnSuccess,
                             failure: function (response) {
                                 alert(response.d);
                             },
                             error: function (response) {
                                 alert(response.d);
                             }
                         });
                         $('#dvLoader').fadeOut(2000);
                     }
                     function OnSuccess(response) {
                         var data = response.d;
                         if (data != null) {
                             var arrayName = data[0].category1_name.split("#");
                             var r1 = [];
                             var r2 = [];
                             var s1 = [];
                             var s2 = [];
                             var weeks = data[0].weeks.split("#");
                             s1 = data[0].brand_name.split("#");
                             s2 = data[0].brand_id.split("#");

                             for (i = 0; i < s1.length; i++) {
                                 var k1 = [];
                                 k1 = s1[i].split(",");
                                 var g1 = [];
                                 for (j = 0; j < k1.length; j++) {
                                     g1.push(parseInt(k1[j]));
                                 }
                                 r1.push(g1);
                             }

                             for (i = 0; i < s2.length; i++) {
                                 var k2 = [];
                                 k2 = s2[i].split(",");
                                 var g2 = [];
                                 for (j = 0; j < k2.length; j++) {
                                     g2.push(parseInt(k2[j]));
                                 }
                                 r2.push(g2);
                             }

                             for (var i = 0; i < arrayName.length - 1; i = i + 2) {
                                 var html = '<tr><td>';
                                 html += '<div class="col-md-5">';
                                 html += '<div id=\'' + arrayName[i] + '\'></div>';
                                 html += '<div style="text-align: center;"><b>' + arrayName[i] + '</b></div></div><div class="col-md-1"></div>';
                                 if (i < arrayName.length) {
                                     html += '<div class="col-md-5">';
                                     html += '<div id=\'' + arrayName[i + 1] + '\'></div>';
                                     html += '<div style="text-align: center;"><b>' + arrayName[i + 1] + '</b></div></div>';
                                 }
                                 html += '</td></tr>';
                                 $(".headerRow").before(html);
                             }
                             doDrawChart(arrayName, r1, r2, weeks);
                         }
                         else {
                             var html = '<tr><td>';
                             html += 'No data found!</td></tr>';
                             $(".headerRow").before(html);
                         }
                     }

                     function doDrawChart(arrayName, r1, r2, weeks)
                     {
                         arr = arrayName;
                         var ticks = weeks;
                         for (i = 0; i < arrayName.length; i++) {
                             plot3 = $.jqplot(arrayName[i], [r1[i], r2[i]], {
                                 stackSeries: true,
                                 captureRightClick: true,
                                 seriesDefaults: {
                                     renderer: $.jqplot.BarRenderer,
                                     rendererOptions: {
                                         barMargin: 30,
                                         highlightMouseDown: true
                                     },
                                     pointLabels: { show: true }
                                 },
                                 axes: {
                                     xaxis: {
                                         renderer: $.jqplot.CategoryAxisRenderer,
                                         ticks: ticks
                                     },
                                     yaxis: {
                                         padMin: 0
                                     }
                                 },
                                 legend: {
                                     show: true,
                                     location: 'e',
                                     placement: 'outside'
                                 },
                                 series:[
                                    {label:'Panasonic'},
                                    {label:'Others'}
                                 ],
                             });
                         }
                     }
                     var imgData = $('#FRIDGE').jqplotToImageStr({});
                     var imgElem = $('<img/>').attr('src', imgData);
                     $('#imgChart1').append(imgElem);
                 </script>
                <div class="left breadcrumbs">
                    <span>DashBoard</span>/
                    <a href="/DashBoard">DashBoard</a>
                </div>
                <div class="con_title">
                    <h1>Dashboard
                    </h1>
                </div>
                <div class="con_article left">
                        <div id="myTabContent" class="tab-content left">
                            <div class="tab-pane fade active in" id="draft">
                               @*<div class="col-md-9">
                                        <div class="form-group">
                                            <span>
                                            <label class="col-md-3 control-label" style="text-align:right; padding-top:8px;">DateTo </label>
                                            <div class="col-md-6">
                                                <input class="form-control required" id="txtDateTo" name="txtDateTo" type="datetime-local" />
                                            </div>
                                            </span>
                                        </div>
                                </div>*@
                               <div class="col-md-12">
                                        <div class="form-group">
                                            <label class="col-md-1 control-label" style="text-align:right; padding-top:8px;">Country </label>
                                            <div class="col-md-4">
                                                <select id="drdCountry" name="drdCountry" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                    @if (ViewBag.drdCountry != null)
                                                     {
                                                         foreach (DataRow rows in ViewBag.drdCountry.Rows)
                                                         {
                                                            <option value='@rows[0]'>@rows[1]</option>
                                                         }
                                                     }
                                                </select>
                                            </div>
                                        </div>
                                </div>
                                <div class="col-md-12">
                                        <div class="form-group">
                                            <span>
                                            <label class="col-md-1 control-label" style="text-align:right; padding-top:8px;">Area </label>
                                            <div class="col-md-4">
                                                <select id="drdArea" name="drdArea" class="form-control description">
                                                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                                </select>
                                            </div>
                                            </span>
                                        </div>
                                </div>
                               <div class="tmt_clr left"></div>
                               <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                     <tr class="headerRow">
                                     </tr>
                                   </table>
                                </div>
                              @*  <div class="tmt_clr left"></div>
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
                                            <option value="50">50</option>
                                            <option value="100">100</option>
                                            <option value="150">150</option>
                                            <option value="200">200</option>
                                        </select>
                                    </div>
                                 </div>*@
                                </div>
                            </div>
                        </div>
            </section>
            </div>
        </div>
}

@{
    ViewBag.Title = "Index";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@{
    shoppana.Models.SortingPagingInfo info = ViewBag.SortingPagingInfo;
}
@section featured {
<div id="content" class="full">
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
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width:349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Country");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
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
                                    Add New Country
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
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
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
                            CreatePopupMessage('divMessage', 'The Country has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCountry");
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
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
    ViewBag.Title = "City";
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
        GetRecords(0, 0 , pagesize);

        $('#selectPageSize').change(
         function () {
             var pagesize = $("#selectPageSize").val()
             GetRecords(0, 0, pagesize);
         }
        );

        $("#drdCountry").change(function () {
            $.ajax({
                type: "POST",
                url: "../Services/area.asmx/getDropdownlist",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    countryId: $("#drdCountry").val()
                }),
                success: function (response) {
                    var dropdown = $('#drdArea');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    if (data == null) {
                        $('#drdArea').empty();
                        $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                        $('#drdProvince').empty();
                        $('#drdProvince').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].areaId,
                                    text: data[i].areaName
                                }, '<option/>'))
                        }
                        //loadProvince(data[0].areaId);
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    $('#drdArea').empty();
                    $('#drdArea').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    $('#drdProvince').empty();
                    $('#drdProvince').append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                     alert(thrownError);
                 }
            });

            GetRecords(0, 0, pagesize);
        });

        $("#drdArea").change(function () {
            var areaId = $("#drdArea").val();
            loadProvince(areaId);
        });

        $("#drdProvince").change(function () {
            GetRecords(0, 0, pagesize);
        });
    });
        function loadProvince(areaId) {
            $.ajax({
                type: "POST",
                url: "../Services/province.asmx/getDropdownlist",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    areaId: areaId
                }),
                success: function (response) {
                    var dropdown = $('#drdProvince');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                if (data == null) {
                    emptyDropdown2();
                }
                else {
                    for (var i = 0; i < data.length; i++) {
                        dropdown.append(
                            $('<option>', {
                                value: data[i].provinceId,
                                text: data[i].provinceName
                            }, '<option/>'))
                    }
                    loadCity(data[0].provinceId);
                }
            },
            error: function (xhr, ajaxOptions, thrownError) {
                emptyDropdown2();
                alert(thrownError);
            }
        });
        var pagesize = $("#selectPageSize").val()
        GetRecords(0, 0, pagesize);
        }

        function GetRecords(startPage, currentPageIndex, pagesize) {
            $('.activePager').empty();
            var rowCount = $('#tableGridViewContent tbody tr').length;
            $("table").find('tr').slice(1, rowCount).remove();
            $.ajax({
                type: "POST",
                url: "../Services/City.asmx/LoadData",
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                data: JSON.stringify({
                    startpage: startPage,
                    currentpageindex: currentPageIndex,
                    pagesize: pagesize,
                    country: $("#drdCountry").val(),
                    area: $("#drdArea").val(),
                    province: $("#drdProvince").val()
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
                    html += '<td hidden="hidden">' + data[i].cityId + '</td>';
                    html += '<td>' + data[i].cityName + '</td>';
                    html += '<td>' + data[i].description + '</td>';
                    html += '<td>' + data[i].provinceId + '</td>';
                    html += '<td>' + data[i].areaId + '</td>';
                    html += '<td>' + data[i].countryId + '</td>';
                    html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/City/Edit?iD=' + data[i].cityId + '">' + '' + 'Edit </a>';
                    html += '</td>';
                    html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].cityId + '\');" href="#">' + '' + 'Delete </a>';
                    html += '</td>';
                    html += '</tr>';
                    $(".headerRow").after(html);
                }

                var endPage = data[0].endPage.valueOf();//pagecount get here
                var currentPage = data[0].currentPage.valueOf();//currentPage get here
                var pageSize = data[0].pageSize.valueOf();//pageSize get here
                var startPage = data[0].startPage.valueOf();//startPage get here
                var totalPage = data[0].totalPage.valueOf();//totalPage get here

                if (currentPage > 0) {
                    $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                    $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
                }

                for (var i = startPage; i < startPage+endPage; i++) {
                    if (i == currentPage) {
                        $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                    }
                    else if (i == (startPage+endPage - 1)) {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                    }
                    else {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                    }
                }

                if (endPage > 1) {
                    $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                    $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
                }

            }
        }

        function getPage(startPage, currentPage) {
            if (currentPage == '>') {
                currentPage = parseInt(startPage);
            }

            if (currentPage == '>>') {
                startPage = startPage;
                currentPage = startPage;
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
            var arrIdValidationName = ["city_id"];
            var arrTableValidationName = ["Branch"];
            $("#dialog-confirm").dialog({
                resizable: true,
                height: 197,
                width: 349,
                modal: true,
                buttons: {
                    "Delete": function () {
                        deleteItem(id, arrIdValidationName, arrTableValidationName, "/City");
                        $(this).dialog("close");
                    },
                    Cancel: function () {
                        $(this).dialog("close");
                    }
                }
            });
        }
    
</script>
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/City">City</a>
                </div>
                <div class="con_title">
                    <h1>City List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input City Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Country:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdCountry" name="drdCountry" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.tableCountry != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.tableCountry.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Province:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdProvince" name="drdProvince" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Area:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdArea" name="drdArea" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/City/Create">
                                    Add New City
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>City Id</span></th>
                                         <th><span>City Name</span></th>
                                         <th><span>Description</span></th>
                                          <th><span>Province</span></th>
                                          <th><span>Area</span></th>
                                          <th><span>Country</span></th>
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
</div>
}
@{
    ViewBag.Title = "EditCity";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/City/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/City.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    province_id: $('#drdProvince').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The City has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCity");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The City does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCity");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'City name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'City name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit City</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Province</th>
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
                             <select id="drdProvince" class="form-control description" >
                                  @if (ViewBag.tableArea != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                                  {
                                      if(dataRows[0].Equals(@ViewBag.dtv.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                  }
                              </select>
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
    ViewBag.Title = "CreateCity";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.City> 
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
                txtName: "required"
            },
            // Specify the validation error messages
            messages: {
                txtName: "Please enter your name."
            },
            submitHandler: function (form) {
                form.submit();
            }
        });

        $('#btnCancelSubmit').click(function () {
            window.location.href = "/City/";
        });

        $('#btnAdd').unbind('click').click(function () {
            var value = $('#QuickImport').css('display');
            if (value == 'none') {
                $('#QuickImport').css('display', 'block');
            } else {
            }
            return false;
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
        var arrProvinceId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrProvinceId.push($("#drdProvince", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/city.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        province_id: arrProvinceId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The City has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCity");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The City does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCity");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'City name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'city name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'city name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/city/Create");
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
    <h1>Add New city</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
       @* <div class="col-md-12">
            <div class="col-md-6" style="text-align: right;">
                <label class="col-lable">Country:</label>
            </div>
            <div class="col-md-6">
                <select id="drdCountry" name="drdArea" class="form-control description">
                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                </select>
            </div>
        </div>
          <div class="col-md-12">
            <div class="col-md-6" style="text-align: right;">
                <label class="col-lable">Area:</label>
            </div>
            <div class="col-md-6">
                <select id="drdArea" name="drdArea" class="form-control description">
                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                </select>
            </div>
        </div>
          <div class="col-md-12">
            <div class="col-md-6" style="text-align: right;">
                <label class="col-lable">Province:</label>
            </div>
            <div class="col-md-6">
                <select id="drdProvince" name="drdArea" class="form-control description">
                    <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                </select>
            </div>
        </div>*@
        <div class="col-md-12"></div>
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Province</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.cityName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdProvince" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                             @if (ViewBag.tableProvince !=null)
                                {foreach (System.Data.DataRow dataRows in ViewBag.tableProvince.Rows)
                              {
                                  if ((Html.Raw(item.provinceId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdProvince" class="form-control description" >
                          @if (ViewBag.tableProvince !=null)
                          {
                              foreach (System.Data.DataRow dataRows in ViewBag.tableProvince.Rows)
                              {
                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                              }
                          }
                      </select>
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

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
            url: "../Services/Channel.asmx/LoadData",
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
            html += '<td hidden="hidden">' + data[i].channelId + '</td>';
            html += '<td>' + data[i].channelName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Channel/Edit?iD=' + data[i].channelId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].channelId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage + endPage - 1; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = ["channel_id"];
        var arrTableValidationName = ["Dealer"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Channel");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

</script>
@using (Html.BeginForm("Index", "Channel", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Channel">Channel</a>
                </div>
                <div class="con_title">
                    <h1>Channel List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Channel Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Channel/Create">
                                    
                                    Add New Channel
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Channel-id</span></th>
                                         <th><span>Channel Name</span></th>
                                         <th><span>description</span></th>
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
            window.location.href = "/Channel/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/channel.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Channel has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewChannel");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Channel does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewChannel");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Channel name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Channel name can not be empty.', 'Message', 255, 400, "#");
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
    <h1>Edit Channel</h1>
  </div>
  <div class="con_article left form-horizontal">

    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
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
    ViewBag.Title = "Create";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Channel> 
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
               window.location.href = "/Channel/";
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
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/channel.asmx/AddNewItem",
                    async: false,
                    contentType: "application/json; charset=utf-8",
                    dataType: "json",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Channel has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewChannel");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Channel does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewChannel");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Channel name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Channel name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Channel name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
    <h1>Add New Channel</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" novalidate="novalidate">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
               @if (Model.Count() > 0)
                {
                    foreach (var item in Model)
                    { 
                      <tr>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.channelName) " />
                          </td>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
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
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
            url: "../Services/Category.asmx/LoadData",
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
                html += '<td hidden="hidden">' + data[i].categoryId + '</td>';
                html += '<td>' + data[i].categoryName + '</td>';
                html += '<td>' + data[i].description + '</td>';
                html += '<td>' + data[i].level + '</td>';
                html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Category/Edit?iD=' + data[i].categoryId + '">' + '' + 'Edit </a>';
                html += '</td>';
                html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].categoryId + '\');" href="#">' + '' + 'Delete </a>';
                html += '</td>';
                html += '</tr>';
                $(".headerRow").after(html);
                }
                var endPage = data[0].endPage.valueOf();//pagecount get here
                var currentPage = data[0].currentPage.valueOf();//currentPage get here
                var pageSize = data[0].pageSize.valueOf();//pageSize get here
                var startPage = data[0].startPage.valueOf();//startPage get here
                var totalPage = data[0].totalPage.valueOf();//totalPage get here

                if (currentPage > 0) {
                    $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                    $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
                }

                for (var i = startPage; i < startPage+endPage; i++) {
                    if (i == currentPage) {
                        $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                    }
                    else if (i == (startPage+endPage - 1)) {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                    }
                    else {
                        $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                    }
                }

                if (endPage > 1) {
                    $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                    $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
                }

            }
        }

        function getPage(startPage, currentPage) {
            if (currentPage == '>') {
                currentPage = parseInt(startPage);
            }

            if (currentPage == '>>') {
                startPage = startPage;
                currentPage = startPage;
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
            var arrIdValidationName = ["category_id"];
            var arrTableValidationName = ["Category_Hierarchy"];
            $("#dialog-confirm").dialog({
                resizable: true,
                height: 197,
                width: 349,
                modal: true,
                buttons: {
                    "Delete": function () {
                        deleteItem(id, arrIdValidationName, arrTableValidationName, "/Category");
                        $(this).dialog("close");
                    },
                    Cancel: function () {
                        $(this).dialog("close");
                    }
                }
            });
        }
</script>
@using (Html.BeginForm("Index", "Category", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Category">Category</a>
                </div>
                <div class="con_title">
                    <h1>Category List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Category Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Category/Create">
                                    Add New Category
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Category-id</span></th>
                                         <th><span>Category Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Level</span></th>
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
    ViewBag.Title = "EditCategory";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Category/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/Category.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    Level_id: $('#drdLevel').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Category has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCategory");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Category does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCategory");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Category name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Category name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Category</h1>
  </div>
  <div class="con_article left form-horizontal">
    
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Level</th>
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
                             <select id="drdLevel" class="form-control description" >
                                 @if (ViewBag.tableLevel != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableLevel.Rows)
                                  {
                                      if(dataRows[0].Equals(@ViewBag.dtv.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateCategory";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Category> 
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
                txtName: "required"
            },
            // Specify the validation error messages
            messages: {
                txtName: "Please enter your name."
            },
            submitHandler: function (form) {
                form.submit();
            }
        });
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Category/";
        });
        $('#btnAdd').unbind('click').click(function () {
            var value = $('#QuickImport').css('display');
            if (value == 'none') {
                $('#QuickImport').css('display', 'block');
            } else {
            }
            return false;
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
        var arrLevelId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }

            var name = '';
            name = $("#txtName", tr).val() + '#'+ $("#drdLevel", tr).val();
            if (isInArray(arrName, name) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push(name);
            arrDescription.push($("#txtDescription", tr).val());
            arrLevelId.push($("#drdLevel", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Category.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        Level_id: arrLevelId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Category has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCategory");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Category does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewCategory");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Category name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Category name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Category name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb" + "/Category/Create");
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
    <h1>Add New Category</h1>
  </div>
  <div class="con_article left form-horizontal">
      
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">Level</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.categoryName) " />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdLevel" class="form-control description">
                               <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                             @if (ViewBag.tableLevel != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableLevel.Rows)
                              {
                                  if ((Html.Raw(item.level)).ToString().Equals(dataRows[0].ToString()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdLevel" class="form-control description" >
                           <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                          @if (ViewBag.tableLevel != null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableLevel.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
            url: "../Services/Bulletin.asmx/LoadData",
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
            html += '<td hidden="hidden">' + data[i].bulletinId + '</td>';
            html += '<td>' + data[i].content+ '</td>';
            html += '<td>' + data[i].startDate + '</td>';
            html += '<td>' + data[i].endDate + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Bulletin/Edit?iD=' + data[i].bulletinId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].bulletinId + '\');" href="#">' + '' + 'Delete </a>';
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

        for (var i = startPage; i < startPage+endPage; i++) {
            if (i == currentPage) {
                $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
            }
            else if (i == (startPage+endPage - 1)) {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
            }
            else {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
            }
        }

        if (endPage > 1) {
            $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage +1 ) + '\',' + '\'' + '>\');"></a>');
            $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage-1) + '\',' + '\'' + '>>\');"></a>');
        }

    }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = [];
        var arrTableValidationName = [];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Bulletin");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

</script>
@using (Html.BeginForm("Index", "Bulletin", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Promoter Management</span>/
                    <a href="/Bulletin">Bulletin</a>
                </div>
                <div class="con_title">
                    <h1>Bulletin List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Bulletin Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Bulletin/Create">
                                    
                                    Add New Bulletin
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Bulletin-id</span></th>
                                         <th><span>Content</span></th>
                                         <th><span>Start Date</span></th>
                                         <th><span>End Date</span></th>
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
    ViewBag.Title = "EditBulletin";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
<div id="content" class="full">
<div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">

    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Bulletin/";
        });

        $(function () {
            $("#txtStartDate").datepicker({ dateFormat: 'dd/mm/yy' });
        });

        $(function () {
            $("#txtEndDate").datepicker({ dateFormat: 'dd/mm/yy' });
        });
    });

    function UpdateData() {
        var txtStartDate = $('#txtStartDate').val();
        var txtEndDate = $('#txtEndDate').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
        var arrCategory= [];
        var isEmpty = false;

        if ($("#drdCategory").val() != null) {
            arrCategory.push($("#drdCategory").val().toString());
        }
        else {
            arrCategory.push("");
        }

        var arrUsers = [];
        if ($("#drdUsers").val() != null) {
            arrUsers.push($("#drdUsers").val().toString());
        }
        else {
            arrUsers.push("");
        }

        if (!isEmpty) {
            $.ajax({
                type: "POST",
                url: "../Services/Bulletin.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    startdate: txtStartDate,
                    enddate:txtEndDate,
                    name: txtName,
                    category: arrCategory,
                    user: arrUsers
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Province has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBulletin");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Province does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBulletin");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Province name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'province name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Bulletin</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width:300px;text-align:left;">Bulletin Name</th>
                    <th style="width:110px;text-align:left; padding-left:20px;">Start Date</th>
                    <th style="width:110px;text-align:left; padding-left:20px;">End Date</th>
                    <th style="width:250px;text-align:left; padding-left:20px;">Categories</th>
                    <th style="width:250px;text-align:left; padding-left:20px;">Users</th>
                </thead>
                <tbody id="insertRow">
                    @if (ViewBag.dtv != null)
                    {
                    <tr class="old">
                        <td class="paddingr5 paddingl15" style="width:300px;">
                            <input type="hidden" id="txtId" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[0]" />
                            <input type="text" id="txtName" class="form-control name" value="@ViewBag.dtv.Rows[0].ItemArray[3]" />
                        </td>
                        
                        <td class="paddingr5 paddingl15" style="width:110px;">
                              <input type="text" id="txtStartDate" name="txtStartDate" style="width:110px;" class="form-control startdate" value="@ViewBag.dtv.Rows[0].ItemArray[1]"  />
                        </td>
                        <td class="paddingr5 paddingl15" style="width:110px;">
                              <input type="text" id="txtEndDate" name="txtEndDate"  class="form-control startdate" value="@ViewBag.dtv.Rows[0].ItemArray[2]"  />
                        </td>
                        <td class="paddingr5 paddingl15" style="width:250px;">
                             <select id="drdCategory" class="form-control startdate" aria-multiselectable="true" multiple="multiple" >
                                  @if (ViewBag.tableCategoryEdit != null)
                                        {
                                            foreach (System.Data.DataRow dataRows in ViewBag.tableCategoryEdit.Rows)
                                            {
                                                if (dataRows[0].Equals("1"))
                                                {
                                                    <option value='@dataRows[1]' selected="selected" >@dataRows[2]</option>
                                                }
                                                else
                                                {
                                                <option value='@dataRows[1]'>@dataRows[2]</option>
                                                }
                                           }
                                      }
                              </select>
                        </td>
                        <td class="paddingr5 paddingl15" style="width:250px;">
                             <select id="drdUsers" class="form-control startdate" aria-multiselectable="true" multiple="multiple" >
                                  @if (ViewBag.dtUserEdited != null)
                                        {
                                            foreach (System.Data.DataRow dataRows in ViewBag.dtUserEdited.Rows)
                                            {
                                                if (dataRows[0].Equals("1"))
                                                {
                                                    <option value='@dataRows[1]' selected="selected" >@dataRows[2]</option>
                                                }
                                                else
                                                {
                                                <option value='@dataRows[1]'>@dataRows[2]</option>
                                                }
                                           }
                                      }
                              </select>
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
            url: "../Services/Brand.asmx/LoadData",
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
            html += '<td hidden="hidden">' + data[i].brandId + '</td>';
            html += '<td>' + data[i].brandName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" onclick="viewCategories(\'' + data[i].brandId + '\',' + '\'' +data[i].brandName +'\');" href="#">' + '' + 'View </a>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Brand/Edit?iD=' + data[i].brandId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].brandId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
        var endPage = data[0].endPage.valueOf();//pagecount get here
        var currentPage = data[0].currentPage.valueOf();//currentPage get here
        var pageSize = data[0].pageSize.valueOf();//pageSize get here
        var startPage = data[0].startPage.valueOf();//startPage get here
        var totalPage = data[0].totalPage.valueOf();//totalPage get here

        if (currentPage > 0) {
            $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
            $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
        }

        for (var i = startPage; i < startPage+endPage; i++) {
            if (i == currentPage) {
                $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
            }
            else if (i == (startPage+endPage - 1)) {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
            }
            else {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
            }
        }

        if (endPage > 1) {
            $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
            $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
        }

    }
}

function getPage(startPage, currentPage) {
    if (currentPage == '>') {
        currentPage = parseInt(startPage);
    }

    if (currentPage == '>>') {
        startPage = startPage;
        currentPage = startPage;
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
        var arrIdValidationName = ["brand_id"];
        var arrTableValidationName = ["Transaction_Data"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Brand");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

    function Create_Popup(_dialog, _title, _width, _height, _url, _openStatus) {
        $jq = jQuery.noConflict();
        $jq(_dialog).dialog({
            title: _title,
            modal: true,
            autoOpen: _openStatus,
            open: function () {
                $jq(this).load(_url);
            },
            width: _width,
            height: _height,
            minWidth: _width,
            minHeight: _height,
            resizable: false,
            overlay: true
        });
    }
    function viewCategories(id,name) {
        $jq = jQuery.noConflict();
        Create_Popup("#dialog", "List Categories of "+ name, 300, 400, "/Brand/viewCategories?id=" + id, false);
        $jq("#dialog").dialog("open");
    }
</script>
<div id="dialog" title="Basic modal dialog" style="background: white !important; display: none;"></div>
@using (Html.BeginForm("Index", "Brand", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("CurrentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Brand">Brand</a>
                </div>
                <div class="con_title">
                    <h1>Brand List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Brand Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Brand/Create">
                                    Add New Brand
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Brand-id</span></th>
                                         <th><span>Brand Name</span></th>
                                         <th><span>Description</span></th>
                                         <th style="text-align: left; width: 50px;"><span>Categories</span></th>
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
    ViewBag.Title = "EditBrand";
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
            window.location.href = "/Brand/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
        var arrCategory = [];
        var isEmpty = false;

        if ($("#drdCategory").val() != null) {
            arrCategory.push($("#drdCategory").val().toString());
        }
        else {
            arrCategory.push("");
        }

        if (!isEmpty) {
            $.ajax({
                type: "POST",
                url: "../Services/brand.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    categories: arrCategory
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Brand has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBrand");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Brand does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBrand");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Brand name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Brand name can not be empty.', 'Message', 255, 400, "#");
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

     <script type="text/javascript">
         $(document).ready(function () {
             $('#btnAdd').unbind('click').click(function () {
                 var value = $('#QuickImport').css('display');
                 if (value == 'none') {
                     $('#QuickImport').css('display', 'block');
                 } else {
                 }
                 return false;
             });

             $('#btnCancelSubmit').click(function () {
                 $('#QuickImport').css('display', 'none');
             });

             $("#addline_CreateNew").unbind('click').click(function (e) {
                 var $tr = jQuery('div#form_body table#tableGridViewContent').find("tbody tr:first").clone(true);
                 jQuery('table#tableGridViewContent').find("tbody tr:last").after($tr);
                 e.preventDefault();
                 return false;
             });

         });
    </script>
<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Brand</h1>
  </div>
  <div class="con_article left form-horizontal">
    <div class="row" id="form_body">
         <link href="~/Content/multiple-select.css" rel="stylesheet"/>
        <script src="~/Content/js/query.multiple.select.js"></script>
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Category</th>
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
                        <td style="" class="paddingr5 paddingl15">
                            <select id="drdCategory" name="drdCategory" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;">
                                        @if (ViewBag.tableCategoryEdit != null)
                                        {
                                            foreach (System.Data.DataRow dataRows in ViewBag.tableCategoryEdit.Rows)
                                            {
                                                if (dataRows[0].Equals("1"))
                                                {
                                                    <option value='@dataRows[1]' selected="selected" >@dataRows[2]</option>
                                                }
                                                else
                                                {
                                                <option value='@dataRows[1]'>@dataRows[2]</option>
                                                }
                                          }
                                    }
                              </select>
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateBrand";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Brand> 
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
            $('#btnAdd').unbind('click').click(function () {
               var value = $('#QuickImport').css('display');
               if (value == 'none') {
                   $('#QuickImport').css('display', 'block');
               } else {
               }
               return false;
           });
            $('#btnCancelSubmit').click(function () {
                window.location.href = "/Brand/";
            });
           $('#btnCancelLoad').click(function () {
               $('#QuickImport').css('display', 'none');
           });

           $("#addline_CreateNew").unbind('click').click(function (e) {
               var $tr = jQuery('div#form_body table#tableGridViewContent').find("tbody tr:first").clone(true);
               jQuery('table#tableGridViewContent').find("tbody tr:last").after($tr);
               e.preventDefault();
               return false;
           });
    });

    function SaveData() {
        var arrName = [];
        var arrDescription = [];
        var arrCategory = [];
        var isEmpty = false;
        var isDoubleName = false;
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

            if($("#drdCategory", tr).val() !=null)
            {
                arrCategory.push($("#drdCategory", tr).val().toString());
            }
            else
            {
                arrCategory.push("");
            }
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/brand.asmx/AddNewItem",
                    async: false,
                    contentType: "application/json; charset=utf-8",
                    dataType: "json",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        categories: arrCategory
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Brand has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBrand");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Brand does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBrand");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Brand name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Brand name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Brand name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
  function MultiselectDropdown()
  {
      $("#drdCategory").multipleSelect({
          width: 340,
          multiple: true,
          multipleWidth: 55
      });
  }
     
</script>
    
<div class="con_content view32">
   <div class="con_title">
    <h1>Add New Brand</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" novalidate="novalidate">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:240px;text-align:left; padding-left:20px;">Description</th>
            <th style="width:140px;text-align:left; padding-left:20px;">Categories</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
               @if (Model.Count() > 0)
               {
                   foreach (var item in Model)
                   { 
                      <tr>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.brandName) " />
                          </td>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                          </td>
                          <td class="paddingr5 paddingl15">
                              <select id="drdCategory" class="form-control description" aria-multiselectable="true" multiple="multiple" >
                               @if (ViewBag.tableCategory != null)
                                {
                                    if (item.categories != null)
                                    {
                                        string[] inputCategories = item.categories.ToString().Split(',');
                                        foreach (System.Data.DataRow dataRows in ViewBag.tableCategory.Rows)
                                        {
                                            string selected = "";
                                            foreach (string itemCategory in inputCategories)
                                            {
                                                if (itemCategory.Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                                {
                                                    selected = "selected=selected";
                                                    break;
                                                }
                                            }
                                            <option value='@dataRows[0]' @selected>@dataRows[1]</option>
                                        }
                                    }
                                }
                              </select>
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
                              <select id="drdCategory" name="drdCategory" aria-multiselectable="true" multiple="multiple" size="4" style="width: 300px;">
                                  @if (ViewBag.tableCategory != null)
                                  {
                                      foreach (System.Data.DataRow dataRows in ViewBag.tableCategory.Rows)
                                      {
                                          <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              </select>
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
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
    ViewBag.Title = "Branch";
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

        $("#drdCountry").change(function () {
            $.ajax({
                type: "POST",
                url: "../Services/area.asmx/getDropdownlist",
                contentType: "application/json; charset=utf-8",
                data: JSON.stringify({
                    countryId: $("#drdCountry").val()
                }),
                success: function (response) {
                    var dropdown = $('#drdArea');
                    dropdown.empty();
                    var data = response.d;
                    dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                    if (data == null) {
                        emptyDropdown('country', '- All -');
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].areaId,
                                    text: data[i].areaName
                                }, '<option/>'))
                        }
                        emptyDropdown('area', '- All -');
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    emptyDropdown('country', '- All -');
                    alert(thrownError);
                }
            });

            GetRecords(0, 0, pagesize);
         });

        $("#drdArea").change(function () {
            var areaId = $("#drdArea").val();
            loadProvince(areaId);
            GetRecords(0, 0, pagesize);
        });

        $("#drdProvince").change(function () {
            var areaId = $("#drdProvince").val();
            loadCity(areaId);
            GetRecords(0, 0, pagesize);
        });

        $("#drdCity").change(function () {
            var pagesize = $("#selectPageSize").val()
            GetRecords(0, 0, pagesize);
        });
    });

    function loadProvince(areaId) {
        $.ajax({
            type: "POST",
            url: "../Services/province.asmx/getDropdownlist",
            contentType: "application/json; charset=utf-8",
            data: JSON.stringify({
                areaId: areaId
            }),
            success: function (response) {
                var dropdown = $('#drdProvince');
                dropdown.empty();
                var data = response.d;
                dropdown.append('<option value="">' + "@shoppana.common.GlobalVariation.selectValueAsAll" + '</option>');
                if (data == null) {
                    emptyDropdown('area', '- All -');
                }
                else {
                    for (var i = 0; i < data.length; i++) {
                        dropdown.append(
                            $('<option>', {
                                value: data[i].provinceId,
                                text: data[i].provinceName
                            }, '<option/>'))
                    }
                    emptyDropdown('province', '- All -');
                }
            },
            error: function (xhr, ajaxOptions, thrownError) {
                emptyDropdown('area', '- All -');
                alert(thrownError);
            }
        });
    }

    function loadCity(provinceId) {
        $.ajax({
            type: "POST",
            url: "../Services/city.asmx/getDropdownlist",
            contentType: "application/json; charset=utf-8",
            data: JSON.stringify({
                provinceId: provinceId
            }),
            success: function (response) {
                var dropdown = $('#drdCity');
                dropdown.empty();
                var data = response.d;
                dropdown.append('<option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>');
                    if (data == null) {
                        emptyDropdown('province', '- All -');
                    }
                    else {
                        for (var i = 0; i < data.length; i++) {
                            dropdown.append(
                                $('<option>', {
                                    value: data[i].cityId,
                                    text: data[i].cityName
                                }, '<option/>'))
                        }
                        emptyDropdown('city', '- All -');
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    emptyDropdown('province', '- All -');
                }
            });
    }
    function GetRecords(startPage, currentPageIndex, pagesize) {
        $('.activePager').empty();
        var rowCount = $('#tableGridViewContent tbody tr').length;
        $("table").find('tr').slice(1, rowCount).remove();
        $.ajax({
            type: "POST",
            url: "../Services/Branch.asmx/LoadData",
            contentType: "application/json; charset=utf-8",
            dataType: "json",
            data: JSON.stringify({
                startpage: startPage,
                currentpageindex: currentPageIndex,
                pagesize: pagesize,
                country: $("#drdCountry").val(),
                area: $("#drdArea").val(),
                province: $("#drdProvince").val(),
                city: $("#drdCity").val()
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
            html += '<td hidden="hidden">' + data[i].branchId + '</td>';
            html += '<td>' + data[i].branchName + '</td>';
            html += '<td>' + data[i].description + '</td>';
            html += '<td>' + data[i].cityId + '</td>';
            html += '<td>' + data[i].provinceId + '</td>';
            html += '<td>' + data[i].areaId + '</td>';
            html += '<td>' + data[i].countryId + '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Branch/Edit?iD=' + data[i].branchId + '">' + '' + 'Edit </a>';
            html += '</td>';
            html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].branchId + '\');" href="#">' + '' + 'Delete </a>';
            html += '</td>';
            html += '</tr>';
            $(".headerRow").after(html);
        }
        var endPage = data[0].endPage.valueOf();//pagecount get here
        var currentPage = data[0].currentPage.valueOf();//currentPage get here
        var pageSize = data[0].pageSize.valueOf();//pageSize get here
        var startPage = data[0].startPage.valueOf();//startPage get here
        var totalPage = data[0].totalPage.valueOf();//totalPage get here

        if (currentPage > 0) {
            $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
            $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
        }

        for (var i = startPage; i < startPage+endPage; i++) {
            if (i == currentPage) {
                $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
            }
            else if (i == (startPage+endPage - 1)) {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
            }
            else {
                $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
            }
        }

        if (endPage > 1) {
            $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage +1 ) + '\',' + '\'' + '>\');"></a>');
            $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage-1) + '\',' + '\'' + '>>\');"></a>');
        }

    }
}

function getPage(startPage, currentPage) {
    if (currentPage == '>') {
        currentPage = parseInt(startPage);
    }

    if (currentPage == '>>') {
        startPage = startPage;
        currentPage = startPage;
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
        var arrIdValidationName = ["branch_id","branch_id"];
        var arrTableValidationName = ["Shop","Dealer"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Branch");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }
    
</script>
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Branch">Branch</a>
                </div>
                <div class="con_title">
                    <h1>Branch List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Branch Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Country:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdCountry" name="drdCountry" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                             @if (ViewBag.tableCountry != null)
                                             {
                                                 foreach (System.Data.DataRow dataRows in ViewBag.tableCountry.Rows)
                                              {
                                                  <option value='@dataRows[0]'>@dataRows[1]</option>
                                              }
                                              }
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Province:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdProvince" name="drdProvince" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">Area:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdArea" name="drdArea" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="col-md-6" style="padding:5px;">
                                    <div class="col-md-2" style="text-align: right;">
                                        <label class="col-lable">City:</label>
                                    </div>
                                    <div class="col-md-4">
                                        <select id="drdCity" name="drdCity" class="form-control description" style="width:260px;">
                                            <option value="">@shoppana.common.GlobalVariation.selectValueAsAll</option>
                                        </select>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Branch/Create">
                                    Add New Branch
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>Branch Id</span></th>
                                         <th><span>Branch Name</span></th>
                                         <th><span>Description</span></th>
                                          <th><span>City Name</span></th>
                                          <th><span>Province Name</span></th>
                                         <th><span>Area Name</span></th>
                                          <th><span>Country Name</span></th>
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
</div>
}
@{
    ViewBag.Title = "EditBranch";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@section featured {
<section class="featured">
  <div id="content" class="full">
    <div class="tmt_container">
<section class="con_content left">
<script type="text/javascript">

    $(document).ready(function () {
        $('#btnCancelSubmit').click(function () {
            window.location.href = "/Branch/";
        });
    });

    function UpdateData() {
        var txtDescription = $('#txtDescription').val();
        var txtName = $('#txtName').val();
        var txtId = $('#txtId').val();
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
                url: "../Services/Branch.asmx/Update",
                data: JSON.stringify({
                    iD: txtId,
                    name: txtName,
                    description: txtDescription,
                    city_id: $('#drdCity').val()
                }),
                contentType: "application/json; charset=utf-8",
                //dataType: "json",
                success: function (data) {
                    var results = data.d;
                    if (results == '#200#') {
                        CreatePopupMessage('divMessage', 'The Branch has been updated successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBranch");
                        return;
                    }
                    else if (results == '#201#') {
                        CreatePopupMessage('divMessage', 'The Branch does has exception when updated items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBranch");
                        return;
                    }
                    else {
                        var arrayName = results.split("#");
                        DisplayWarning(arrayName);
                        CreatePopupMessage('divMessage', 'Branch name has existed. Do not create double name.', 'Message', 255, 400, "#");
                        return;
                    }
                },
                error: function (xhr, ajaxOptions, thrownError) {
                    alert(thrownError);
                }
            });
        }
        else {
            CreatePopupMessage('divMessage', 'Branch name can not be empty.', 'Message', 255, 400, "#");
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
 </script>

<div class="con_content view32">
   <div class="con_title">
    <h1>Edit Branch</h1>
  </div>
  <div class="con_article left form-horizontal">
      
    <div class="row" id="form_body">
            <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
                <thead>
                    <th style="width: 140px; text-align: left;">Name<span style="color:red;"> (*)</span></th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">Description</th>
                    <th style="width: 340px; text-align: left; padding-left: 20px;">City</th>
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
                             <select id="drdCity" class="form-control description" >
                                  @if(ViewBag.tableCity !=null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableCity.Rows)
                                  {
                                      if(dataRows[0].Equals(@ViewBag.dtv.Rows[0].ItemArray[3]))
                                      {
                                          <option value='@dataRows[0]' selected="selected" >@dataRows[1]</option>
                                      }
                                      else
                                        {
                                        <option value='@dataRows[0]'>@dataRows[1]</option>
                                        }
                                  }
                                  }
                              </select>
                        </td>
                    </tr>}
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
    ViewBag.Title = "CreateBranch";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@model IEnumerable<shoppana.Models.Branch> 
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
                txtName: "required"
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
            window.location.href = "/Branch/";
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
        var arrCityId = [];
        var isEmpty = false;
        var isDoubleName = false;
        $("#tableGridViewContent tbody tr").each(function () {
            var tr = $(this).closest('tr');
            if ($("#txtName", tr).val().trim() == '') {
                isEmpty = true;
                $("#txtName", tr).addClass('error');
            }
            if (isInArray(arrName, $("#txtName", tr).val()) == true) {
                isDoubleName = true;
                $("#txtName", tr).addClass('error');
            }
            arrName.push($("#txtName", tr).val());
            arrDescription.push($("#txtDescription", tr).val());
            arrCityId.push($("#drdCity", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/Branch.asmx/AddNewItem",
                    contentType: "application/json; charset=utf-8",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        city_id: arrCityId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#') {
                            CreatePopupMessage('divMessage', 'The Branch has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBranch");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Branch does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewBranch");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Branch name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Branch name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Branch name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
        CreatePopupMessage('divMessage', 'You must have at least 1 line item', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpRootWeb"+"/Branch/Create");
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
    <h1>Add New Branch</h1>
  </div>
  <div class="con_article left form-horizontal">
      
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" enctype="multipart/form-data">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
              <th style="width:140px;text-align:left; padding-left:20px;">City</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
                @if (Model.Count() >0 )
                {
                    foreach (var item in Model)
                    { 
                  <tr>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.branchName)" />
                      </td>
                      <td class="paddingr5 paddingl15">
                          <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description)"/>
                      </td>
                      <td class="paddingr5 paddingl15">
                          <select id="drdCity" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                              @if (ViewBag.tableCity != null)
                              {
                                  foreach (System.Data.DataRow dataRows in ViewBag.tableCity.Rows)
                                  {
                                     if ((Html.Raw(item.cityId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                      {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                      }
                                      else
                                      {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                      }
                                  }
                              }
                          </select>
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
                      <select id="drdCity" class="form-control description" >
                          @if(ViewBag.tableCity !=null)
                              {foreach (System.Data.DataRow dataRows in ViewBag.tableCity.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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

     <div class="row" id="noteAdd" style="padding-top:25px;">
        <button class="btn_none addline" id="btnAdd">
            <i class="tmt_icon_large tmt_add_line left"></i>
            <span class="left">Quick Import</span>
        </button>
     </div>
     <div id="QuickImport" style="display: none;">
            <div class="form-group">
                <div class="col-sm-10">
                    <form id="frmQuickImport" method="post" enctype="multipart/form-data" action="">  
                      <span class="left"><input type="file" name="file" style="height: 36px;" /></span>    
                      <span class="left"><input type="submit" value="Load" class="addline btn btn-info" style="width:69px;font-weight: normal;" /></span>
                    </form>
                     &nbsp;<input id="btnCancelLoad" name="btnCancelLoad" type="button" value="Cancel" class="addline btn btn-add-line" style="font-weight: normal;" />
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
<modules>
      <remove name="FormsAuthentication" />
		<remove name="UrlRoutingModule-4.0" />
		<add name="UrlRoutingModule-4.0" type="System.Web.Routing.UrlRoutingModule" preCondition="" />
</modules>
	
@{
    ViewBag.Title = "View2";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

@{
    shoppana.Models.SortingPagingInfo info = ViewBag.SortingPagingInfo;
}
@section featured {
<div id="content" class="full">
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
            url: "../Services/Area.asmx/LoadData",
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
                html += '<td hidden="hidden">' + data[i].areaId + '</td>';
                html += '<td>' + data[i].areaName + '</td>';
                html += '<td>' + data[i].description + '</td>';
                html += '<td>' + data[i].countryId + '</td>';
                html += '<td style="text-align: center;"><a class="btn btn-xs btn-edit" href="/Area/Edit?iD=' + data[i].areaId + '">' + '' + 'Edit </a>';
                html += '</td>';
                html += '<td style="text-align: center;"><a class="btn btn-xs btn-delete" onclick="doDeleteItem(\'' + data[i].areaId + '\');" href="#">' + '' + 'Delete </a>';
                html += '</td>';
                html += '</tr>';
                $(".headerRow").after(html);
            }

            var endPage = data[0].endPage.valueOf();//pagecount get here
            var currentPage = data[0].currentPage.valueOf();//currentPage get here
            var pageSize = data[0].pageSize.valueOf();//pageSize get here
            var startPage = data[0].startPage.valueOf();//startPage get here
            var totalPage = data[0].totalPage.valueOf();//totalPage get here

            if (currentPage > 0) {
                $('.activePager').append('<a class="pager first" onclick="getPage(\'' + startPage + '\',' + '\'' + '<<\');"></a>');
                $('.activePager').append('<a class="pager previous" onclick="getPage(\'' + currentPage + '\',' + '\'' + '<\');"></a>');
            }

            for (var i = startPage; i < startPage+endPage; i++) {
                if (i == currentPage) {
                    $('.activePager').append('<a class="pager" style="background-color: #FF9500;" onclick="getPage(\'' + currentPage + '\',' + '\'' + i + '\');">' + (i + 1) + '</a>');
                }
                else if (i == (startPage+endPage - 1)) {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '<b>...</b></a>');
                }
                else {
                    $('.activePager').append('<a class="pager" onclick="getPage(\'' + i + '\',' + '\'' + '...' + '\');">' + (i + 1) + '</a>');
                }
            }

            if (endPage > 1) {
                $('.activePager').append('<a class="pager next" onclick="getPage(\'' + (currentPage + 1) + '\',' + '\'' + '>\');"></a>');
                $('.activePager').append('<a class="pager last" onclick="getPage(\'' + (totalPage - 1) + '\',' + '\'' + '>>\');"></a>');
            }

        }
    }

    function getPage(startPage, currentPage) {
        if (currentPage == '>') {
            currentPage = parseInt(startPage);
        }

        if (currentPage == '>>') {
            startPage = startPage;
            currentPage = startPage;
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
        var arrIdValidationName = ["area_id"];
        var arrTableValidationName = ["Province"];
        $("#dialog-confirm").dialog({
            resizable: true,
            height: 197,
            width: 349,
            modal: true,
            buttons: {
                "Delete": function () {
                    deleteItem(id, arrIdValidationName, arrTableValidationName, "/Area");
                    $(this).dialog("close");
                },
                Cancel: function () {
                    $(this).dialog("close");
                }
            }
        });
    }

</script>
@using (Html.BeginForm("Index", "Area", FormMethod.Post))
{
   @Html.Hidden("PageCount", info.PageCount)
   @Html.Hidden("PageSize", info.PageSize)
   @Html.Hidden("currentPageIndex", info.CurrentPageIndex)
    <div class="tmt_container">
            <section class="con_content left">
                <div class="left breadcrumbs">
                    <span>Master Maintenance</span>/
                    <a href="/Area">Area</a>
                </div>
                <div class="con_title">
                    <h1>Area List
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
                                            <input class="form-control required" id="searchString" name="searchString" placeholder="Please input Area Name" style="width: 250px;" type="text" value="" />
                                            <span class="input-group-btn">
                                                <input class="btn btn-default" type="button" id="btnSearch" value="Search" />
                                            </span>
                                        </div>
                                    </div>
                                </div>
                                <div class="tmt_toolbar" style="float: right;">
                                <a class="btn btn-success" href="/Area/Create">
                                    Add New Area
                                </a>
                                </div>
                                <div class="tmt_clr left"></div>
                                <div class="tab_content_article">
                                   <table cellpadding="0" cellspacing="0" width="1005" id="tableGridViewContent">
                                      <tr class="headerRow">
                                         <th hidden="hidden"><span>area-id</span></th>
                                         <th><span>Area Name</span></th>
                                         <th><span>Description</span></th>
                                         <th><span>Country</span></th>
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
    ViewBag.Title = "CreateArea";
    Layout = "~/Views/Shared/_Layout.cshtml";
}
@using shoppana
@model IEnumerable<shoppana.Models.Area> 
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

        $('#btnAdd').unbind('click').click(function () {
               var value = $('#QuickImport').css('display');
               if (value == 'none') {
                   $('#QuickImport').css('display', 'block');
               } else {
               }
               return false;
           });

            $('#btnCancelSubmit').click(function () {
                window.location.href = "/Area/";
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
        var arrAreaId = [];
        var isDoubleName = false;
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
            arrAreaId.push($("#drdArea", tr).val());
        });
        if (arrName.length > 1)
        { $('#dvLoader').fadeIn(2000); }
        if (!isEmpty) {
            if (!isDoubleName) {
                $.ajax({
                    type: "POST",
                    url: "../Services/area.asmx/AddNewItem",
                    async: false,
                    contentType: "application/json; charset=utf-8",
                    dataType: "json",
                    data: JSON.stringify({
                        name: arrName,
                        description: arrDescription,
                        countryId: arrAreaId
                    }),
                    success: function (data) {
                        var results = data.d;
                        if (results == '#200#')
                        {
                            CreatePopupMessage('divMessage', 'The Area has been created successfully.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewArea");
                            return;
                        }
                        else if (results == '#201#') {
                            CreatePopupMessage('divMessage', 'The Area does has exception when created items.', 'Message', 255, 400, "@shoppana.common.GlobalVariation.httpViewArea");
                            return;
                        }
                        else {
                            var arrayName = results.split("#");
                            DisplayWarning(arrayName);
                            CreatePopupMessage('divMessage', 'Area name has existed. Do not create double name.', 'Message', 255, 400, "#");
                            return;
                        }
                    },
                    error: function (xhr, ajaxOptions, thrownError) {
                        alert(thrownError);
                    }
                });
            }
            else {
                CreatePopupMessage('divMessage', 'Area name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
            }
        }
        else {
            CreatePopupMessage('divMessage', 'Area name has double or empty. The name can not create either double or empty.', 'Message', 255, 400, "#");
        }
        if (arrName.length > 1)
        { $('#dvLoader').fadeOut(); }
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
    <h1>Add New Area</h1>
  </div>
  <div class="con_article left form-horizontal">
      <div class="row" id="form_body">
        <form action="" id="frmMain" method="post" novalidate="novalidate">
        <table id="tableGridViewContent" cellpadding="0" cellspacing="0" width="1072">
          <thead>
            <th style="width:140px;text-align:left;">Name<span style="color:red;"> (*)</span></th>
            <th style="width:340px;text-align:left; padding-left:20px;">Description</th>
            <th style="width:150px;text-align:left; padding-left:20px;">Country</th>
            <th style="width:50px;text-align:center;">Delete</th>
          </thead>
          <tbody id="insertRow">
               @if (Model.Count() > 0)
               {
                   foreach (var item in Model)
                   { 
                      <tr>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtName" required="required" name="txtName" class="form-control required" value="@Html.Raw(item.areaName) " />
                          </td>
                          <td class="paddingr5 paddingl15">
                              <input type="text" id="txtDescription" name="txtDescription" class="form-control description" value="@Html.Raw(item.description) "/>
                          </td>
                           <td class="paddingr5 paddingl15">
                          <select id="drdArea" class="form-control description">
                              <option value="" selected="selected">@shoppana.common.GlobalVariation.selectValueAsSelect</option>
                             @if (ViewBag.tableArea != null)
                          { foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                              {
                                  if ((Html.Raw(item.countryId)).ToString().Trim().ToLower().Equals(dataRows[1].ToString().Trim().ToLower()))
                                  {
                                   <option value='@dataRows[0]' selected="selected">@dataRows[1]</option>
                                  }
                                  else
                                  {
                                    <option value='@dataRows[0]'>@dataRows[1]</option>
                                  }
                              }
                              }
                          </select>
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
                      <select id="drdArea" class="form-control description" >
                          @if (ViewBag.tableArea != null)
                          {foreach (System.Data.DataRow dataRows in ViewBag.tableArea.Rows)
                          {
                              <option value='@dataRows[0]'>@dataRows[1]</option>
                          }
                          }
                      </select>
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
     <div id="QuickImport" style="display: none;">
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