# [[UserCustom extensions|UserCustom extensions]]

### Auto-link Bible references

Implements [RefTagger](http://reftagger.com/) in the preview panel. Each Bible reference will be linked to that particular Bible passage offsite. You can also mouse over each link for a preview:

[![RefTagger in StackEdit][1]][1]


```javascript
// config
window.refTagger = {
    settings: {
        noSearchClassNames: ['editor-content', 'navbar'],			
        tagChapters: true
    }
};

// create <script>
var refTaggerScript = document.createElement('script');
refTaggerScript.src = '//api.reftagger.com/v2/RefTagger.js';

// append <script>
var firstScript = document.getElementsByTagName('script')[0];
firstScript.parentNode.insertBefore(refTaggerScript, firstScript);

userCustom.onPreviewFinished = function() {
    refTagger.tag();
};
```

 [1]: https://cloud.githubusercontent.com/assets/1326984/7343563/a0478ffc-ec77-11e4-8ccc-38cceacf7363.png