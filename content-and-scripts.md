main.js.Scripts
var $jq = jQuery.noConflict();
$(document).ready(function () {
	
    $jq('#countmessage a').click(function () {
        $jq('#countmessage .popover').toggle('slow');
	});

    $jq('.showpopover').click(function () {
        $jq(this).next('.popover').toggle('slow');
	}).focusout(function () {
	    var $this = $jq(this);
	    setTimeout(function () { $this.next('div.popover').hide(); }, 200);
	});

    $jq('#popover_close').click(function () {
		$(this).parent('.popover').hide('slow');							 
	});
	
	$jq('.menu').jqsimplemenu();
})

multiple-select
/**
 * @author zhixin wen <wenzhixin2010@gmail.com>
 */

.ms-parent {
    display: inline-block;
    position: relative;
    vertical-align: middle;
}

.ms-choice {
    display: block;
    width: 100%;
    height: 30px;
    padding: 0;
    overflow: hidden;
    cursor: pointer;
    border: 1px solid #aaa;
    text-align: left;
    white-space: nowrap;
    line-height: 30px;
    color: #444;
    text-decoration: none;
    -webkit-border-radius: 4px;
    -moz-border-radius: 4px;
    border-radius: 4px;
    background-color: #fff;
}

.ms-choice.disabled {
    background-color: #f4f4f4;
    background-image: none;
    border: 1px solid #ddd;
    cursor: default;
}

.ms-choice > span {
    position: absolute;
    top: 0;
    left: 0;
    right: 20px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    display: block;
    padding-left: 8px;
}

.ms-choice > span.placeholder {
    color: #999;
}

.ms-choice > div {
    position: absolute;
    top: 0;
    right: 0;
    width: 20px;
    height: 25px;
    background: url('multiple-select.png') left top no-repeat;
}

.ms-choice > div.open {
    background: url('multiple-select.png') right top no-repeat;
}

.ms-drop {
    width: 100%;
    overflow: hidden;
    display: none;
    margin-top: -1px;
    padding: 0;
    position: absolute;
    z-index: 1000;
    background: #fff;
    color: #000;
    border: 1px solid #aaa;
    -webkit-border-radius: 4px;
    -moz-border-radius: 4px;
    border-radius: 4px;
}

.ms-drop.bottom {
    top: 100%;
    -webkit-box-shadow: 0 4px 5px rgba(0, 0, 0, .15);
    -moz-box-shadow: 0 4px 5px rgba(0, 0, 0, .15);
    box-shadow: 0 4px 5px rgba(0, 0, 0, .15);
}

.ms-drop.top {
    bottom: 100%;
    -webkit-box-shadow: 0 -4px 5px rgba(0, 0, 0, .15);
    -moz-box-shadow: 0 -4px 5px rgba(0, 0, 0, .15);
    box-shadow: 0 -4px 5px rgba(0, 0, 0, .15);
}

.ms-search {
    display: inline-block;
    margin: 0;
    min-height: 30px;
    padding: 4px;
    position: relative;
    white-space: nowrap;
    width: 100%;
    z-index: 10000;
}

