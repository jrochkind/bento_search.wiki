Bento_search includes an RISCreator class that can be used to serialize any individual BentoSearch::ResultItem to the [RIS format](http://en.wikipedia.org/wiki/RIS_%28file_format%29), which can then be imported into EndNote, used for RefWorks export, etc. 

~~~ruby
    results  = some_engine.search("something")
    item     = results.first
    ris_data = RISCreator.new( bento_item ).export 
~~~

Other export format translations may be provided later, as needed. 

However, using this to actually implement export in a web app can be tricky, because of how a user's transactional flow works in a web app. You'll usually first fetch results and display them to users, and perhaps display them along with an 'export' link.  When the user clicks the export link, and issues a new request to your app -- at that point the app has to figure out what record they were interested in and get an object representing it, so it can be translated to (eg) RIS. 

Bento_search provides a feature where each record can be given an engine-specific unique_id, which can then be used to fetch a record by unique_id.  This feature will likely come in handy for providing exports. You can set up an action in your app that takes a unique id, and create a url routing to it using an individual records unique_id, which might look something like:

     bento_record_path( bento_item.unique_id )

Then in that hypothetical `bento_record` action, you can take the unique id and fetch the single record from the remote service:

     def get
       bento_item = BentoSearch.get_engine("my_engine").get(params[:id])
       respond_to do |format|
          #....
          format.ris {   RISCreator.new( bento_item ).export  }
       end
     end

You might want to register the RIS mime type with your app for this to work smoothly, eg in your `./config/initializers/mime_types.rb, `Mime::Type.register "application/x-research-info-systems", :ris`

Not every engine supports `#unique_id` or the `#get(unique_id)` function -- look in engine source code, or check `some_engine.respond_to?(:get)`.  If an engine supports `#get`, it ought to support `#unique_id` too, but some engines may support `#unique_id` without `#get`. 

## Refworks Export