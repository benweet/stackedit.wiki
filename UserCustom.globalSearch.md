# [[UserCustom extensions|UserCustom extensions]]
### Global search in documents

By default, StackEdit only searches document titles. This extension creates a button on the sidebar menu that opens a global search dialog box. The first match on the document is highlighted, and clicking the document title opens it.

<kbd>  
![stackedit editor](https://cloud.githubusercontent.com/assets/1542052/4778478/f5e8b286-5bec-11e4-89d5-d6f99dae8469.jpg)</kbd>


```javascript
/**
 * StackEdit Sub Extension
 *
 * Creates a sidebar button with a search for text inside documents feature
 *
 * @package B5F_SearchContent
 * @version 1.0
 * @author brasofilo
 * @license MIT  http://opensource.org/licenses/MIT
 */
    
(function(userCustom, document, localStorage) {
    
    /**
     * Clean linebreaks and white space
     * @package B5F_SearchContent
     */
    $.fn.htmlClean = function() {
        this.contents().filter(function() {
            if (this.nodeType != 3) {
                $(this).htmlClean();
                return false;
            }
            else {
                this.textContent = $.trim(this.textContent);
                return !/\S/.test(this.nodeValue);
            }
        }).remove();
        return this;
    };
    /**
     * Highlight plugin
     * http://stackoverflow.com/a/119473/1287812
     * @package B5F_SearchContent
     */
    $.extend({
        highlight: function (node, re, nodeName, className) {
            if (node.nodeType === 3) {
                var match = node.data.match(re);
                if (match) {
                    var highlight = document.createElement(nodeName || 'span');
                    highlight.className = className || 'highlight';
                    var wordNode = node.splitText(match.index);
                    wordNode.splitText(match[0].length);
                    var wordClone = wordNode.cloneNode(true);
                    highlight.appendChild(wordClone);
                    wordNode.parentNode.replaceChild(highlight, wordNode);
                    return 1; //skip added node in parent
                }
            } else if ((node.nodeType === 1 && node.childNodes) && // only element nodes that have children
            !/(script|style)/i.test(node.tagName) && // ignore script and style nodes
            !(node.tagName === nodeName.toUpperCase() && node.className === className)) { // skip if already highlighted
                for (var i = 0; i < node.childNodes.length; i++) {
                    i += $.highlight(node.childNodes[i], re, nodeName, className);
                }
            }
            return 0;
        }
    });
    $.fn.highlight = function (words, options) {
        var settings = { className: 'highlight', element: 'span', caseSensitive: false, wordsOnly: false };
        $.extend(settings, options);

        if (words.constructor === String) {
            words = [words];
        }
        words = $.grep(words, function(word, i){
            return word != '';
        });
        words = $.map(words, function(word, i) {
            return word.replace(/[-[\]{}()*+?.,\\^$|#\s]/g, "\\$&");
        });
        if (words.length == 0) { return this; };

        var flag = settings.caseSensitive ? "" : "i";
        var pattern = "(" + words.join("|") + ")";
        if (settings.wordsOnly) {
            pattern = "\\b" + pattern + "\\b";
        }
        var re = new RegExp(pattern, flag);

        return this.each(function () {
            $.highlight(this, re, settings.element, settings.className);
        });
    };
    
    var B5F_SearchContent = {
        onCreatePreviewButton: function() {
            return '<button class="btn btn-success" id="btn-search-open" '
                + 'title="Search text"><i class="icon-search"></i></button>'
                + '<div class="dropdown-menu pull-right" id="b5f-modal-search">'
                + '     <header><h3>Search text</h3>'
                + '         <input type="text" id="b5f-search-value" placeholder="search string + enter" value="" />'
                + '     </header>'
                + '     <div id="b5f-search-content"></div>'
                + '</div>';
        },

        onReady: function() {
            var text = 'Resultado da busca :)',
                css = [
                    '#b5f-modal-search { height: 86%; width: 32%; display: none;',
                        'top: 49px; right: 30px; padding-top: 1em; z-index:35 }',
                    '#b5f-modal-search h3 { margin: 5px 0 0; color: #FFF;',
                        'text-shadow: 2px 2px 2px rgba(44,44,44,.47); float: left;',
                        'line-height: .5em; margin-right: 1em;}',
                    '#b5f-modal-search header { height:40px }',
                    '#b5f-search-content {width: 100%; height: 87%; overflow:auto}',
                    '#b5f-search-content ol {padding-left: 18px;}',
                    '#b5f-search-content li {font-size:.8em;border-top: 1px solid #ddd;margin-top: -9px;}',
                    '#b5f-search-content h4 {font-weight: 400;}',
                    '#b5f-search-content pre {margin-top:-1em; padding: 5px;}',
                    '#b5f-search-content pre .important {background-color: #F8FFBD;}',
                    '.search-results { position: absolute; top: 31px;',
                        ' right: 31px; font-style: italic; font-size: .7em;}'
                ],
                appendCSS = function(){
                    $('head').append('<style id="b5f-search-css">' + css.join(' ') + '</style>');
                },
                clickOpenClose = function(){
                    var parent = $(this).parent().parent();
                    if( $('#b5f-search-content').is(':visible') ) { // closing
                        $('#b5f-modal-search').fadeOut();
                    }
                    else { // opening
                        $('#b5f-modal-search').fadeIn();
                        $('#b5f-search-value').focus();
                        $(document).mouseup(clickDocument);
                    }                    
                },
                clickSearch = function(e){
                    if (e.keyCode !== 13) // don't send if not enter key
                        return;
                    
                    var searchstr = $(this).val(),
                        found = searchLocalStorage(searchstr),
                        html = '<span class="search-results" style="display:none">Found ' + found.length + ' matches</span>',
                        gotoDoc = function(e){
                            e.preventDefault();
                            var thisIndex = $(this).data('file-index');
                            var fileDesc = _.find(fileSystem, function(fileDesc) {
                                if ( fileDesc.fileIndex === thisIndex ) 
                                    return fileDesc;
                                return false;
                            });
                            if( fileDesc )
                                fileMgr.selectFile(fileDesc);                            
                        };
                        
                    if( found.length !== 0 ) {
                        html += '<ol>';
                        found.forEach(function(e){
                            var encodedStr = e.context.replace(/[\u00A0-\u9999<>\&]/gim, function(i) {
                                return '&#'+i.charCodeAt(0)+';';
                            });
                            html += '<li><h4><a href="' + e.title 
                                + '" data-file-index="' + e.id + '">' 
                                 + e.title + '</a></h4><pre>' 
                                 + encodedStr + '</pre></li>';
                        });
                        html += '</ol>';
                    }
                    $('#b5f-search-content').html(html);
                    $('#b5f-search-content a').click(gotoDoc);
                    $('#b5f-modal-search .search-results').fadeIn();
                    $("#b5f-search-content pre").highlight(searchstr, { element: 'span', className: 'important' });
                },
                clickDocument = function(e) {
                    var container = $("#b5f-modal-search");
                    if (!container.is(e.target) // if the target of the click isn't the container...
                        && container.has(e.target).length === 0) // ... nor a descendant of the container
                    {
                        container.fadeOut();
                        $(document).unbind( 'mouseup', clickDocument );
                    }
                },
                searchLocalStorage = function(searchstr){
                    var found = [];
                    for(var i in localStorage){
                        if( i.indexOf('file.') === 0 && i.indexOf('.title') > -1 ) {
                            var item = i.replace('.title',''),
                                content = localStorage.getItem(item+'.content'),
                                title = localStorage.getItem(i),
                                index = content.toLowerCase().indexOf(searchstr.toLowerCase());
                            if( index > -1 ) { 
                                var context = content
                                        .substring( index-90, index + searchstr.length + 90 )
                                        .replace(/(\r\n|\n|\r|\t|\s{2,})/gm, '')
                                found.push({'id':item, 'title':title, 'context':context});
                            }
                        }
                    }
                    return found;
                };
            
            $('#b5f-modal-search').appendTo( '.layout-wrapper-l2' );
            $('#b5f-search-content').val(text);
            $('#btn-search-open').click(clickOpenClose);
            $('#b5f-search-value').keyup(clickSearch);
            setTimeout( appendCSS, 2000 );
        },
        
        onPreviewFinished: function() {
            $('#preview-contents a').click(function(e) {
                var anchor,
                    href = $(this).attr('href'),
                    anchorIndex = href.indexOf('#');
                    
                if(anchorIndex !== -1) {
                    anchor = href.substring(anchorIndex);
                    href = href.substring(0, anchorIndex);
                }
                var fileDesc = _.find(fileSystem, function(fileDesc) {
        	        var uriDecode = decodeURI(href);
        	        if(uriDecode == fileDesc.title)
        		        return fileDesc.fileIndex;
                    return;
                });
                if(!fileDesc) {
                    return true;
                }
                e.preventDefault();
                fileMgr.selectFile(fileDesc);
                return false;
            });
        }
   };

    userCustom.onReady = function() {
        if( location.pathname === '/viewer' ) return;     
        B5F_SearchContent.onReady(); 
        
    }         

    userCustom.onCreatePreviewButton = function() {
        var elements = B5F_SearchContent.onCreatePreviewButton();
        var insert = '<div>' + elements + '</div>';
        return $(insert).wrap('<div></div>').parent()[0];
    };

})(userCustom, document, window.localStorage);
```
