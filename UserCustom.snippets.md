# [[UserCustom extensions|UserCustom extensions]]
### Insert snippets and wrap words with custom text
Adds a dropdown where we can add snippets or wrapping blocks to be inserted in the editor.

<kbd>  
![](https://cloud.githubusercontent.com/assets/1542052/4522532/5833b5de-4d2a-11e4-85b1-a03298bf276a.png)</kbd>


```javascript
(function(userCustom, document, localStorage) {
    /**
     * Insert text at caret
     * (not sure if all of this is needed but was the only one I found, looks like the thing is IExFF)
     * http://stackoverflow.com/a/1064139/1287812
     */
     function insertAtCaret(text) {
         var txtarea = document.getElementById('wmd-input');
         var scrollPos = txtarea.scrollTop;
         var strPos = 0;
         var br = ((txtarea.selectionStart || txtarea.selectionStart == '0') ? 
             "ff" : (document.selection ? "ie" : false ) );
         if (br == "ie") { 
             txtarea.focus();
             var range = document.selection.createRange();
             range.moveStart ('character', -txtarea.value.length);
             strPos = range.text.length;
         }
         else if (br == "ff") strPos = txtarea.selectionStart;

         var front = (txtarea.value).substring(0,strPos);  
         var back = (txtarea.value).substring(strPos,txtarea.value.length); 
         txtarea.value=front+text+back;
         strPos = strPos + text.length;
         if (br == "ie") { 
             txtarea.focus();
             var range = document.selection.createRange();
             range.moveStart ('character', -txtarea.value.length);
             range.moveStart ('character', strPos);
             range.moveEnd ('character', 0);
             range.select();
         }
         else if (br == "ff") {
             txtarea.selectionStart = strPos;
             txtarea.selectionEnd = strPos;
             txtarea.focus();
         }
         txtarea.scrollTop = scrollPos;
     }
     
     /**
      * Wrap selection with text
      * http://stackoverflow.com/a/1712588/1287812
      */
     function wrapText(openTag, closeTag) {
         var textArea = $('#wmd-input');
         var len = textArea.val().length;
         var start = textArea[0].selectionStart;
         var end = textArea[0].selectionEnd;
         var selectedText = textArea.val().substring(start, end);
         var replacement = openTag + selectedText + closeTag;
         textArea.select().val(textArea.val().substring(0, start) + replacement + textArea.val().substring(end, len));
     }
     
     /**
      * Generates string dd/mm/yyyy with current date
      */
     function getToday() {
         var today = new Date();
         var dd = today.getDate()
             dd = (dd<10) ? '0' + dd : dd;
         var mm = today.getMonth() + 1, // January is 0
             mm = (mm<10) ? '0' + mm : mm;
         var yyyy = today.getFullYear();
         
         return dd+'/'+mm+'/'+yyyy;
     } 
     
    userCustom.onReady = function() {
        if( location.pathname === '/viewer' )
            return;

        var ddwn = '<ul class="nav left-buttons">'
        		 + '<li class="wmd-button-group4 btn-group">'
        		 + '  <select id="my-snippets" class="form-control">'
        		 + '    <option value="default">snippets</option>'
        		 + '    <option value="js">JS</option>'
         		 + '    <option value="php">PHP</option>'
         		 + '    <option value="kbd">kbd</option>'
         		 + '    <option value="lorem">Lorem ipsum</option>'
         		 + '    <option value="today">Today</option>'
        		 + '</select></li></ul>';
        		 
        var snipps = {
            'js':  { start:'\r```javascript\r', end: '\r```\r'},
            'php': { start: '```php\r', end: '\r```\r'},
            'kbd': { start: '<kbd>', end: '</kbd>'},
            'lorem': 'Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.'
        };
        $dropdown = $(ddwn).appendTo($('.navbar-inner'))
        $('#my-snippets')
            .on('change',function(){
                if( 'default' !== $(this).val() ) {
                    var val = $(this).val();
                    
                    // Today has a custom action
                    if( 'today' === val ) 
                        val = getToday();
                    else
                        val = snipps[val];
                        
                    // If the selection has start/end, do wrap; otherwise, insert at caret
                    if( val.start )
                        wrapText(val.start, val.end)
                    else
        	            insertAtCaret( val );
        	            
        	        // Reset dropdown to default position
        	        $(this).val('default');
    	        }
            })
            .css('height','25px')
            .parent().css('top','6px');
    }
    
})(userCustom, document, window.localStorage);
```