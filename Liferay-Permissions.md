##General

Liferay Permission are granted from most general to individual (range dimension), most power to least power (adminstrative dimension) and can't be revoked/denied:
- To get the most fine grained permission stucture, all entities have to be added through liferay Resource System (this could be done systematically on migration)
- Without adding individual Instances to the Resource System when added to the database, Group Scope on Entity Level is the most Detail achievable
- Adjustment of Permissions on site(group) Scope is most comfortable because the can be toggled in frontend
- Programtically add permission on model layer will overide individual instance permissions
- When opening Permissions to be managed on group scope, by non-control panel users, you can only disallow granting permission to guest or removing permission to users, but not other way round
i.e. Removing global permission, disallowing checkbox of non granted permission for Roles

## PermissionChecker 

http://www.liferay.com/de/web/mohit.soni/blog/-/blogs/deep-dive-in-roles-and-permissions

`<c:choose>`  
	`<c:when test="<%= permissionChecker.hasPermission(groupId, name, primKey, actionId) %>">`  
		`Yes`  
	`</c:when>`  
	`<c:otherwise>`  
		`No`  
	`</c:otherwise>`  
`</c:choose>`  

### Notes:
- Old Actions/Permission Configuration entries are not removed from Database automatically
- To fully rebuild the RessourceAction and ResourcePermissions, liferay hast to be started twice after dropping the corrsponding DB Tables and then clear cookies if liferay fails to match owner permission to stored browser session.

### groupId: 

Defines Site Scope... Actually a constant for l2g because we only have one scope and one company   
long groupId = scopeGroupId;  
long groupId = themeDisplay.getLayout().getGroupId();

In Backend: long groupId = serviceContext.getScopeGroupId();

Actually even though there is only one company, ScopeGroup Id is indeed not neccesassarily the group associated with this company (global) but rather defaults to "guest" group.

In cases neither ThemeDisplay nor ServiceContects nor Request are available, group can be called by name: 

`Group guestGroup = GroupLocalServiceUtil.getGroup(u.getCompanyId(), GroupConstants.GUEST);`
`long guestGroupId = guestGroup.getGroupId();`

This only works if site/group can be conidered as constant.

### name, primKey: 

**On Portlet Level:**
For given <portlet-resource> with portlet-name like defined in portlet.xml, refers to configuration settings shown on top of portlet, e.g. "lg-admin-institution-management"
BUT, 'name' is "lgadmininstitutionmanagement_WAR_lecture2goportlet"

This changes settings for individual portlet instance:  
String name = portletDisplay.getRootPortletId();  
String primKey = portletDisplay.getResourcePK(); 

Configurtaion in Backend sets Permissions on company level and overides individual settings. 

### On Model Resource:
For given Model <model-resource>

### On individual Resource

Only applicable if individual Resources are added and there are no Group/Company Permissions overriding individual settings

`<%--Permission for setting permissions regarding concrete entity --%>`
`Entity Permissions:`
		`<liferay-security:permissionsURL`
	    `modelResource="<%= Entity.class.getName() %>"`
	    `modelResourceDescription="<%= entity.getName() %>"`
	    `resourcePrimKey="<%= String.valueOf(entityId) %>"`
	    `var="rootentitypermissionsURL" />`

	`<liferay-ui:icon image="permissions" url="<%= entitypermissionsURL %>" />`

### On Portlet:
For given Portlet or Prtlet Instance <portlet-resource> (those permssions are shown in frontend configuration tool)
### On Layout:
??? (defines who can view menu items & co) 

A portlet does not know intrinsically where it is placed. Thus a portlet can only manipulate/affect its contenxt when knowing its context or hardcodeing at least parts of the group,user,portlet dynamics.