.ms-search input {
    width: 100%;
    height: auto !important;
    min-height: 24px;
    padding: 0 20px 0 5px;
    margin: 0;
    outline: 0;
    font-family: sans-serif;
    font-size: 1em;
    border: 1px solid #aaa;
    -webkit-border-radius: 0;
    -moz-border-radius: 0;
    border-radius: 0;
    -webkit-box-shadow: none;
    -moz-box-shadow: none;
    box-shadow: none;
    background: #fff url('multiple-select.png') no-repeat 100% -22px;
    background: url('multiple-select.png') no-repeat 100% -22px, -webkit-gradient(linear, left bottom, left top, color-stop(0.85, white), color-stop(0.99, #eeeeee));
    background: url('multiple-select.png') no-repeat 100% -22px, -webkit-linear-gradient(center bottom, white 85%, #eeeeee 99%);
    background: url('multiple-select.png') no-repeat 100% -22px, -moz-linear-gradient(center bottom, white 85%, #eeeeee 99%);
    background: url('multiple-select.png') no-repeat 100% -22px, -o-linear-gradient(bottom, white 85%, #eeeeee 99%);
    background: url('multiple-select.png') no-repeat 100% -22px, -ms-linear-gradient(top, #ffffff 85%, #eeeeee 99%);
    background: url('multiple-select.png') no-repeat 100% -22px, linear-gradient(top, #ffffff 85%, #eeeeee 99%);
}

.ms-search, .ms-search input {
    -webkit-box-sizing: border-box;
    -khtml-box-sizing: border-box;
    -moz-box-sizing: border-box;
    -ms-box-sizing: border-box;
    box-sizing: border-box;
}

.ms-drop ul {
    overflow: auto;
    margin: 0;
    padding: 5px 8px;
}

.ms-drop ul > li {
    list-style: none;
    display: list-item;
    background-image: none;
    position: static;
}

.ms-drop ul > li .disabled {
    opacity: .35;
    filter: Alpha(Opacity=35);
}

.ms-drop ul > li.multiple {
    display: block;
    float: left;
}

.ms-drop ul > li.group {
    clear: both;
}

.ms-drop ul > li.multiple label {
    width: 100%;
    display: block;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}

.ms-drop ul > li label {
    font-weight: normal;
    display: block;
    white-space: nowrap;
}

.ms-drop ul > li label.optgroup {
    font-weight: bold;
}

.ms-drop input[type="checkbox"] {
    vertical-align: middle;
}

.ms-drop .ms-no-results {
    display: none;
}

main.css
/* CSS Document */
@font-face {
    font-family: 'HelveticaLTStd';
    src: url('../Content/fonts/HelveticaLTStd-Roman.eot');
    src: url('../Content/fonts/HelveticaLTStd-Roman.eot?iefix') format('eot'), url('../Content/fonts/HelveticaLTStd-Roman.woff') format('woff'), url('../Content/fonts/HelveticaLTStd-Roman.ttf') format('truetype'), url('../Content/fonts/HelveticaLTStd-Roman.svg#helvetica') format('svg');
    font-weight: normal;
    font-style: normal;
}

@font-face {
    font-family: 'UTMBitsumishi';
    src: url('../Content/fonts/UTM_Bitsumishi_Pro.eot');
    src: url('../Content/fonts/UTM_Bitsumishi_Pro.eot?iefix') format('eot'), url('../Content/fonts/UTM_Bitsumishi_Pro.woff') format('woff'), url('../Content/fonts/UTM_Bitsumishi_Pro.ttf') format('truetype'), url('../Content/fonts/UTM_Bitsumishi_Pro.svg#helvetica') format('svg');
    font-weight: normal;
    font-style: normal;
}

body.body_login {
    font-family: HelveticaLTStd;
    color: #282828;
    font-style: inherit;
}

input, button, select, textarea {
    font-family: arial;
}

.left {
    float: left;
}

.right {
    float: right;
}

input {
    font-size: 12px;
    color: #939393;
    outline: none;
}

ul {
    margin: 0px;
    padding: 0px;
}

li {
    list-style: none;
}

td, th {
    height: 43px;
}

.con_content table th {
    background-color: #bebebe;
    background-image: -moz-linear-gradient(top, #efefef, #e4e4e4);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#efefef), to(#e4e4e4));
    background-image: -webkit-linear-gradient(top, #efefef, #e4e4e4);
    background-image: -o-linear-gradient(top, #efefef, #e4e4e4);
    background-image: linear-gradient(to bottom, #efefef, #e4e4e4);
    background-repeat: repeat-x;
    border-top: 1px solid #c2c2c2;
    border-bottom: 1px solid #c2c2c2;
}

.con_content table tr.old {
    background: #f4f4f4;
}

.con_content table tr.even {
    background: #efefef;
}

.con_content table tr:hover, .con_content table tr:active, .con_content table tr:focus {
    background: #d5d5d5;
}

table th .checkbox, table td .checkbox {
    /*margin-left: 20px;*/
    margin-left: 10px;
}

table td .qty, table td .unitprice {
    width: 75px;
}

.textchange60 {
    width: 50px;
}

.tableinput {
    margin-left: 20px;
    height: 30px;
    padding: 4x 12px;
}

.paddingl20 {
    padding-left: 20px;
}

.margintop20 {
    margin-top: 20px !important;
}

.borderright {
    border-right: 1px solid #c2c2c2;
}

.borderleft {
    border-left: 1px solid #c2c2c2;
}

.padding25 {
    padding: 25px 0;
}

.textalignleft {
    text-align: left;
}

.textalignright {
    text-align: right;
}

.margintop15 {
    margin-top: 15px;
}

.margintop7 {
    margin-top: 7px;
}

.margin15 {
    margin: 0 15px;
}

.marginl15 {
    margin-left: 15px;
}

.col-md-9 .margincheck {
    margin-left: 15px;
    margin-top: 7px;
}

.show-grid {
    margin-bottom: 15px;
}

.size24 {
    font-size: 24px;
}

.showdate {
    color: #848484;
}

.paddingr5 {
    padding-right: 5px;
}

.paddingl5 {
    padding-left: 5px;
}

.textaligncenter {
    text-align: center;
}

.textalignright {
    text-align: right;
}

.bold18, .con_article .bold18 label {
    font-size: 18px;
}

.width230 {
    width: 230px;
}

.width270 {
    width: 270px;
}

.width300 {
    width: 300px;
}

.width320 {
    width: 320px;
}

.width1068 {
    width: 1068px;
    border: 1px solid #d7d7d7;
    background: #ebebeb;
    padding-left: 40px;
}

.width390 {
    width: 390px;
}

.padding0 .form-group {
    margin-left: 0px;
}

.padding0 .col-sm-12, .padding0 .col-sm-4 {
    padding-left: 0px;
}

.padding0 label {
    padding: 0px;
}

.con_article .title1 {
    font-size: 14px;
    color: #4d4d4d;
}

.con_article .title2 {
    font-size: 12px;
    color: #4d4d4d;
}

.alert_total {
    background: none repeat scroll 0 0 #ED774E;
    color: #FFFFFF;
    float: left;
    height: 50px;
    line-height: 40px;
    width: 100%;
    margin-left: 37px;
    padding-left: 15px;
}

.con_article .alert_total label {
    color: #FFFFFF;
}

.con_article .alert_total span {
    margin-top: 5px;
}

.viewinfo {
    background: #f8f8f8;
    border-top: 1px solid #dddddd;
    margin-top: 12px;
    padding: 20px 30px;
}

.linehor {
    height: 100%;
    border-right: 1px solid #959595;
}

.viewchart {
    width: 100%;
}

    .viewchart .viewchart_title {
        height: 62px;
        background-color: #bebebe;
        background-image: -moz-linear-gradient(top, #e4e4e4, #c7c7c7);
        background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#e4e4e4), to(#c7c7c7));
        background-image: -webkit-linear-gradient(top, #e4e4e4, #c7c7c7);
        background-image: -o-linear-gradient(top, #e4e4e4, #c7c7c7);
        background-image: linear-gradient(to bottom, #e4e4e4, #c7c7c7);
        background-repeat: repeat-x;
        border-top: 1px solid #c2c2c2;
        border-bottom: 1px solid #c2c2c2;
    }

        .viewchart .viewchart_title .viewchart_title_name {
            margin: 15px 0 0 20px;
        }

.viewchart_title .viewchart_title_name {
    position: relative;
}

.viewchart .viewchart_title .viewchart_title_name h2 {
    color: #209cd7;
    font-size: 18px;
    float: left;
    margin: 0px;
}

.viewchart .viewchart_title .viewchart_title_name span {
    color: #3e3e3e;
    clear: both;
    float: left;
}

.viewchart_title_name .popover {
    right: 25px;
    top: 35px;
    left: auto;
    width: 370px;
    max-width: none;
}

    .viewchart_title_name .popover.bottom .arrow {
        left: auto;
        right: 35px;
    }

.viewchart_title_name.right button {
    margin-right: 30px;
    background-color: #bebebe;
    background-image: -moz-linear-gradient(top, #fff, #d2d2d2);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#fff), to(#d2d2d2));
    background-image: -webkit-linear-gradient(top, #fff, #d2d2d2);
    background-image: -o-linear-gradient(top, #fff, #d2d2d2);
    background-image: linear-gradient(to bottom, #fff, #d2d2d2);
    background-repeat: repeat-x;
    border: 1px solid #b8b8b8;
}

    .viewchart_title_name.right button:hover {
        margin-right: 30px;
        background-color: #bebebe;
        background-image: -moz-linear-gradient(top, #0994d6, #067ec3);
        background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#0994d6), to(#067ec3));
        background-image: -webkit-linear-gradient(top, #0994d6, #067ec3);
        background-image: -o-linear-gradient(top, #0994d6, #067ec3);
        background-image: linear-gradient(to bottom, #0994d6, #067ec3);
        background-repeat: repeat-x;
        border: 1px solid #b8b8b8;
    }

.viewchart .viewchart_title .viewchart_title_name.right button:hover span {
    color: #fff;
}

.viewchart_title_name.right button .tmt_icon.tmt_green_arrow {
    margin-left: 5px;
    margin-top: 7px;
    line-height: 10px;
}

.btn_drashbroad {
    background-color: #bebebe;
    background-image: -moz-linear-gradient(top, #fff, #d2d2d2);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#fff), to(#d2d2d2));
    background-image: -webkit-linear-gradient(top, #fff, #d2d2d2);
    background-image: -o-linear-gradient(top, #fff, #d2d2d2);
    background-image: linear-gradient(to bottom, #fff, #d2d2d2);
    background-repeat: repeat-x;
    border: 1px solid #b8b8b8;
}

.viewchart_title_name.right button:hover .tmt_icon.tmt_green_arrow {
    background: url(../Content/imgs/icons/icon_green_arrow_hover.png) top left no-repeat;
    width: 8px;
}

.viewchart .viewchart_title .viewchart_title_name.right button span {
    color: #209cd7;
}

.viewchart_content {
    width: 100%;
    background-color: #bebebe;
    background-image: -moz-linear-gradient(top, #ececec, #e2e2e2);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#ececec), to(#e2e2e2));
    background-image: -webkit-linear-gradient(top, #ececec, #e2e2e2);
    background-image: -o-linear-gradient(top, #ececec, #e2e2e2);
    background-image: linear-gradient(to bottom, #ececec, #e2e2e2);
    background-repeat: repeat-x;
    padding: 15px 0px;
    float: left;
}

.chart_info {
    float: left;
    width: 155px;
    margin-left: 20px;
}

.chart_image {
    width: 810px;
    float: left;
    margin-left: 50px;
}

    .chart_image .check {
        float: right;
    }

.con_article table {
    font-size: 12px;
}

.width170 {
    width: 170px;
}

.drashbroad_statics {
    height: 65px;
    background-color: #e4e4e4;
    background-image: -moz-linear-gradient(top, #e4e4e4, #c8c8c8);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#e4e4e4), to(#c8c8c8));
    background-image: -webkit-linear-gradient(top, #e4e4e4, #c8c8c8);
    background-image: -o-linear-gradient(top, #e4e4e4, #c8c8c8);
    background-image: linear-gradient(to bottom, #e4e4e4, #c8c8c8);
    background-repeat: repeat-x;
}

    .drashbroad_statics span, .drashbroad_char span {
        font-size: 18px;
    }

    .drashbroad_statics .width170 {
        padding: 15px 10px;
    }

    .drashbroad_statics .btn_drashbroad span {
        font-size: 12px;
    }

.drashbroad .col-md-6.left {
    padding-left: 0px;
}

.drashbroad .col-md-6.right {
    padding-right: 0px;
}

.drashbroad_box {
    margin-bottom: 45px;
}

.drashbroad_char {
    background-color: #ececec;
    background-image: -moz-linear-gradient(top, #ececec, #e2e2e2);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#ececec), to(#e2e2e2));
    background-image: -webkit-linear-gradient(top, #ececec, #e2e2e2);
    background-image: -o-linear-gradient(top, #ececec, #e2e2e2);
    background-image: linear-gradient(to bottom, #ececec, #e2e2e2);
    background-repeat: repeat-x;
}

.drashbroad_list {
    padding: 30px 0;
}

    .drashbroad_list .row {
        padding-bottom: 20px;
    }

.drashbroad_box, .box6 {
    border-radius: 4px;
    border: 1px solid #939393;
}

.allocatetotal {
    margin-top: 30px;
}

    .allocatetotal p {
        float: left;
        width: 100%;
        color: #282828;
        font-size: 14px;
    }

        .allocatetotal p label {
            font-size: 14px;
            color: #282828;
            width: 340px;
        }

.con_article table.tablenone td, .con_article table.tablenone th {
    border: 0px;
    background: none;
}
/********************MENU******************************/

.menu, .menu ul {
    margin: 0;
    padding: 0;
    list-style-type: none;
    position: relative;
}

    .menu a {
        text-decoration: none;
    }

    .menu > li:first {
        margin-left: 0px!important;
    }

    .menu > li > a {
        padding: 0px 10px;
        margin: 0;
        width: 100%;
        text-decoration: none;
        color: #838383;
        font-weight: bold;
    }

div.box {
    position: absolute;
    z-index: -1;
    background-color: #75CDD2;
    left: 0;
    top: 0;
    border-radius: 4px 4px 0px 0px;
    -moz-border-radius: 4px 4px 0px 0px;
    -webkit-border-radius: 4px 4px 0px 0px;
}

li.pull-down {
    padding-right: 6px;
}

    li.pull-down > a {
        /*background-image: url('../images/darrow.png');*/
        background-position: 96% 75%;
        background-repeat: no-repeat;
        padding-right: 20px;
    }

li.right-menu > a {
    background-image: url('../images/rarrow.png');
    background-position: 97% 45%;
    background-repeat: no-repeat;
}

.menu a.selected {
    background-color: #75CDD2;
    border-radius: 0px 4px 4px 4px;
    -moz-border-radius: 0px 4px 4px 4px;
    -webkit-border-radius: 0px 4px 4px 4px;
}

.menu li {
    float: left;
    position: relative;
}

.menu ul {
    position: absolute;
    display: none;
    width: 200px;
    background: #f7f7f7;
    border-radius: 4px 4px 4px 4px;
    -moz-border-radius: 4px 4px 4px 4px;
    -webkit-border-radius: 4px 4px 4px 4px;
    border: 1px solid #ccc;
}

    .menu ul.haschild {
        top: 47px !important;
        z-index: 100;
    }

    .menu ul ul {
        background: #f7f7f7;
        z-index: 1000;
    }

.menu li li {
    position: relative;
}

.menu li ul li.arrow_top {
    background: url("../Content/imgs/icons/icons_menu_top.png") no-repeat scroll center top rgba(0, 0, 0, 0) !important;
    height: 9px;
    position: absolute;
    top: -9px;
    width: 17px;
    left: 15px;
    z-index: 100;
}

.menu li ul a {
    width: 198px;
    height: auto;
    float: left;
    color: #FFFEFD;
    padding: 0 10px;
}

.menu li ul li {
    padding: 0!important;
    margin: 0;
}

    .menu li ul li a {
        padding: 10px !important;
    }

.menu li li.item_parent > a {
    background: url("../Content/imgs/icons/icons_menu_right_arrow.png") #f7f7f7 no-repeat 95% center;
}

    .menu li li.item_parent > a:hover {
        background: url("../Content/imgs/icons/icons_menu_right_arrow_hover.png") #dfdfdf no-repeat 95% center;
    }

.menu li ul li a:hover {
    background-color: #dfdfdf !important;
}

.menu ul ul {
    top: auto;
}

.menu li ul ul {
    left: 198px; /*margin: 0px 0 0 10px;*/
}

.menu-item-selected > a {
    background-color: #FFFEFD;
    -moz-opacity: .50;
    filter: alpha(opacity=50);
    opacity: .50;
}

    .menu-item-selected > a:hover {
        color: #257E84 !important;
    }


hr {
    border-color: #959595;
    margin: 10px 0;
}

.drashbroad_title {
    background: #0287EC;
    height: 50px;
    font-size: 14px;
    color: #fff;
    padding: 10px;
}

    .drashbroad_title h3 {
        margin: 0px;
        float: left;
    }

        .drashbroad_title span, .drashbroad_title h3 span {
            font-size: 14px;
            line-height: 30px;
            margin-left: 10px;
        }

    .drashbroad_title .icon_drashbroad {
        width: 30px;
        height: 30px;
        float: left;
    }

        .drashbroad_title .icon_drashbroad.icon_drashbroad_account {
            background: url('../Content/imgs/icons/icons_drashbroad_account.png') no-repeat top left;
        }

        .drashbroad_title .icon_drashbroad.icon_drashbroad_import {
            background: url('../Content/imgs/icons/icons_drashbroad_import.png') no-repeat top left;
        }

        .drashbroad_title .icon_drashbroad.icon_drashbroad_export {
            background: url('../Content/imgs/icons/icons_drashbroad_export.png') no-repeat top left;
        }

        .drashbroad_title .icon_drashbroad.icon_drashbroad_money {
            background: url('../Content/imgs/icons/icons_drashbroad_money.png') no-repeat top left;
        }
/*******************Edit boostrap***********************/
.alert-edit {
    padding: 5px 15px;
}

.list-group-item {
    border: #c2c2c2 1px solid;
    background-color: #FFF;
}

.btn {
    padding: 7px 10px;
    font-size: 12px;
    border: 1px solid #9b9b9b;
    /*height:30px;*/
}

.chart_info .btn {
    padidng: 7px 10px;
}

.btn-add-line {
    padding: 5px 10px;
}

    .btn-add-line:hover {
        background-color: #FFFFFF;
        border-color: #CCCCCC;
        color: #333333;
    }

    .btn-add-line span {
        margin-top: 5px;
    }

/*.btn-primary {
    background-color: #006dcc;
    background-image: -moz-linear-gradient(top, #01a4e4, #0063bc);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#01a4e4), to(#0063bc));
    background-image: -webkit-linear-gradient(top, #01a4e4, #0063bc);
    background-image: -o-linear-gradient(top, #01a4e4, #0063bc);
    background-image: linear-gradient(to bottom, #01a4e4, #0063bc);
    background-repeat: repeat-x;
    border-color: #0063bc #0063bc #01a4e4;
    border-color: rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.25);
}*/

.btn-grey {
    background-color: #bebebe;
    background-image: -moz-linear-gradient(top, #eaeaea, #bebebe);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#eaeaea), to(#bebebe));
    background-image: -webkit-linear-gradient(top, #eaeaea, #bebebe);
    background-image: -o-linear-gradient(top, #eaeaea, #bebebe);
    background-image: linear-gradient(to bottom, #eaeaea, #bebebe);
    background-repeat: repeat-x;
    border-color: #bebebe #bebebe #eaeaea;
    border-color: rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.25);
}
.btn-edit {
    background-color: #3C8DBC;
    color: #fff;
    border-color: #bebebe #bebebe #424242;
    border-color: rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.25);
}

.btn-delete {
    background-color: #F56954;
    color: #fff;
    border-color: #bebebe #bebebe #424242;
    border-color: rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.1) rgba(0, 0, 0, 0.25);
}

.btn_none {
    background: none;
    border: 0px;
    line-height: 24px;
}

    .btn_none:hover span {
        color: #209cd7;
    }

.form-horizontal .control-label {
    text-align: left;
    padding-left: 0px;
}

.form-horizontal div {
}

.row {
    margin-left: 0px;
    margin-right: 0px;
}

.form-control {
    height: 30px;
    padding: 4px 4px;
    /*padding: 4px 12px;*/
}

.form-horizontal .modal-body .form-group {
    margin: 0 0 15px 0;
}

.dropdown-menu > li > a:hover, .dropdown-menu > li > a:focus {
    background: none;
}

.con_article label {
    margin-top: 5px;
}

.paddingr15 {
    padding-right: 15px;
}

.paddingl15 {
    padding-left: 15px;
}

table .col-sm-3, table .col-sm-9 {
    padding: 4px 5px;
}
/*for screen 13*/
.col-md-4 .col-sm-4 {
    width: 38% !important;
}

.col-md-4 .col-sm-8 {
    width: 60% !important;
}

.view13 table tr td {
    border-bottom: 1px solid #ccc;
}

.view13 table {
    margin-bottom: 20px;
}

.rowbottom {
    width: 1038px;
}

    .rowbottom .col-md-4 {
        padding: 0px;
    }

    .rowbottom .bold18.rowtotal input {
        width: 90%;
        text-align: right;
    }
/***************For screen 18******************/
.view18 .viewchar, .view29 .viewchar {
    background-color: #e2e2e2;
    background-image: -moz-linear-gradient(top, #ececec, #e2e2e2);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#ececec), to(#e2e2e2));
    background-image: -webkit-linear-gradient(top, #ececec, #e2e2e2);
    background-image: -o-linear-gradient(top, #ececec, #e2e2e2);
    background-image: linear-gradient(to bottom, #ececec, #e2e2e2);
    background-repeat: repeat-x;
    border-bottom: 1px solid #a6a6a6;
    margin-bottom: 20px;
}
/*For screen 32 */
.toolbar_history {
    margin-left: -20px;
    margin-bottom: 10px;
}

.title_size18 {
    font-size: 18px;
    margin-top: 50px;
    margin-bottom: 0px;
}

.con_article table td {
    border-bottom: 1px solid #c2c2c2;
}

.view32 .tmt_clr {
    margin: 10px 0;
}

.view32 .history span {
    color: #6e6e6e;
    font-size: 12px;
}

.view32 .history button::hover span {
    color: #209cd7;
}

.view32 .history .tmt_clr {
    margin-left: -20px;
}

.clr {
    clear: both;
}
/*For screen 22*/
.total {
    background: #f7f7f7;
    height: 50px;
    line-height: 40px;
    margin-top: 15px;
    font-size: 18px;
    color: #6e6e6e;
}

    .total label {
        font-size: 24px;
    }

    .total .row .col-md-1, .totalpay .row .col-md-1 {
        padding: 0px;
    }

.payslip {
    padding: 0 15px;
}
/*for screen 29*/
.view29 h3 {
    font-size: 18px;
    color: #272727;
}

.titlestatistics {
    width: 100%;
}

    .titlestatistics h3 {
        float: left;
    }

    .titlestatistics ul {
        float: left;
        margin-top: 22px;
    }

        .titlestatistics ul li {
            display: inline;
            float: left;
            border-right: 1px solid #0287EC;
            padding: 0 15px;
        }

            .titlestatistics ul li a {
                font-size: 14px;
            }

            .titlestatistics ul li:last-child {
                border-right: 0px;
            }

.viewstatistics {
    background-color: #f0f0f0;
    background-image: -moz-linear-gradient(top, #e7e7e7, #f0f0f0);
    background-image: -webkit-gradient(linear, 0 0, 0 100%, from(#e7e7e7), to(#f0f0f0));
    background-image: -webkit-linear-gradient(top, #e7e7e7, #f0f0f0);
    background-image: -o-linear-gradient(top, #e7e7e7, #f0f0f0);
    background-image: linear-gradient(to bottom, #e7e7e7, #f0f0f0);
    background-repeat: repeat-x;
    border-bottom: 1px solid #b9b9b9;
    border-top: 1px solid #f9f9f9;
    border-left: 1px solid #dedede;
    border-right: 1px solid #dedede;
    border-radius: 10px;
    margin-bottom: 20px;
    height: 115px;
    width: 100%;
}

.countstatistics {
    font-size: 30px;
}

    .countstatistics.colorblue {
        color: #0287EC;
    }

    .countstatistics.colorred {
        color: #dd0000;
    }

.viewstatistics .col-md-3 {
    height: 115px;
    border-right: #b9b9b9 1px solid;
    cursor: pointer;
}

    .viewstatistics .col-md-3:last-child {
        border-right: 0px;
    }
/*For screen 34*/
.boxcolorgray {
    background: #ebebeb;
    width: 100%;
    height: 80px;
    border: 1px solid #d7d7d7;
    border-radius: 5px;
    padding-top: 25px;
}

.titlepage h3 {
    color: #008cd0;
    font-size: 18px;
}

.titlepage span {
    color: #5e5e5e;
    font-size: 18px;
    font-family: HelveticaLTStd;
}

.titlepage {
    margin-bottom: 20px;
}

.selectoption {
    margin-top: 20px;
}
/*for screen 36*/
.view36 .col-md-6, .view36 .col-md-12, .view36 .width270 {
    padding-left: 0px;
    padding-right: 15px;
}

.view36 .col-md-6, .view36 .col-md-12, .view36 .width230 {
    padding-left: 0px;
    padding-right: 15px;
}

.view36 .form-horizontal .form-group {
    margin-left: 0px;
    margin-right: 0px;
}

.view36 .title1 {
    margin-top: 20px;
    margin-bottom: 10px;
}

.view36 .width390 .col-sm-4 {
    padding: 3px;
}

.view36 .width390 .form-group {
    margin-bottom: 11px;
}

.view36 .tmt_toolbar {
    margin-bottom: 40px;
}

.con_article .titleblue, .drashbroad .titleblue {
    color: #008cd0;
}

.con_article .red {
    color: #ff4141;
}

.con_article .title1 span {
    color: #a1a1a1;
}

.padding0 .col-sm-12 {
    background: #f7f7f7;
    border-radius: 5px;
    padding: 10px 10px 0px;
}
/* for screen 41*/
.showimage {
    width: 255px;
    height: 145px;
    background: #f7f7f7;
    border-radius: 5px;
    margin-left: auto;
}

.image_default {
    margin-top: 15px;
    margin-left: 70px;
}
/* for screen 43 */
.view43 h3 {
    font-size: 18px;
    margin-bottom: 0px;
}

.popup_title h3 {
    margin: 0px;
}

.popup_title .col-sm-6 {
    padding: 0px;
}
/*For screen drashbroad */
.drashbroad .chart_image {
    width: 330px;
    margin-left: 0px;
}
/*For screen payment*/
.paymenttotal {
    border-top: 1px solid #a7a7a7;
    background: #f0f0f0;
    padding: 7px 0;
    margin: 0px;
}

    .paymenttotal label, .paymentamount label, .paymenttotal span, .paymentamount span {
        font-size: 18px !important;
    }

.paymentamount {
    border-top: 1px solid #000000;
    border-bottom: 1px solid #000000;
    background: #e1e1e1;
    padding: 7px 0;
}

.box5 {
    border: 1px solid #dcdcdc;
    background: #ebebeb;
    margin-top: 40px;
    padding: 10px;
    float: left;
    width: 1052px;
}

.con_article .box5 label {
    font-size: 14px;
    color: #434343;
}

.box5 .col-sm-2 {
    padding: 0 6px;
}

.box5 .col-sm-4 {
    padding-top: 28px;
}

.allocatetotal .col-sm-5 {
    padding-right: 0px;
}

.viewpayment h3 {
    padding: 0px;
    margin: 0px;
}

.payment_vat input[type="checkbox"] {
    margin-left: 10px;
    margin-top: 6px;
}

.tablenone th, .tablenone td {
    height: 35px;
}

.con_content .tablenone tr:hover {
    background: none;
}

/********************Icons*******************/
.tmt_icon {
    display: inline-block;
    width: 14px;
    height: 14px;
    margin-top: 3px;
    line-height: 14px;
    vertical-align: text-top;
    margin-right: 4px;
}

.tmt_icon_large {
    display: inline-block;
    width: 21px;
    height: 21px;
    margin-top: 3px;
    line-height: 14px;
    vertical-align: text-top;
    margin-right: 4px;
}

.tmt_icon.tmt_user {
    background: url(../Content/imgs/icons/icons_user.png) top left no-repeat;
}

.tmt_icon.tmt_pass {
    background: url(../Content/imgs/icons/icons_pass.png) top left no-repeat;
}

.tmt_icon.tmt_email {
    background: url(../Content/imgs/icons/icons_email.png) top left no-repeat;
}

.tmt_icon.tmt_home {
    background: url(../Content/imgs/icons/icons_home.png) top left no-repeat;
}

.tmt_icon.tmt_admin {
    background: url(../Content/imgs/icons/icons_admin.png) top left no-repeat;
}

.tmt_icon.tmt_logout {
    background: url(../Content/imgs/icons/icons_logout.png) top left no-repeat;
}

.tmt_icon.tmt_arrow {
    background: url(../Content/imgs/icons/icons_menu_arrow.png) top left no-repeat;
}

.tmt_icon.tmt_green_arrow {
    background: url(../Content/imgs/icons/icon_green_arrow.png) top left no-repeat;
    width: 8px;
}

.tmt_icon.tmt_close {
    background: url(../Content/imgs/icons/icons_close.png) top left no-repeat;
}

.tmt_icon.tmt_table_close {
    background: url(../Content/imgs/icons/icons_table_close.png) top left no-repeat;
}

.tmt_add_line {
    background: url(../Content/imgs/icons/icons_add_line.png) top left no-repeat;
}

.tmt_add_sort {
    background: url(../Content/imgs/icons/icons_add_sort.png) top left no-repeat;
}

.tmt_icon.tmt_sort {
    background: url(../Content/imgs/icons/icons_sort.png) top left no-repeat;
    margin-top: 5px;
    margin-left: 5px;
}

.icon_content_menu {
    margin-left: 10px;
    margin-top: 8px;
    height: 4px;
}

.nav-tabs {
    border-bottom: 0px;
}

.col-md-25 {
    width: 225px;
    float: left;
    padding: 0 15px;
}

.col-md-20 {
    width: 150px;
    float: left;
    padding: 0 15px;
    line-height: 30px;
}

.paddingt25 {
    padding-top: 25px;
}

.btnpadding12 {
    padding: 1px 15px 13px;
}

.marginr15 {
    margin-right: 15px;
}
/*********************Login*************************/
.body_login {
    background: url(../Content/imgs/background.png) center top no-repeat#196c94;
}

#form_login {
    width: 420px;
    height: 365px;
    margin: 100px auto;
    position: relative;
}

#form_login_top {
    background: url(../Content/imgs/login_background_top.png) left top no-repeat;
    width: 420px;
    height: 26px;
}

#form_login_bottom {
    background: url(../Content/imgs/login_background_bottom.png) left bottom no-repeat;
    overflow: hidden;
    padding-bottom: 14px;
    width: 420px;
}

    #form_login_bottom p {
        margin-bottom: 40px;
    }

#form_login form {
    width: 360px;
    margin: 0px auto;
    overflow: hidden;
}

    #form_login form h1 {
        color: #249cd5;
        font-size: 40px;
        text-align: center;
        font-family: UTMBitsumishi;
        margin-top: 40px;
    }

    #form_login form p {
        text-align: center;
    }

#form_login ul.list-group {
    width: 360px;
    margin-top: 10px;
}

#form_login .list-group-item {
    padding: 7px 15px;
}

#form_login ul li input {
    border: 0px;
    width: 300px;
}

.login_button {
    background: #fff;
    width: 360px;
    height: 36px;
    border: #c2c2c2 1px solid;
}

    .login_button:hover {
        background: #ebebeb;
        color: #196d94;
        font-weight: bold;
    }

#form_login_footer {
    background: url(../Content/imgs/login_footer.png) top left repeat-x;
    float: left;
    height: 42px;
    line-height: 42px;
    margin-left: 9px;
    margin-top: 16px;
    text-align: center;
    width: 400px;
}

/***************************Content*******************************/
body {
    background: #ededed;
    font: Arial, Helvetica, sans-serif;
    font-size: 11px;
}

.full {
    width: 100%;
    float: left;
}

.tmt_container {
    width: 1170px;
    margin: 0 auto;
}

#header {
    background: url(../Content/imgs/header_background.png) top left repeat-x;
    height: 60px;
    color: #fff;
}

    #header a {
        color: #fff;
    }

    #header .header {
        height: 60px;
    }

    #header #logo {
        width: 145px;
        padding: 15px 20px;
    }

    #header ul > li {
        display: inline;
        float: left;
        margin-left: 30px;
        padding: 20px 15px 20px 0;
    }

        #header ul > li li {
            padding: 0px;
            margin-left: 10px;
        }

    #header ul li.dropdown ul.dropdown-menu a {
        color: #666666;
    }

        #header ul li.dropdown ul.dropdown-menu a:hover,
        #header ul li.dropdown ul.dropdown-menu a:active,
        #header ul li.dropdown ul.dropdown-menu a:focus {
            color: #000000;
        }

    #header #countMessage {
        background: url(../Content/imgs/message_background.png) top left repeat-x;
        color: #FFF000;
        font-weight: bold;
        margin-left: 10px;
        padding: 0 5px;
    }

#menu {
    background: url(../Content/imgs/menu_background.png) top left repeat-x;
    height: 48px;
}
/*#menu .breadcrumbs{
	padding:13px 20px;
	color:#b5b5b5;
}
#menu .breadcrumbs a{
	color:#565656;
}
#menu .breadcrumbs span,#menu .breadcrumbs a{
	padding:0 15px;
}
#menu .breadcrumbs span.home{
	padding-left:0px;
}*/

.breadcrumbs {
    padding: 13px 20px;
    color: #b5b5b5;
    position: absolute;
    top: -160px;
    left: -20px;
}

    .breadcrumbs a {
        color: #565656;
    }

    .breadcrumbs span, .breadcrumbs a {
        padding: 0 15px;
    }

        .breadcrumbs span.home {
            padding-left: 0px;
        }

#menu .right ul {
    padding: 13px 20px;
    float: right;
}

    #menu .right ul li {
        display: inline;
        float: left;
        margin-right: 20px;
    }

#content {
    background: #ededed;
}

#content_menu {
    background: url(../Content/imgs/menu_item_background.png) top left repeat-x;
    border-radius: 3px;
    height: 48px;
    margin-top: 20px;
    margin-bottom: 45px;
}

#pagelist_top_search {
    width: 300px;
}

#content_menu ul li {
    display: inline;
    float: left;
    padding: 0 20px;
    background: url(../Content/imgs/menu_item_li.png) top right no-repeat;
}

    #content_menu ul li li {
        background: none;
    }

        #content_menu ul li li a {
            color: #666666;
        }

            #content_menu ul li li a:hover {
                color: #434343;
            }

        #content_menu ul li li:hover {
            background: none;
        }

    #content_menu ul li:hover, #content_menu ul li:focus, #content_menu ul li:active {
        background: #17658a;
        cursor: pointer;
    }

    #content_menu ul li a {
        color: #fff;
        font-weight: bold;
        font-size: 12px;
        padding: 15px 0;
        float: left;
    }

    #content_menu ul li li a {
        padding: 7px 0;
    }

.con_content {
    border: 1px solid #b6b6b6;
    border-radius: 5px;
    width: 100%;
    position: relative;
}

    .con_content .con_title {
        height: 48px;
        line-height: 48px;
        background: #17658a;
        padding-left: 25px;
        color: #fff;
    }

        .con_content .con_title h1 {
            margin: 0px;
            font-size: 18px;
            line-height: 48px;
            color:#fff;
        }

.con_article {
    padding: 25px 47px;
    width: 100%;
}

    .con_article label {
        color: #6e6e6e;
        font-size: 12px;
        font-weight: normal;
    }

.tmt_toolbar button {
    /*margin-right:15px;*/
    margin-right: 5px;
}

.tmt_toolbar {
    float: left;
}

    .tmt_toolbar.right {
        float: right;
    }

#pagelist_top {
    width: 100%;
    float: left;
}

.input-group-btn .btn {
    padding: 6px 30px 5px 30px;
}

.nav-tabs > li > a {
    border-radius: 0px;
}

.nav-tabs > li.active > a, .nav-tabs > li.active > a:hover, .nav-tabs > li.active > a:focus {
    border-top: 2px solid #43a0f2;
    outline: none;
}

.tab-content {
    background: #fff;
    /*padding: 25px 40px;*/
    padding: 25px 33px;
    border: 1px solid #dedede;
    width: 100%;
}

#pagelist_top .nav-tabs > li {
    margin-bottom: -2px;
}

#countmessage {
    position: relative;
}

    #countmessage .popover {
        left: -104px;
        top: 35px;
        width: 370px;
        color: #3a3a3a;
        max-width: none;
        opacity: 0.9;
    }

#popover_close {
    position: absolute;
    right: 5px;
    cursor: pointer;
}

#countmessage .popover h2 {
    font-size: 18px;
    float: left;
    margin: 0px;
}

.tmt_popover_content {
    width: 250px;
    margin-left: 17px;
}

.tmt_popover_content_title span {
    color: #7f7f7f;
    margin-left: 10px;
    margin-top: 3px;
    float: left;
}

.tmt_popover_content .tmt_popover_content_content {
    margin-top: 17px;
}

.popover-content .input-group {
    float: left;
    margin-bottom: 10px;
    margin-top: 15px;
    width: 100%;
}

.popover-content .col-md-4 h5 {
    color: #0e98da;
    font-size: 14px;
    border-bottom: 1px solid #c2c2c2;
    padding-bottom: 3px;
}

.popover-content .col-md-4 ul li {
    margin: 10px 0;
}

    .popover-content .col-md-4 ul li a {
        color: #666666;
        text-decoration: none;
    }

        .popover-content .col-md-4 ul li a:hover {
            color: #000000;
        }

#countmessage .popover .popover-content .tmt_popover_avatar, #countmessage .popover .popover-content .tmt_popover_content {
    float: left;
}

.tab_content_article {
    float: left;
    width: 100%;
}

.content1016 {
    width: 100%;
    border: 1px solid #c2c2c2;
}

.content1016_title {
    background: #e7e7e7;
    height: 50px;
    line-height: 50px;
}

.content1016_title {
    font-weight: bold;
}

.content1016_content {
}

.tmt_tab_content {
    font-size: 12px;
}

    .tmt_tab_content h3 {
        font-size: 18px;
    }

    .tmt_tab_content .box1 {
        width: 236px;
    }

        .tmt_tab_content .box1 .box_content {
            margin-bottom: 15px;
        }

    .tmt_tab_content .box2 {
        width: 503px;
    }

        .tmt_tab_content .box2 table {
            border-right: 1px solid #c2c2c2;
            border-left: 1px solid #c2c2c2;
        }

            .tmt_tab_content .box2 table td {
                border-bottom: 1px solid #c2c2c2;
            }

    .tmt_tab_content .box3 {
        width: 250px;
        margin-left: 75px;
    }

.box31 {
    border-bottom: 1px solid #dddddd;
    padding: 10px 0;
}

    .box31:first-child {
        border-top: 1px solid #dddddd;
    }

.move {
    width: 77px;
    height: 31px;
    margin-top: 13px;
}

    .move .next span {
        background: url('../Content/imgs/Next.jpg') no-repeat top left;
        width: 38px;
        padding: 15px 19px;
    }

    .move .prev span {
        background: url('../Content/imgs/Previous.jpg') no-repeat top left;
        width: 38px;
        padding: 15px 19px;
    }
.next {
   height:30px;
    background: url('../Content/imgs/Next.jpg') no-repeat center center;
}
.previous {
    height:30px;
    background: url('../Content/imgs/Previous.jpg') no-repeat center center;
}
.first {
    background: url('../Content/imgs/First.jpg') no-repeat center center;
    height:30px;
}
.last {
    height:30px;
    background: url('../Content/imgs/Last.jpg') no-repeat center center;
}
/* Pagging */
.pag {
    margin-top: 10px;
    width: 100%;
}

    .pag .showpage {
        width: 160px;
    }

        .pag .showpage select.form-control {
            width: 70px;
        }

    .pag, .pag a {
        color: #676767;
    }

        .pag label {
            margin-right: 10px;
        }

        .pag .listpag {
            width: 400px;
        }

            .pag .listpag ul {
                margin-top: 3px;
            }

                .pag .listpag ul li {
                    display: inline;
                    float: left;
                    padding: 3px 4px;
                    margin: 0 3px;
                }

                    .pag .listpag ul li.current {
                        background: #0287EC;
                        color: #fff;
                        border-radius: 3px;
                        border: 1px solid #1a678c;
                    }
/***********Footer**************/
#footer {
    height: 30px;
    background: #dbdbdb;
}

#footer {
    text-align: center;
    line-height: 30px;
    color: #626262;
    margin-top: 45px;
}

.tmt_clr {
    border: 1px solid #dddddd;
    width: 100%;
    margin: 15px 0;
}
/*for popup*/
#dialog {
    background: #fff !important;
}

    #dialog .form-horizontal .form-group {
        margin-left: 0px;
        margin-right: 0px;
    }

    #dialog .tmt_toolbar {
        padding-left: 25%;
    }

.tmt_toolbar.right {
    width: 100%;
}

.tmt_toolbar.tooltop.right {
    width: auto;
}

.tmt_toolbar.right button, .tmt_toolbar.right input[type="button"], .tmt_toolbar.right input[type="submit"] {
    float: right;
}


/*for error*/
input.error, select.error {
    border: 2px solid red;
}

label.error {
    display: block;
    color: red;
    font-style: italic;
    font-weight: normal;
    margin-bottom: 0px;
}

div.error {
    color: red;
    max-width: 960px;
    margin-left: auto;
    margin-right: auto;
}

.marginleft5 {
    margin-left: 5px;
}

/*BEGIN - NVPhuong*/
.ui-datepicker-calendar td {
    height: auto;
}

div.error {
    margin-left: 15px;
}

.marginb15 {
    margin-bottom: 15px;
}

.clearall, .cleardiv {
    clear: both;
}

#tablePayItem {
    table-layout: fixed;
    width: 100%;
}

#loadContent input[type=text] {
    width: 100%;
}

.aDelete {
    text-align: center;
    display: block;
}

#payrun, #otherPayment, #employeePayment, #batchPayments, #sentPayslips, #earn, #deduction, #payrunEmployee {
    width: 100%;
}

.margintb15 {
    margin-top: 15px;
    margin-bottom: 15px;
}

.tablefooter .pos1 {
    height: 50px;
}

.tablefooter .pos1, .tablefooter .pos2, .tablefooter .pos3 {
    float: left;
    width: 310px;
}

.tablefooter .pos2 {
    color: #313D53;
}

.tablefooter .posprice {
    font-size: 18px;
    height: 50px;
    padding: 0 5px;
}

.ta_label {
    float: left;
}

.posprice .price {
    float: right;
}

.currency, .text-right {
    text-align: right;
}

.posprice p {
    float: left;
    margin: 0;
    width: 100%;
}

.pos3 {
    background: none repeat scroll 0 0 #EE621E;
    border: 2px solid #F9A67E;
    color: #FFFFFF;
    float: right!important;
}

.posprice {
    font-family: OpenSansCondlightBold;
    font-size: 18px;
    height: 50px;
    padding: 0 5px;
}

.form-row {
    margin: 5px 0;
}

    .form-row input, .form-row select {
        margin-top: 5px;
    }

.ucase {
    text-transform: uppercase;
}

.input-group-btn #btnSearch {
    height: 30px;
}

