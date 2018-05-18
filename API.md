# Properties

## `animationClasses`
_(type: Object, default: null, required)_

This property is required for the animations to run, it maps which animations to run depending on what the transition will be. 

The properties of this object each represent a different transition rule, the transition rules can be of one of the following types (in order of priority):

- `from_to`: the most specific kind of transition. It defines an animation which will run when both the page that's being selected and the previously selected page match with the rule. For example, if you want to make a transition from a page identified as `page1` to one identified as `page2` the rule would be `page1_page2

## `attrForSelected`
_(type: String, default: null, optional)_

If set, it will be the name of the attribute used to identify different pages added inside the instance of `helium-animated-pages` (otherwise a the index of the children page will be used).
Any page without this attribute will be ignored and if two pages are found with the same value for the attribute only the first one will be selectable.