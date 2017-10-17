# [[UserCustom extensions|UserCustom extensions]]
### Create a fixed TOC navigator
Clone the TOC box and fix it on the top right of the window. The clone is hidden by default, just mouseover that it appears. Sub-items are togglable: [**check GIF**](https://cloud.githubusercontent.com/assets/1542052/4550767/cd6529e2-4e69-11e4-9d59-120e7812a214.gif).

<sup>Inspired by [Feature Request: Option to show the TOC in it's own fixed pane to allow for fast document navigation... · Issue #566](https://github.com/benweet/stackedit/issues/566) and #565.</sup>

<img title="cloned toc box" src="https://cloud.githubusercontent.com/assets/1542052/4550825/6d79903a-4e6a-11e4-9c8e-f697b6b5c746.png" width="300" />

```javascript
/**
* StackEdit extension
* Creates a copy of the TOC and fixes it to the top left
*/

/* Start with subitems open or closed */
var start_toc_open = true;

/* Remove TOC icon from SE sidebar */
var hide_original_toc = true;

/**
* Startup
*/
userCustom.onReady = function() {
    setTimeout(doCloneToc,500);
}

/**
* Update arrows on file change
*/
userCustom.onFileOpen = function ( fileDesc, textContent ) {
    doUpdateTocIcons();
};

/**
* Create the clone
*/
function doCloneToc() {
    // Hide toc from bar
    if( hide_original_toc )
        $('.extension-preview-buttons.animate').find('.table-of-contents').parent().parent().hide();

    // do clone
    $('.extension-preview-buttons.animate').find('.table-of-contents').parent()
        .clone().prependTo('.layout-wrapper-l2').attr('id','my-toc');
    $('<i class="icon-list"></i>').prependTo('#my-toc');
    $('#my-toc h3,#my-toc hr').remove();
    $('#my-toc')
        .hover(function() {
            if ( $('#my-toc ul li').length > 0 ) {
                $('i.icon-list', this).addClass('i-list-right');
                $(this).stop().animate({ 'opacity':1, 'right':'-2px' }, 200 );
        	}
        },function() {
            if ( $('#my-toc ul li').length > 0 ) { 
                $(this).stop()
                    .animate({ 'opacity':.65, 'right':'-240px' }, 400, function(){ 
                        $('i.icon-list', this).removeClass('i-list-right');
                    });
    	    }
        });

    appendCSS();
    doUpdateTocIcons();
}

/**
* Add custom CSS to the head
*/
function appendCSS() {
    $('head').append('\
    <style id="title-css">\
            #my-toc {position:fixed; top:96px; display:block; width:260px; overflow:scroll; max-height: 75%; right: -240px; opacity:.65;}\
            #my-toc .toc { margin-left: -30px !important; }\
            #my-toc .toc ul li { margin-left:-20px }\
            #my-toc i.icon-list { position: absolute; left: 0; color: #BC2222; }\
            #my-toc i.i-list-right { left: initial; right: 0; }\
            #my-toc i.icon-ellipsis { color: #eee; }\
            #my-toc i.icon-angle-righte { cursor: s-resize; }\
            #my-toc i.icon-angle-downe { cursor: e-resize; }\
            #my-toc i.icon-angle-right, #my-toc i.icon-angle-down { cursor: cell; }\
        </style>'
    );
}

/**
* Add TOC toggle arrows
* 
*/
function doUpdateTocIcons() {
    if ( $('#my-toc .toc ul li').length > 0 ) {
        $('#my-toc').show();
		$('#my-toc .toc li').each( function(){ 
			if( $(this).find('ul').length > 0 ) {
			    // First level starts open
				if( !$(this).parent().parent().hasClass('toc') && !start_toc_open ) {
				    $(this).prepend('<i class="icon-angle-right" />'); 
				    $(this).find('ul').toggle();
				} else {
				    $(this).prepend('<i class="icon-angle-down" />'); 
				}
			
				// Click on arrows
				$('i',this).click( function() {
					if( $(this).hasClass('icon-angle-right') ) {
						$(this).removeClass('icon-angle-right').addClass('icon-angle-down'); 
					} else {
						$(this).removeClass('icon-angle-down').addClass('icon-angle-right'); 
					}
					$(this).parent().find('ul').toggle();
				});
			} else {
			    // Empty icon to compensate the extra width from icon-angle
			    $(this).prepend('<i class="icon-ellipsis" />'); 
			}
		});
    } else {
        $('#my-toc').hide();
    }
}
```