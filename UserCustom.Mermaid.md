#[[UserCustom extensions|UserCustom extensions]]
###Mermaid diagrams/flowcharts

Implements [Mermaid](http://knsv.github.io/mermaid/) in the preview panel.

### Extension code snippet
```javascript
// add CSS file
    var head  = document.getElementsByTagName('head')[0];
    var link  = document.createElement('link');
    link.rel  = 'stylesheet';
    link.type = 'text/css';
    link.href = 'https://cdn.rawgit.com/knsv/mermaid/6.0.0/dist/mermaid.css';
    link.media = 'all';
    head.appendChild(link);

// load javascript requirements
$('#preview-contents .language-mermaid').addClass("mermaid");
require.config({ paths: { "mermaid" : "https://cdn.rawgit.com/knsv/mermaid/6.0.0/dist/mermaid" } });
require( ["mermaid"], function ($) { mermaid.initialize({ startOnLoad:false, cloneCssStyles: true }); mermaid.init(); } );

// hook into preview change events
userCustom.onPreviewFinished = function() {
    $('#preview-contents .language-mermaid').each(function(){
        // grab the section ID to reuse in the mermaid SVG element ID
        var sectionName = $(this).parent().parent().attr('id');
        var sectionId = sectionName.substring(sectionName.lastIndexOf("-")+1);
        var renderId = "mermaidGraph-" + sectionId;
        $(this).html(function(index, html){
            return mermaid.render(renderId, $.parseHTML("<div>"+html+"</div>")[0].innerText)
        })
    });
};
```

### Example mermaid snippets:

```
\`\`\`mermaid
graph LR
stepA-->stepB
stepB-->stepC
stepA-->stepC
\`\`\`
```

and
```
\`\`\`mermaid
graph TB
         subgraph one
         a1-->a2
         end
         subgraph two
         b1-->b2
         end
         subgraph three
         c1-->c2
         end
         c1-->a2
\`\`\`
```

NOTE: in the examples, the backslash in \`\`\` should be removed