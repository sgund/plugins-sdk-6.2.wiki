##Hide failure message

`<script>$(".portlet-msg-error:contains('Your request failed to complete.')").hide();</script>`

##Toggle AUI with jQuery 
`<script type="text/javascript">`
	`function toggleDevices() {`
	    	`if($("#<portlet:namespace/>deviceSpecific").val() != "false") {`
	    		`$("#<portlet:namespace />serverFieldsAndroid").show();`
    		        `$("#<portlet:namespace />serverFieldsIOS").show();`
	    	`}`
	    	`else{`
	    		`$("#<portlet:namespace />serverFieldsAndroid").hide();`
	    		`$("#<portlet:namespace />serverFieldsIOS").hide();`
	    	`}`
	`}`
	`$(document).ready(function() {`
			`$("#<portlet:namespace/>deviceSpecificCheckbox").change(toggleDevices);   // when the input changes`
			`toggleDevices(); // when the page is loaded`
	`});`
`</script>`