ul.horz-stack li {
    float: left;
    padding-right: 10px;
}

ul.horz-stack:after {
    content: " ";
    margin-bottom: 10px;
    display: block;
    clear: both;
}

.remove {
    text-align: center;
}

.marginright5 {
    margin-right: 5px;
}

.paddinglr5 {
    padding: 0 5px;
}

.table2 {
    width: 100%;
    float: none !important;
    clear: both !important;
}

.ui-dialog {
    overflow: hidden;
}

thead th { text-align: left}
tbody tr td { text-align: left }
/*END - Nguyen van Phuong*/

.tmt_datetime {
    position: relative;
}

    .tmt_datetime .icon_datetime {
        padding: 8px;
        position: absolute;
        right: 24px;
        top: 7px;
        background: url("../imgs/calendar_view_month.png") top left;
        cursor: pointer;
    }

.datepicker {
    background: url("../Content/imgs/calendar_view_month.png") no-repeat 98% center;
    cursor: pointer !important;
}


/*BEGIN - NVPhuong*/
.bankstatement_title_name .popover {
    right: 75px;
    top: 105px;
    left: auto;
    width: 370px;
    max-width: none;
}

    .bankstatement_title_name .popover.bottom .arrow {
        left: auto;
        right: 35px;
    }
/*END - NVPhuong*/

