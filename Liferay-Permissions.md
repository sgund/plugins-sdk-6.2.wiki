PermissionChecker 

`<c:choose>`
	`<c:when test="<%= permissionChecker.hasPermission(groupId, name, primKey, actionId) %>">`
		`Yes`
	`</c:when>`
	`<c:otherwise>`
		`No`
	`</c:otherwise>`
`</c:choose>`

groupId: Defines Scope... Actually not needed for l2g because we only have one scope and one company (can be retireveved 

name: 
portlet-name like defined in portlet.xml refers to configuration settings shown on top of portlet
