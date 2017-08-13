* `andRuleset` is useless.
Find an alternative, possibly following elm-css.
Maybe "andChildrenWithRuleset", "andDescendantsWithRuleset"?


* Class names can be Union types (what does elm-css do?)
---> Use rtfeldman/elm-css-util:Css.Helpers.toCssIdentifier

* Move StyledHtml.Css to StyledHtml?


* Elm-Css bindings



----------

https://github.com/rtfeldman/elm-css/wiki/Long-Term-Goals

* you want to use names that make sense *within a component*
If you create Login component, within the Login module you want to call classes .root and .container, not .Login-root and .Login-container

* sometimes you don't care about creating a class at all, you just want ONE element to have some specific style.
The way to do this in HTML is by using in-line styles, but they have a couple of big problems:
1) you can't use pseudo-classes
2) browser dev-tools are not as good for in-line style as they are for classes
3) they add lot of clutter to the html

* you want the full power of a programming language to create your CSS: composing together variables and lists and functions that come from different, self-contained modules, even better if it's the same programming language you are using for all the rest


---

in Css.selector docs, explain that "," does not work


--

https://github.com/evancz/react-angular-ember-elm-performance-comparison