/*NVPhuong*/
.alert_total .control-label
{
    padding-top:0px;
}
p.alert_total
{
    margin-left:0px;
}
.row100
{
    width:100%;
}
.row100 .rowtotal{
    padding-right:5px;
}
.width70 { width:70%; }
.width30 { width:30%; }

.btn-group > .btn, .btn-group-vertical > .btn {
    float: left; 
    position:static;
}

/** NVPhuong Begin **/
.Delalign {
    text-align: center!important
}

.display-none
{
    display:none;
}

/** NVPhuong End **/

.fu {
    width: 1036px;
    margin: 0 auto;
}

.uom-action-add, .uom-action-remove {
  margin-left: 5px;
}
custom.js
var custom = {

  Init: function () {
    //NVPhuong - Fix table th and td
    $('table').find('tr').each(function () {
      $(this).find('th:eq(0), td:eq(0)').css('padding-left', '10px');
      $(this).find('th, td').last().css('padding-right', '10px');
    });

    $("input[type=text]").bind("input propertychange", function () {
      CheckDangerousScript(this);
    });

    $("textarea").on("input propertychange", function () {
      CheckDangerousScript(this);
    });

    $('.datepicker').attr('readonly', true);

    $(".datepicker").datepicker({ dateFormat: 'dd-M-yy' });
    //xét giá trị lớn nhất cho Create date
    $('.dtFrom').attr('readonly', true);
    $('.dtFrom').datepicker({
      dateFormat: 'dd-M-yy',
      onClose: function (selectedDate) {
        $(".dtTo").datepicker("option", "minDate", selectedDate);
      }
    });
    //xét giá trị nhỏ nhất cho due date
    $('.dtTo').attr('readonly', true);
    $('.dtTo').datepicker({
      dateFormat: 'dd-M-yy',
      onClose: function (selectedDate) {
        $(".dtFrom").datepicker("option", "maxDate", selectedDate);
      }
    });

    $('.dt_To').datepicker({
      dateFormat: 'dd-M-yy',
      beforeShow: function () {
        //get date startDate is set to
        var txt = $('#aStartDate').text().trim();

        var startDate = Date.parseExact(txt, "dd-MMM-yyyy");

        //if a date was selected else do nothing
        if (startDate != null) {
          startDate.setMonth(startDate.getMonth());
          $(this).datepicker('option', 'minDate', startDate);
        }
      }
    });

    $(".accordion").accordion();
    $(".numeric").numeric();
    //xóa ký tự nếu di chuyển hoặc copy ký tự vào kiểu số
    $(".numeric").on("input propertychange", function () {
      if (this.value != "") {
        return this.value = $(this).val().replace(/[^0-9\.]/g, '');
      }
    });

    $('body').on('focus', '.qty', function () {
      if ($(this).hasClass('onlyNumber')) return;
      $(this).onlyNumber({
        allowDot: true,
        allowDotAsFirstCharacter: false,
        autoNextOnEnter: true,
        precisionLength: 2,
        maxNumber: 9999999999,
        maxLength: 10
      });
    });

    $(".readonly").attr('readonly', true);

    $(".disc").change(function () {
      var tr = $(this).closest('tr');
      var discount = $('.disc', tr).asNumber();
      if (discount > 100) {
        $('.disc', tr).val(0.00).formatcurrency();
        return false;
      } else {
        var count = $('.disc', tr).val().replace(/[^0-9.]/g, '');
        $('.disc', tr).val(count).formatcurrency();
        var value = $('.disc', tr).asNumber();
        if (value > 100) {
          count = 0.00;
        }
        if (count == "") {
          count = 0.00;
        }
        $('.disc', tr).val(count).formatcurrency();
      }
    })
  },
  /*Create dialog
  _dialog: div which show dialog
  _title: Show dialog title 
  _with: width of div tag
  _height: height of div tag
  _url: Url of dialog
  _openStatus: Open or close status of dialog
  */
  CreatePopup: function (_dialog, _title, _width, _height, _url, _openStatus) {
    $(_dialog).dialog({
      title: _title,
      modal: true,
      autoOpen: _openStatus,
      dialogClass: 'dlgfixed',
      open: function () {
        //$(this).load(_url, function () { initDialog(_dialog); });
        $(this).load(_url, function () {
        });
        initDialog(_dialog);
      },
      width: _width,
      //height: _height,
      resizable: false,
      overlay: true,
    });
  },
  ///******************InitDialog ********************************/
  initDialog: function (s) {
    var w = Math.floor(parseInt($(s).width()) / 2);
    var h = Math.floor(parseInt($(s).height()) / 2);
    var o = { 'position': 'fixed', 'left': '50%', 'top': '50%', 'margin-left': '-' + w + 'px', 'margin-top': '-' + h + 'px' };
    $(s).parent().css(o).css(o);
  },
  ///******************End InitDialog ********************************/

  Create_Popup: function (_dialog, _title, _width, _height, _url, _openStatus) {
    $(_dialog).dialog({
      title: _title,
      modal: true,
      autoOpen: _openStatus,
      open: function () {
        $(this).load(_url);
        //$(this).css('left', ($(window).width() - $(this).outerWidth()) / 2 + 'px');
        //$(this).css('top', ($(window).height() - $(this).outerHeight()) / 2 + 'px');
      },
      width: _width,
      height: _height,
      dialogClass: 'dlgfixed',
      position: ['top', 50],
      resizable: false,
      overlay: true
    });
  },

  ShowBug: function (iStatus, goodID) {
    if (iStatus != 0) {
      var bSetDefault = true;
      $.each($(".colCheckValid"), function () {
        if ($(this).val() != "") {
          var stup = $(this).parent().parent().find(".checkvalid");
          $.each(stup, function () {
            if ($(this).val() == "") {

              $(this).addClass("required error");
              $(this).removeClass("checkvalid");
            }
          });
          bSetDefault = false;
        }
      });
      if (bSetDefault && $(".colCheckValid").parent().parent().parent().find("tr:first").find('#' + goodID).val() == "") {
        //first element is empty
        $(".colCheckValid").parent().parent().parent().parent().find("tbody > tr:gt(0)").remove();
        var stup = $(".colCheckValid").parent().parent().find(".checkvalid");
        $.each(stup, function () {
          if ($(this).val() == "") {
            $(this).addClass("required error");
            $(this).removeClass("checkvalid");
          }
        });
      }
    } else {
      $.each($(".colCheckValid").parent().parent().find(".required.error"), function () {
        $(this).addClass("checkvalid");
        $(this).removeClass("required error");
      });
    }
  },

  ShowBug: function (iStatus) {
    if (iStatus != 0) {
      var bSetDefault = true;
      $.each($(".colCheckValid"), function () {
        if ($(this).val() != "") {
          var stup = $(this).parent().parent().find(".checkvalid");
          $.each(stup, function () {
            if ($(this).val() == "") {

              $(this).addClass("required error");
              $(this).removeClass("checkvalid");
            }
          });
          bSetDefault = false;
        }
      });
      if (bSetDefault && $(".colCheckValid").parent().parent().parent().find("tr:first").find("#ddlGoodID").val() == "") {
        //first element is empty
        $(".colCheckValid").parent().parent().parent().parent().find("tbody > tr:gt(0)").remove();
        var stup = $(".colCheckValid").parent().parent().find(".checkvalid");
        $.each(stup, function () {
          if ($(this).val() == "") {
            $(this).addClass("required error");
            $(this).removeClass("checkvalid");
          }
        });
      }
    } else {
      $.each($(".colCheckValid").parent().parent().find(".required.error"), function () {
        $(this).addClass("checkvalid");
        $(this).removeClass("required error");
      });
    }
  },

    //For shipment in
    //if Qty>0 => input location
  ShowBug: function () {
        var bSetDefault = true;
        $.each($(".colCheckValid"), function () {
            if ($(this).val() != "") {
                var stup = $(this).parent().parent().find(".checkvalid");
                $.each(stup, function () {
                    if ($(this).val() == "" || $(this).val() == "0") {
                        $(this).addClass("required error");
                        $(this).removeClass("checkvalid");
                    }
                });
                bSetDefault = false;
            }
        });
        if (bSetDefault && $(".colCheckValid").parent().parent().parent().find("tr:first").find("#txtQuantity").val() == "") {
            var stup = $(".colCheckValid").parent().parent().find(".checkvalid");
            $.each(stup, function () {
                if ($(this).val() == "") {
                    $(this).addClass("required error");
                    $(this).removeClass("checkvalid");
                }
            });
        }

  }
};

