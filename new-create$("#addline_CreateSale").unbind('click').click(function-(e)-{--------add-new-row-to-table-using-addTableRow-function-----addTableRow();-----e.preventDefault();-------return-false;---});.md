function addTableRow() {
  var $tr = jQuery('div#form_body table#tblSaleDetail').find("tbody tr:last").clone(true);
  $tr.find("input,select").val('');
  jQuery('table#tblSaleDetail').find("tbody tr:last").after($tr);
  //$('.goodchange', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  //$('.description', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  //$('.qty', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  //$('.unitprice', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  //$('.miniminePrice', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  //$('.disc', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  //$('.amount', jQuery('table#tblSaleDetail').find("tbody tr:last")).val("");
  CalSubTotal();
  CalTax();
  CalTotal();
};


// jQuery.Event is based on DOM3 Events as specified by the ECMAScript Language Binding
// http://www.w3.org/TR/2003/WD-DOM-Level-3-Events-20030331/ecma-script-binding.html
jQuery.Event.prototype = {
	preventDefault: function() {
		this.isDefaultPrevented = returnTrue;

		var e = this.originalEvent;
		if ( !e ) {
			return;
		}

		// if preventDefault exists run it on the original event
		if ( e.preventDefault ) {
			e.preventDefault();

		// otherwise set the returnValue property of the original event to false (IE)
		} else {
			e.returnValue = false;
		}
	},
	stopPropagation: function() {
		this.isPropagationStopped = returnTrue;

		var e = this.originalEvent;
		if ( !e ) {
			return;
		}
		// if stopPropagation exists run it on the original event
		if ( e.stopPropagation ) {
			e.stopPropagation();
		}
		// otherwise set the cancelBubble property of the original event to true (IE)
		e.cancelBubble = true;
	},
	stopImmediatePropagation: function() {
		this.isImmediatePropagationStopped = returnTrue;
		this.stopPropagation();
	},
	isDefaultPrevented: returnFalse,
	isPropagationStopped: returnFalse,
	isImmediatePropagationStopped: returnFalse
};