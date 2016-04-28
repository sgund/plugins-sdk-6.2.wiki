## Job Scheduling in Java

There are several task which should be perfomed on a regular basis, but rather at a given time or date insteadt of a preset interval.

This capability is generally expected as standard in web applications, as unix servers are generally configured to run cron. Unfortuantely invoking execution of java code within an apllication server is not as straightforward as using cron to perform simple script execution.

Java itself is still not bundled with a fixed time scheduling extensions, which is why third party engines like https://www.quartz-scheduler.org/ are widely accepted as substitute for lacking real "cron" functionality within Java apllications (e.g. Spring and Quartz https://docs.spring.io/spring/docs/current/spring-framework-reference/html/scheduling.html#scheduling-quartz).

Liferay 6.2 is delivered with built in quartz scheduling engine, which can be configured in liferay-portlet.xml and provides a clustering ready job scheduler, with base features and compatibility to liferay's portlet environment. However ist is not preconfigured to be managed dynamically, i.e. scheduling and unscheduling jobs is tied to portlet deploy and undeployment. 

## Basic Liferay Scheduling Job

For basic cron job functionality Liferay Scheduling shows itself perfectly sufficient. On clustered machines, scheduling can simply be switched off in portal properties so the execution is performed by a single master. An "untouched" Liferay Scheduler shuts down automatically on server stop and redeployment and can simply be repaired by redeploy/ server restart.

You only need to create one class per basic liferay job, which extends MessageListener and implemnts its receive(Message m) method. In the following example it is called SchedulerListner and located within lecture2go util directory.

Simply adjust class and cron setting, and place the following into the appropriate position in your portlets liferay-portlet.xml section (Liferay IDE will show an error if you placed it wrong according to dtd). 

> `   	 	<scheduler-entry> `  
>    	 	    `<scheduler-description>`  
>       		`This scheduler sends repeated messages that are listend to by de.uhh.l2g.plugins.util.SchedulerListener` 
>   		 	`</scheduler-description> `  
>   			`<scheduler-event-listener-class>de.uhh.l2g.plugins.util.SchedulerListener</scheduler-event-listener-class>  `  
>          		`<trigger>  `  
>          			`<cron>  `  
>          			  `<cron-trigger-value>0 * * * * ?</cron-trigger-value>  `  
>          			`</cron>  `  
>  			`</trigger>   `  
>    		`</scheduler-entry> `   

`<scheduler-event-listener-class>`: Fully Qualified Name of the Class that will execute the Jobs  
`<cron-trigger-value>`: Cron Setting like in Crontable (mostly compatible with standard cron formatting)

Now fill your MessageListners receive(Message m) method with your task logic (you practically do not need the content of Message m at all, except for debugging/monitoring). 

Now you are done! Your job should be running happily ever after, as long as you don't touch its configruation setting from within liferay.