function CheckDangerousScript(elm) {
  var indexSpection1 = $(elm).val().indexOf('<');
  var indexSpection2 = $(elm).val().indexOf('>');
  var indexSpection3 = $(elm).val().indexOf('[');
  var indexSpection4 = $(elm).val().indexOf(']');
  var indexSpection5 = $(elm).val().indexOf('{');
  var indexSpection6 = $(elm).val().indexOf('}');
  if (((indexSpection1 > -1) && (indexSpection2 > -1)) || ((indexSpection3 > -1) && (indexSpection4 > -1)) || ((indexSpection5 > -1) && (indexSpection6 > -1))) {
    $(elm).val("");
    $(elm).focus();
  }
}

function IsEmpty(obj) {
  return (typeof obj === "undefined" || obj == null || obj.length === 0);
}

var roleArray = [];
var controlInRoleArray;

function deleteItem(id, arrIdValidationName, arrTableValidationName, url) {
    $.ajax({
        type: "POST",
        url: "../Services/Country2.asmx/VerifyRelationToDelete",
        contentType: "application/json; charset=utf-8",
        dataType: "json",
        data: JSON.stringify({
            itemId: id,
            arrIdValidationName: arrIdValidationName,
            arrTableValidationName: arrTableValidationName
        }),
        success: function (data) {
            var results = data.d;
            if (results == '#200#') {
                window.location.href = url+"/Delete?iD=" + id;
            }
            else if (results == '#201#') {
                CreatePopupMessage('divMessage', 'Exception when verify relation to delete the item.', 'Message', 255, 400, "#");
                return;
            }
            else {
                CreatePopupMessage('divMessage', 'You can not delete because there are some ' + results + ' under it. You need to change ' + url.substr(1, url.length) + ' of those ' + results + ' or delete them first', 'Message', 255, 400, "#");
                return;
            }
        },
        failure: function (response) {
            alert(response.d);
        },
        error: function (response) {
            alert(response.d);
        }
    });
}

