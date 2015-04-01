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
5. Created a Survey Model

```       
            public string SurveyId { get; set; }
            public string Question { get; set; }
            public List<string> Answers { get; set; }
            public string SelectedAnswer { get; set; }
```

6. Creating the functionality to submit the survey question's answer:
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

    ```
         <AppPermissionRequests>
         <AppPermissionRequest Scope="http://sharepoint/content/sitecollection/web/list" Right="Read"/>
         </AppPermissionRequests>
    ``` 

  * Created the view to display question and give options for answers

While coding the view and creating the model for it I realized that having a Multiline text field or comma separated list in a single line text field for "Answers" won't do as I need to store the vote count for each answer. I was actually trying to follow the design of already created SmartPoll app. But this single list was not useful to me. So I changed my Survey list to store Question Number and Question and created one more list which stores Survey Answers. (Question Number, Answer, VoteCount) following the same steps as above.

After my lists were created and populated with some test data. I added code to get the Survey model. Here is where I realized now I need my app to have read access on two lists. With above mentioned entry in appmanifest, it asks while installing the app which list you want the app to have read access on and shows a drop down list of all the lists in the site collection. This is not useful for two reasons: 

1. We need the app to read more than one list.
2. User who is installing the app does not know the lists app uses.

After googling for a while I found a solution: 

You have to give the app read/write permission at web scope and not at the list scope. I have given Write permission as we'll need the app to update the vote count column of the list later.

So you have to add below line in the app manifest:


```    
      <AppPermissionRequests AllowAppOnlyPolicy="true">
         <AppPermissionRequest Scope="http://sharepoint/content/sitecollection/web" Right="Write" />
      </AppPermissionRequests>
```