For personal use and testing you can grab and install (put the downloaded file in tomcat's deploy directory) Backend Thread Managaing/Monitoring Tool (https://www.liferay.com/de/marketplace/-/mp/application/35025281), which allows basic operations on Liferay Schedulers (Source is also available). Be aware taht the tool will break liferay's sheduling logic to some extent though.

## Using th ThreadManager

Thread Manager will automtaically try to fetch all Jobs registered in liferay-portlet.xml for Portlet Thread Management and List them.

The Portlet uses ClassLoader to register the Scheduler, MessageBus and Message Consumer. By default Liferay adds Quartz Jobs with JobName and Group being equal to the Listenr's Class fully qualified Name ans StorageType.MEMORY_CLUSTERED. The ClassName is passed as prameter to the Thread Manager Actions. 

To Use the PortletScheduler your Listner must be ins the same package and extend Class PortletScheduler and implement MessagListener. Quartz assumes unique Identification by Job,Group,StorageType, which is after Liferay's defaults, the unique Name of MessageListnerClass.

Currently Thread Management supports Pause/Resume of Threads registered in liferay-portlet.xml and a remove All() function that shutsDown and deletes all Schedulers associated within the Package as PortletScheduler. Other SchedulerEngingeHelperUtil Methods do work with some restrictions. 

In order to make Jobs dynamically configurable through interface, one would further need to add a Database Entity for storing the Trigger values (check if StoraType.PERSITANT does the job) and overwrite the config ones on portlet deploy (init()).  

## Manipulating Liferay configured Jobs

Although Liferay provides an interface for its Scheduling Engine called SchedulerEngineHelperUtil (https://docs.liferay.com/portal/6.2/javadocs-all/com/liferay/portal/kernel/scheduler/SchedulerEngineHelperUtil.html) it follows some sort of "all or nothing" approach. Using it the way proposed within Tutorials and Liferay Support forums will most certainly break your initial job configuration. So be aware of the following nasty glitches and "features":

### Bug: SchedulerEngineHelperUtil.scheduler(Trigger,.... does not properly register Listener to MessageBus
It does not work to use SchedulerEngineHelperUtil.(un)schedule() with SchedulerResponse argument from SchedulerEngineHelperUtil.getScheduledJobs(). Fetch your SchedulerEntry from portlet.getSchedulerEntries()! 

However this should actually not be  an issue:

		message.put(
			SchedulerEngine.MESSAGE_LISTENER_CLASS_NAME,
			schedulerEntry.getEventListenerClass());
		message.put(SchedulerEngine.PORTLET_ID, portletId);

Theoretically adding these Keys to your message and constantly using DestinationNames.SCHEDULER_DISPATCH should provide all of the configuration needed from SchedulerEntry... see com.liferay.portal.kernel.scheduler.SchedulerEngineHelper.schedule(SchedulerEntry, StorageType, String, int)

Symptom:
ListenerClass is not registered allthough the Quartz job is running. However registering MessgeListener manually will register your Class to all Schedulers on DESTIATION. Assembling the same Trigger and Message Information into a SchedulerEntry works fine though.

### Bug: on unregister() Portlet, Liferay does not correctly clean it's Scheduler Memory for unscheduled jobs 

If an Scheduler is allready uscheduled, Quartz will throw and SchedulerException, saying that it can't perform the action twice. Liferay doe not properly handle the exception, but aborts shutting down Schedulers, especially deleting uscheduled schedulers from internal Memory (unfortuantely, we lose our Timing information here). Solving this thoroughly would require to overide Liferay's deployment methods. 

Symptom: Unscheduled schedulers stack up in internal Memory, causing muliple threads beeing started after redeploy.

### Feature: Liferay supports multiple Schedulers for same MessageListener Class, that means distinct Cron Trigger for the same Job in Quartz

Combined with the glitches above, this feature makes Liferay SchedulerEntries logically incompatible with Quartz Job Identification. Combined with the "Bugs" above, this especially means we can't keep our cronText in Memory, because we have to remove duplicates as soon as possible.

Symptom: Liferay won't check for duplicates on deploy().

## Details about Scheduler handling...

Liferay Job Handling is closely tied to MessageBus (https://dev.liferay.com/develop/tutorials/-/knowledge_base/6-2/liferays-message-bus-system) which generally is not meant to support message distribution to single "consumers" (a concrete ListnerClass or Instance thereof) all registered to the same Listner "destination". Your "basic" liferay job is uniquely identified by the class instance used on portlet deployment. 

Observation: Simple use of SchedulerEngineHelperUtil.unschedule(SchedulerResponse,...) and schedule(SchedulerResponse,...) , will unregister your MessageListener but not register it correctly to a new instance of your MessageListener. Manually registering however will register your class to all Schedulers on same destination. Rescheduling to a new unique destination, will route your messages correctly but a copy of the original scheduler thread will keep on firing and fail to be destroyed eventually, stacking up duplicate threads with each deploy.

So there basically seem to be only two approaches to work with Liferay Scheduler configuration, either transfer all of your scheduling behavior to one unique "destination" working around the destination to customer routing issue while destroying liferay configured threads, or try match the originally bound Listener Instance of your portlet. Otherwise you would have to retreat to implementing most of the SchedulerEngines behaviour by yourself, independent from portlet configuration.

The above marketplace scheduler mangemenent tool, will use the new destiantion workaround, hence detaching your scheduler form its orignial messaging path. Thereafter you can't put it back to its original state, risking unexpected behaviour on unrgister and shutdown events. Like for example QuartzSchedulerEngine would search for its original source and try "unscheduling" an already removed job.  

When Liferay scheduler configuration is used, Scheduler Messages are automatically preprocessed and blocked to only match individual receivers, depending on SchedulerEngine.RECEIVER_KEY. This preprocessing is happening behind the scenes, like within SchedulerEventMessageListenerWrapper where Messages on DestinationNames.Scheduler_Dispatch (Liferay/Scheduler_Dispatch) destination are handled separately. This filtering happens silently and does not output exception when RECEIVER_KEY is left out. 

Liferay explains the malfunction of Listener registration by missmatch of instances invoked by ClassLoader, whereas it is practically unfeasable to grab the original loading instance. Another unituitive characteristc of liferay scheduler response messages is, that even though Message comes with getters and setters for Destination, JobName and so on, real information is put into values() Array of a Message. When building a message from liferay response these values have to be copied twice, so they are also available as (Key,Value) pair without reading value Array.

However no matter how the message and listener are prepared, schedule does not seem to reinvoke the Listener in the correct way. None of the suggestions on Stackoverflow/Liferay Support Forums (like switching destination,  putting ID/ReceiverKey into message, adjusting Trigger fire Time, seems to pass the correct information). I suspect this is a bug in Liferay, as all of this works fine when using schedule(SchedulerEntry,...) although the SchedulerEntry does not pass additional information to the method.

## Solution...

Actually semi-permanent Storage of Schedulers in Liferay is the key Issue here.

Whilst most of the tutorials describe working with Liferay's SchedulerEngine (essentially Quarz Scheduler), there is also Liferay's cluster storage mechanism that needs to be adressed when manipulating Jobs, that are invoked viea portlet config. Ineed while SchedulerEngine identifies job (SchedulerResponse) uniquely by name, group and storage type, uniquenes is not assured in SchedulerEntry List.

This means, on deploy Liferay adds Schedulers to SchedulerEntry List, without checking for duplicates.
On unregister the Schedulers in the List are unscheduled (which also triggers removal from List), but only when they have not been unscheduled allready. Otherwise uscheduling fails, hence also removal from List is skipped, the Scheduler remains in Memory.
Result: The Scheduler is scheduled multiple Times.
	 
TODO: Remove duplicates from List beforey the can be scheduled, or correctly remove allready unscheduled Entries

Liferay handling on unregister in HotDeploylistener.java:

		if (PropsValues.SCHEDULER_ENABLED) {
			List<SchedulerEntry> schedulerEntries =
				portlet.getSchedulerEntries();

			if ((schedulerEntries != null) && !schedulerEntries.isEmpty()) {
				for (SchedulerEntry schedulerEntry : schedulerEntries) {
					SchedulerEngineHelperUtil.unschedule(
						schedulerEntry, StorageType.MEMORY_CLUSTERED);
				}
			}
		}

Liferay handling on init in PortletBagFactory.java:

		for (SchedulerEntry schedulerEntry : schedulerEntries) {
			initScheduler(schedulerEntry, portlet.getPortletId());
		}

Liferay reading in scheduler Data in PortletLocalServiceUtil.java:

		for (Element schedulerEntryElement :
				portletElement.elements("scheduler-entry")) {
                ....
                			portletModel.addSchedulerEntry(schedulerEntry);
		}
There is obviously no check for duplicates! And unregister does not clear the SchedulerEntries List, nor does redeploy initilize the list anew.

When so when unschedule() is called further action will be performed in QuartzSchedulerEngine.

Unschedule() tries to receive a list of jobKeys or a given Job name when being called. Keys are a combination of jobName and jobGroup and are supposed to be unique by Quartz though uniqueness is not enforced.

Quartz:

		Jobs have a name and group associated with them, which should uniquely identify them within a single      Scheduler.
		Triggers are the 'mechanism' by which Jobs are scheduled. Many Triggers can point to the same Job, but a single Trigger can only point to one Job.

JobDetail is concrete Quartz Job instance with trigger.
On unschedule messageListener is unrgistered and trigger is set to next fire time  = null and state = unscheduled. Finally uschedule removes the Trigger from the job.

"If the related job does not have any other triggers, and the job is not durable, then the job will also be deleted."

Finally Quartz does add the (durable) Job back again without trigger, replacing the old one with a stale version, until ist scheduled with an trigger again.

Now each Job within List scheduled on portlet deploy again.

	protected void initScheduler(
			SchedulerEntry schedulerEntry, String portletId)
		throws Exception {

		String propertyKey = schedulerEntry.getPropertyKey();

		if (Validator.isNotNull(propertyKey)) {
			String triggerValue = null;

			if (_warFile) {
				triggerValue = getPluginPropertyValue(propertyKey);
			}
			else {
				triggerValue = PrefsPropsUtil.getString(propertyKey);
			}

			if (_log.isDebugEnabled()) {
				_log.debug(
					"Scheduler property key " + propertyKey +
						" has trigger value " + triggerValue);
			}

			if (Validator.isNull(triggerValue)) {
				throw new SchedulerException(
					"Property key " + propertyKey + " requires a value");
			}

			schedulerEntry.setTriggerValue(triggerValue);
		}

		if (_classLoader == ClassLoaderUtil.getPortalClassLoader()) {
			portletId = null;
		}

		SchedulerEngineHelperUtil.schedule(
			schedulerEntry, StorageType.MEMORY_CLUSTERED, portletId, 0);
	}