function isInArray(array, search) {
    return (array.indexOf(search) >= 0) ? true : false;
}

function setControlShowHide(userId, form) {
  var isAdmin = false;
  roleArray = GetRoleFromUserID(userId);
  controlInRoleArray = GetControlInRole(form);
  //Admin role show all
  for (var i = 0; i < roleArray.length; i++) {
    if (roleArray[i] == 'Admin') {
      isAdmin = true;
    }
  }
  if (!isAdmin) {
    //  var obj1 = jQuery.parseJSON(controlInRoleArray);
    if (controlInRoleArray instanceof Array) {
      $.each(controlInRoleArray, function () {
        var controlID = this.controlID;
        var data = this.data;
        setPermission4Control(data, controlID);
      });
    }
  }
}
//Set disable , show , hidden ... for each control
function setPermission4Control(data, controlID) {
  for (var i = 0; i < roleArray.length; i++) {
    if (data instanceof Array) {
      $.each(data, function () {

        var rolename = this.rolename;
        var viewtype = this.viewtype;
        if (rolename == roleArray[i]) {
          //disabled
          if (viewtype == 1) {
            $('[id=' + controlID + ']').attr('disabled', 'disabled');
          }
            //Show
          else if (viewtype == 2) {
            $('[id=' + controlID + ']').css("display", "block");
          }
            //hidden
          else if (viewtype == 0) {
            //$('[id=' + controlID+']').css("display", "none");
            $('[id=' + controlID + ']').hide();
          }
        }
      });
    }
  }
}

function CreatePopupMessage(_controlID, _message, _title, _height, _width, _url) {
    $("#" + _controlID).empty();
    $("#" + _controlID).append('<p style="width: 100%; font-weight: bold; font-size: 12px; margin-top: 10px; margin-bottom: 5px; text-align: center;">' + _message + '</p>');
    $("#" + _controlID).dialog(
        {
            title: _title,
            height: _height,
            width: _width,
            buttons: {
                        'OK': function () {
                            $("#" + _controlID).dialog('close');
                        }
            },
            close: function () {
                    if (_url && _url != '') window.location.href = _url;
                  }
        });
    //$("#" + _controlID).empty();
  //  alert(_message);
  //  $("#" + _controlID).append('<p style="width: 100%; font-weight: bold; font-size: 12px; margin-top: 10px; margin-bottom: 5px; text-align: center;">' + _message + ' </p></div><br/><br/>');
  //$("#" + _controlID).dialog({
  //  title: _title,
  //  modal: false,
  //  height: _height,
  //  width: _width,
  //  autoOpen: true,
  //  dialogClass: 'dlgfixed',    
  //  open: function () {
  //  },
  //  position: ['center', 300],
  //  buttons: {
  //    'OK': function () {
  //      $("#" + _controlID).dialog('close');
  //    }
  //  },
  //  close: function () {
  //    if (_url && _url != '') window.location.href = _url;
  //  }
  //});
  
}

function ConfirmPopupMessage(_controlID, _message, _title, _height, _width) {
  var retConfirm = false;
  $('#' + _controlID).empty();
  $('#' + _controlID).append('<p style="width: 100%; font-weight: bold; font-size: 12px; height:0px !important; text-align: center;">' + _message + ' </p>');
  $('#' + _controlID).dialog({
    title: _title,
    modal: true,
    height: _height,
    width: _width,
    autoOpen: false,
    position: ['top', 50],
    dialogClass: 'dlgfixed',
    buttons: {
      'OK': function () {
        $(this).dialog('close');
        retConfirm = true;
      },
      'Cancel': function () {
        $(this).dialog('close');
        retConfirm = false;
      }
    }
  });
  $('#' + _controlID).dialog('open');
  return retConfirm;
}

function isNumber(evt) {
  evt = (evt) ? evt : window.event;
  var charCode = (evt.which) ? evt.which : evt.keyCode;
  if (charCode > 31 && (charCode < 48 || charCode > 57)) {
    return false;
  }
  return true;
}
//obtion 0: nextmonth, 1: nextday, 2: currentmonth
// billDate : 15-Jan-2014
function getDueDate(billDate, due, obtion) {

  var dueDate = "";
  var dateString = [];
  var strNextMonthYear = ""
  if (billDate != "") {
    dateString = billDate.split('-');
    switch (obtion) {
      //next month
      case "0":
        strNextMonthYear = getNextMonth(dateString[1], dateString[2]);
        dueDate = due < 10 ? '0' + due + '-' + strNextMonthYear : due + '-' + strNextMonthYear;
        break;
        //next bill date
      case "1":
        dueDate = AddDate(billDate, due)
        break;
        //current month
      case "2":
        dueDate = due < 10 ? '0' + due + '-' + dateString[1] + '-' + dateString[2] : due + '-' + dateString[1] + '-' + dateString[2];
        break;
      default:
        break;
    }
  }
  return dueDate;
}

function getNextMonth(month, year) {

  var nextMonth = 0;
  var strNextMonthYear = "";
  var months = new Array('Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec');
  for (var i = 0; i < months.length; i++) {
    var strMonth = months[i];
    if (strMonth == month) {
      nextMonth = i + 1;
      if (nextMonth == 12) {
        nextMonth = 0;
        year = year + 1;
      }
      break;
    }
  }
  strNextMonthYear = months[nextMonth] + '-' + year;
  return strNextMonthYear;
}
//return 1, 2, 3 , 4.....
function getMonth(month) {
  var Month = "";
  var months = new Array('Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec');
  for (var i = 0; i < months.length; i++) {
    var strMonth = months[i];
    if (strMonth == month) {
      Month = i + 1;
      if (Month < 10)
        Month = '0' + i;
      break;
    }
  }
  return Month;
}
//return Jan, Feb, Mar, Apr ....
function getStrMonth(numMonth) {
  var strMonth = "";
  var months = new Array('Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec');
  strMonth = months[numMonth - 1];
  return strMonth;
}
//return 01, 02 ,03 from yy-mm-dd
function getDay(strDate) {
  var dateString = [];
  dateString = strDate.split('-');
  if (dateString != "") {
    return parseInt(dateString[0]);
  }
  return 0;
}

function AddDate(billDate, addDays) {

  var strReturnDate = "";
  var dateString = [];
  dateString = billDate.split('-');
  var remainDays_month;
  var nYear = parseInt(dateString[2]);
  var nMonth = parseInt(getMonth(dateString[1]));
  var nDate = parseInt(dateString[0]);
  var remainDays = parseInt(addDays);

  if (remainDays > 0) {
    remainDays_month = DaysOfMonth(nYear, nMonth) - nDate;
    if (remainDays > remainDays_month) {
      remainDays = remainDays - remainDays_month;
      nDate = remainDays;
      if (nMonth < 12) { nMonth = nMonth + 1; }
      else {
        nMonth = 1;
        nYear = nYear + 1;
      };
    }
    else {
      nDate = nDate + remainDays;
      remainDays = 0;
    };
    strReturnDate = nDate + '-' + getStrMonth(nMonth) + '-' + nYear;
  }
  return strReturnDate;
};

function DaysOfMonth(nYear, nMonth) {
  switch (nMonth) {
    case 1:     // January
      return 31; break;
    case 2:     // February
      if ((nYear % 4) == 0) {
        return 29;
      }
      else {
        return 28;
      };
      break;
    case 3:     // March
      return 31; break;
    case 4:     // April
      return 30; break;
    case 5:     // May
      return 31; break;
    case 6:     // June
      return 30; break;
    case 7:     // July
      return 31; break;
    case 8:     // August
      return 31; break;
    case 9:     // September
      return 30; break;
    case 10:     // October
      return 31; break;
    case 11:     // November
      return 30; break;
    case 12:     // December
      return 31; break;
  }
}

