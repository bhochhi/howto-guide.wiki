[Here](http://codepen.io/ionic/pen/odqCz) is the example from this documentation of [**ionNavView**](http://ionicframework.com/docs/api/directive/ionNavView/) that demonastrates its usages with different states. The history navigation and links on the page page perfectly works with various states. However, with multi leve nested states, you need to specify absolute viewname in the form of ```viewname@statename,``` so that it can target ionNavView where template should be rendered. Check out [this](http://codepen.io/bhochhi/pen/xZbXEN) for the examplae.

Also check [this](http://codepen.io/bhochhi/pen/xZbXEN) out if you use uiView directly with multi level nested states. 

Cheers!!