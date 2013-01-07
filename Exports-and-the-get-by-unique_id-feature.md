Bento_search includes an RISCreator class that can be used to serialize any individual BentoSearch::ResultItem to the [RIS format](http://en.wikipedia.org/wiki/RIS_%28file_format%29), which can then be imported into EndNote, used for RefWorks export, etc. 

~~~ruby
    results  = some_engine.search("something")
    item     = results.first
    ris_data = RISCreator.new( bento_item ).export 
~~~

Other export format translations may be provided later, as needed. 

However, using this to actually implement export in a web app can be tricky, because of how a user's transactional flow works in a web app. You'll usually first fetch results and display them to users, and perhaps display them along with an 'export' link.  When the user clicks the export link, and issues a new request to your app -- at that point the app has to figure out what record they were interested in and get an object representing it, so it can be translated to (eg) RIS. 