function showString(strShow, NOShowingCharacters, NOLimitedCharacters, charMore) {
  //NOShowingCharacters: Number of character that needs to displaying
  //NOLimitedCharacters: Number of character that needs to displaying more after cut of the string
  var strShowTrim = $.trim(strShow);
  var realLen = strShowTrim.length;
  if (realLen <= NOShowingCharacters) {
    var floatShowTrim = parseFloat(strShowTrim);
    if (floatShowTrim < 0) {
      strShowTrim = floatShowTrim.toString().replace('-', '');
      strShowTrim = '(' + strShowTrim + ')';
      return strShowTrim;
    }
    else {
      return strShowTrim;
    }
  } else {
    var floatShowTrim = parseFloat(strShowTrim);
    if (floatShowTrim > 0) {
      strShowTrim = strShowTrim.substr(0, NOShowingCharacters);
      var strMore = '';
      for (var i = 0; i < NOLimitedCharacters; i++)
        strShowTrim = strShowTrim + charMore;
      return strShowTrim;
    } else {

      strShowTrim = strShowTrim.substr(0, NOShowingCharacters);
      var strMore = '';
      for (var i = 0; i < NOLimitedCharacters; i++)
        strShowTrim = strShowTrim + charMore;
      strShowTrim = '(' + strShowTrim.replace('-', '') + ')';
      return strShowTrim;
    }
  }
}

function emptyDropdown(id, textDefault) {
    if (id == 'country') {
        $('#drdArea').empty();
        $('#drdArea').append('<option value="">' + textDefault  + '</option>');
        $('#drdProvince').empty();
        $('#drdProvince').append('<option value="">' + textDefault  + '</option>');
        $('#drdCity').empty();
        $('#drdCity').append('<option value="">' + textDefault  + '</option>');
        $('#drdBranch').empty();
        $('#drdBranch').append('<option value="">' + textDefault  + '</option>');
        $('#drdShop').empty();
        $('#drdShop').append('<option value="">' + textDefault  + '</option>');
    }
    else if (id == 'area') {
        $('#drdProvince').empty();
        $('#drdProvince').append('<option value="">' + textDefault  + '</option>');
        $('#drdCity').empty();
        $('#drdCity').append('<option value="">' + textDefault  + '</option>');
        $('#drdBranch').empty();
        $('#drdBranch').append('<option value="">' + textDefault  + '</option>');
        $('#drdShop').empty();
        $('#drdShop').append('<option value="">' + textDefault  + '</option>');
    }
    else if (id == 'province') {
        $('#drdCity').empty();
        $('#drdCity').append('<option value="">' + textDefault  + '</option>');
        $('#drdBranch').empty();
        $('#drdBranch').append('<option value="">' + textDefault  + '</option>');
        $('#drdShop').empty();
        $('#drdShop').append('<option value="">' + textDefault  + '</option>');
    }
    else if (id == 'city') {
        $('#drdBranch').empty();
        $('#drdBranch').append('<option value="">' + textDefault  + '</option>');
    }
    else if (id == 'branch') {
        $('#drdShop').empty();
        $('#drdShop').append('<option value="">' + textDefault  + '</option>');
    }
    else if (id == 'channel') {
        $('#drdDealer').empty();
        $('#drdDealer').append('<option value="">' + textDefault  + '</option>');
    }
}

Number.prototype.formatMoney = function (c, d, t, f) {
  var n = this,
          c = isNaN(c = Math.abs(c)) ? 2 : c,
          d = d == undefined ? "." : d,
          t = t == undefined ? "," : t,
          s = n < 0 ? "-" : "",
          i = parseInt(n = Math.abs(+n || 0).toFixed(c)) + "",
          j = (j = i.length) > 3 ? j % 3 : 0;
  return s + (j ? i.substr(0, j) + t : "") + i.substr(j).replace(/(\d{3})(?=\d)/g, "$1" + t) + (c ? d + Math.abs(n - i).toFixed(c).slice(2) : "");
};
/**query.multiple.select.js
 * @author zhixin wen <wenzhixin2010@gmail.com>
 * @version 1.1.0
 *
 * http://wenzhixin.net.cn/p/multiple-select/
 */

