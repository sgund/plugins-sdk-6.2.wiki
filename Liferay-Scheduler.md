## Job Scheduling in Java

There are several task which should be perfomed on a regular basis, but rather at a given time or date insteadt of a preset interval.

This capability is generally expected as standard in web applications, as unix servers are generally configured to run cron. Unfortuantely invoking execution of java code within an apllication server is not as straightforward as using cron to perform simple script execution.

Java itself is still not bundled with a fixed time scheduling extensions, which is why third party engines like https://www.quartz-scheduler.org/ are widely accepted as substitute for lacking real "cron" functionality within Java apllications.

Liferay 6.2 is delivered with built in quartz scheduling engine, which can be configured in liferay-portlet.xml and provides a clustering ready job scheduler, with base features and compatibility to liferay's portlet environment. However ist is not preconfigured to be managed dynamically, i.e. scheduling and unscheduling jobs is tied to portlet deploy and undeployment. 

## Basic Liferay Scheduling Job

For basic cron job functionality Liferay Scheduling is perfectly sufficient. On clustered mashines, scheduling can simply switched off in portal properties so the execution is performed by a single master.

Simply place and adjust the following into your portlets liferay-portlet.xml section. 

`   	 	<scheduler-entry> `  
   	 	    `<scheduler-description>`  
      		`This scheduler sends repeated messages that are listend to by de.uhh.l2g.plugins.util.SchedulerListener` 
  		 	`</scheduler-description> `  
  			`<scheduler-event-listener-class>de.uhh.l2g.plugins.util.SchedulerListener</scheduler-event-listener-class>  `  
         		`<trigger>  `  
         			`<cron>  `  
         			  `<cron-trigger-value>0 * * * * ?</cron-trigger-value>  `  
         			`</cron>  `  
 			`</trigger>   `  
   		`</scheduler-entry> `   


