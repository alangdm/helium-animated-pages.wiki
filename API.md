# Properties

## `animationClasses`
_(type: Object, default: null, required)_

This property is required for the animations to run, it maps which animations to run depending on what the transition will be. 

The properties of this object each represent a different transition rule, the transition rules can be of one of the following types (in order of priority, all the examples asume you have at least two pages which identify respectively as `page1` and `page2`):

- `from_to`: The most specific kind of transition. It defines an animation which will run when both the newly selected page and the previously selected page match with the rule. For example: `page1_page2`.
  - `_to ` is a special subtype of this rule when there was no previously selected page. For example: `_page1`
- `*_to`: It defines an animation which will run when only the newly selected page matches this rule. For example: `*_page2`
- `from_*`: It defines an animation which will run when only the previously selected page matches this rule. For example: `page1_*`
- `default`: It defines an animation which will run when none of the other rules apply.

Any transition rule should be an object with this format: 

```javascript
{
  in: 'inbound_css_animation_class_name',
  out: 'outbound_css_animation_class_name' 
}
``` 

## `attrForSelected`
_(type: String, default: null, optional)_

If set, it will be the name of the attribute used to identify different pages added inside the instance of `helium-animated-pages` (otherwise a the index of the children page will be used).
Any page without this attribute will be ignored and if two pages are found with the same value for the attribute only the first one will be selectable.

# Functions
(coming soon)