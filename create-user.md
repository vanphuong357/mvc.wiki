@using PagedList.Mvc;
@using TMT.ERP.DataAccess.Model
@model PagedList.IPagedList<TMT.ERP.DataAccess.Model.User>

@{
    ViewBag.Title = "Index";
    <script src="~/Scripts/custom.js"></script>
}

<script type="text/javascript">

    $(document).ready(function () {
        $('#selectPageSize').val($('#hdfPageSize').val());
        $("#btnAddNew").click(function (e) {

            $.ajax({
                type: 'GET',
                url: "/Users/Create/",
                success: function () {

                    Create_Popup("#dialog", "Create New User", 650, 600, "/Users/Create/", false);
                    $('#dialog').css('height:auto !important;');
                    $("#dialog").dialog("open");
                }
            });

        });
        $("table > tbody > tr > td > a#UserEditID").unbind('click').click(function (e) {
            e.preventDefault();

            var _url = "/Users/Edit/" + $(this).find('input').val();
            $.ajax({
                type: 'GET',
                url: _url,
                success: function () {
                    Create_Popup("#dialog", "Edit User", 650, 700, _url, false);
                    $("#dialog").dialog("open");
                }
            });

        });
        $('#btnDeleteUser').click(function (e) {
            e.preventDefault();

            var valueString = [];
            $("input[name=cbCheck]:checked").each(
                function () {
                    valueString.push($(this).val());
                });
            if (valueString.length != 0) {
                $('#confirmDel').empty();
                $('#confirmDel').append('<p style="text-align:center;font-weight:bold;">@Resources.Resource.TMT_Index_ConfirmDel</p>');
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
                $('#confirmDel').append('<p style="text-align:center;font-weight:bold;">@Resources.Resource.Common_Msg_NotSelectDelete</p>');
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
        function deleteObject(value) {
            if (value.length > 0) {
                var user = {
                    id: value

                };
                $.ajax(
                    {
                        type: "POST",
                        url: "/Users/DeleteConfirmed/",
                        traditional: true,
                        data: user,
                        success: function (data) {

                            if (data == "success") {
                                var urlSuccess = '/Users/';
                                var msgSuccess = '@Resources.Resource.Common_Msg_DeleteSuccess';
                                CreatePopupMessage('divMessage', msgSuccess, '@Resources.Resource.Common_Message', 160, 400, urlSuccess);
                            } else {
                                var url = '/Users/';
                                var msg = '@Resources.Resource.Common_Msg_DeleteFail';
                                CreatePopupMessage('divMessage', msg, '@Resources.Resource.Common_Message', 160, 400, url);
                            }
                        }
                    });
                }
            }

        $('#cbCheckAll').click(function () {
            $(".cbCheck").prop('checked', $(this).prop('checked'));
        });
    });

        function UpdateActive(obj) {
            
            var id = $(obj).attr('rel');
            $.ajax(
                {
                    type: "POST",
                    url: "/Users/UpdateActive/",
                    data: { "id": id },
                    success: function () {
                        location.reload();
                    }
                });
        }
        function SetPageSize(pageSize) {

            $.ajax(
                {
                    type: 'POST',
                    url: '/Users/SetPageSize/',
                    data: { "pageSize": pageSize },
                    success: function () {
                        location.reload();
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

        $(document).ready(function () {
            
            var status = $('#hdfStatus').val();            
            var url;
            var message;
            if (status == "Create") {
                url = "/Users/";
                message = '@Resources.Resource.Common_Msg_CreateSuccess';
                CreatePopupMessage('divMessageDisplay', message, '@Resources.Resource.Common_Message', 120, 400, url);
                return false;
            }
            if (status == "Edit") {
                url = "/Users/";
                message = '@Resources.Resource.Common_Msg_UpdateSuccess';
                CreatePopupMessage('divMessageDisplay', message, '@Resources.Resource.Common_Message', 120, 400, url);
                return false;
            }
            $('#selectPageSize').change(function () {
                var pageSize = $('#selectPageSize').val();
                $.ajax({
                    type: 'POST',
                    url: '/Users/SetPageSize/',
                    data: { "pageSize": pageSize },
                    success: function () {
                        location.reload();
                    }
                });
            });
        });
</script>
<input type="hidden" id="hdfPageSize" value="@ViewBag.PageSize"/>
<div id="dialog" title="Basic modal dialog" style="background: white !important;"></div>
<div id="confirmDel" title="Confirm!" style="background: white !important;"></div>
<div id="divMessage" style="background: white;"></div>
<div id="divMessageDisplay"></div>
<input type="hidden" id="hdfStatus" value="@ViewBag.Status"/>
<div class="left breadcrumbs">
    <span>@Resources.Resource.Common_Permissions</span>/
    <a href="/Users/">@Resources.Resource.Common_User</a>
</div>
<div class="con_title">
    <h1>
        @Resources.Resource.Users_Index_List
    </h1>
</div>
<div class="con_article left">
    <div class="pagelist">
        <div id="myTabContent" class="tab-content left">
            <div class="tab-pane fade active in" id="draft">
                <div class="tmt_toolbar" style="float: right;">
                    <button class="btn btn-primary" id="btnAddNew">@Resources.Resource.User_AddNew</button>
                    <button class="btn btn-grey" id="btnDeleteUser">@Resources.Resource.User_Delete</button>
                </div>
                <div class="tmt_clr left"></div>
                <div class="tab_content_article">
                    @if (Model.Count > 0)
                    {
                        <table id="tblUser" class="table2">
                            <thead>
                                <tr>
                                    <th align="center">
                                        <div class="checkbox">
                                            <label>
                                                <input type="checkbox" id="cbCheckAll" />
                                            </label>
                                        </div>
                                    </th>
                                    <th>
                                        <span class="left">
                                            @Resources.Resource.User_Index_UserName
                                        </span>
                                    </th>
                                    <th>
                                        <span class="left">
                                            @Resources.Resource.User_FullName
                                        </span>
                                    </th>
                                    <th>
                                        <span class="left">
                                            @Resources.Resource.User_Index_Email
                                        </span>
                                    </th>
                                    <th>
                                        <span class="left">
                                            @Resources.Resource.User_Index_Phone
                                        </span>
                                    </th>
                                    <th>
                                        <span class="left">
                                            @Resources.Resource.User_Index_Avatar
                                        </span>
                                    </th>
                                    <th>
                                        <span class="left">
                                            @Resources.Resource.User_Index_Active
                                        </span>
                                    </th>
                                </tr>
                            </thead>
                            <tbody>
                                @{
                                    var iIndexStt = 0;
                                }
                                @foreach (var item in Model)
                                {
                                    iIndexStt++;
                                    var className = (iIndexStt%2 == 0) ? "even" : "old";
                                    <tr class="@className">
                                        <td>
                                            <div class="checkbox">
                                                <label>
                                                    <input type="checkbox" id="cbCheck" name="cbCheck" class="cbCheck" value="@item.ID"/>
                                                </label>
                                            </div>
                                        </td>
                                        <td>@if (item.Active == true)
                                            {
                                                <a id="UserEditID">
                                                    @item.UserName
                                                    @Html.HiddenFor(modelItem => item.ID)
                                                </a>
                                            }
                                            else
                                            {
                                                @item.UserName
                                            }
                                        </td>
                                        <td>
                                            @item.FullName
                                        </td>
                                        <td>
                                            @if (item.Email != null)
                                            {
                                                @item.Email
                                            }
                                        </td>
                                        <td>
                                            @if (item.Phone != null)
                                            {
                                                @item.Phone
                                            }
                                        </td>
                                        <td>
                                            @if (item.Avartar != null)
                                            {
                                                <img src="@item.Avartar.Replace("~", "")" style="max-width: 30px;max-height: 30px;" title="@item.FullName"/>
                                            }
                                            else
                                            {
                                                <img src='~/Uploads/noimage.jpg' alt="Images" title="Images" style="max-height: 30px; max-width: 30px;" />
                                            }
                                        </td>
                                        <td>
                                            @if (item.Active == true)
                                            {
                                                <a id="aUpdateActive" onclick="UpdateActive(this);" rel="@item.ID">

                                                    <img src="~/Images/active.png" style="max-width: 30px; max-height: 30px;" />
                                                </a>
                                            }
                                            else
                                            {
                                                <a id="aUpdateInActive" onclick="UpdateActive(this);" rel="@item.ID">

                                                    <img src="~/Images/inactive.png" style="max-width: 30px; max-height: 30px;" />
                                                </a>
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
                                @Html.PagedListPager(Model, page => Url.Action("Index", new { page }))
                            </div>
                            <div class="showpage right">
                                <label class="left">@Resources.Resource.Common_Sale_Showing</label>
                                <select class="form-control" id="selectPageSize">
                                    <option>50</option>
<option>100</option>
                                    <option>150</option>
                                    <option>200</option>
                                </select>
                            </div>
                        </div>     
                    }
                    else
                    {
                        <div id="error">
                            <label>
                                @Resources.Resource.SaleInvoices_Error
                            </label>
                        </div>
                    }
                </div>
            </div>
        </div>
    </div>
</div>

