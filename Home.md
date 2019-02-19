##  Vue JS Development 

* Add chrome extention for vue devtool.

* Vue instance is root of vue application.

* el property for plugin in div
* {{}} expresion are used to perform various action like display data conditional operations etc.
* v-bind dynamically bind an attribute to an expression  v-bind:src="expression".
example of v-bind       :alt="description"
			:href="url"
			:title="toolTip"
			:class="isActive"
			:style="isStyle"

* The double mustaches interprets the data as plain text, not HTML. In order to output real HTML, you will need 
  to use triple mustaches: <div>{{{ raw_html }}}</div>

* Mustaches can also be used inside HTML attributes: <div id="item-{{ id }}"></div>

# JavaScript Expressions
* So far we’ve only been binding to simple property keys in our templates. But Vue.js actually supports the full power of JavaScript expressions inside data bindings: 

{{ number + 1 }}
{{ ok ? 'YES' : 'NO' }}
{{ message.split('').reverse().join('') }}
	
* conditional rendering data v-if, v-else, v-else-if.

* v-for for display a list of an array and key is represent a particular data id.

* v-on:click for event binding in vue js eg v-on:click="addToCart" . 

** @mouseover="updateProduct(variant.variantColor)"

** @click event.


# Filters
  *Vue.js allows you to append optional “filters” to the end of an expression, denoted by the “pipe” symbol:

   ---{{ message | capitalize }}

* Filters can be chained:

{{ message | filterA | filterB }}

* Filters can also take arguments:

{{ message | filterA 'arg1' arg2 }}

#
v-on Shorthand
<!-- full syntax -->
<a v-on:click="doSomething"></a>
<!-- shorthand -->
<a @click="doSomething"></a>


//  ## 
Vue.component('product', {

template: 
		`<div>
		<h1>i am component</h1>
		</div>`,

data() {
return{
					<= return a freash data object for each component.
}
}


})





// ##***


**** Props => a custome attribute for passing data into our components.