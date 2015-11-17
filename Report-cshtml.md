@model TMT.ERP.Models.Cash_Summary
<script type="text/javascript">
    $(document).ready(function () {
        $('#btnSearch').click(function () {
            var createdate = $('#MonthID option:selected').text();
            window.location.href = "/Report/CashSummary_Report?s_dtReport=" + createdate;
        });
    });
</script>


<div class="left breadcrumbs">
    <span>@Resources.Resource.Common_Report</span>/
    <a href="/Report/CashSummary_Report/">@Resources.Resource.Common_CashSummary</a>
</div>
<div class="con_title">
    <h1>@Model.TitleDocument</h1>
</div>
<div class="con_article left">
    <div class="form-horizontal">
        <div class="boxcolorgray row">
            <div class="col-md-4">
                <div class="form-group">
                    <div class="col-md-2">
                        <label style="color: #008cd0;">Date:</label>
                    </div>
                    <div class="col-md-10">
                        @{Html.RenderAction("GetMonth_CashSummary", "Report");}
                    </div>
                </div>
            </div>
            <div class="col-md-4">
                <button class="btn btn-primary" id="btnSearch">Update</button>
            </div>
        </div>
    </div>
    <div class="row text-center titlepage">
        <h3>
            @Model.TitleDocument
        </h3>
        <span>
            @Model.CompanyName
        </span>
        <br />
        <span>
            @Model.ReportDate
        </span>
    </div>
    <table cellpadding="0" cellspacing="0" width="1072">
        <thead>
            <tr>
                <th></th>
                @foreach (var item in Model.ColumnName)
                {
                    <th>
                        <span class="left">
                            @item
                        </span>
                    </th>
                }
            </tr>
        </thead>
        <tbody>
            <tr>
                <td class="SectionTitle2" colspan="16">
                    @Model.Set_Income.Title
                </td>
            </tr>
            @foreach (var item in Model.Income)
            {
                <tr>
                    <td class="Indent1">
                        <label>@Html.DisplayFor(model => item.AccountName)</label>
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_01.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.IncomePer_CurrMonth.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_02.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_03.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_04.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_05.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_06.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_07.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_08.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_09.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_10.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_11.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_12.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.YTD.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.IncomePer_YTD.Name)
                    </td>
                </tr>
            }
            <tr>
                <td class="Indent1 Total1Indented">
                    @Model.Set_Income.Title_Result
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_01.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_IncomePer_CurrMonth.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_02.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_03.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_04.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_05.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_06.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_07.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_08.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_09.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_10.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_11.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_Month_12.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_YTD.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_Income.Total_IncomePer_YTD.Name
                </td>
            </tr>

            <tr>
                <td class="SectionTitle2" colspan="16">
                    @Model.Set_OperatingExpenses.Title
                </td>
            </tr>
            @foreach (var item in Model.OperatingExpenses)
            {
                <tr>
                    <td class="Indent1">
                        <label>@Html.DisplayFor(model => item.AccountName)</label>
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_01.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.IncomePer_CurrMonth.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_02.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_03.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_04.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_05.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_06.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_07.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_08.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_09.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_10.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_11.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_12.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.YTD.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.IncomePer_YTD.Name)
                    </td>
                </tr>
            }
            <tr>
                <td class="Indent1 Total1Indented">
                    @Model.Set_OperatingExpenses.Title_Result
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_01.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_IncomePer_CurrMonth.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_02.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_03.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_04.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_05.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_06.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_07.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_08.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_09.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_10.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_11.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_12.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_YTD.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_IncomePer_YTD.Name
                </td>
            </tr>

            <tr>
                <td class="SectionTitle2 Total3">
                    @Model.Set_OperatingSurPlus.Title_Result
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_01.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_IncomePer_CurrMonth.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_02.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_03.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_04.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_05.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_06.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_07.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_08.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_09.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_10.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_11.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_Month_12.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_YTD.Name
                </td>
                <td class="Total3">
                    @Model.Set_OperatingSurPlus.Total_IncomePer_YTD.Name
                </td>
            </tr>

            <tr>
                <td class="SectionTitle2" colspan="16">
                    @Model.Set_TaxMovements.Title
                </td>
            </tr>
            @foreach (var item in Model.TaxMovements)
            {
                <tr>
                    <td class="Indent1">
                        <label>@Html.DisplayFor(model => item.AccountName)</label>
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_01.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.IncomePer_CurrMonth.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_02.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_03.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_04.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_05.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_06.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_07.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_08.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_09.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_10.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_11.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.Month_12.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.YTD.Name)
                    </td>
                    <td>
                        @Html.DisplayFor(model => item.IncomePer_YTD.Name)
                    </td>
                </tr>
            }
            <tr>
                <td class="Indent1 Total1Indented">
                    @Model.Set_TaxMovements.Title_Result
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_01.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_IncomePer_CurrMonth.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_02.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_03.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_04.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_05.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_06.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_07.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_08.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_09.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_10.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_OperatingExpenses.Total_Month_11.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_Month_12.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_YTD.Name
                </td>
                <td class="Total1Indented">
                    @Model.Set_TaxMovements.Total_IncomePer_YTD.Name
                </td>
            </tr>

            <tr>
                <td class="SectionTitle2 Total3">
                    @Model.Set_NetCashMovement.Title_Result
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_01.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_IncomePer_CurrMonth.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_02.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_03.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_04.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_05.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_06.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_07.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_08.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_09.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_10.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_11.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_Month_12.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_YTD.Name
                </td>
                <td class="Total3">
                    @Model.Set_NetCashMovement.Total_IncomePer_YTD.Name
                </td>
            </tr>
        </tbody>
    </table>
    <div class="tmt_clr left"></div>
    <div class="right selectoption">
        <div class="btn-group">
            <button type="button" class="btn btn-primary dropdown-toggle" data-toggle="dropdown">
                Export <span class="caret"></span>
            </button>
            <ul class="dropdown-menu" role="menu">
                <li>
                    <a href="/Report/ExportReport?iType=3">Excel</a>
                </li>
            </ul>
        </div>
    </div>
</div>