(function ($) {

    'use strict';

    function MultipleSelect($el, options) {
        var that = this,
            name = $el.attr('name') || options.name || ''

        var originalParentStyle = $el.parent().attr('style') || '';
        $el.parent().hide();
        var elWidth = $el.css("width");
        $el.parent().show().attr('style', originalParentStyle);
        if (elWidth == "0px") { elWidth = $el.outerWidth() + 20 }

        this.$el = $el.hide();
        this.options = options;
        this.$parent = $('<div' + $.map(['class', 'title'], function (att) {
            var attValue = that.$el.attr(att) || '';
            attValue = (att === 'class' ? ('ms-parent' + (attValue ? ' ' : '')) : '') + attValue;
            return attValue ? (' ' + att + '="' + attValue + '"') : '';
        }).join('') + ' />');
        this.$choice = $('<button type="button" class="ms-choice"><span class="placeholder">' +
            options.placeholder + '</span><div></div></button>');
        this.$drop = $('<div class="ms-drop ' + options.position + '"></div>');
        this.$el.after(this.$parent);
        this.$parent.append(this.$choice);
        this.$parent.append(this.$drop);

        if (this.$el.prop('disabled')) {
            this.$choice.addClass('disabled');
        }
        this.$parent.css('width', options.width || elWidth);

        if (!this.options.keepOpen) {
            $('body').click(function (e) {
                if ($(e.target)[0] === that.$choice[0] ||
                    $(e.target).parents('.ms-choice')[0] === that.$choice[0]) {
                    return;
                }
                if (($(e.target)[0] === that.$drop[0] ||
                    $(e.target).parents('.ms-drop')[0] !== that.$drop[0]) &&
                    that.options.isOpen) {
                    that.close();
                }
            });
        }

        this.selectAllName = 'name="selectAll' + name + '"';
        this.selectGroupName = 'name="selectGroup' + name + '"';
        this.selectItemName = 'name="selectItem' + name + '"';
    }

    MultipleSelect.prototype = {
        constructor: MultipleSelect,

        init: function () {
            var that = this;
            if (this.options.filter) {
                this.$drop.append(
                    '<div class="ms-search">' +
                    '<input type="text" autocomplete="off" autocorrect="off" autocapitilize="off" spellcheck="false">' +
                    '</div>'
                );
            }
            var ul = $('<ul></ul>');
            if (this.options.selectAll && !this.options.single) {
                ul.append(
                    '<li class="ms-select-all">' +
                    '<label>' +
                    '<input type="checkbox" ' + this.selectAllName + ' /> ' +
                    this.options.selectAllDelimiter[0] + this.options.selectAllText + this.options.selectAllDelimiter[1] +
                    '</label>' +
                    '</li>'
                );
            }
            $.each(this.$el.children(), function (i, elm) {
                ul.append(that.optionToHtml(i, elm));
            });
            ul.append('<li class="ms-no-results">' + this.options.noMatchesFound + '</li>');
            this.$drop.append(ul);

            this.$drop.find('ul').css('max-height', this.options.maxHeight + 'px');
            this.$drop.find('.multiple').css('width', this.options.multipleWidth + 'px');

            this.$searchInput = this.$drop.find('.ms-search input');
            this.$selectAll = this.$drop.find('input[' + this.selectAllName + ']');
            this.$selectGroups = this.$drop.find('input[' + this.selectGroupName + ']');
            this.$selectItems = this.$drop.find('input[' + this.selectItemName + ']:enabled');
            this.$disableItems = this.$drop.find('input[' + this.selectItemName + ']:disabled');
            this.$noResults = this.$drop.find('.ms-no-results');
            this.events();
            this.updateSelectAll(true);
            this.update(true);

            if (this.options.isOpen) {
                this.open();
            }
        },

        optionToHtml: function (i, elm, group, groupDisabled) {
            var that = this,
                $elm = $(elm),
                multiple = this.options.multiple,
                optAttributesToCopy = ['class', 'title'],
                clss = $.map(optAttributesToCopy, function (att, i) {
                    var isMultiple = att === 'class' && multiple;
                    var attValue = $elm.attr(att) || '';
                    return (isMultiple || attValue) ?
                        (' ' + att + '="' + (isMultiple ? ('multiple' + (attValue ? ' ' : '')) : '') + attValue + '"') :
                        '';
                }).join(''),
                disabled,
                type = this.options.single ? 'radio' : 'checkbox';

            if ($elm.is('option')) {
                var value = $elm.val(),
                    text = that.options.textTemplate($elm),
                    selected = $elm.prop('selected'),
                    style = this.options.styler(value) ? ' style="' + this.options.styler(value) + '"' : '';

                disabled = groupDisabled || $elm.prop('disabled');
                if ((this.options.blockSeparator > "") && (this.options.blockSeparator == $elm.val())) {
                    var li = $(
                        '<li' + clss + style + '>',
                        '<label class="' + this.options.blockSeparator + (disabled ? 'disabled' : '') + '">',
                        '</label>',
                        '</li>'
                    );
                    li.find('label').append(document.createTextNode(text));
                    return li;
                } else {
                    var li = $(
                        '<li' + clss + style + '>' +
                        '<label' + (disabled ? ' class="disabled"' : '') + '>' +
                        '<input type="' + type + '" ' + this.selectItemName +
                            (selected ? ' checked="checked"' : '') +
                            (disabled ? ' disabled="disabled"' : '') +
                            (group ? ' data-group="' + group + '"' : '') +
                            '/> ' +
                        '</label>' +
                        '</li>');
                    li.find('input').val(value);
                    li.find('label').append(document.createTextNode(text));
                    return li;
                }
            } else if (!group && $elm.is('optgroup')) {
                var _group = 'group_' + i,
                    label = $elm.attr('label');

                disabled = $elm.prop('disabled');
                var group = $('<div/>');
                group.append(
                    '<li class="group">' +
                    '<label class="optgroup' + (disabled ? ' disabled' : '') + '" data-group="' + _group + '">' +
                    (this.options.hideOptgroupCheckboxes ? '' : '<input type="checkbox" ' + this.selectGroupName +
                        (disabled ? ' disabled="disabled"' : '') + ' /> ') +
                    label +
                    '</label>' +
                    '</li>');
                li.find('label').append(document.createTextNode(text));
                $.each($elm.children(), function (i, elm) {
                    group.append(that.optionToHtml(i, elm, _group, disabled));
                });
                return group.html();
            }
        },

        events: function () {
            var that = this;

            function toggleOpen(e) {
                e.preventDefault();
                that[that.options.isOpen ? 'close' : 'open']();
            }

            var label = this.$el.parent().closest('label')[0] || $('label[for=' + this.$el.attr('id').split(':').join('\\:') + ']')[0];

            if (label) {
                $(label).off('click').on('click', function (e) {
                    if (e.target.nodeName.toLowerCase() !== 'label' || e.target !== this) {
                        return;
                    }
                    toggleOpen(e);
                    if (!that.options.filter || !that.options.isOpen) {
                        that.focus();
                    }
                    e.stopPropagation(); // Causes lost focus otherwise
                });
            }
            this.$choice.off('click').on('click', toggleOpen)
                .off('focus').on('focus', this.options.onFocus)
                .off('blur').on('blur', this.options.onBlur);

            this.$parent.off('keydown').on('keydown', function (e) {
                switch (e.which) {
                    case 27: // esc key
                        that.close();
                        that.$choice.focus();
                        break;
                }
            });
            this.$searchInput.off('keydown').on('keydown', function (e) {
                if (e.keyCode === 9 && e.shiftKey) { // Ensure shift-tab causes lost focus from filter as with clicking away
                    that.close();
                }
            }).off('keyup').on('keyup', function (e) {
                if (that.options.filterAcceptOnEnter &&
                    (e.which === 13 || e.which == 32) && // enter or space
                    that.$searchInput.val() // Avoid selecting/deselecting if no choices made
                    ) {
                    that.$selectAll.click();
                    that.close();
                    that.focus();
                    return;
                }
                that.filter();
            });
            this.$selectAll.off('click').on('click', function () {
                var checked = $(this).prop('checked'),
                    $items = that.$selectItems.filter(':visible');
                if ($items.length === that.$selectItems.length) {
                    that[checked ? 'checkAll' : 'uncheckAll']();
                } else { // when the filter option is true
                    that.$selectGroups.prop('checked', checked);
                    $items.prop('checked', checked);
                    that.options[checked ? 'onCheckAll' : 'onUncheckAll']();
                    that.update();
                }
            });
            this.$selectGroups.off('click').on('click', function () {
                var group = $(this).parent().attr('data-group'),
                    $items = that.$selectItems.filter(':visible'),
                    $children = $items.filter('[data-group="' + group + '"]'),
                    checked = $children.length !== $children.filter(':checked').length;
                $children.prop('checked', checked);
                that.updateSelectAll();
                that.update();
                that.options.onOptgroupClick({
                    label: $(this).parent().text(),
                    checked: checked,
                    children: $children.get()
                });
            });
            this.$selectItems.off('click').on('click', function () {
                that.updateSelectAll();
                that.update();
                that.updateOptGroupSelect();
                that.options.onClick({
                    label: $(this).parent().text(),
                    value: $(this).val(),
                    checked: $(this).prop('checked')
                });

                if (that.options.single && that.options.isOpen && !that.options.keepOpen) {
                    that.close();
                }
            });
        },

        open: function () {
            if (this.$choice.hasClass('disabled')) {
                return;
            }
            this.options.isOpen = true;
            this.$choice.find('>div').addClass('open');
            this.$drop.show();

            // fix filter bug: no results show
            this.$selectAll.parent().show();
            this.$noResults.hide();

            // Fix #77: 'All selected' when no options
            if (this.$el.children().length === 0) {
                this.$selectAll.parent().hide();
                this.$noResults.show();
            }

            if (this.options.container) {
                var offset = this.$drop.offset();
                this.$drop.appendTo($(this.options.container));
                this.$drop.offset({ top: offset.top, left: offset.left });
            }
            if (this.options.filter) {
                this.$searchInput.val('');
                this.$searchInput.focus();
                this.filter();
            }
            this.options.onOpen();
        },

        close: function () {
            this.options.isOpen = false;
            this.$choice.find('>div').removeClass('open');
            this.$drop.hide();
            if (this.options.container) {
                this.$parent.append(this.$drop);
                this.$drop.css({
                    'top': 'auto',
                    'left': 'auto'
                });
            }
            this.options.onClose();
        },

        update: function (isInit) {
            var selects = this.getSelects(),
                $span = this.$choice.find('>span');

            if (selects.length === 0) {
                $span.addClass('placeholder').html(this.options.placeholder);
            } else if (this.options.countSelected && selects.length < this.options.minimumCountSelected) {
                $span.removeClass('placeholder').text(
                    (this.options.displayValues ? selects : this.getSelects('text'))
                        .join(this.options.delimiter));
            } else if (this.options.allSelected &&
                selects.length === this.$selectItems.length + this.$disableItems.length) {
                $span.removeClass('placeholder').html(this.options.allSelected);
            } else if ((this.options.countSelected || this.options.etcaetera) && selects.length > this.options.minimumCountSelected) {
                if (this.options.etcaetera) {
                    $span.removeClass('placeholder').text((this.options.displayValues ? selects : this.getSelects('text').slice(0, this.options.minimumCountSelected)).join(this.options.delimiter) + '...');
                }
                else {
                    $span.removeClass('placeholder').html(this.options.countSelected
                        .replace('#', selects.length)
                        .replace('%', this.$selectItems.length + this.$disableItems.length));
                }
            } else {
                $span.removeClass('placeholder').text(
                    (this.options.displayValues ? selects : this.getSelects('text'))
                        .join(this.options.delimiter));
            }
            if (this.options.addTitle)
                $span.prop('title', this.getSelects('text'));

            // set selects to select
            this.$el.val(this.getSelects());

            // add selected class to selected li
            this.$drop.find('li').removeClass('selected');
            this.$drop.find('input[' + this.selectItemName + ']:checked').each(function () {
                $(this).parents('li').first().addClass('selected');
            });

            // trigger <select> change event
            if (!isInit) {
                this.$el.trigger('change');
            }
        },

        updateSelectAll: function (Init) {
            var $items = this.$selectItems;
            if (!Init) { $items = $items.filter(':visible'); }
            this.$selectAll.prop('checked', $items.length &&
                $items.length === $items.filter(':checked').length);
            if (this.$selectAll.prop('checked')) {
                this.options.onCheckAll();
            }
        },

        updateOptGroupSelect: function () {
            var $items = this.$selectItems.filter(':visible');
            $.each(this.$selectGroups, function (i, val) {
                var group = $(val).parent().attr('data-group'),
                    $children = $items.filter('[data-group="' + group + '"]');
                $(val).prop('checked', $children.length &&
                    $children.length === $children.filter(':checked').length);
            });
        },

        //value or text, default: 'value'
        getSelects: function (type) {
            var that = this,
                texts = [],
                values = [];
            this.$drop.find('input[' + this.selectItemName + ']:checked').each(function () {
                texts.push($(this).parents('li').first().text());
                values.push($(this).val());
            });

            if (type === 'text' && this.$selectGroups.length) {
                texts = [];
                this.$selectGroups.each(function () {
                    var html = [],
                        text = $.trim($(this).parent().text()),
                        group = $(this).parent().data('group'),
                        $children = that.$drop.find('[' + that.selectItemName + '][data-group="' + group + '"]'),
                        $selected = $children.filter(':checked');

                    if ($selected.length === 0) {
                        return;
                    }

                    html.push('[');
                    html.push(text);
                    if ($children.length > $selected.length) {
                        var list = [];
                        $selected.each(function () {
                            list.push($(this).parent().text());
                        });
                        html.push(': ' + list.join(', '));
                    }
                    html.push(']');
                    texts.push(html.join(''));
                });
            }
            return type === 'text' ? texts : values;
        },

        setSelects: function (values) {
            var that = this;
            this.$selectItems.prop('checked', false);
            $.each(values, function (i, value) {
                that.$selectItems.filter('[value="' + value + '"]').prop('checked', true);
            });
            this.$selectAll.prop('checked', this.$selectItems.length ===
                this.$selectItems.filter(':checked').length);
            this.update();
        },

        enable: function () {
            this.$choice.removeClass('disabled');
        },

        disable: function () {
            this.$choice.addClass('disabled');
        },

        checkAll: function () {
            this.$selectItems.prop('checked', true);
            this.$selectGroups.prop('checked', true);
            this.$selectAll.prop('checked', true);
            this.update();
            this.options.onCheckAll();
        },

        uncheckAll: function () {
            this.$selectItems.prop('checked', false);
            this.$selectGroups.prop('checked', false);
            this.$selectAll.prop('checked', false);
            this.update();
            this.options.onUncheckAll();
        },

        focus: function () {
            this.$choice.focus();
            this.options.onFocus();
        },

        blur: function () {
            this.$choice.blur();
            this.options.onBlur();
        },

        refresh: function () {
            this.init();
        },

        filter: function () {
            var that = this,
                text = $.trim(this.$searchInput.val()).toLowerCase();
            if (text.length === 0) {
                this.$selectItems.parent().show();
                this.$disableItems.parent().show();
                this.$selectGroups.parent().show();
            } else {
                this.$selectItems.each(function () {
                    var $parent = $(this).parent();
                    $parent[$parent.text().toLowerCase().indexOf(text) < 0 ? 'hide' : 'show']();
                });
                this.$disableItems.parent().hide();
                this.$selectGroups.each(function () {
                    var $parent = $(this).parent();
                    var group = $parent.attr('data-group'),
                        $items = that.$selectItems.filter(':visible');
                    $parent[$items.filter('[data-group="' + group + '"]').length === 0 ? 'hide' : 'show']();
                });

                //Check if no matches found
                if (this.$selectItems.filter(':visible').length) {
                    this.$selectAll.parent().show();
                    this.$noResults.hide();
                } else {
                    this.$selectAll.parent().hide();
                    this.$noResults.show();
                }
            }
            this.updateOptGroupSelect();
            this.updateSelectAll();
        }
    };

    $.fn.multipleSelect = function () {
        var option = arguments[0],
            args = arguments,

            value,
            allowedMethods = [
                'getSelects', 'setSelects',
                'enable', 'disable',
                'checkAll', 'uncheckAll',
                'focus', 'blur',
                'refresh', 'close'
            ];

        this.each(function () {
            var $this = $(this),
                data = $this.data('multipleSelect'),
                options = $.extend({}, $.fn.multipleSelect.defaults,
                    $this.data(), typeof option === 'object' && option);

            if (!data) {
                data = new MultipleSelect($this, options);
                $this.data('multipleSelect', data);
            }

            if (typeof option === 'string') {
                if ($.inArray(option, allowedMethods) < 0) {
                    throw "Unknown method: " + option;
                }
                value = data[option](args[1]);
            } else {
                data.init();
                if (args[1]) {
                    value = data[args[1]].apply(data, [].slice.call(args, 2));
                }
            }
        });

        return value ? value : this;
    };

    $.fn.multipleSelect.defaults = {
        name: '',
        isOpen: false,
        placeholder: '',
        selectAll: true,
        selectAllText: 'Select all',
        selectAllDelimiter: ['[', ']'],
        allSelected: 'All selected',
        minimumCountSelected: 3,
        countSelected: '# of % selected',
        noMatchesFound: 'No matches found',
        multiple: false,
        multipleWidth: 80,
        single: false,
        filter: false,
        width: undefined,
        maxHeight: 250,
        container: null,
        position: 'bottom',
        keepOpen: false,
        blockSeparator: '',
        displayValues: false,
        delimiter: ', ',
        addTitle: false,

        styler: function () {
            return false;
        },
        textTemplate: function ($elm) {
            return $elm.text();
        },

        onOpen: function () {
            return false;
        },
        onClose: function () {
            return false;
        },
        onCheckAll: function () {
            return false;
        },
        onUncheckAll: function () {
            return false;
        },
        onFocus: function () {
            return false;
        },
        onBlur: function () {
            return false;
        },
        onOptgroupClick: function () {
            return false;
        },
        onClick: function () {
            return false;
        }
    };
})(jQuery);