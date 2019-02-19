//  Vue JS Development 

## Add chrome extention for vue devtool.

## Vue instance is root of vue application.

* el property for plugin in div
* {{}} expresion are used to perform various action like display data conditional operations etc.
* v-bind dynamically bind an attribute to an expression  v-bind:src="expression".
example of v-bind       :alt="description"
			:href="url"
			:title="toolTip"
			:class="isActive"
			:style="isStyle"	

* conditional rendering data v-if, v-else, v-else-if.

* v-for for display a list of an array and key is represent a particular data id.

* v-on:click for event binding in vue js eg v-on:click="addToCart" . 

** @mouseover="updateProduct(variant.variantColor)"

** @click event.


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