bento_search provides a standard display of search results using the `bento_search` helper, which can help you prototype very quickly. In some cases, it's standard display can be good enough for a production app, but in many cases you will want to customize your results. 

The most drastic way to customize your results is simply not to use the `bento_search` helper for results display, you can just write whatever code you want to display the `BentoSearch::Results` object full of `BentoSearch::Items`.  However, the `bento_search` helper includes logic for displaying errors and no-results conditions you may not want to duplicate; and the standard display methods contain a lot of useful things you may not want to duplicate. There are a variety of other ways to customize results without abandoning bento_search's display framework entirely:

## CSS 

The built-in bento_search templates are written to be more-or-less presentable without any CSS at all, but the right CSS can make them a lot more usable.  The built-in templates take advantage of some bootstrap classes -- you certainly don't need to use bootstrap with bento_search, but you may want to manually add some CSS to duplicate some aspects of the bootstrap styles if not using it. You can look at the `sample_megasearch` app to see how results display with bootstrap, and decide if there is some CSS you want to copy to get closer to that. 

With or without bootstrap, the built-in templates try to provide semantic CSS classes (usually prefixed `bento_`) in all the right places to allow flexible styling. 

TODO: suggested_styles asset pipeline include. 

## i18n

Any string literals in built-in templates are provided via Rails [i18n](http://guides.rubyonrails.org/i18n.html) feature; you can use I18n to customize strings, not just for multi-lingualization but if you prefer different strings even in English. 

See default strings and keys in `./config/locales/en.yml`. You can over-ride these piece-by-piece in a `./config/locales/en.yml` in your own app. 

## Helpers and Presenters

## Item Decorators: Customizing links or output on an engine-by-engine basis

## Custom templates

## Partial wrappers
