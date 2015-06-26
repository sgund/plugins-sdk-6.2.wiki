##Hide failure message
Liferay outputs failure as soon as error message is not empty, even if there is no failure...

`<script>$(".portlet-msg-error:contains('Your request failed to complete.')").hide();</script>`

##Toggle AUI Field within Liferay Panel with jQuery 

The generated html of checkbox ist named 'mynameCheckbox', but the value of the checkbox ist stored in an seperate tag named 'myname'.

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

`<liferay-ui:panel title="Server Preset Configuration" collapsible="true" id="serverTemplates"`
		    	`defaultState="open"`
		    	`extended="<%= false %>"`
		    	`persistState="<%= true %>">`
				`<aui:form action="<%= updateServerTemplateEntryURL %>" name="<portlet:namespace />fm" inlineLabel="true">`
			    `<aui:fieldset column="true">`
			    	`<aui:input label="Use Device Specific Templates" type="checkbox" name="deviceSpecific"></aui:input>`
			    `</aui:fieldset>`
			    `<div id="<portlet:namespace />serverFieldsDefault" >`
				    `<aui:fieldset column="true">`
						`<aui:input label="Template Name" name="name" required="true" inlineField="true"></aui:input>`
				        `<aui:input label="Prefix" name="prefixURL" inlineField="true"></aui:input>`
				        `<aui:input label="Suffix" name="suffixURL" inlineField="true"></aui:input>`
				        `<aui:input label="Extension" name="secExt" inlineField="true"></aui:input>`
				        `<aui:input name='type' type='hidden' inlineField="true" value='0'/>`
				        `<aui:input name='serverTemplateId' type='hidden' inlineField="true" value='<%= ParamUtil.getString(renderRequest, "serverTemplateId") %>'/>`
				        `<aui:input label="URL Template String" required="true" name="templateURL"></aui:input>`
				    `</aui:fieldset>`
			    `</div>`
			    `<div id="<portlet:namespace />serverFieldsAndroid" style="display: none">`
			    `<aui:fieldset column="true">`
				        `<aui:input label="Prefix" name="prefixURL" inlineField="true"></aui:input>`
				        `<aui:input label="Suffix" name="suffixURL" inlineField="true"></aui:input>`
				        `<aui:input label="Extension" name="secExt" inlineField="true"></aui:input>`
				        `<aui:input name='type' type='hidden' inlineField="true" value='0'/>`
				        `<aui:input name='serverTemplateId' type='hidden' inlineField="true" value='<%= ParamUtil.getString(renderRequest, "serverTemplateId") %>'/>`
				        `<aui:input label="URL Template String" required="false" name="templateURL"></aui:input>`
				    `</aui:fieldset>`
			    `</div>`
		 	  `<div id="<portlet:namespace />serverFieldsIOS" style="display: none">`
				    `<aui:fieldset column="true">`
				        `<aui:input label="Prefix" name="prefixURL" inlineField="true"></aui:input>`
				        `<aui:input label="Suffix" name="suffixURL" inlineField="true"></aui:input>`
				        `<aui:input label="Extension" name="secExt" inlineField="true"></aui:input>`
				        `<aui:input name='type' type='hidden' inlineField="true" value='0'/>`
				        `<aui:input name='serverTemplateId' type='hidden' inlineField="true" value='<%= ParamUtil.getString(renderRequest, "serverTemplateId") %>'/>`
				        `<aui:input label="URL Template String" required="false" name="templateURL"></aui:input>`
			    `</aui:fieldset>`
			    `</div>`
		 	    `<aui:fieldset column="true">`
		 	    `</aui:fieldset>`
		 	    `<aui:button-row>`
		 	    	`<aui:button type="submit"></aui:button>`
					`<aui:button type="cancel" onClick="<%= viewURL.toString() %>"></aui:button>`
			    `</aui:button-row>`
`</aui:form>`
`</liferay-ui:panel>`