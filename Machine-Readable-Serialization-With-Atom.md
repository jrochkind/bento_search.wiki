We provide a standard way to serialize a `BentoSearch::Results` set of `BentoSearch::ResultItem`s to a machine-readable serialization based on the [Atom](https://tools.ietf.org/html/rfc4287) format. 

While this ought to be able to used in 'feed reader' software expecting an Atom read, it's main motivation is actually more than this: It's been enhanced with metadata elements representing nearly every part of a BentoSearch::Item, so it can be used as a machine-readable serialization of bento_search results, used to construct an API response. 

You can serialize any `BentoSearch::Results` set to enhanced Atom using the `bento_search/atom_results.atom.builder` view template. Atom requires a feed name and author, so you need to provide, or some rather dumb defaults will be used. You might typically add an atom response format to a rails controller action that's already providing an HTML results page, like so:

~~~~ruby
# ...
respond_to do |format|
   format.html # default view
   format.atom do
      render( :template => "bento_search/atom_results",              
              :locals   => {
                 :atom_results     => @results,
                 :feed_name        => "Acme results",
                 :feed_author_name => "MyCorp"
              }      
      ) 
end
~~~~

