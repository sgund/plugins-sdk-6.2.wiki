## PermissionChecker 

`<c:choose>`
	`<c:when test="<%= permissionChecker.hasPermission(groupId, name, primKey, actionId) %>">`
		`Yes`
	`</c:when>`
	`<c:otherwise>`
		`No`
	`</c:otherwise>`
`</c:choose>`

### groupId: 

Defines Site Scope... Actually a constant for l2g because we only have one scope and one company 

### name, primKey: 

**On Portlet Level:**
For given <portlet-resource> with portlet-name like defined in portlet.xml, refers to configuration settings shown on top of portlet, e.g. "lg-admin-institution-management"
BUT, 'name' is "lgadmininstitutionmanagement_WAR_lecture2goportlet"

### On Model level:
For given Model <model-resource>


