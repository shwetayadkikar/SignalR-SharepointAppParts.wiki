### March 30th 2015

Decision made : To create a survey poll app in Sharepoint and show the real time updates to polls in one app part
	
1. Created solution
2. Added project SharePointPollApp (TODO: Add screenshots)
   1. Create new project by selecting App for Sharepoint
   2. Put in your sharepoint tenant Url
   3. Select provider hosted app
   4. Select ASP .NET MVC app
3. Created a new List in the same site collection as the app is installed in (TODO: Add screenshots)
   1. Add an app
   2. Select Custom List
   3. Name : SurveyList
   4. Once created go in settings => create new column
   5. Create a column 'Options' with Multiple Lines text type
   6. Add an entry in the list (Title => Question, Option => one option on each line)
4. In the MVC app web, renamed the Home controller as Survey Controller
5. Creating the app part to submit the survey question's answer:
   * After a lot of googling found a way to access the list in the host web	
	
				`		List surveyList = clientContext.Web.Lists.GetByTitle("SurveyList");
		                    clientContext.Load<List>(surveyList);
		                    clientContext.ExecuteQuery();
		                    CamlQuery query = CamlQuery.CreateAllItemsQuery();
		                    ListItemCollection items = surveyList.GetItems(query);
		                    clientContext.Load<ListItemCollection>(items);
		                    clientContext.ExecuteQuery();
		                    foreach (var item in items)
		                    {
		                        model.Question = item["Title"].ToString();
		                    }
`    

    This code can be found in many blogs but the important thing to remember here is: **When accessing a list from   Host Web (A list created through an app is in the app web) we need to give the app a permission to "Read" in appmanifest. (put exactly the above lines in app manifest irrespective of any tenanat)**

    `
     <AppPermissionRequests>
         <AppPermissionRequest Scope="http://sharepoint/content/sitecollection/web/list" Right="Read"/>
     </AppPermissionRequests>
    `  

  * Created the view to display question and give options for answers