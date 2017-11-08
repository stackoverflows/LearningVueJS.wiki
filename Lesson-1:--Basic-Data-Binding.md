
Need root div
~~~
<div id = "root">
 // .. Rest of content

</div>
~~~

Then you need to define root Vue object:
~~~
var  app = new Vue({
    el: "#root",
    data: {
         desc = "Hello World"
    }
});
~~~


Next bind elements:

~~~
<input type = 'text' v-model = "desc" />
~~~
Or you can display the text in html:
~~~
<p>Our description: {{desc}} </p>
~~~

