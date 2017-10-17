# [[UserCustom extensions|UserCustom extensions]]
### Using Fontello icons to display custom checkboxes

Using [fontello icons](http://benweet.github.io/stackedit/res/libs/fontello/demo.html) and translating `[ ]` and `[*]` to icons, it shows like this:

[![checkbox_icons][1]][1]

<sup>From [Feature request: checklist rendering #324 ](https://github.com/benweet/stackedit/issues/324) and #433.</sup>


```javascript
userCustom.onPreviewFinished = function() {
	$('#preview-contents dd').each(function() {
	    $(this).html(function(index,html){
		    return html.replace(/\[\]/g,'<i class="icon-check-empty"></i>');
		});
	    $(this).html(function(index,html){
		    return html.replace(/\[\*\]/g,'<i class="icon-check"></i>');
		});
	});
	$('#preview-contents li').each(function() {
	    $(this).html(function(index,html){
		    return html.replace(/\[\]/g,'<i class="icon-check-empty"></i>');
		});
	    $(this).html(function(index,html){
		    return html.replace(/\[\*\]/g,'<i class="icon-check"></i>');
		});
	});	
};
```

 [1]: https://cloud.githubusercontent.com/assets/4989990/3287354/71d4e2b4-f556-11e3-9ec8-cada923bf9f6.jpg "bigger"